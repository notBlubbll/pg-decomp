# Client rendering: how a chunk becomes geometry

This page answers the question the chunk-record analysis left open: the grid is
2D, 64×64, one 12-bit id per cell, with no 3D layer model anywhere — **so where
does the vertical axis come from?**

## The answer: there is no column-height step at all

Not a fixed column height, not a per-id height table, and nothing derived from the
biome strips. The strips appear on the render path only as raw bytes copied by the
chunk copy constructor, and are consumed by the biome blender `0x4D5010`, never by
the mesher.

**The vertical coordinate of a cell is the tile entry's own 12-bit id** — the same
`(byte[0] << 4) | (byte[1] >> 4)` value that fills the 64×64 grid.

A "column" is simply the set of entries with consecutive ids at the same (x, z).
Column height N means "how many consecutive ids exist", and it is produced by
sorting and run-merging, never by a formula.

## The evidence, in call order

**The chunk records an id range, not a height.** The constructor tail initialises
`chunk + 0x1D2C` as a max and `chunk + 0x1D2E` as a min, then tracks the 12-bit id
of each entry against them. It does this only for entries whose flags byte has bit
`0x80` set — the "real geometry" entries.

```
uVar7 = (ushort)(pbVar1[1] >> 4) + (ushort)*pbVar1 * 0x10;      // the 12-bit id
if (*(ushort *)(param_1 + 0x74b) < uVar7) { *(ushort *)(param_1 + 0x74b) = uVar7; }
```

**`0x427360` sorts the entries by that 12-bit value** into a sorted index table at
`chunk + 0x18`, merging equal or short runs. That sort key is the only ordering
quantity in the chunk.

**Run merging happens on consecutive values.** The greedy run insert `0x40AF60`
extends a run only when the next value is +1:

```
if ((sVar11 == (ushort)(*pbVar7 - 0x10)) &&
   ((byte)(param_1._2_1_ + '\x01') == (byte)(pbVar7[1] + 1))) { ... merge ... }
```

**The neighbour layer lookup is id ± 1.** `0x420850` builds a search key from the
entry's own value and steps it by one before scanning the sorted table, then
`0x4306A0` binary-searches it.

**Regions cull by a 12-bit layer window.** `0x40A1E0` is literally "the region's
layer bound", reading `u16`s at `region + 0x2`/`+0x4` and `+0x38`/`+0x3A`, all
clamped below `0x1000`. That is a 12-bit vertical space, consistent with the
server's top-Y bounds of `0x84C`/`0x84D` — 2125 fits comfortably inside 4096.

## The mesher emits runs, not vertices

No code on the mesh path sets a vertex Y from geometry. The mesher's output is
per-face **run tables**: four faces of 5-byte records `{face, u, v, w, extra}`,
with `u` based at `0x10` and `w` at `0x40` — a 16-by-64 face texture space, whose
default full-face run is `0x200010`.

The actual vertex stream is assembled at draw time. `0x52D080` binds two float
attributes plus one byte attribute with a stride of `0x14` — position and UV floats
plus a packed light byte. Nothing computes a Y float there either; the only float
math near a coordinate on this path is the light-direction centring.

**`0x52D080` is a thin GL binding wrapper, not a vertex builder.** It is three
`glVertexAttribPointer` calls (resolved from `wglGetProcAddress
("glVertexAttribPointerARB")`) pointing at one interleaved 20-byte vertex, and
the `0x428`/`0x42c`/`0x444` operands are VBO names rather than data. The matching
upload is `GL_ARRAY_BUFFER`/`GL_STATIC_DRAW`, but the enclosing function
`0x49D5B0` is a **HUD renderer**, not terrain: it reads a
`param_2 * 7 + 0x1E0` record and does menu layout.

A server never sends an id-to-Y scale. The 12-bit id is a block type selector;
the only Y information that crosses the wire is the packed-Y bounds written as
`0x84C`/`0x84D` u16 header slots, which land in the chunk's own header rather
than a vertex.

**The scale is now known: 1 world unit per 12-bit id, and the Y of a tile is
`(float)id − 0.9`.** The mesher is `0x41C540` (per-chunk, 4494 bytes), the
function the function-cluster table below already listed. Its position triples
come from `0x42F0B0`, reached via `0x41E570`/`0x41E890`/`0x41C410`, which reads
a 6-byte tail record and converts its 12-bit id with a bare integer-to-float
conversion — no `*16`, no `*0x10`, no `/16`:

```
worldX = chunkX * 0x40 + 0x20 + fx
worldY = (float)(12-bit id) − 0.9
worldZ = chunkZ * 0x40 + 0x20 + fz
```

The chunk origin fields are `chunk+0x00` (X) and `chunk+0x04` (Z), each as
`chunk * 0x40 + 0x20` — 64 blocks per chunk plus half a chunk. The in-face
horizontal offset `fx`/`fz` comes from the tail record's bytes 2 and 3 through
`0x42FE70`, as `(val * 2 − 0x3F) / 2`, i.e. centred on 32. The 12-bit packing is
the tail packing `((byte[2] & 0xF0) << 4) | byte[1]`, the same shape the tile
entries use.

The scale is corroborated three ways. Every consumer clamps the id with
`< 0x1000`, which only makes sense for a 12-bit vertical space; the server's top
Y of 2125 fits inside 4095 with room to spare; and the region's u16 layer window
at `region+0x2/+0x4` compares raw ids against tile ids with no scaling anywhere.
The rejected alternatives are worth recording too: `1/16 unit per id` would put
2125 at Y≈133 and make the `<0x1000` clamps meaningless, and a packed `id*16`
split is contradicted by the direct `id − 0.9` conversion.

Note also that the sibling VBO uploads use strides `0x14`, `0x2c` and `0x30` —
three different interleaved vertex formats for three different renderers — so the
"16-by-64 face texture space" above may belong to a HUD run table rather than the
terrain mesher, and should be treated as unconfirmed until the correct mesher
entry point is identified.
terrain mesher, and should be treated as unconfirmed until the correct mesher
entry point is identified.

## The function cluster

| Function | Address | Role |
|---|---|---|
| chunk constructor and tile walker | `0x41A570` | builds the offset table at `+0x14` and the blob at `+0x24`, then sorts by layer |
| face-set init | `0x409CF0` | four faces of run records, default run `0x200010` |
| region pass | `0x41B830` | walks a region's chunk list, classifying and lighting each entry |
| per-chunk mesher | `0x41C540` | tile entry to visibility class to face runs plus light |
| per-entry face adjacency test | `0x41FD60` | walks eight directions and per-face counts, rejecting covered quads |
| greedy run insert and read | `0x40AF60`, `0x40AE10` | 5-byte run records |
| occlusion predicate | `0x40F44A0` | registry flag bits plus a neighbour-row test |
| vertex and light pack | `0x523560` | angle byte plus a 4-bit light into a vertex attribute |
| light accumulators | `0x40CE50`, `0x40CF60`, `0x422BB0` | area, sector integral, per-class sum |

## What this means for a replacement server

The server does not send geometry and does not need to. It sends tile blobs whose
12-bit ids encode both the block and its vertical position, and the client
reconstructs columns by sorting and merging. A server that invents a height field,
or that sends per-vertex coordinates, would be sending something the real
protocol does not contain.