# Outbound packets

Every packet the server sends to clients, with the function that builds it.
All of them go through one of two paths:

- **Reliable** (ID `0x80` and above): the builder fills a buffer and queues it
  with `0x4A6E70`.
- **Unreliable** (below `0x80`): the builder calls `sendto` directly. Only the
  main network tick `0x4A0310` and the connection functions do this.

This page was read from the code; none of it has been checked against a
running server.

## Common header

Reliable packets share one header shape:

| Offset | Size | Meaning |
|---|---|---|
| 0 | 1 | packet ID |
| 1 | 1 | not written by most builders |
| 2 to 3 | 2 | outgoing sequence number from `conn + 0x10` |

The connection object is `owner[slot * 4 + 0x5AC4]`.

## Reliable sender `0x4A6E70`

It takes a packet buffer and four 4-byte arguments. It:

1. allocates a 20-byte queue node,
2. copies the packet into it and records its length,
3. reads the sequence number from `conn + 0x10` and stores it in the node,
4. advances the sequence number by one,
5. appends the node to the connection's send queue.

The four arguments are stored on the connection at `+0x14` to `+0x20` for the
first packet queued. Their meaning is not known.

## Builders

Sizes are the buffer sizes seen in the code. The exact number of bytes put on
the wire for a reliable packet is set at the send call and could not be read
from the pseudocode.

| ID | Builder | Size | Built when | Sent to |
|---|---|---|---|---|
| `0x82` | `0x4A0310` | 6 | every 4 seconds | each connected player |
| `0x83` | `0x4A4B10` | 11 | entity target set | one player |
| `0x84` | `0x4A33A0` | 5 + 8 per entry | queued updates exist | one player |
| `0x88` | `0x4A4640` | 5 + text length | chat or server message | every connected player |
| `0x89`, `0x8A` | `0x4A3F50`, `0x49F8F0` | 11 + entity data | an entity comes into view | one player |
| `0x8B`, `0x8C` | `0x4A3F50` | 6 | an entity leaves view | one player |
| `0x8C` | `0x4A4810` | 6 | a player leaves | every other player |
| `0x8D` | `0x4A43E0` | variable | block modification | one player |
| `0x90` | `0x4A3680` | variable | inventory changes | one player |
| `0x95` | `0x4A45E0`, `0x4A0310` | 6 | a request is rejected | one player |
| `0x96` | `0x4A4BA0` | 13 | movement accepted | one player |
| `0x9B` | `0x4A31B0` | 4 | every 60 seconds | one player |
| `0x9E` | `0x4A3CA0`, `0x4A3B10` | variable | block update | one player |
| `0xA2` | `0x4A0310` | 6 | player stat changed (bit 0) | one player |
| `0xA3` | `0x4A0310` | 6 | player stat changed (bit 1) | one player |
| `0xA5` | `0x4A4E90` | variable | region data | one player |
| `0xA6` | `0x4A4F90` | 4 + 2 per entry | entity list | eligible players |
| `0xA8` | `0x4A3980` | 6 | entity owner value | the entity's owner |
| `0xA9` | `0x4A0310` | 5 | player value changes | one player |
| `0xAA` | `0x4A0310` | 14 or more | every fifth tick | one player |
| `0xAC` | `0x4A4CC0` | 5 | view distance accepted | one player |
| `0xAD` | `0x4A5150` | 5 | small action | one player |
| `0xAE` | `0x4A3A10` | 5 | entity owner value | the entity's owner |
| `0xAF` | `0x4A0310` | 8 | player stat changed (bit 2) | one player |
| `0xB2` | `0x4A0310` | about 21 | entity detail, type 1 | one player |
| `0xB3` | `0x4A0310` | about 10 | entity detail, type 2 | one player |
| `0xB4` | `0x4A0310` | 22 + name | entity detail, type 3 | one player |
| `0xB5` | `0x4A0310` | 34 | entity detail, type 4 | one player |
| `0xB6` | `0x4A0310` | 6 | entity detail, type 5 | one player |
| `0xB7` | `0x4A2630` | 18 | directed data update | one player |
| `0xBA` | `0x4A0310` | 16 + name | named definition (item or ability) | one player |
| `0xBB` | `0x4A34F0` | 16 | broadcast payload | connected players |

The network tick `0x4A0310` builds many of these in one place. It keeps a
queue of pending updates per player, and for each entry sends one of `0xB2` to
`0xB7` or `0xBA` according to the entry's type:

| Queue type | Packet |
|---|---|
| 1 | `0xB2` |
| 2 | `0xB3` |
| 3 | `0xB4` |
| 4 | `0xB5` |
| 5 | `0xB6` |

## Unreliable packets

| ID | Builder | Sent when |
|---|---|---|
| `0x05` to `0x08` | `0x4A0310` | every tick, see [world-sync.md](world-sync.md) |
| `0x09` | `0x4A1F20` | part of the world snapshot |
| `0x0A` | `0x49DBA0`, `0x49DDD0`, `0x49F8F0`, `0x4A0310` | disconnect notice (19 bytes) |
| `0x7E` | `0x49E0F0` | LAN discovery reply (37 bytes) |

### `0x09` world snapshot section

`0x09` is not a packet on its own. `0x4A1F20` writes it as a section inside the
snapshot buffer that `0x4A0310` sends with `sendto`.

```
u16   0x0009
u16   byte count of the records that follow
then, per entity:
  u16   entity id
  u8    visibility state
  ...   entity data, as serialised by the entity (at most 489 bytes)
```

### Disconnect notices (19 bytes)

| First two bytes | Meaning | Sent by |
|---|---|---|
| `0A 03` | refused because of a ban | `0x49F8F0` |
| `0A 04` | server shutting down | `0x49DDD0` |
| `0A 05` | could not authenticate | `0x49DBA0` |
| `0A 06` | took too long | `0x4A0310` |

## Confirmed layouts

### `0x82`: keepalive

6 bytes: ID, unwritten byte, sequence number, then a 2-byte value from
`conn + 0x48`.

### `0x84`: queued updates

```
[0]    0x84
[2..3] sequence number
[4]    entry count
[5..]  count entries of 8 bytes each
```

The entries are copied from a per-player queue at
`owner + slot * 0x10 + 0x8448`. What an entry contains is not known, because
the code that writes them was not found.

### `0x83`: entity target

11 bytes: ID, unwritten byte, sequence number, then two 4-byte values passed in
by the caller.

### `0x88`: chat

```
[0]    0x88
[2..3] sequence number
[4]    text length, at most 125
[5..]  text
```

### `0x89` and `0x8A`: entity enters view

```
[0]    0x8A normally, 0x89 in one case
[2..3] entity id
[4..5] sequence number
[6..7] entity type
[8]    entity byte at +0x18
[9..10] size of the entity data that follows
[11..] entity data, at most 488 bytes
```

`0x49F8F0` also builds `0x8A` when a player joins, once for each player
already in the world.

### `0x96`: movement accepted

13 bytes: ID, unwritten byte, sequence number, two 4-byte coordinates, a flag
byte and a yaw byte. The yaw byte is computed from the player's facing angle
at `player + 0x18`:

```
yaw = round((angle / 3.1415927) * 128 + 256.5)
```

The server only sends it when the flag byte is zero or the new coordinates
differ from the old ones.

### `0x8B` and `0x8C`: entity leaves view

6 bytes: ID, unwritten byte, sequence number, entity id. `0x8B` is used when
the entity's byte at `+7` is zero and `0x8C` otherwise.

When a player leaves, `0x4A4810` sends `0x8C` with the leaving player's slot
number in place of the entity id.

### `0x9A`: player info

21 bytes: ID, unwritten byte, sequence number, slot number, then the 16-byte
player name. Sent during the join sync by `0x49F8F0`.

### `0xA6`: entity list

```
[0]    0xA6
[2..3] sequence number
[4]    count
[5..]  count values of 2 bytes each
```

### `0xB5`: full player stats

34 bytes, taken field by field from the player object at offsets `+0x14`,
`+0x8C`, `+0x90`, `+0x92`, `+0x93`, `+0x97`, `+0x99`, `+0x9A`, `+0x9E`,
`+0xA0`, `+0xA1`, `+0xA5` and `+0xA7`. Which stat each one is has not been
worked out.

### `0xB7`: directed update

18 bytes: ID, unwritten byte, sequence number, a 2-byte value, three bytes,
an unwritten byte, then two 4-byte values.

### `0xBA`: named definition

```
[0]    0xBA
[2..3] sequence number
[4..7] value
[8..11] value
[12..13] value
[14]   cooldown in seconds
[15]   name length, at most 32
[16..] name
```

## Not fully confirmed

- The exact number of bytes put on the wire for each reliable packet.
- Byte 1 of most packets, which the builders never set.
- The contents of the `0x84` entries.
- Packet `0xAA` beyond byte 13.
- Packet `0xB2` beyond byte 9, the byte order of `0xB3` at bytes 4 and 5,
  and how flags and name length share bytes 20 and 21 of `0xB4`.
- The first 4 and last 4 bytes of `0xBB`.
- The meaning in game terms of most fields.

## Also found

`0x4A3B10` is a general send helper: it takes the packet ID and payload as
arguments, which is why a search for fixed IDs does not find it. Several other
vtable functions pass IDs through in the same way: `0x4A4B10`, `0x4A4BA0`,
`0x4A4CC0`, `0x4A4E90`, `0x4A4F90`, `0x4A5150` and `0x4A43E0`.
