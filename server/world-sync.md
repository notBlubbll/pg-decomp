# World sync stream

After a player has joined, the server sends a steady stream of small
unreliable packets describing nearby players. There are four channels,
`0x05` to `0x08`.

## Where they are sent

All four are built and sent from the main network tick, `0x4A0310`. The tick
loops over the 64 player slots and sends with `sendto`. A slot receives the
stream only if it is connected, has a player object and has a valid peer
address. There is no separate timer: every run of the tick processes the loop.

## Which channel a player gets

The channels are one decision tree, tested in this order for each player:

| Condition on the player object | Channel |
|---|---|
| `player + 0x43` is clear | `0x08` |
| `player + 0x43` is set, `player + 0x4E` is clear, `player + 0x25` is clear | `0x06` |
| `player + 0x43` is set, `player + 0x4E` is clear, `player + 0x25` is set | `0x07` |
| `player + 0x4E` is set | `0x05` |

So each player is sent on exactly one channel per tick, and moves from `0x08`
to `0x06` or `0x07` to `0x05` as its state bytes change.

## Packet layouts

Every channel begins with the channel ID and one sequence byte. The sizes are
confirmed from the code. The meaning of the payload fields is taken from an
earlier analysis of the client and is not confirmed by the server code, which
only shows which player fields are copied.

| Channel | Size | Layout |
|---|---|---|
| `0x05` | 16 | `[05][seq][posX:f32][posZ:f32][yaw:u16]` |
| `0x06` | 24 | `[06][seq][posX:f32][posZ:f32][camX:f32][camZ:f32][yaw:u16]` |
| `0x07` | 24 | same shape as `0x06`, built with a different 4-byte value |
| `0x08` | 32 | `[08][seq][posX:f32][posY:f32][posZ:f32][camX:f32][camY:f32][camZ:f32][flags][light]` |

For `0x08`, the three position values come from the player object at
`+0x28`, `+0x2C` and `+0x30`, and the last byte is
`round(player[0x11] * 255)`.

**This is the correct triple.** `game/entities.md` used to claim
`+0x28`..`+0x30` were zeroed. They are not: the spawn-area director writes a
random walk step into them, and the monster spawn path copies a vector from
`0x498470` into them. `+0x1C/+0x20/+0x24` is the other triple, committed by the
physics tick `0x498920` and read by `vtable +0x5C` getPosition. See
[`../game/entities.md`](../game/entities.md) under "Creature behaviour".

## Packed yaw word

The 16-bit word at the end of `0x05`, `0x06` and `0x07` is built the same way
in each:

```
word = (player[0x10] & 0x0FFF)
     | 0x1000 if player + 0x93 is set
     | 0x2000 if player + 0x42 is set
     | 0x4000 or 0x8000 for per-slot state 1 or 2
```

Bits 14 and 15 hold a two-bit state. The low 12 bits are believed to be the
facing angle; that comes from the earlier client analysis.

## Sequence byte

The sequence byte is **one server-wide counter** at `owner + 0x2219`, not one
per channel or per player.

- It starts at 0 when the stored value is `0xFF`.
- Otherwise each tick stores the old value and sets the counter to old + 1.
- It wraps from `0xFF` to 0.

So every sync packet sent in the same tick carries the same sequence byte, and
the byte advances by one per tick. The client's rule for accepting a sequence
value (drop if it is more than 128 behind) comes from an earlier client
analysis and has not been re-checked.

## State bytes on the player object

| Offset | Role |
|---|---|
| `+0x10`, `+0x11` | source of the yaw word and of the `0x08` light byte |
| `+0x25` | selects `0x06` or `0x07` |
| `+0x28`, `+0x2C`, `+0x30` | position values sent in `0x08` |
| `+0x42`, `+0x93` | two flag bits in the yaw word |
| `+0x43` | clear: the player is sent on `0x08` |
| `+0x4E` | set: the player is sent on `0x05` |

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

The outcome matches the decision tree, but two steps are still not proven:

- `0x97` triggers the spawn, but the join path does not write `+0x43`. The
  `0x97` handler calls `0x49E060`, which calls `0x4C0D50`, and neither
  contains a store to `+0x43`. The only demonstrable `+0x43 = 1` write is the
  monster spawn inside `0x469620`, which sets it on the new monster when the
  spawn area's own `+0x43` is set.
- `+0x4E` is set to `1` in exactly one place in the whole dump: the physics
  tick `0x498920`. Every other store to it clears it. So the `0x9F` handler
  does not set it directly; the code that reads the queued `0x9F` records and
  drives the tick to set it has not been found.

Both links are marked unverified until those two writes are found.

## Rules for a replacement server

- Do not send `0x05` until the client has sent `0x9F`. In live traffic the
  client only sends `0x9F` after it has received `0x06`.
- Do not send `0x06` until the client has sent `0x97`.
- Send each player on one channel per tick, following the table above.
- Advance one sequence counter by one per tick and put it in every sync packet
  sent in that tick.
