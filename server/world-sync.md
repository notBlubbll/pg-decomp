# World sync stream

After a player has joined, the server sends a steady stream of small
unreliable packets describing nearby players and entities. There are four
channels, `0x05` to `0x08`, each with its own one-byte sequence number.

## Where they are sent

All four are built and sent from the main network tick, `0x4A0310`, in a loop
that visits every player slot.

## When each channel is sent

| Channel | Condition on the player object |
|---|---|
| `0x06` | `player + 0x43` is set, `player + 0x4E` is clear and `player + 0x25` is clear |
| `0x05` | `player + 0x4E` is set |
| `0x07`, `0x08` | not yet traced |

The three state bytes therefore select the channel:

- A player in the "loaded but not yet fully in world" state is sent with
  `0x06`.
- Once `player + 0x4E` is set, the same player is sent with `0x05` instead.

## Packet layouts

| Channel | Size | Layout |
|---|---|---|
| `0x05` | 16 | `[05][seq][posX:f32][posZ:f32][yaw:u16]` |
| `0x06` | 24 | `[06][seq][posX:f32][posZ:f32][camX:f32][camZ:f32][yaw:u16]` |
| `0x07` | 24 | same shape as `0x06` |
| `0x08` | 32 | `[08][seq][posX:f32][posY:f32][posZ:f32][camX:f32][camY:f32][camZ:f32][flags][light]` |

These layouts come from an earlier analysis of the batch builder `0x4AF920`
and have not yet been re-checked against the Ghidra output.

`yaw` packs the facing angle with flag bits:

```
yaw = (angle & 0xFFF)
    | 0x1000 if flag147
    | 0x2000 if flag66
    | 0x4000 or 0x8000 for state
```

## Sequence byte

Byte 1 of each packet is a per-connection sequence number that advances by one
per packet on that channel. The client drops a packet whose sequence number is
more than 128 behind the last one it accepted.

## What starts the stream

The client sends two small packets after it receives the first entity data:

1. `0x97`, a 4-byte packet. On the server this is the **player join** handler.
   It calls `0x49E060`, which spawns the player, and announces
   `<name> joined the game`.
2. `0x9F`, an 8-byte packet carrying a state byte and a state word. The server
   appends it to a list at `dispatch + 0x3414`.

The order seen in live traffic is:

```
server: first entity data
client: 0x97
server: begins sending 0x06
client: 0x9F
server: begins sending 0x05 continuously
```

The match with the conditions above is clear in its outcome but not yet proven
step by step:

- `0x97` triggers the spawn. The spawn must succeed before the `0x06` branch
  can run, because that branch needs `player + 0x43` to be set. The code that
  sets `player + 0x43` during the spawn has not been located.
- The main network tick reads the list filled by `0x9F`. The `0x05` branch
  needs `player + 0x4E` to be set. The code that sets `player + 0x4E` from a
  queued `0x9F` record has not been located.

Both links are marked unverified until those two writes are found.

## State bytes on the player object

| Offset | Role |
|---|---|
| `+0x25` | must be clear for the `0x06` branch |
| `+0x43` | set: the player is active in the world |
| `+0x4E` | set: the player is fully in world; switches `0x06` to `0x05` |
| `+0x74`, `+0x78` | last position given by a `0xBC` movement update |

## Rules for a replacement server

- Do not send `0x05` until the client has sent `0x9F`. In live traffic the
  client only sends `0x9F` after it has received `0x06`.
- Do not send `0x06` until the client has sent `0x97`.
- Keep one sequence counter per channel per player and advance it by one for
  each packet.
- Advance the counter only when a packet is actually sent. A gap larger than
  the client's window makes later packets look stale.
