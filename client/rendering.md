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

**Confirmed on the terrain path, with the record shape corrected.** The mesher
`0x41C540` emits classified entry nodes plus per-face **run tables**, not GPU
vertices. Inside its own body, per classified entry, it calls face-set init
`0x409CF0` and then runs a hard four-iteration loop of read/insert pairs against
per-face counts at `ctx+0x40..0x43`.

A run record is **5 bytes** `{u32 packed coordinates, u8 count-ish}`, indexed by
`(count & 0xFF) * 5` into the selected per-face vector. The face is **not stored
in the record** — it is implicit in which per-face vector the record lives in,
selected through `ctx+0x30 + face*4`. The `+0x40` byte array holds per-face run
counts, not geometry. Face-set init writes four 10-byte default slots of
`{u8 faceId, u32 0x200010}` with count 1.

The bases are real: the greedy merge test in `0x405AA0` compares run coordinate
halves against **`0x10`** and **`0x40`**, and the default full-face run `0x200010`
is exactly `lo16 = 0x0010`, `hi16 = 0x0020` in that basis. An earlier note here
described the record as `{face, u, v, w, extra}` with the face stored in it; that
was wrong on both counts.

### The GL side is a vtable cluster, which is why nothing has callers

An earlier version of this page called the object fields `+0x428`/`+0x42c`/`+0x444`
"VBO names". **They are shader attribute locations**, cached by the shader-init
function `0x52AE20` from `glGetAttribLocationARB` — `"vertex"` → `+0x428`,
`"texCoord"` → `+0x42c`, `"normal"` → `+0x430`, `"colorBase"` → `+0x434`,
`"alphaBase"` → `+0x438`, `"colorLight"` → `+0x43c`, `"boneWeight"` → `+0x440`,
`"textureID"` → `+0x444`, `"materialID"` → `+0x448`, `"boneID"` → `+0x44c`. The
owner is the render-device/shader wrapper: program handles at `+0x41c`/`+0x420`,
uniform locations from `+0x450`, state flags at `+0x168`.

The whole upload/bind/draw surface — `0x52CC20`, `0x52CCB0`, `0x52CD40`,
`0x52CDD0`, `0x52CE80`, `0x52CFF0`, `0x52D030`, `0x52D080` and siblings — has
**zero direct calls, jumps or pointer references anywhere in the image**. That was
read as "no callers" for several passes. The missing link is a table of their
addresses held consecutively in `.rdata` at VA **`0x661E2C`**, installed as an
object vtable by `mov [reg], 0x661E2C` at two initialiser prologues. The slot map:

| Slot | Function | Role |
|---|---|---|
| `+0x104` | `0x52CD40` | `glBufferData`, stride `0x14` |
| `+0x108` | `0x52CCB0` | stride `0x30` |
| `+0x10C` | `0x52CC20` | stride `0x2C` |
| `+0x110` | `0x52CDD0` | element array buffer, `u16` indices |
| `+0x114` | `0x52CE60` | buffer-delete passthrough |
| `+0x118` | `0x52CE80` | variable-stride binder |
| `+0x11C` | `0x52CFF0` | `drawArrays` wrapper |
| `+0x120` | `0x52D030` | `drawElements` wrapper |
| `+0x124` | `0x52D080` | stride-`0x14` binder |

The map is self-consistent: `0x52CFF0` internally vcalls `+0x118` before
`glDrawArrays`, and `0x52D030` binds the element buffer then vcalls `+0x6c` before
`glDrawElements`. Three interleaved vertex formats exist — `0x14` (two variants:
`float2 pos, float2 uv, u8 light` and `float3 pos, float2 uv`), `0x2C` and `0x30`
(the full layout with normalised ubyte colour, alpha, texture/material/bone ids).

**One attribution from this page is withdrawn:** the claim that the `0x14`
upload's enclosing function was `0x49D5B0`, a HUD renderer doing menu layout.
That upload site sits inside the wrapper `0x52CD40` itself; nothing links
`0x49D5B0` to it. It should be dropped from the terrain story entirely.

### Which chunk list feeds the mesh build

Two structures, two phases of the same function:

- **`chunk+0x18` is the sorted input index.** The mesher's first loop iterates it
  by index, bounded by the entry count. It is the sort artifact of `0x427360`
  (ctor-time sort by 12-bit id, also binary-searched for layer ±1 adjacency). Its
  purpose is ordered access to tile entries for classification and neighbour tests.
- **`chunk+0x34`/`+0x38` is the head and count of the classified-entry list** —
  the output. Nodes are **0x54 bytes**, filled by `0x42F2E0`: blob byte at `+0x00`,
  `u16` 12-bit id at `+0x02`, `u16` neighbour/extended id at `+0x04`, a `u16`
  Y-window pair at `+0x0A`/`+0x0C`, shaded/light bytes at `+0x44..+0x49`, flag
  bytes at `+0x4C`/`+0x4F`. They are appended by `FUN_004113C0`, and the mesher's
  **second loop iterates this list**, filtering nodes against the build context's
  Y window and relinking survivors.

So the vertex/face-build phase consumes `chunk+0x34`/`+0x38`; `chunk+0x18` is
purely the sorted input. The region pass `0x41B830` builds its own throwaway list
the same way while walking `chunk+0x18` — same two-phase pattern, separate output.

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

### The upload chain is pinned — and it is not terrain

The probe was run, and the literal device-slot chain it targeted has been traced end to end:

| Stage | Function | Slot |
|---|---|---|
| fill | `0x562590` | — |
| upload | `0x562DF0` | `+0x104` (stride `0x14`) |
| draw | `0x562EA0` | `+0x11C` / `+0x120` |

driven by `0x44E4B0` through `Client::+0x78`. **Its geometry is a 300-bin angular
sky/horizon ring band, not chunk terrain.** That confirms an earlier elimination from
the mesher pass, which had identified `0x562590` as 300 vertices of `0x14`-byte records
and dismissed it as sky — the chain is now pinned rather than merely suspected, and
the stride-`0x14` format belongs to the sky renderer.

### The terrain candidate — tested, and the data source corrected

The scatter pipeline `0x447AB0` → `0x5B3290` was read, and the call chain is real
(`0x447AB0` calls `0x5B3290`). **But it does not consume the
mesher's `chunk+0x34` classified-entry list** — `0x447AB0` contains no read of that list, no walk
of 0x54-byte entry nodes, and no call to the mesher's node machinery.

The third hop originally guessed at this point — `0x5A91B0` — was later read and is **not** an
upload stage at all. `0x5B3290` does call it, twice, but per *placed object*: `0x5A91B0` samples
the terrain's four 4-bit surface channels at a world position (bilinear over the cell corners, with
height-layer selection, via `0x54DDD0`) and the caller hands the four values straight to the
object's `vtable+0x44` setter. Nine call sites across eight functions use that same
produce-position / sample / consume-four-floats idiom. It is a world query — "what are the terrain
surface values at this point" — so it colours scatter instances from the ground they stand on
rather than contributing vertices. The chain shape is therefore a placement pipeline with a
per-object side query, not a mesh upload.

The offsets that seemed to match the entry-node fields are a different structure: `+0x44`/`+0x46`
read as a `u16` min/max pair with a float derived as `value * *(float *)(rec + 0x30)` — the
min/max/scale signature of a UI slider widget, with the byte at `+0x54` gating the scaling. The
coincidence is close enough to mislead and is recorded so it does not mislead twice.

What the pipeline *does* consume is the mesher's **input**: `0x5B3290` walks the raw chunk's
variable-length tile entries (count masked `& 0x7F`, entries stepping in threes) and indexes the
0x34-stride block registry through `(u16 at rec+8) * 0x34 + *(int *)(chunk + 0x1D30)` — the same
registry arithmetic documented in `block-id-names.md` — with the chunk reached through a per-slot
array at `param_1 + slot*8 + 0xBD0`.

So the stratum is: raw tile blob + block registry → `0x447AB0` → `0x5B3290` (scatter placement),
with each placed object then asking `0x5A91B0` for the terrain surface values under it. The
classified-entry output list at `+0x34`/`+0x38` is a separate concern, consumed **inside the mesher
itself** — and the pass that does it is now pinned. `0x41C540` runs three passes over chunk data: Pass A walks the
sorted index, fills the 0x54-byte classified nodes (`FUN_0042F2E0`) and initialises the per-face
run tables; **Pass B walks `chunk+0x34` and builds the face runs**, reading the node's flag byte
at `+0x13` (bit 1 selects the window short, bits 2/4/`0x20`/`0x40` gate faces), the Y-window `u16`s
at `+0x03` and `+0x0A`, the orientation bytes at `+0x4E`/`+0x4F` (compared as `(b & 7) + 1` against
`(b2 >> 5) + 1`), and the 12-bit id at `+0x02` to index the block registry and test bit 3 of
`registry + 0xC` — the solid / sky-transparent bit; Pass C walks the list a third time and unlinks
and frees the nodes that fail the build-context window, the region layer bound
(`FUN_0040A1E0`) or the face-adjacency test (`FUN_0041FD60`).

So the classified-entry list is produced, consumed and pruned all inside `0x41C540`; no external
renderer consumes it, which is consistent with the scatter pipeline reading the raw chunk records
instead.

### The 5-byte run record — decoded

Pass B's four-face run loop writes and reads a five-byte record. The layout is now pinned from
both the store (`FUN_00523B60`, raw `0x523D34`–`0x523D4B`) and the read (`FUN_0040AE10`,
raw `0x40AE10`–`0x40AE32`):

| Byte | Content | Producer instruction |
|---|---|---|
| 0 | face, 0..3 — also the vector index | `mov [esi],al` |
| 1 | `u + 0x10` — **u is biased by an additive `0x10`** | `add al,0x10` then `mov [esi+1],al` |
| 2 | `len - 1` | `dec bl` then `mov [esi+2],bl` |
| 3 | `v + 0x40` — **v is biased by an additive `0x40`** | `add cl,0x40` then `mov [esi+3],cl` |
| 4 | `w`, **no bias** | `mov [esi+4],dl` |

The reader walks them with a stride of exactly five (`lea esi,[ecx+ecx*4]`) out of a per-face
vector at `ctx + 0x30 + face*4`. **The two bases are additive biases, not multipliers** — every
reader subtracts them, and the producer applies them with `add` immediates. A third offset,
`0x20` (half the 0..64 square), is applied to the position before the biases, so
`v = x - 0x20` and `w = y - 0x20`. There are **four** faces, 0..3, at 90° steps, not six.

The upload path is now resolved, and the inherited attribution survives: the device slot is
**`RendererOpenGL` vtable `+0x10C`** and the vertex stride is **`0x2C` = 44 bytes**.

The call site is `0x5B3B5E`, inside the terrain pipeline, and it is a plain indirect call through
the slot:

```
0x5B3B5A  mov esi, dword ptr [eax]        ; the renderer object
0x5B3B5E  mov edx, dword ptr [esi + 0x10c]  ; vtable slot +0x10C
0x5B3B64  lea ecx, [edi + 0x10]           ; the vertex buffer
0x5B3B6A  call edx                        ; submit
```

The renderer's vtable is `0x661E2C` (identified by its `+4` slot being the shader loader
`FUN_0052A500`, the same loader `ClientGUI+0x138` uses), and its `+0x10C` slot holds `0x52CC20` —
the stride-`0x2C` buffer-upload function, exactly as the slot map above already records. Note for
future passes: the `0x52A500` value that identifies this vtable sits at `0x661E30`, which is
`base+4`, not the base itself — reading it as the base shifts every slot by four and silently turns
`+0x10C` into `+0x110`.

The 44-byte stride is the sum of the documented fields and they add up exactly:

| Field | Size |
|---|---|
| position, `float3` | 12 |
| uv, `float2` | 8 |
| normal, `float3` | 12 |
| colour bytes (3 + 1 + 4) | 8 |
| `textureID` | 1 |
| `materialID` | 1 |
| pad | 2 |
| **total** | **44 = `0x2C`** |

So the terrain upload is a 44-byte interleaved vertex: position, uv, normal, an 8-byte colour
block, one texture id, one material id, two bytes of pad.

`0x5A91B0` is no longer on that list, and **all three of its open parts are now closed** by a
decoding pass that chased the consumer class through RTTI and into the GL renderer.

**The class is `RenderContext`.** Its vtable is `0x662DB4` and the RTTI name reads directly from
the Complete Object Locator at `vtable-4` (`COL 0x66F178`, signature 0, type descriptor
`0x67EF00` → `.?AVRenderContext@@`). The observed slots are `+0x3C` → `0x4F2BD0` (a resample gate,
not a bind), `+0x40` → `0x54EE70` (produce the sample position) and `+0x44` → `0x54EEA0` (store
the four floats at `this+0x24..+0x30`). The object holding the context is now named: it is **`Entity`** — vtable `0x660C5C`, RTTI read
straight from the COL at `vtable-4` (`0x66E5C4`, signature 0, type descriptor `0x67EE1C`) as
`.?AVEntity@@`. The `RenderContext*` sits at `Entity+8`, filled through the `+0x3C` override.

**The four channels are the shader attribute `colorLight`.** The GL renderer sends them with
`glVertexAttrib4fARB` from `RendererOpenGL+0xA8` (`0x52BC30`, a four-float setter through a
resolved GL function pointer at `[0x683a08]`), and the binary carries the four shader attribute
names as literals: `colorBase`, `alphaBase`, **`colorLight`**, `boneWeight`. So the layer
descriptor's four planar `0x400`-byte banks are `.xyzw` — light R, G, B in the first three planes
and the sun/moon scale in the fourth — and the bilinear blend is exactly the vertex
colour-and-light attribute the shaders consume. "Surface attribute" is thereby upgraded to a
proven reading: it is light, not material weights.

The full body-level decode is in `research/.opencode-findings/terrain-attribute-sampler.md`, and
the consumer-side evidence in `research/.opencode-findings/scatter-class.md`.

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

## The renderer object, and what it loads

The renderer is reached through `ClientGUI + 0x138` and it is a **`RendererOpenGL`**.
Its `vtable +4` (`FUN_0052A500`) loads the shader programs from `shaders/*.vert`
and `shaders/*.frag` — the binary carries `shaders/shadow.vert` and
`shaders/shadow.frag` as literals — and two texture loaders, `FUN_0058EF70` then
`FUN_0058F570`, fill two 512×512 atlases from `textures/<name>.tga` and
`textures/alpha/<name>.tga`.

For a replacement client those are the files the game expects to find on disk:
a `shaders/` directory with `.vert`/`.frag` pairs, and `textures/` plus
`textures/alpha/` holding 512×512 TGA atlases. The server ships none of them —
they are client-side assets, so a replacement server does not need to provide
them, but a replacement *client* cannot start without them.