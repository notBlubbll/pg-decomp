# Client network core

How `pgCore.dll` moves packets. The client mirrors the server: a receive pump
walks a datagram and splits reliable from unreliable, a dispatcher routes IDs,
and every reliable packet is acked immediately.

This page was read from the code; none of it has been checked against a
running server.

## Objects

| Object | Size | Notes |
|---|---|---|
| connection object | `0x15234` bytes | allocated by `0x46E380` through `0x5240A0`, stored at `gameObj + 0x130` |
| callback sub-object | at `conn + 0x10D04` | its first dword is the vtable `0x6611C4`; most network functions take this in `ECX` |
| ack tracker | at `conn + 0x10D48` | per-connection reliable state |
| network client | 52 bytes | global pointer at `0x6839B4`; the game tick reads `global + 8` |

## Receive pump `0x519B40`

Called each tick with the socket. It:

1. reads one datagram of up to 512 bytes with `recvfrom`,
2. walks the packets inside it using a running offset,
3. computes each packet's length from a switch on the packet ID,
4. passes the packet to vtable slot 0 for IDs below `0x80`, or slot 1 with the
   sequence number for IDs of `0x80` and above.

### Length table

| ID | Length |
|---|---|
| `0x00` | 42 |
| `0x0A` | 19 |
| `0x7D` | 2 |
| `0x7E` | 37 |
| `0x02`, `0x0B` | 1 |
| `0x03` and most 6-byte IDs | 6 |
| `0x04` | 7 |
| `0x05`, `0x96`, `0xA0`, `0xBB`, `0xBC` | 16 |
| `0x06`, `0x07`, `0x8E`, `0x9C`, `0xB2` | 24 |
| `0x08` | 32 |
| `0x83` | 12 |
| `0x85`, `0x86`, `0x8F`, `0x99`, `0x9D`, `0xB0` | 20 |
| `0x9A` | 22 |
| `0xB3` | 10 |
| `0xB5` | 34 |
| `0xB7` | 18 |
| `0x7F`, `0x97`, `0xBD` | 4 |
| `0x01`, `0x9B`, `0x9F`, `0xAF`, `0xB1`, `0xB9`, `0x91`, `0x92`, `0x94` | 8 |

Variable-length IDs take their length from a field in the packet:

| ID | Length |
|---|---|
| `0x09` | 4 + `u16` at offset 2 |
| `0x80` | 16 + byte at offset 11 |
| `0x81` | 8 + `u32` at offset 2 |
| `0x84` | 6 + 8 × (count byte at offset 4) |
| `0x87`, `0x88` | 6 + length byte at offset 5 |
| `0x89`, `0x8A` | 12 + (`u32` at offset 8 >> 16) |
| `0x8D` | 10 + `u16` at offset 8 |
| `0x90` | `(u16 at offset 4 & 0x1FF) + 6` — a payload byte count plus header, not an entry count times a fixed stride |
| `0x98` | 20 + 2 × ((`u32` at offset 16 >> 8) & 0x3F) |
| `0x9E` | 8 + byte at offset 4 |
| `0xA5` | 20 + byte at offset 16 |
| `0xA6` | 6 + 2 × byte at offset 4 |
| `0xAA`, `0xBA` | 16 + byte at offset 15 |
| `0xB4` | 24 + byte at offset 23 |

An unknown ID or a packet that does not fit in the datagram drops the rest of
the datagram.

## Dispatcher `0x524B70`

It takes the packet, its length, a source address and a sequence number.

**Source check:** a datagram from any address other than the configured peer
(the peer IP is stored at `conn + 0x10D30`) is dropped unopened.

**Before connecting** (the flag at `conn + 0x1C` region is clear) it handles
four IDs:

| ID | What the client does |
|---|---|
| `0x01` subtype 1 | stores the peer tick and sets the phase to 8 |
| `0x01` subtype 2 | marks the connection as up and allocates the 928-byte game object |
| `0x00` | passes the reason byte to a virtual notify |
| `0x0A` | calls `0x526BF0` |

**After connecting** it switches on the packet ID, covering about 40 IDs
through the jump table at `0x526A7C` with the index table at `0x526B24`
(indexed by ID minus 5). Unhandled IDs go to `0x526A55`.

### World-sync sequence check

For the four world-sync channels the client keeps a last-sequence byte at
`conn + 0x1DD` and a quality counter at `conn + 0x1E0`:

```
delta = (packet[1] - last) & 0xFF
drop if delta == 0        (duplicate)
drop if delta > 0x80      (more than 128 behind)
drop if delta > (conn+0x1DC - conn+0x1DD) & 0xFF
on accept: last = packet[1]
```

So the client accepts a sequence number that is ahead by 0 to 128 and drops
one that is at or behind it.

### Reliable chunk reassembly

The dispatcher's `0x80` and `0x81` cases are the chunk stream; see
[`../protocol/chunks.md`](../protocol/chunks.md).

## Acking and reliable send

**Every reliable packet is acked immediately.** The ack handler is the block
at `0x526A40`, and it calls `0x52E780`, which:

1. walks the tracker's pending list,
2. on a head match frees the record and frees all following records already
   marked acked (cumulative ack),
3. on any other match only marks the record acked,
4. if the record had been resent, or the retry counter
   (retry counter limit `8`) at tracker `+0x4E` has been reached, calls
   `0x52E880`,
5. else increments the retry counter.

`0x52E880` folds an RTT sample into 8 slots at tracker `+0x28` to `+0x44` and
keeps the average at tracker `+0x48`.

### Sending a reliable packet `0x52E5F0`

Takes the packet and its size. It:

1. allocates a 20-byte record,
2. stamps the deadline (current tick plus 100 ms plus twice the average RTT),
3. copies the packet and stamps its sequence from tracker `+0x10` at
   record `+0xC`,
4. appends the record and increments the pending count,
5. advances the counter at tracker `+0x10` by one, wrapping at `0xFFFF`.

The packet's own bytes 2 and 3 are written by the builder from the same
counter before this call, for example:

```
mov ax, [edi+0x10]      ; sequence from the tracker
mov [ebp-2], ax         ; into packet bytes 2..3
```

### Resend walker `0x52E6E0`

Each tick it:

1. skips acked and expired records,
2. copies up to 64 records into one outgoing datagram,
3. gives up after 10 resends and returns 0, which the caller treats as a
   disconnect,
4. re-arms the deadline to now plus 100 ms plus twice the average RTT.

The datagram is sent by `0x526D70` with `sendto` to the peer address.

### Ack builder `0x526D00`

The client's ack packet is 4 bytes and sent immediately on receiving a
reliable packet:

```
[0] 0x7F
[1] 0
[2..3] the sequence number of the packet being acked
```

The same builder also records the packet for duplicate suppression into a list
at `conn + 0x10D44`.

The server's ack builder is `0x4A1F20`. An earlier note that the client shared
that address was wrong: `0x4A1F20` exists only in the server binary.

## Input sampling and the camera

The client's input path does not read key or mouse memory directly inside the
samplers — it reads latches the game loop maintains.

`0x455490` builds the modifier byte as the OR of six key latches at
`conn + 0xC484`..`0xC48A`, plus two vtable-gated buttons at `0xC3DD`/`0xC3DE`.
`0x455350` takes two x87 `ST(0)` floats, clamps them to `0xFFF` and `0x7FF`, and
sets bit `0x80` from `conn + 0xC48B`.

All the writers live in the tick `0x447AB0`, through the slot-keyed helper
`0x4F1090`:

| Offset | Field |
|---|---|
| `+0xC48D`, `+0xC48E` | the quantized aim yaw byte and pitch nibble |
| `+0xC489`, `+0xC48A` | toggle latches |
| `+0xC3DD` | a button debounced over 200 ticks |
| `+0xC484`, `+0xC488` | momentary key latches |

The camera position comes from a render-rig struct at `conn + 0x10`, reached
through renderer vfuncs `+0x178`/`+0x17C` on `conn[0x523]`. Its angles are
seeded from the player entity's `+0x1C` in radians, scaled by 180/π into
`conn + 0xC428`/`0xC42C`, then modified by mouse delta at `+0xC448`, sensitivity
at `+0xC44C`..`0xC450`, orbit at `+0xC42...`, free-spin at `+0xC434` and zoom
smoothers at `+0xC43C`..`0xC440`. **No direct `camX`/`camZ` feed is visible**, so
the world-sync camera fields are not what drives the local camera.

Entity deltas flow through the dispatcher's case-9 batch into a per-entity
`vtable + 0x14` parse, and they **snap-apply**. There is no client-side blend of
the received world-sync packets: the staging block that cases 5 to 8 write has
**zero readers** anywhere in `pgCore.dll`, confirmed by exhaustive constant, index
and alias searches.

An earlier version of this page described the `cur*t + prev*(1-t)` interpolation as
the scheme that smooths received entity movement. That was wrong. The blend exists,
but it belongs to **local prediction** in `0x456940`, which runs at
`t = 0.025 / maxAxisDist` per tick and does **not** extrapolate past the last
received position. Remote entities are not smoothed on the client at all — they
snap to each server update.

The dispatcher's cases 5 through 8 stage their payload into a snapshot block at
`ECX + 0x654`: an id pair at `+0x654`, a 12-bit float at `+0x658`, packed
coordinates at `+0x660`/`+0x668`, and for case 8 a full eight-dword byteswapped
resync with light divided by 255 at `+0x674`, plus a quality counter that moves by
±1. Nothing reads that block.

| Server function | Client counterpart |
|---|---|
| `0x49C710` receive pump | `0x519B40` receive pump, same 512-byte buffer and length switch |
| the connect handler `0x49F450` | the connection tick `0x526DC0`, which assembles the 42-byte `0x00` packet inline and sends it raw through `0x526D70` |
| `0x49E0F0` inbound dispatch | `0x524B70` dispatcher; builders found for `0x8F`, `0x97` (`0x524AA0`), `0x9F` (`0x528B50`) and `0xBC` (`0x5292A0`) |
| `0x4A7000` server ack tracker | `0x526D00` ack builder |
| `0x4A6E70` server reliable send | `0x52E5F0` client reliable send (same queue-node shape) |
| `0x49DBA0` auth result (`01 02 ...`) | the dispatcher's pre-connect `0x01` cases |

**The connect packet is built inline, not by a builder.** `0x526DC0` writes the
ID, the version word `0x17`, a 16-byte credential blob read from
`conn+0x10F05..0x10F16`, the 20-byte player name from `conn+0x43BC..0x43C0`
and the version byte from `conn+0x30E6`, then calls `0x526D70` with size 42.
The byte layout is in [`../protocol/overview.md`](../protocol/overview.md).
`0x529310`, once thought to build it, sends only a 4-byte `0xBD` probe: the
ID, an unwritten byte, and the sequence number.

The path from HTTP login to that first datagram is `0x46AD30` (the HTTP login
reply handler) → `0x46BF00` (server list) → `0x46E9C0`/`0x46E310` → `0x46E380`
→ the connection constructor `0x5240A0` → the tick `0x526DC0`. The
pre-connect gate is `conn+0x10D1D`, set after the auth POST and cleared on
accept, with up to 3 retries on a 4000 ms timer.

The server's own reliable path is the dispatch vtable slot `+0x04`
(`0x49F3A0`), which tracks the client's sequence in a 64-entry window and
silently drops a reliable packet whose retry counter has reached its limit.

The client's outgoing packet `0x03` (6 bytes) **has** been found: it is the
`CONCAT31(uVar2,3)` frame in the connection tick `0x526DC0`, sent raw with
`sendto` at line 215851. See [`../protocol/packets.md`](../protocol/packets.md)
for the layout.