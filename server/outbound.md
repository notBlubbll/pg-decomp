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
| `0x83` | `0x4A4B10` | 12 | entity target set | one player |
| `0x84` | `0x4A33A0` | 5 + 8 per entry | queued updates exist | one player |
| `0x88` | `0x4A4640` | 5 + text length | chat or server message | every connected player |
| `0x89`, `0x8A` | `0x4A3F50`, `0x49F8F0` | 12 + body | an entity comes into view | one player |
| `0x8B`, `0x8C` | `0x4A3F50` | 6 | an entity leaves view | one player |
| `0x8C` | `0x4A4810` | 6 | a player leaves | every other player |
| `0x8D` | `0x4A43E0` | 10 + n | an entity changes state | the entity's owner |
| `0x90` | `0x4A3680` | variable | inventory changes | one player |
| `0x95` | `0x4A45E0`, `0x4A0310` | 6 | a request is rejected | one player |
| `0x96` | `0x4A4BA0` | 13 | movement accepted | one player |
| `0x9B` | `0x4A31B0` | 8 | every 60 s and at join — world config seed word | one player |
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
| `0x7E` | `0x49E0F0` | 37 | LAN discovery reply: server name, player counts, password flag, query echo — see [lan-discovery.md](lan-discovery.md) |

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
| `0A 02` | kicked by an admin; the player name follows at offset 2 | `0x49D570` |
| `0A 03` | refused because of a ban | `0x49F8F0` |
| `0A 04` | server shutting down | `0x49DDD0` |
| `0A 05` | could not authenticate | `0x49DBA0` |
| `0A 06` | took too long, 120 s past the deadline | `0x4A0310` |

**Only bytes 0 and 1 are ever written.** The remaining 17 bytes are uninitialized — the
sender's raw store is a single fused word write such as
`mov word ptr [esp+0x64], 0x40A`. The client reads only byte 1, plus the name at
offset 2 for the `0A 02` kick subtype, so the rest is unobservable.

## Confirmed layouts

### `0x82`: keepalive

6 bytes: ID, unwritten byte, sequence number, then a 2-byte value from
`conn + 0x48`.

The payload is a per-connection word stored on the **receiving** connection object
itself, not any player or entity field. What `conn + 0x48` measures is now resolved: it is the
**mean of the last eight acknowledgement round-trips in milliseconds** — each sample is
`now - sendTime`, shifted right by three (`>> 3`) into the running mean. It is neither client
activity nor an echo of anything the client sent.

### `0x84`: queued updates

```
[0]    0x84
[2..3] sequence number
[4]    entry count
[5..]  count entries of 8 bytes each
```

The entries are copied from a per-player queue at
`owner + slot * 0x10 + 0x8448`. Each entry is a **(region X, region Y)** pair in
region-grid units, pushed by `0x4A3240` from the region unload and distance-cull
paths. See [`../protocol/packets.md`](../protocol/packets.md).

### `0x83`: the player was placed at a position

11 bytes: ID, unwritten byte, sequence number, then `X` as a 4-byte int at
`[4..7]` and the low 3 bytes of `Y` at `[8..10]`.

**The semantics were the interesting part.** The builder ends with a tail call to
`0x4C1610` passing the same two values, and that function treats them as **integer
world-grid coordinates**: it fires owner vtable `+0x84` for the eight neighbours
around the point, then walks a square with the same per-slot view-radius getter the
`0xAB` handler uses, calling the region lookup for each cell inside
`dx² + dy² < (r-1)*r + r/4`.

So `0x83` is not an "entity target set". It is **"this player has been placed at
(X, Y)"** — a position notice, paired with a full re-sync of chunk visibility
around the new location. Units are grid cells.

One caveat: the declared buffer spans 12 bytes, so byte 11 — the high byte of `Y` —
may or may not reach the wire. The transmit length lives in a register the
decompiler does not show.

### `0x88`: chat

```
[0]    0x88
[1]    never written
[2..3] sequence number of each receiving slot's own connection
[4]    text length
[5..]  text
```

Three things worth knowing:

- **The sequence is per receiver.** The builder loops the 64 slots and fetches each
  connected slot's own sequence, so a broadcast chat produces a different sequence
  per player.
- **There is no terminator field.** The text is framed solely by the length byte.
- **Messages over about 126 characters are silently dropped** — a guard wraps the
  whole broadcast loop, and the sender is not told.

An off-by-one is flagged but unresolved: the pseudocode computes the length byte as
`strlen(text) - 1`, not `strlen`. Settling it needs a captured packet.

### `0x9B`: the 60-second tick

4 bytes, header and sequence only — **the payload is empty.**

The builder does load a dword from `(vtable + 0x4C result) + 0x148` into a buffer
slot, but at the documented 4-byte wire size it does not reach the wire. Either it
is a dead store or the real size is 8. Flagged, not resolved.

### `0xAD`: small action

5 bytes: ID, unwritten byte, sequence, then the **low byte of the word at
object `+4`**. Offset `+4` is the standard entity-id word in this codebase, so the
payload is the low byte of the acting or affected entity's id.

### `0xAC`: view distance accepted

5 bytes: ID, unwritten byte, sequence, then a radius byte.

**It does not echo the client's `0xAB` value.** Byte `[4]` is the server's
*persisted per-slot* radius at `owner + slot + 0xB128`, read **before** the handler
stores the new value. The reply therefore tells the client what the radius *was*,
not what it now is.

The clamped copy of the current request sits at buffer byte `[5]`, which drops off a
5-byte wire. One earlier note recorded this packet as 6 bytes; the documented capture
size is 5. Either way the semantics stand.

That persisted byte is initialised at join from the client's connect value at packet
offset `0x28`, clamped to 4..8, and overwritten only at the end of each `0xAC` run.
The runtime clamp is 6..8.

### `0x8D`: an entity changed state, not a block

**This was documented as "block modification". That is wrong.** `0x8D` is built by
`0x4A43E0` (owner vtable `+0x160`) and carries an entity serialization:

```
[0]       0x8D
[1]       never written
[2..3]    sequence
[4..5]    subject entity id, u16
[6]       tag byte
[7..8]    serialized length, u16
[9..]     the serialized blob, at most 0x1E8 bytes
```

It is triggered by entity state changes routed through `FUN_004A5E80` with tags
**2, 6, 7, 8 and `0x4F`** — not by block edits at all.

### `0x90`: fragmented inventory sync

Built by `0x4A3680` (owner vtable `+0x134`).

```
[0..3]    ID, unwritten byte, sequence
[4..5]    control word: cursor | 0x200 (force) | param_3 << 10
[6..]     TLV records: {u8 inventory index, then len data bytes}
```

The dirty mask is at `player + 0x220`/`+0x224` covering the 56 slots, with the
records themselves at `player + 0x97`, stride 7. **Record lengths come from the
tag-to-length table in `FUN_004864C0`**:

| Tag | Length |
|---|---|
| `0x00`, `0x7B`, `0x7A` | 1 |
| `0x01`, `0x8F` | 4 |
| `0x8E` | 2 |
| `0xA0`, `0x99`, `0x3C`, `0x98`, `0x9B`, `0xC8`, `0x8D` | 3 |
| anything else | 7 |

### `0xA5`: region or area data

Built by `0x4A4E90` (owner vtable `+0xE8`). The documented layout was wrong in three ways and is
corrected here — the builder was re-read at instruction level, because the Ghidra pseudocode for it
misleads: it shows no length write at all and models the blob buffer as starting at offset 17, which
is exactly what produced the old "raw blob at 14, no length" reading.

```
[0]       opcode 0xA5
[1]       never written (stack garbage) — send 0
[2..3]    seq, u16 LE
[4..5]    Y, u16  — round-half-away-from-zero of the float arg
[6..7]    pad    — never written; send 0
[8..11]   X, u32 — same rounding
[12..15]  Z, u32 — same rounding
[16]      N, the blob length in bytes — must be non-zero or the client skips the copy
[17..19]  pad
[20..20+N) blob
```

The three coordinates are **three independent float arguments** (`ebp+0xC`, `ebp+0x10`,
`ebp+0x14`), each negated-adjusted by ±`0.5` from `0x52B4E0` by the sign test and converted by
`FUN_0051A030`. They are **not** chained digests, and their widths differ — Y is stored as `u16`,
X and Z as `u32`.

**The shipped builder has an off-by-three bug.** It writes the length byte at offset 16 and
enqueues `L + 20` bytes, both consistent with the 20-byte header above — but its blob copy
destination is `lea eax,[ebp-0x17]`, i.e. **offset 17, three bytes early**. A correct build would
use `ebp-0x14`. There is exactly one copy site in the whole function (the disassembly runs from
`0x4A4E90` to `ret 0x18` at `0x4A4F8C` and contains no write to `ebp-0x14`).

The client, by contrast, is self-consistent: its validator expects `byte[16] + 0x14`
(`byte16 + 20`), its handler reads the length from byte 16 and the blob from offset 20, and the
server's own send-size calculation also assumes 20. So the server's length field, its send size and
the client's parse all agree on a 20-byte header; only the server's payload copy deviates.

Consequence on the wire, stated as arithmetic inference rather than observation: with the stock
server, `blob[0..2]` land in the pad zone and are lost, the client copies bytes 20..19+N, and the
frame's final 3 bytes are uninitialised stack that the client ingests as the blob tail. Framing is
unaffected, so coalescing and sequence gating still work — only the blob content is shifted. Also
indicative: the security cookie sits at `F+36`, so any `N ≥ 20` would smash it, which suggests the
shipped blobs are all under 20 bytes.

An emulator should **emit the layout above with the blob at 20**. That is not a workaround for the
server bug — it is what the client parses, and the validator, the handler and the server's own size
calculation all already assume it. Only bit-exact replication of the broken feature would require
copying at 17, and no evidence says any client ever got a usable blob out of the stock path.

A sibling caller at dump lines 143204–143215 fans the same packet out with the same
chunk-viewer gate as `0xA6`. Sent to one slot.

### `0xA6`: entity list for a chunk

Built by `0x4A4F90` (owner vtable `+0xEC`).

```
[0..3]    ID, unwritten byte, sequence
[4]       count, 2 to 9
[5..]     count × u16 entity ids
```

The chunk is resolved from `entity[0]` by dividing by 64 to get the grid cell, then
the region lookup. It fans out to every slot whose `chunk + 0xCD[slot]` is 1 — the
per-slot region viewer byte, the same gate the distance cull maintains.

### `0xA8` and `0xAE`: entity owner values

Both are keyed the same way: the owner is the player slot equal to the entity's
`dword[1]`.

| Packet | Builder | Size | Payload |
|---|---|---|---|
| `0xA8` | `0x4A3980` (vtable `+0x138`) | 6 | a value byte, then `(param_4 & 0x7F) \| 0x80` |
| `0xAE` | `0x4A3A10` (vtable `+0x13C`) | 5 | a value byte only |

`0xAE` is `0xA8` minus the second value and its bit-7 set flag.

### `0xB2` to `0xB6`: the entity detail family

**What selects between them:** `FUN_0047ABB0`, a handler-claim walk over the
`owner + 0x4A4` chain. It returns a type from 1 to 5, plus a sub-index out-parameter
that feeds `0xB3` and `0xB4`. When nothing claims, the builder falls through to
`0xBA`.

All five read their data through a *provider* object, using `vtable +0x18` and
`vtable +0x1C` as indexed accessors.

**`0xB2`** (type 1, about 21 bytes):

| Offset | Source |
|---|---|
| `[4..5]` | word at provider `+0x14` |
| `[6..7]` | provider `vtable +0xC` |
| `[8..9]` | `ceil(ms at provider +0x28 / 1000)`, or `0xFFFF` |
| `[10..13]` | gap, not written |
| `[14]` onward | up to four records via `vtable +0x18` / `+0x1C`; the interleave order is unresolved |
| last byte | `player + 0x368 == id && player + 0x36A` |

**`0xB3`** (type 2, about 10 bytes): the id byte (low byte of provider `+0x14`),
a sub-index below 4, `vtable +0x18(idx)`, the word at `provider + 0x2C + idx`, and
`vtable +0x1C(idx)`. The field order remains ambiguous.

**`0xB4`** (type 3, 22 plus name): a record from the provider's vector at
`+0x7C`/`+0x80`.

| Offset | Source |
|---|---|
| `[6..7]` | word at `(record + 0xC object) + 4`, conditional |
| `[8..15]` | the two dwords at record `+0` and `+4` |
| `[16..17]` | word at record `+8` |
| `[18]` | byte at record `+0x15` |
| `[20]` | name length |
| `[21]` | flags — **bit 0 is required or the record is skipped**; bit 3 sets both `0x8` and `0x10` |
| `[22]` onward | name, at most 32 bytes, from record `+0x20` |

**`0xB6`** (type 5, 6 bytes) is a heartbeat: sequence plus the word at provider
`+0x14`, and it arms a 10-second timer by setting `provider + 0x74 = 10000`.

### `0x89` and `0x8A`: entity enters view

One builder serves both (`0x4A3F50`), with an identical **12-byte** header. An earlier
version of this page gave 11 bytes and had the sequence and entity id in the wrong
order:

```
[0]    0x8A normally, 0x89 in one case
[1]    never written
[2..3] sequence number
[4..5] entity id
[6..7] entity type
[8]    entity class byte (the object's +0x18)
[9]    never written
[10..11] size of the entity data that follows
[12..] entity data
```

The size guard is strictly `measured < 0x1E9`, i.e. under 489 bytes of body; at or above
it nothing is sent.

**There are no length-prefixed name or animation fields.** That reading came from a
capture-era guess. Names ride inside the body as fixed-width fields — for a Monster the
name is 47 bare bytes taken from `+0x96` at body offset 38 — so an emulator encodes a
fixed record per type, not a string.

What selects `0x89`: exactly one producer, the region-driven broadcast `FUN_004A3DC0`,
which loops all 64 slots requiring slot-active, `region + 0xCD + slot == 1`, the entity's
own visibility getter non-zero, and the region transient gate clear. Every other path
uses `0x8A`: directed batch enter-view (`FUN_004A2830`), player join (`FUN_0049F8F0`),
and region-crossing transitions (`FUN_004A3EB0`). The client's only opcode-dependent act
is a single vtable call taking `1` when the opcode was `0x89`.

### `0x96`: movement accepted

**16 bytes on the wire**, not 13: ID, unwritten byte, sequence number, two 4-byte
coordinates, a flag byte, a yaw byte, then two padding bytes that are the spillover of a
fused 4-byte store at offset 14. The yaw byte is computed from the player's facing angle
at `player + 0x18`:

```
yaw = round((angle / 3.1415927) * 128 + 256.5)
```

The server only sends it when the flag byte is zero or the new coordinates differ from
the old ones. Note that the client decodes the yaw with no unbiasing, so the `+256.5`
term must be reproduced verbatim rather than corrected.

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
