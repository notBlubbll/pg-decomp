# Chunk streaming

World data travels as a stream of fragments in packets `0x80` and `0x81`.

This page is confirmed from the server builder `0x4A2A90` and the client
dispatcher `0x524B70` with the chunk processor `0x527F60`.

## When data is compressed

The server collects chunk records (16-byte header each) into a buffer.

| Buffer size | What is sent |
|---|---|
| less than 512 bytes | raw, in one `0x80` |
| 512 bytes or more | zlib deflated, then split into `0x80` plus one or more `0x81` |

The compressed stream begins with the usual zlib header `78 9C`. The zlib code
is linked statically into both binaries (version string `1.2.5`), which is why
no zlib import shows up in the import table.

The client decides whether to inflate by comparing two header fields: if the
transmitted length and the uncompressed length are equal, the data is used as
is; otherwise it is inflated.

## First fragment (0x80)

```
offset 0    0x80
offset 1    not written by the server: uninitialised stack data
offset 2    u16   sequence number
offset 4    u32   low byte is the record count; the upper 3 bytes are never written
offset 8    u32   total length of the data being sent
offset 12   u32   uncompressed length of the record buffer
offset 16   up to 488 bytes of data
```

Total wire size is at most 504 bytes.

| Offset | Confirmed by | Meaning |
|---|---|---|
| 8 | server and client | length of the data: the client allocates this many bytes |
| 12 | server and client | uncompressed size: the client allocates this for the inflated output |
| 4 | client and server | low byte is the record count, written with `CONCAT31` so only the low byte is stored |
| 1 | server | **never written.** Uninitialised stack data, copied into the packet and read by nobody |

The server writes the type byte alone at offset 0 and nothing at offset 1, in
this packet and in every other packet this builder emits. So offset 1 is padding
the compiler placed freely, not a field.

## Continuation (0x81)

```
offset 0    0x81
offset 1    not written by the server: uninitialised stack data
offset 2    u16   sequence number
offset 4    u32   this fragment's payload length, as a full 32-bit write
offset 8    data
```

There is **no fragment-size field** on the client's side — it copies 488 bytes,
or only the bytes that remain if fewer than 489 are left. The server does write
the real length at offset 4 as a full dword (`min(remaining, 0x1E8)`), so the
field exists on the wire but is unused by the client.

## Reassembly on the client

When a `0x80` arrives with a length below 489, the client passes its data
straight to the chunk processor. Otherwise it stores the packet's fields in the
connection object:

| Offset in connection object | Holds |
|---|---|
| `+0x1C8` | reassembly buffer, allocated to the total length |
| `+0x1CC` | total length |
| `+0x1D0` | uncompressed length |
| `+0x1D4` | low byte of header offset 4 |
| `+0x1D8` | write position, starting at 488 |

Each `0x81` appends its data at the write position and advances it by 488.
When fewer than 489 bytes remain, the last piece is copied, the whole buffer is
passed to the processor and the buffer is freed.

A `0x81` is ignored if no reassembly is in progress.

## Chunk processor (0x527F60)

It takes the data, its transmitted size, the uncompressed size and one byte.
It rejects a size of zero. It inflates when the two sizes differ, then walks
the result as records.

## Records

A chunk batch is a stream of records. Each record has a 16-byte header
followed by its payload. All integers are little-endian on the wire.

| Offset in record | Size | Field |
|---|---|---|
| 0 | 4 | key: chunk **X**, or `0x7FFFFFFF` for the special record |
| 4 | 4 | chunk **Z**; for the special record it is `(X << 16) \| Z` |
| 8 | 2 | tile-entry count (the length of the offset table) |
| 10 | 2 | tail-entry count |
| 12 | 4 | payload length in bytes |
| 16 | payload | the whole tile blob |

The server builder is `0x4A2A90`, owner vtable slot `+0x110`, called once per
player from the network tick. It drains a per-player pending list whose
begin pointer is at `owner + slot*0x10 + 0x8048`, whose end is at
`owner + slot*0x10 + 0x804C`, and whose entries are 12 bytes:
`{u32 key, u32 coord, u32 kind}`. Total buffer is `16 * count + payload`.

Kinds:

| Kind | [0..3] | [4..7] | [8..11] | [12..15] | Payload |
|---|---|---|---|---|---|
| 0 | X | Z | tile count | tile size | the tile blob |
| 1 | X | Z | 0 | 0 | none |
| 2 | X | Z | 0 | size from the chunk `+0xAC` list | the extra blob |
| 3 | X | Z | 0 | size from `0x42C620` | the extra blob |
| 4 | X | Z | 1 | 0 | none |
| 5 | `0x7FFFFFFF` | `(X<<16)\|Z` | tile count | tile size | the tile blob |

### How the client walks the stream

`0x527F60` takes the data, the transmitted length, the uncompressed length and
the record count. When the two lengths are equal it does not inflate; otherwise
it inflates and jumps to the same processing path. The record count is **byte 4
of the `0x80` fragment header**, and each step is `16 + payload length`.

| Condition | Client action |
|---|---|
| key `== 0x7FFFFFFF` | mark the chunk, construct a `0x1EA0`-byte object, call chunk vtable `+0x28` |
| payload non-zero, tile count zero | find or create the chunk in `world+0x3B8`, push the payload onto the chunk `+0xAC` list |
| payload non-zero, tile count non-zero | construct the full chunk object and insert it into the world |
| payload zero, tile count 1 | unload the chunk |
| payload zero, tile count 0 | create an empty chunk |

Chunk lookup buckets by `(x & 7, z & 7)`.

### Tile blob layout

Chunk fields `+0x14` and `+0x24` are the **offset table** and the tile blob.
The tile blob is a sequence of variable-length entries followed by a tail:

```
entry size = 6 + 3 * (byte[4] & 0x7F)
           + 1 if byte[5] & 0x40 and byte[1] & 4
           + 2 if byte[5] & 0x80
entry id   = (byte[0] << 4) | (byte[1] >> 4)     // 12-bit block id
```

`chunk+0x2C` is the tail-entry count, `chunk+0x30` is `tileSize - 6 * count`,
and the tail is the last `6 * count` bytes of the blob. A tail record is copied
verbatim, 6 bytes at a time, and its 12-bit id is packed differently:
`((byte[2] & 0xF0) << 4) | byte[1]`.

### The 64 by 64 grid

Both sides derive a 64×64 grid of block ids from the tile blob. The 12-bit id
is split across two arrays: the low 8 bits go one byte per cell at
`chunk+0x110`, and the high 4 bits go one nibble per cell at `chunk+0x1110`.
Grid 1 is `0x1000` bytes and grid 2 is `0x800` bytes.

**There is no 3D layer model and no Y formula.** The 16 values of `col >> 2` in
the nibble array are a packing artifact, not a height layer. The only
height-like quantity is the 12-bit block id itself. The 64-byte array at
`chunk+0xCD` is a flag array, not a 64×64 mask.

So of the four things the earlier analysis claimed, the offset table and the
6-byte entries are real, the 64×64 grid is real but is derived rather than
stored, and the layer formula does not exist.

## How chunks are chosen

The server decides which chunks to send. When a player's view distance changes,
the handler for packet `0xAB` marks the chunks that come into view and calls
the batch builder.

**The client never requests a chunk.** It is push-only. The client builds its
chunk objects from the records it is sent, and every other call to its chunk
lookup is a pure read. The full client-to-server set accepted by the server
dispatcher is `0x00-0x0B`, `0x7F`, `0x85`, `0x86`, `0x87`, `0x8E`, `0x8F`,
`0x91-0x94`, `0x97-0x99`, `0x9F-0xA1`, `0xA4`, `0xA7`, `0xAB`, `0xB0`, `0xB1`,
`0xB8`, `0xB9`, `0xBC`, `0xBD`; none of them is a chunk request. A replacement
server must push every chunk the client needs.

## Acks

Both fragments are reliable packets and both need their own ack. The client
acks with `0x7F`; the server handler is `0x4A7000`, which walks the reliable
queue, matches the message's u16 at `+0xC`, and frees the head plus every
following message whose `+0xE` byte is 1.

**An ack does not advance the chunk stream.** `0x4A2A90` drains the whole
pending list in one call and clears it, so the batch is sent as a run of
back-to-back fragments with no per-fragment wait. This settles the earlier
question: `0x4909F0` is a 5-byte function that only returns 1, and no function
uses it to advance anything. `0x4A7100`, called from the same ack path, is an
RTT sampler with an 8-slot ring, not a sender.

A replacement server therefore needs only: queue the chunk in the per-player
pending list, let the tick call the batch builder, send all fragments, and
retire fragments when `0x7F` arrives.

## Save file link

A region file `worlds/<world>/x%dz%d.klw` is read by `0x4F0AE0` and written by
`0x4F1040`.

| Field | Value |
|---|---|
| magic | `KL` |
| version | `0x0018` |
| payload size | 4 bytes, big-endian, at offset 4 |
| digest | 32 bytes at offset 8 |
| payload | starts at offset 40: a region id, a chunk count, then one entry per chunk |

Each chunk entry begins with a 21-byte fixed header. The loader checks the
payload with `0x478810`; the writer produces it with `0x478750`. The 32-byte
field at offset 8 is the lowercase hex MD5 of the raw payload — those two
functions are an MD5 producer and checker, not a cipher pair. See
[`../game/saves.md`](../game/saves.md).

## Chunk lifecycle

**Chunks are never individually unloaded.** There is no LRU, no memory cap and
no idle unload. A chunk record dies only in the network tick's bulk sweep — when
a slot flag is clear and a mode gate passes, up to 64 records go through
`0x4EC1F0` — or during a shutdown pass.

**Correction:** an earlier version of this page said the 60-second field has *no
consumer*. It does. The tick counts it down at `server:178909`–`178922` and pushes
the group onto the save queue when it expires.

### The region gate byte `+0xC8`

The byte that unload, the distance cull and the lookup all require to be zero is
**"staged but not yet committed"**, and exactly one function clears it:
`0x42DFF0`.

```
35301:   *(undefined1 *)(param_1 + 0x32) = 0;
```

`param_1` is a `uint *`, so `+0x32` is byte `0xC8`. A complete writer census found
only three writes: the runtime constructor sets it to 1, the saved-data
constructor `0x4131B0` takes it from caller argument 9, and `0x42DFF0` clears it.
Nothing else touches it — not the cull, the sweep, the viewer-register primitive,
or the region loader.

Clearing the gate is a **transaction**, not a load-complete side effect.
`0x42DFF0` drains one item off a pending vector at `+0x40`/`+0x44`/`+0x48`, clears
the gate, notifies the owner through `vtable + 0x80`, propagates neighbour edges
through `0x4EE850`, and then runs the heavy generator `0x41F980` (5698 bytes).

**Region reuse is gated by the tick pipeline, not by load completion.** Both call
sites of `0x42DFF0` are inside the world tick's map-materialisation state machine
`0x4F2860`: one drains the request list at `world + 0x2E8`, the other commits the
current rectangle record from the stage at `world + 0x2EB`/`+0x2EC`/`+0x2EF`.
Neighbours become resolvable only *after* the commit, because those walks use
non-forced lookups.

The practical consequences: you may not cull, grace, detach viewers from, or
unload an uncommitted record. Adopting via `0x4EC080` destructs and replaces a
record whose gate is set, so an uncommitted record carries no salvageable data.
And freshly created records stay gated but remain fully usable by their creators,
because every player-driven path passes the force flag.

A replacement server should model `+0xC8` as a single-transition staged-to-
committed flag driven from the tick's request-list drain.

### Generation chain

**Generation is not called directly by the generator.** `0x4CB930` has a single
caller, the save-pump branch at `world + 0xBB1`. The real chain for a new chunk
is: a lookup with `create = 1`, then `0x4EF5A0` enqueuing into the manager lists
at `mgr + 0xA84`/`+0xBA0`, then the tick setting `world + 0xA91`, then the region
loader `0x4F0AE0` doing the work.

### View distance, packet `0xAB`

The handler is vtable `+0x30` = `0x4A4CC0`. It clamps the radius to 6..8, echoes
the **old** radius back reliably as `0xAC`, and calls `0x4C1DB0`, which touches
only the boundary cells of the old and new discs.

Leaving a cell sets `region + 0xCD[slot]` to 2, decrements `+0x10D`, and calls
vtable `+0x10C`. Enting sets `+0xCD[slot]` to 1, increments `+0x10D`, and calls
vtable `+0x108`. The queue is flushed through vtable `+0x110`, and the new radius
is stored only afterwards.

**This resolves the old conflict with the region pass.** `region + 0xCD[slot]` is a
three-state byte, not a flag: `0` absent (constructor default, 64 bytes zeroed),
`1` viewing, `2` just-left/grace. Leave writes `1 → 2` and enter writes
`0 → 1`; a reader that only samples one side of those transitions reports
either "saturates at 1" or "zeroed on cull", which is where the two earlier
readings diverged. The region-wide counter is the separate byte at `+0x10D`,
and consumers that test `1 < byte` are testing for the "2" state.

### Block break, packet `0x9C`

The replacement rule is simpler than previously documented. Types `0x30`, `0x31`
and `0x32` all reduce to exactly `0x2F` — the mask `type & 0xAF` is a no-op for
these three — and the world-setter branch is dead code, because the signed test
guarding it cannot fail. The 6-byte copy keeps the original bytes 4 and 5.

The neighbour cascade is a **3×3 chunk scan** filtered by squared distance below
`0x101`, using the same transform. The "8" in earlier notes is a **break counter
cap**, not eight directions.

- A fragment never carries more than 488 bytes of data.
- Several fragments may arrive in one datagram.
- Every fragment is a reliable packet and needs its own ack.
