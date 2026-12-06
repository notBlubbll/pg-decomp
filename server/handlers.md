# Inbound packet handlers

The server reads each datagram in `0x49C710` and hands every packet to the
dispatch at `0x49E0F0`. The dispatch looks the packet ID up in an index table
and jumps to one of 30 handlers.

| Table | Address | Contents |
|---|---|---|
| Handler jump table | `0x49F260` | 30 function addresses |
| Handler index table | `0x49F2D8` | 190 bytes, one per packet ID `0x03` to `0xBD` |

## Finding the player

The dispatch matches the datagram's source address and port against a 64-entry
table at `dispatch + 0x192` (16 bytes per slot). The matching entry gives the
slot, 0 to 63. A datagram from an address that is not in the table is not
dispatched.

In every handler the packet buffer is addressed as `EDI`. Offsets below are
from the first byte of the packet. Bytes 1 to 3 are read but not used by most
handlers.

## Sequence byte

The dispatch object holds one server-wide sequence byte at `dispatch + 0x3430`.
Handlers compare the sequence byte in the packet against it, modulo 256.

## Rejection packet `0x95`

A 6-byte reliable packet built by `0x4A45E0`:

| Offset | Meaning |
|---|---|
| 0 | `0x95` |
| 2 to 3 | reliable sequence number |
| 4 | **echoed tag** — a byte copied from the originating client packet, not a server-chosen reason (see [`../protocol/packets.md`](../protocol/packets.md)) |

Bytes 1 and 5 are not initialised by the builder.

## Handlers

The server acts on 25 packet IDs. Every other ID goes to handler 29, which
does nothing.

| Handler | Address | Packet ID | Size | What it does | Reply |
|---|---|---|---|---|---|
| 0 | `0x49E2BE` | `0x03`, `0x04` | 6, 7 | input update: stores the packet in per-slot rings | none |
| 1 | `0x49E400` | `0x0B` | 1 | calls a function that does nothing | none |
| 2 | `0x49E29E` | `0x7F` | 4 or more | ack: passes the sequence number to `0x4A7000` | none |
| 3 | `0x49E41A` | `0x85` | 20 | block placement request | `0x95` on failure |
| 4 | `0x49E53F` | `0x86` | 20 | interact request | `0x95` on failure |
| 5 | `0x49E5A7` | `0x87` | 134 max | chat text or console command | `0x88` for chat |
| 6 | `0x49E613` | `0x8E` | 24 | player action: stores a derived byte at `player + 0x316` | none |
| 7 | `0x49E77A` | `0x8F` | 20 | player action with a target position | `0x95` on failure, `0x9E` on success |
| 8 | `0x49E899` | `0x91` | 8 | move an inventory item between slots | `0x90` |
| 9 | `0x49E8C7` | `0x92` | 8 | drop an item into the world | `0x90` |
| 10 | `0x49E8EF` | `0x93` | 6 | select the active hotbar slot | none |
| 11 | `0x49E91D` | `0x94` | 8 | activate an object: resolves the entity through a cached resolver filtered on the dead flag, then writes a per-slot interaction triple (`0x2A10`/`0x2A90`/`0x2B90`, state 5). An earlier note here called it a mount request; no consumer of those cells exists anywhere in the dump, so it is effectively bookkeeping | none observed |
| 12 | `0x49EA12` | `0x97` | 4 | player join: spawns the player | chat "joined the game" |
| 13 | `0x49EA29` | `0x98` | 20 + 2n | blueprint outline | none |
| 14 | `0x49EBA2` | `0x99` | 20 | blueprint place | none |
| 15 | `0x49EC45` | `0x9C` | 24 | block hit or break request | `0x90`, or `0x95` on failure |
| 16 | `0x49ED85` | `0x9D` | 20 | block request, second form | `0x90`, or `0x95` on failure |
| 17 | `0x49EE3A` | `0x9F` | 8 | queues a state update | none directly |
| 18 | `0x49EEA8` | `0xA0` | 16 | block placement or destruction | `0x90` |
| 19 | `0x49EED9` | `0xA1` | 6 | use held item | `0x90` |
| 20 | `0x49EF35` | `0xA4` | 6 | equipment or item combination | `0x90` |
| 21 | `0x49EF07` | `0xA7` | 6 | sets the player byte at `player + 0x316` | none |
| 22 | `0x49EF63` | `0xAB` | 6 | view distance | `0xAC` |
| 23 | `0x49EF8D` | `0xB0` | 20 | spawn or enter a box-range entity | see below |
| 24 | `0x49F00E` | `0xB1` | 8 | move an item into a container | none from the handler |
| 25 | `0x49F076` | `0xB8` | 6 | use an item by id | none |
| 26 | `0x49F0DB` | `0xB9` | 8 | use an item by id with an action byte | none |
| 27 | `0x49F143` | `0xBC` | 16 | movement update: commits two grid cells, randomises facing | `0x96` only when the cell pair changed |
| 28 | `0x49F16E` | `0xBD` | 4 | **inert** — see below | none |
| 29 | `0x49F239` | all others | any | does nothing | none |

All 30 handlers are located and their behaviour read from the code; none of it has been
checked against a running server. **"Decoded" is a stronger claim than the evidence
supported**, though: several handlers had their size and callee recorded without their
payload bytes being named. Where a payload is still only described by size, that is stated
rather than implied.

### `0xBD`: accepted, dispatched, inert

Handler 28 makes one vcall — owner vtable `+0xE4`, which resolves to `FUN_004C2880` (56
bytes) on the server vtable at `0x52ACC4`:

```c
if ((byte)slot < 0x40) {
    if (vtable[+0x60](slot, 0))            // slot liveness
        if (vtable[+0x5C](slot))           // player object
            FUN_004ACE60();
}
```

**Server vtable slot `+0x60` is a zero stub.** It resolves to `FUN_0044D9B0`, whose raw
bytes are `32 c0 c2 08 00 cc cc cc` — `xor al,al` / `ret 8` / padding. So the liveness test
always fails, `FUN_004ACE60` is never reached, and the packet does nothing observable.

Two consequences worth recording:

- An emulator need not implement `0xBD` beyond accepting a 4-byte datagram and ignoring it.
  It is *not* a connect probe despite its shape, and it is not the connect path either.
- This independently confirms, from a second call site, that **every path gated on server
  vtable `+0x60` is dead**. The monster despawn sweep's proximity-survival check was already
  documented as unreachable for this reason; `0xBD` is a second instance.

One discrepancy flagged rather than merged: slots `+0xE8`, `+0xEC` and `+0xF0` of this same
vtable all point at `0x501C01`, so the AreaData broadcast attributed elsewhere to "owner
vtable `+0xE8`" must belong to a *different* object's vtable. That attribution needs
re-checking before an emulator relies on it.

## Packet layouts

### `0x03` and `0x04`: input update

The handler checks the sequence byte, then stores the packet's bytes in
per-slot rings inside the dispatch object (five byte rings at
`dispatch + 0x5D34` to `+0x5E34` and a 64-bit mask at `+0x5E74`). It also calls
`0x4E7730` and records the result. What consumes these rings has not been
traced.

Writes happen in full only when the packet's sequence byte is less than 64 ahead
of the server's byte.

### `0x7F`: ack

The sequence number is taken from bytes 2 and 3 of the packet. This confirms
the ack layout in [`../protocol/reliable.md`](../protocol/reliable.md).

### `0x85`: block placement

A 20-byte packet. The handler takes two integers from the packet, which are in
units of 1/64 block, and converts them to block coordinates. It then either:

- **fast path:** queues the request without validation, when the packet's
  sequence byte is 1 to 39 ahead of the server's byte, or
- **validation:** calls `0x4C33B0`, which checks that the player's position is
  within 10 blocks of the target.

If validation fails, the server sends `0x95`.

### `0x86`: interact

A 20-byte packet. The handler calls `0x4C3A70`, which applies the same distance
check as `0x85` with a 100.0 squared-distance limit, but with an override keyed on
**bit 13 of packet byte 13**, with the override value taken from **packet byte 14**.

**That is not server state — it is client-supplied.** An earlier version of this
page described it as a flag bit at offset +8 of the connection object, and another
pass could find no writer for it because there isn't one: the object being tested
is the dispatcher's own stack copy of the packet payload. Disassembly confirms the
tested object is `param_1`, the payload copy.

So the effect is that a client can force the entity-type code to `-2` and bypass
the `{5, 2, -2, -3, -4, -5}` gate entirely, by setting bit 5 of byte 13 and
supplying byte 14. **Any client can do this.** Treat it as an unvalidated input,
not as a privilege.

When the bit is clear, the type test runs first and the distance test applies.

### `0x87`: chat and console commands

| Offset | Size | Meaning |
|---|---|---|
| 0 | 1 | `0x87` |
| 1 to 3 | 3 | not used |
| 4 | 1 | text length |
| 5 | length | text |

The text is capped at 127 characters. A tokenizer (`0x4A6290`) splits it into a
command word and up to 8 arguments, then passes them to the command interpreter
at `0x49D570`.

The command `say <text>` is chat. The server prints it on its own console and
sends it to every player as a `0x88` packet through the reliable sender.

Other commands are console or admin commands. Only `say` sends a packet to
players, so this handler is not an inventory transfer.

### `0x8E`: player action

A 24-byte packet. The handler derives a 6-byte value from the packet and the
player's stored action record, then calls `0x4C47F0`, which stores it at
`player + 0x316`. No position is validated.

### `0x8F`: player action with target

A 20-byte packet. The **client builder is `0x528300`** (288 bytes), and the full
20-byte layout is now known from that side, which corrects the earlier note that
only bytes 14 to 17 carried data:

| Offset | Size | Source on the client |
|---|---|---|
| 0 | 1 | `0x8F` |
| 1 | 1 | never written |
| 2 to 3 | 2 | sequence, from `conn+0x10D48 → +0x10` |
| 4 to 7 | 4 | `param_2`, a dword argument |
| 8 to 11 | 4 | `param_3`, a dword argument |
| 12 to 13 | 2 | `param_1[1] \| ((param_1[2] & 0xF0) << 4)` |
| 14 | 1 | `(param_1[3] >> 2 & 0x30) \| (param_1[2] & 0xF)` |
| 15 | 1 | `param_1[3] & 0x3F` |
| 16 | 1 | `param_1[4]` |
| 17 | 1 | `param_1[5] >> 7`, a single top bit |
| 18 | 1 | `param_4` |
| 19 | 1 | never written |

On the server the handler copies the payload into a local struct and reads **all
four dwords**, then splits each byte out: byte 12 feeds a bit field, byte 13 is a
flag that sets or clears bit `0x8000` of a local, and byte 14 is passed to the
reject helper `0x4A45E0`. Bytes 15 and 18 to 19 are unused by the server. The
call goes through owner vtable slot `+0x90`, which is almost certainly
`0x4C45B0` — it takes an entity id byte and accepts the same
`{5, 2, -2, -3, -4, -5}` type set.

The server does not treat `0x8F` as a position update, so the earlier layout
`[8F][seq][x][y][z][yaw]` is wrong. Note also that `0x528300` is the exact
builder; the earlier guess of `~0x5282B0` was off by `0x50`, and `0x5282B0` is a
hash-map lookup, not a packet builder.

**The handler's vtable slot was misidentified.** Raw vtable slot `+0x90` resolves
to **`0x4C2E30`**, which is the real `0x8F` implementation: it inverts the
client's exact coordinate bit-packing, applies a distance check of 100 or less,
and calls `0x4ECC90` as the place action. `0x4C45B0` — which an earlier version of
this page named as the `0x8F` target — actually sits at slot **`+0xA4`** and is the
entity interact-or-use handler. The two are different functions with different
purposes.

### `0x91`: move inventory item

| Offset | Size | Meaning |
|---|---|---|
| 4 to 5 | 2 | count |
| 6 | 1 | source inventory slot |
| 7 | 1 | destination inventory slot |

Calls `0x4C4810`, which moves or swaps the stacks and sends an inventory
update `0x90`.

| Offset | Size | Meaning |
|---|---|---|
| 4 to 5 | 2 | count |
| 6 | 1 | inventory slot |

Calls `0x4C4E20`, which places a dropped-item entity in front of the player
and sends `0x90`.

### `0x93`: select the active hotbar slot

| Offset | Size | Meaning |
|---|---|---|
| 4 | 1 | slot, must be below 10 |

Calls owner vtable `+0xB8` = `0x4C5450`, a distinct 38-byte hotbar-slot selector. It
bounds-checks with `cmp al, 9 / ja` and forwards to `0x4ACC20`.

**An earlier note flagged this as disputed**, reading `0x93` as an NPC interaction
that reached `0x494AB0`. That was wrong. `0x93` and `0x94` call two adjacent but
distinct owner vtable slots — `+0xB8` and `+0xBC` — and `0x93` never reaches
`0x494AB0`. The hotbar reading in this page was correct all along.

### `0x94`: open a conversation on a creature

Reaches `0x4C5480` through owner vtable `+0xBC`, then the entity's `vtable + 0x9C` =
`0x494AB0`, which resolves a conversation pair, emits packet `0xB7`, and sets the
creature's conversation state.

**There is no mount system.** An earlier version of this page described `0x94` as a
mount request with a rider slot and a dismount. That reading is retracted — see
[`../game/entities.md`](../game/entities.md) under "Engaging a creature".

### `0x97`: player join

Only the packet ID is used. The handler calls `0x49E060` with the slot, which
spawns the player, and broadcasts `<name> joined the game` through the chat
sink. The player's joined flag at `owner + 0xB0E8 + slot` is set to 1.

The server does not read the three bytes the client sends after the ID.

### `0x98`: blueprint outline

| Offset | Size | Meaning |
|---|---|---|
| 4 | 4 | base X |
| 8 | 4 | base Z |
| 14 to 16 | 3 | two 12-bit values |
| 17 | 1 | bits 0 to 5: point count (at most 32); bits 6 and 7 must be 0 |
| 18 | 2 per point | point offsets from the base |

The handler builds a polygon from the points and stores it on the player at
`player + 0x234`, `+0x238` and `+0x23C`. A point count of zero clears the
stored outline. More than 32 points drops the packet.

### `0x99`: blueprint place

A 20-byte packet. It carries the same two 12-bit values as `0x98` and rebuilds
the stored outline through `0x4C2910`. No validation and no reply.

**The place handler's store is refuted.** `0x4C2910` is a three-argument
wrapper with no store to `player + 0x234` anywhere in its body: `param_1` is
unused, `param_2` is a slot handed to owner vtable `+0x5C`, and `param_3` must
be zero before it calls owner vtable `+0xF4` and then `0x438EA0`. The store at
`player + 0x234` belongs to **`0x4C2950`**, which zeroes `+0x234`, `+0x238` and
`+0x23C` when freeing the outline pair. So the blueprint outline is proven only
for `0x4C28C0`, and the place path ends in a cleanup function, not a store.

### `0x9F`: state update

| Offset | Size | Meaning |
|---|---|---|
| 4 | 1 | state byte |
| 6 to 7 | 2 | state word |

The handler appends a 12-byte record to a list at `dispatch + 0x3414`. A record
with the same slot, byte and word as one already in the list is dropped.

The main network tick reads this list. See
[`world-sync.md`](world-sync.md) for how it relates to the sync stream.

### `0xA0`: block placement or destruction

| Offset | Size | Meaning |
|---|---|---|
| 4 to 7 | 4 | block coordinates or face |
| 8 to 11 | 4 | hit distance |
| 12 to 13 | 2 | block coordinates |
| 14 | 1 | flags; bit 0 selects place or destroy |

Calls `0x4C3EE0`, which raycasts from the player's position and either places a
block, throws an item or uses a tool. It then sends `0x90`.

### `0x9C` and `0x9D`: block requests

Two forms of the same request. Both carry a chunk reference followed by a block
record, and both are handled by `0x4C54C0`.

| Packet | Size | Chunk reference | Block record |
|---|---|---|---|
| `0x9C` | 24 | bytes 4 to 11 | bytes 12 to 23 |
| `0x9D` | 20 | bytes 4 to 11 | bytes 12 to 19 |

The block record holds a position, a block type, a rotation and a key byte.
The record is decoded byte by byte in the shared worker `0x4C54C0`, and the bit
positions are proven:

| Record byte(s) | Reading | Meaning |
|---|---|---|
| byte 0 bit 7 | sign-tested | mode flag: set selects the alternate emitter `0x41A120`, clear uses `0x4193D0` plus the `0xA6` broadcast |
| byte 0 bits 0–6 | `& 0x7f` | block type — only `0x30`, `0x31` and `0x32` act; everything else falls through |
| byte 0 | `& 0xFFFFFFAF \| 0x2F` | a normalisation mask applied before the type is forwarded (bit 4 cleared, bits 0–3 and 5 forced) |
| bytes 4–5 | `u16` word | forwarded verbatim and echoed back |
| byte 1 + byte 2 bits 4–7 | `(b2 & 0xF0) << 4 \| b1` | a 12-bit coordinate |
| byte 2 bits 0–3 + byte 3 bits 6–7 | `(b2 & 0xF) \| ((b3 >> 2) & 0x30)` | a 6-bit coordinate term, added to a `*0x40` chunk base |
| byte 3 bits 0–5 | `& 0x3F` | a 6-bit column, `chunk*0x40 + column` |
| byte 5 bit 7 | `& 0x80` | gate flag — when set the `0xA6` broadcast is suppressed |

So "rotation" is not a field: what the earlier note called rotation is the 12-bit
coordinate at byte 1 plus the high nibble of byte 2. `0x9C` carries this record at
bytes 12–23 and `0x9D` at bytes 12–19; both are fixed-size, 24 and 20 bytes.

On success the server sends an inventory update `0x90`. On failure it sends a
`0x95` rejection whose reason byte is the last byte of the record.

### `0xA1`: use held item

| Offset | Size | Meaning |
|---|---|---|
| 4 to 5 | 2 | argument passed to the item's use handler |

Calls `0x4C45B0`, which takes two arguments. The word at offset 4 is
**completely unused by the handler**; only the mode byte is forwarded to the
player's `vtable +0x160`, the held-item getter. On success the server sends
`0x90`.

### `0xA4`: equipment or item combination

| Offset | Size | Meaning |
|---|---|---|
| 4 | 1 | mode |

Calls `0x4C5150`, which dispatches on the mode to combine or equip items. Only
some modes have been read. On completion the server sends `0x90`.

### `0xAB`: view distance

| Offset | Size | Meaning |
|---|---|---|
| 4 | 1 | requested view distance |

Calls `0x4A4CC0`. The requested distance is clamped to the range 6 to 8. The
server then marks which chunks the player can see, rebuilds the chunk batch and
stores the new distance at `owner + 0xB128 + slot`.

It replies with a 6-byte `0xAC` packet carrying the clamped distance.

### `0xA7`: set player byte

| Offset | Size | Meaning |
|---|---|---|
| 4 | 1 | value stored at `player + 0x316` |

### `0xB0`: spawn or enter vehicle

A 20-byte packet.

| Offset | Size | Meaning |
|---|---|---|
| 0 to 3 | 4 | unused by the handler |
| 4 to 7 | 4 | base value A, an index or entity |
| 8 to 11 | 4 | start of the second axis |
| 12 to 15 | 4 | a float or other value |
| 16 | 1 | bits 0 to 5: extension for A, so the end A is `byte4 + (byte16 & 0x3F) + 1`; bits 6 and 7: the **2-bit orientation** |
| 17 | 1 | bits 0 to 5: extension for the second axis, so its end is `byte8 + (byte17 & 0x3F) + 1`; bit 6: a boolean flag |
| 18 to 19 | 2 | unused |

Calls owner vtable slot `+0xD0` (previously read as `0x4C29C0`) with the base
value, the two computed end values, both start values, the 2-bit orientation and
the boolean, plus the connection slot index. The player must be holding an item
whose type byte is `0x8C`, and the call creates a new entity from the held item.

**This is a box or range command, not a movement or orientation packet.** The
"orientation bits" are a 2-bit field at byte 16 bits 6 and 7, passed as the sixth
argument, alongside a boolean at byte 17 bit 6. The slot `+0xD0` implementation
was not identified from the decompiled text, so whether the new entity is
broadcast to other players is still unproven — the handler itself performs no
send. The client's length table gives `0xB0 = 20` bytes, so both directions use
the same shape, but no sender was traced.

The previous note attached the blueprint-place description here. `0x4C29C0` is
not the blueprint handler; see the outline and place handlers below.

### `0xB1`: move item into container

| Offset | Size | Meaning |
|---|---|---|
| 4 to 5 | 2 | item id |
| 6 to 7 | 2 | destination container slot |

The handler looks the item up with `0x4FB740` and hands it to `0x4C2D00`.

### `0xB8` and `0xB9`: use item

| Packet | Offset | Size | Meaning |
|---|---|---|---|
| `0xB8` | 4 to 5 | 2 | entity id |
| `0xB9` | 4 to 5 | 2 | entity id |
| `0xB9` | 6 | 1 | rider action, 0 to 3 |

`0xB8` is the dismount packet and `0xB9` is a rider action; the action byte is a
gate whose four values select a four-entry table, not a switch on item type.
Neither is a generic "use item" — the mount itself arrives on `0x94`. See
[`../game/entities.md`](../game/entities.md) under "Mounting".
| `0xB9` | 6 | 1 | action, must be below 4 |

### `0xBC`: movement update

A 16-byte packet.

| Offset | Size | Meaning |
|---|---|---|
| 4 | 4 | X |
| 8 | 4 | Z |
| 12 to 13 | 2 | extra value, passed on but not stored |

Calls `0x4C26C0` via owner vtable `+0xE0`. The layout is confirmed except for the
last field: bytes 12 to 13 are **not** an unused extra, they are the **Y or height
`i16`**, used in exact-match validation. Bytes 1 to 3 and 14 to 15 are unused.

The handler commits only the two grid cells at `player + 0x74` and `+0x78`, using
the conversion `(value - 32) * 0.015625`, and randomises the facing at `+0x18` per
accepted move.

**`0x96` is not a rejection packet.** An earlier version of this page said the
handler sends `0x96` on a failed reachability check. That is wrong twice over:

- A **failed** check is a **silent drop**. No packet, no kick, no counter and no
  correction.
- `0x96` is a **16-byte reliable cell-change sync**, sent only when the cell pair
  actually changed, then forwarded to the broadcast `0x4C18A0`. Its shape is
  `[96][?][seq u16][newCellX i32][newCellZ i32][2][random facing byte][??]`.

This packet is not a health update; the earlier layout with health fields is
wrong.

### `0x0B`: client disconnect

The code calls a function that returns immediately. That is the per-packet
helper. The dispatcher's own `0x0B` case **does** call the leave routine
unconditionally, through owner vtable slot `+0x17C`, after it has matched the
packet's source address and port to a connection slot. So a client can leave by
sending `0x0B`.

### `0x00`: connect, via the unknown-peer fallback

**This is not a dispatcher case.** There is no `case 0:` in the ID switch, and the
handler index table only covers `0x03` through `0xBD`. Packet `0x00` is handled by
a **post-loop fallback** in the dispatcher `0x49E0F0`, at `0x49F188`–`0x49F238`.

The full chain:

```
client 0x526DC0 builds the 42-byte ID 0x00 -> sendto 0x526D70
  |  UDP
server 0x49C710  recvfrom(0x200)
  -> length switch case 0 -> 0x2A
  -> ID < 0x80 -> vtable[0] = 0x49E0F0
server 0x49E0F0  cVar4 = *param_1   (= 0)
  -> 64-slot sockaddr scan finds NO in-use match
  -> loop exits -> if (cVar4 == '\0')
  -> sprintf "Incoming connection from %u.%u.%u.%u:%u"
  -> logger 0x4A6580
  -> memcpy the packet into a stack buffer
  -> call 0x49F450
```

Every matched-slot case jumps straight to the epilogue, so the fallback is
reachable **only when no in-use slot matches the source address**.

**The consequence matters for a reimplementation:** a packet with ID `0x00` from an
address that *already* owns an in-use slot is **silently dropped**. The connect path
is keyed on "this address is not in the in-use slot table", not on the ID alone.

The connect handler `0x49F450` then searches for a free slot, gates on the version
`0x17`, the stopping and shutdown flags, duplicate names and capacity, and on
accept sends the 8-byte reply and sets the slot state at
`owner + 0x5444 + slot` to **1**.

### `0x02`: the second half of the handshake

A 1-byte packet with no handler-table entry. The dispatcher checks it **before** the
ID switch: for every slot not in use, whose state is `1`, and whose stored sockaddr
equals the sender, `0x02` promotes the state from `1` to `2`.

So the pre-connect sequence is two packets:

```
client --0x00 (42 B, unreliable)--> unknown peer --> 0x49F450
                                    validates, sends the 8-byte accept
                                    sets state = 1
client --0x02 (1 B)---------------> dispatcher pre-switch check:
                                    state 1 -> 2
```

Note the direction of the flags: `owner + 0x5484 + slot` is the *in-use* bit that
makes the dispatcher take the normal branch instead of the connect fallback, and
`0x49F450` does **not** set it — it only tests it for freeness. Whoever sets it was
not located; the auth result `0x49DBA0`, the join `0x49E060` and the ban check
`0x49F8F0` are the candidates.

### `0x01`: server to client only

Outside the handler index table, so the server never reads it as inbound. It is the
8-byte auth result `{01, subtype, code, slot, float}` sent by `0x49DBA0`.

### `0x03` and `0x04`: sequence and window tracking

Both share handler 0 at `0x49E2BE`. The server calls owner vtable `+0x5C` for the
slot, derives a delta from the packet's high byte against the slot's stored base at
`+0x3430`, stores per-sequence bytes into five slot arrays indexed by
`(pkt[2] >> 8) & 0x3F`, ORs a bit into the 64-bit window at `+0x5E74`/`+0x5E78`, and
sets `+0x5E7C` to 0, 1 or 2 from the delta.

`0x03` alone additionally calls `0x4E7730` on four packet bytes.

### `0x05` through `0x0A`: server to client only

The server frames all of them but they hit the no-op default handler. They are the
world-sync channels and the auth-related replies, sent by the server and consumed by
the client.

**The same numeric ID means different things in each direction.** `0x00`, `0x02` and
`0x0A` are live in both directions with different payloads, because the send and
receive ID spaces are separate namespaces that merely share one length table.

### `0xBD`: a reliable probe, not the connect path

**An earlier version of this page said `0xBD` calls the connect handler `0x49F450`.
That is wrong.** The real handler at `0x49F16E` is five instructions: it calls owner
vtable `+0xE4` with the slot number, then jumps to the epilogue. `0x49F450` appears
nowhere near it.

The confusion came from a disassembly splitter that cuts ranges at handler *entry*
addresses. The span between two consecutive entries contains both the tiny `0xBD`
stub **and** the orphaned `0x00` connect fallback that begins at `0x49F188`, after an
unconditional jump — so the generated description attributed the whole span to
`0xBD`.

`0xBD` also cannot be the first packet, for a structural reason: it is at or above
`0x80`, so the receive pump routes it to vtable slot 1 (`0x49F3A0`, the reliable and
dedupe path), never to the dispatcher. The client builds it as a 4-byte reliable
packet carrying an outgoing sequence number.

So `0x00` and `0xBD` are different stages of the handshake and do not share a
handler. `0x00` is the unreliable hello from an unknown peer that reaches
`0x49F450`; `0xBD` is a sequence-numbered probe from a peer the server already knows.

## Leaving the game

`0x4A4810` has no direct callers anywhere in the dump; it is reached only
through owner vtable slot `+0x17C`. Five call sites:

| Trigger | Function | Guard |
|---|---|---|
| packet `0x0B` | the dispatcher `0x49E0F0`, `case 0x0B` | unconditional once the sender is matched to a slot |
| server stop | `0x49DDD0` | on the "Stopping server..." loop; each occupied slot gets a 0x13-byte farewell datagram first |
| admin or console kick | `0x49D570` | name lookup in the slot-name table at `+0x8968`, guarded by the permission check at slot `+0x16C` |
| ack counter / timeout | `0x49F3A0` | when `slot+0x27D0` reaches the expected value at `slot+0x2790` |
| auth token rejection | `0x4A1F20` | when `0x4A6F60` returns zero for that slot |

`0x4A4810` itself runs when a player leaves:

1. Asks the player object for its save buffer and writes it as a `.klp` file.
2. Sends packet `0x8C` to every other connected player so they remove the
   entity.
3. Frees the per-slot objects and clears the in-game flag.
4. Logs `<name> left the game`.

## Still open

- Owner vtable slot `+0xD0` (the `0xB0` action handler) and whether it
  broadcasts to other players.

Settled since the last revision: the client's unused bytes in `0x8F` and the
orientation bits in `0xB0`. What triggers `0x4A4810` — the dispatcher's `0x0B` case
does call it, contrary to an earlier note. The argument word of `0xA1` and the mode
table of `0xA4`. And the `0x86` type-override bit, which turns out to be a
client-supplied packet byte rather than server state — see that section above.

## Owner vtable slot `+0x140` versus player vtable slot `+0x140`

These are two different slots on two different vtables, and conflating them caused
an error worth recording.

| Vtable | Slot `+0x140` | Function |
|---|---|---|
| owner, base `0x52993C` | `0x4A3B10` | the packet `0x9E` entity-info sender — name plus per-slot context dwords |
| Player, base `0x529DCC` | `0x4AD040` | the player death cleanup |

The caller `0x4A3A90` is itself owner vtable slot **`+0x144`**, "send entity X
info to all connections listing it", and it does not reach the death cleanup. The
death cleanup is fired from the damage path `0x48B110` when the HP word at `+0x58`
hits zero: it stops two sound channels and clears `+0x70` and `+0x42`.

## `0x4014C0` is not a packet emitter

An earlier note claimed `0x4014C0` emits packet `0xB7` through owner vtable
`+0x164`. That is dead. `0x4014C0` is a **deferred entity-retirement sweep**: it
checks pending node index bounds, and when `entity + 0x21` is set it clears
`+0x20`, zeroes the node pointer, and notifies through the container vtable
`+0xD0` with the index and the `+0x22` flag. It emits no packet.

The argument word of `0xA1` and the mode table of `0xA4` are both settled:
the `0xA1` word is unused by the handler, and modes 0 to 7 of `0xA4` match the
published table. See [`../game/combat.md`](../game/combat.md).


## Inbound payload field maps

Byte offsets below are **packet offsets** (byte 0 is the opcode; bytes 1-3 are unused padding
except where noted). Every entry was read from the handler body and, where the handler only
forwards, into the callee it forwards to.

### `0x85` block placement, 20 bytes

| Offset | Size | Meaning |
|---|---|---|
| 4..7 | i32 | box origin X, integer world blocks |
| 8..11 | i32 | box origin Z, integer world blocks |
| 12 | u8 | high part of a 12-bit Y |
| 13 | u8 | low nibble extends that Y to 12 bits; high nibble `== 1` selects extent 2, otherwise 1 |
| 16 | u8 | the byte echoed into `0x95[4]` on rejection |
| 17 | u8 | predicted server sequence; compared against the dispatcher's sequence byte, delta must be 1..39 or the request takes the deferred path |
| 14, 15, 18, 19 | — | not used for geometry |

**The coordinates are integer block origins, not 1/64 fixed point.** An earlier note here said
otherwise; that is refuted by the validator, which compares them as block cells.

All ten rejection conditions come from `FUN_004C33B0`: null player or world, dead (HP word at
`player+0x58 == 0`), held-item gate (record byte 0 must be 1 for the main path), squared
distance to the target box greater than 100.0, the LOS/budget compare `ROUND(dist*100) >
itemBudget`, placement permission or occupancy (`FUN_004EE3D0` / `FUN_004EE620`), and
interference with another player (`FUN_004EE750`). Success consumes count/durability, builds a
`QuestEventPlacedBlocks` record and syncs inventory through `0x90`.

### `0x86` interact / harvest, 20 bytes

Same coordinate and Y packing as `0x85`, but the extent comes from **bit 4 of byte 13 only**.
The type override is pinned at instruction level to **bit 5 of byte 13**: when set it forces
held-item type `-2` and takes the substitute value from **byte 14**, which is then handed to
the collectible-enumeration helper. That makes the harvest key client-forgeable, which is worth
knowing before shipping anything.

Because the extent can only be 1 or 2, the three "span less than 3 per axis" gates are
**vacuous** — they can never fail. A single echo source exists: byte 16.

### `0x8E` action with held item, 24 bytes

The derived byte stored at `player + 0x316` is computed from bytes 8, 10, 12, 14, 15 and 16
plus the held-item type byte. Byte 13 is provably never extracted. Byte 18 is the `0x95` echo
tag. Caveat worth carrying: the callee behind vtable `+0x94` returns nothing yet its result is
tested, so the branch it guards cannot be relied on.

### `0x8F` place / target action, 20 bytes

| Offset | Size | Meaning |
|---|---|---|
| 4..11 | 2 × i32 | grid-base dwords, multiplied by 64 inside the place action |
| 12 | — | low part of a 12-bit coordinate |
| 13 | — | a `0x8000` flag, set or cleared |
| 14 | u8 | the `0x95` echo tag |

The callee `0x4C2E30` gates on held-item kind `== 3` with a type match and squared distance at
most 100.0, then replies `0x90`.

### `0x91` / `0x92` / `0x93`, verified

`0x91` (8 B) is `[count:u16][src:u8][dst:u8]` → vtable `+0xAC` → `FUN_004C4810` move-or-swap,
dirtying both slots and force-flushing a `0x90`. `0x92` (8 B) is `[count:u16][slot:u8]` with
byte 7 unused → vtable `+0xB0` → `FUN_004C4E20` drop, gated on alive state with a hotbar-band
rule for types 5 and `0x37`. `0x93` (6 B) carries a slot byte clamped by `cmp al,9 / ja` to
**0..9** → vtable `+0xB8` = `FUN_004C5450`, the hotbar selector; it never reaches the
conversation opener.

### `0x98` blueprint outline, 20 + 2n

Base X `i32` at offset 4, base Z `i32` at offset 8, two 12-bit values packed across bytes
14–16 with a nibble split at byte 15, and a point count of `p17 & 0x3F` — **more than 32 points
is a silent drop**. Bits 6–7 of byte 17 carry a consumed mode argument; an earlier note said
this byte had to be zero, which is wrong. The n following pairs are `(i8 dx, i8 dz)` deltas fed
to a polygon builder that dedupes, rejects collinear and self-intersecting input, and caps at
32. It commits through owner vtable `+0xC8` into an outline record on the **player** at
`+0x234`/`+8`/`+C` — not into the world's blueprint buckets at `world+0x3CC`, and not as an
entity.

### `0x99` blueprint place, 20 bytes

Repacks the same 14–16 values into `[u16 B][u16 A]`. Bytes 17–19 must all be zero — that is the
`arg3 == 0` gate in `0x4C2910`. It rebuilds the outline's 16-byte footprint records via
`FUN_00438EA0` and stores A and B into the persistent outline record. No world mutation, no
reply.

### `0x9F` state update, 8 bytes — accepted and ignored

Byte 4 plus the `u16` at bytes 6–7 form the dedupe key, inserted with the slot into a list at
`dispatch + 0x3414`. A dump-wide census finds exactly three references to that offset — the
constructor's init, the handler's load and the loop bound — and **no reader anywhere**. The
list is write-only state.

### `0xA0` block place or destroy, 16 bytes

Offset 4 is a `u32` coordinate, offset 8 a **float reach**, offset 12 a `u16` coordinate, and
offset 14 bit 0 is the place-or-destroy selector. Byte 15 is provably unused. The raycast clamps
reach at 121.0 squared inside `0x4C3EE0`. This opcode never emits `0x95`; it replies `0x90`.

### `0xA1` use held item, 6 bytes — the payload word is dead

Verified directly because two readings disagreed. Owner vtable `+0xA4` resolves to
`FUN_004C45B0` (576 bytes), whose signature takes the packet's `u16` as `param_1` — and
**`param_1` appears exactly once in the entire function, in the signature**. The only argument
used is `param_2`, the slot, which builds the float passed to `vtable+0x5C` to resolve the
player. So behaviour is determined entirely by the held-item type, which must be one of
`{5, 2, -2, -3, -4, -5}`; anything else is silently ignored. An emulator can send zero in that
word without changing observable behaviour.

### `0xA4` combination, 6 bytes

Only byte 4 matters: it selects the recipe inside `FUN_00484F80` over the equipment records at
`player + 0x193` and `+0x19A`. Byte 5 is unused, and a `0x90` is sent only when a recipe matches.

### `0xA7`, 6 bytes

Byte 4 is stored raw at `player + 0x316` — the same field family as `0x8E`, though the two
handlers reach it through different slot tables, which is flagged rather than reconciled. No
clamp, no reply. A consumer does exist: `FUN_004AA090` branches on values 0 and 1 and applies a
`v*3 + 2` scaling.

### `0xB0` blueprint paste, 20 bytes — not a vehicle packet

The box comes from a start X/Z plus 6-bit extents computed as `(p & 0x3F) + 1`, with a 2-bit
orientation from `p16 >> 6` and a bool at byte 17 bit 6. Byte 17 bit 7 and bytes 18–19 are
provably unused. Owner vtable `+0xD0` (`FUN_004C29C0`) requires the held item to be type `0x8C`
with `byte2 != 0`, an empty destination and a rectangle no side longer than 32; it pastes cells
via `FUN_004F1F50`, mints an "Untitled" `PatternMetadata`, consumes one item and replies `0x90`
to the actor only.

This settles a retraction: there is no vehicle or mount path here. The same `+0xD0` slot is what
quest completion results route through as a blueprint copy count, so the two uses are one code
path, not two systems.

### `0xB1` move item into container, 8 bytes

The labels were backwards in an earlier note: the `u16` at offset 4 is the **destination
container entity id**, resolved through the world registry, and the `u16` at offset 6 is the
**source inventory slot**, required to be below `0x38`. `FUN_004C2D00` forwards only the
record's first six bytes plus the slot to the receiver's vtable `+0xA0`. Implementers are the
chest (`ContainerInterface` type 4, name `u_chest`, 30 × 7-byte records at `+0x20`) and the Pot
family; a Monster's eight-slot secondary table cannot host `+0xA0`. No `0x90` and no inventory
mutation happens at this level.

### `0xB8` / `0xB9` use item on a target, 6 and 8 bytes

`0xB8` carries a target entity id only, resolved through a lookup that ends at owner vtable
`+0xD8`; that target's address could not be resolved from `.rdata`. `0xB9` adds an action byte at
offset 6, which rides in the low word of the second argument to `+0xDC`. The documented
"action must be below 4, selecting a four-entry table" gate lives inside that unresolved target,
so it is recorded as reported rather than verified. Byte 7 is staged but its semantics are
unproven — treat as reserved.

An earlier note called `0xB8` a dismount packet and `0xB9` a rider action. Those were leftovers
from the retracted mount theory and are deleted.
