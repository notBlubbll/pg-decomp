# Terrain generation

The server generates each chunk on demand into a 9×9 by 17 density field. This
page was read from the code; none of it has been checked against a running
server.

## World seed

The dedicated-server constructor `0x44D9F0` builds the seed when the
configured world folder has no `world.klw`. It calls the CRT `rand` four times
(`0x501BE0`, which returns 15 bits, `0..0x7FFF`) and packs the low bytes in
this order:

```
bits 0-7    = rand4 & 0xFF
bits 8-15   = rand3 & 0xFF
bits 16-23  = rand1 & 0xFF
bits 24-31  = rand2 & 0xFF
```

The seed is written into `world.klw` big-endian at payload offset `0x28` and
read back into the same slot. After startup it lives on the world object at
`+0x144` and is passed once to the terrain constructor `0x4CA880`, which seeds
an MT19937 from it and discards the generator.

An earlier note that the seed came from `0x44C29C0` is wrong; that function is
unrelated.

## Noise

`0x4CA880` builds eleven noise objects, all sharing one MT19937:

| Object offset | Octaves | Used as |
|---|---|---|
| `+0x00`, `+0x04`, `+0x08` | 16 | 3D density noises |
| `+0x0C` | 16 | 2D height input of the density function |
| `+0x10` | 4 | extra surface noise in the chunk generator |
| `+0x14` | 16 | constructed, not on the heightmap path |
| `+0x18` | 16 | 2D input of the cave density pass |
| `+0x1C`, `+0x20`, `+0x24` | 4 | the three heightmap fields |
| `+0x28` | 4 | 3D noise of the cave density pass |

**MT19937.** `0x4119D0` is standard initialisation: 624 state words, the Knuth
multiplier `0x6C078965`, and the index compared with `0x270`. The twist at
`0x405640` uses the constant `0x9908B0DF`. Tempering at `0x4053B0` is the
standard quartet, and `0x412840` turns a tempered word into a uniform float
with scale `1/2^32`.

**Perlin.** `0x4A8510` builds one noise object: each octave block is `0x20C`
bytes and gets three random offsets at `+0x200`, `+0x204` and `+0x208`, an
identity permutation, then a Fisher-Yates shuffle over indices 0 to 254, with
the table mirrored so the doubled lookup works.

`0x4A8760` is improved Perlin in 2D, filling 81 floats:

- the hash is the classic doubled permutation `perm[perm[ix] + iy]`, with the
  low 4 bits selecting the gradient;
- the gradient set is Perlin's improved 16-bucket, 12-direction set;
- the fade polynomial is `t³(t(t·6 − 15) + 10)`, not smoothstep;
- each octave's amplitude halves at the end of the loop, so later octaves are
  both quieter and lower frequency;
- output is the sum of the octaves and is not clamped.

`0x4A86C0` is the 3D counterpart, filling 1377 floats (9×9×17). It is not value
noise.

## Heightmap

`0x4D45C0` fills three 9×9 byte maps from the noise objects at `+0x1C`,
`+0x20` and `+0x24`, all at the same frequency (`0.06` as a double immediate).
The value formula is `noise * 64 + 128`, so a byte of 128 is sea level.

The heightmap is a material and surface control, not the mesh. An earlier note
that sea level was 48 is wrong.

## Density field

`0x4CB930` generates one chunk into a 9×9×17 density field. The geometry is a
density function, not a heightmap extruded into layers.

- The field is filled from three 16-octave 3D density noises.
- A cave carve pass subtracts **exactly 32.0**, confirmed from raw bytes. It is the
  IEEE-754 double `0x4040000000000000`, held resident in x87 `st(2)` for the whole
  loop and applied by `fsub st(2)` at `0x4CBE94`. The constant is loaded from
  `.rdata` VA `0x52B660` and is never recomputed, so it cannot drift.
- The carve runs on **pass 2 only**, unconditionally, over all 9×9×17 = 1377 cells
  with no inner guard — every cell is shifted. Port it as
  `(float)((double)x - 32.0)`, because the operand is loaded as a single while the
  constant is a double and the subtraction runs at 80-bit extended precision.
- Water is placed where the fill is below a threshold; see
  [The fill thresholds](#the-fill-thresholds) below, which resolves that into four
  stacked conditions rather than one.

The block id for an ordinary solid cell is **not** chosen here by a formula — see
[Base block selection](#base-block-selection) below. It is a six-entry table keyed
on a per-cell layer flag.

## Decoration pass

`0x4CE670` is **not a block-selection pass**. It is the decoration and feature
emitter, and it runs after the density fill to stamp plants, snow, ore and ruin
blocks onto the generated surface.

It seeds an MT19937 from the same cell-XOR idiom as the combination emitter,
sums nine octaves of noise over a 112-byte per-cell stride, clamps the count to
at most 40, and then ports random positions. Each position is queried through
`0x42AE80`, which returns the surface height and the surface block type.
Decoration only proceeds when **surface height is above `0x84D` (2125)** and the
surface type is `1`, `2` or `0x1B`, with a second branch on the float at
`cell+0x24` against `0.75`.

The block setter is `0x4193D0`, and the **block id is the low byte of its
packed coordinate word**. The ids this pass writes:

| Pass | Shape | Block ids |
|---|---|---|
| 1 | 4-neighbour cluster, directions 0 and 2 step X by -1 and 0 and 1 step Z by -1 | `1`, `2`, `3`, `0x2A`, `0x2B` |
| 2 | single cell | `7`, `8`, `0x2E`, `0x35` |
| 3 | 5-cell cluster with duplicate rejection | `0x30`, `0x31` |

It also calls `0x4D3C70` when the surface type is `6`, `0x4D1190` for types `2`
and `0x1B` above height `0x851` (2129), and `0x4CF810`, `0x4D39D0` and
`0x4D1E10` by a per-cell random value.

### The five feature emitters

All five write a quadratic quad list into a brush writer — `0x417080`, mirrored
server-side by `0x4ECB40` — which takes the block id as its second argument, then
set individual blocks through `0x4193D0`.

| Function | Called when | What it builds |
|---|---|---|
| `0x4D3C70` | surface type `6` | a **tree**: a vertical trunk of height drawn from the RNG plus 2 on the tall variant, and a four-way crown spun from one 8-delta delta table. **8 quads of block `0xFA`** per pass, plus a second 8-quad set when a branch offset is drawn |
| `0x4D1190` | types `2` and `0x1B`, height `> 0x851` | a **ribbed spire** at height from a 9-bit draw. Block id `3`, `4` or `5` by the RNG, or `0x2F` when the depth float exceeds `0.75`. Two mirrored loops write **3 quads** each and set a block at one of four tips |
| `0x4CF810` | per-cell random `< 3` | a **grove**: four rounds, each with **4 quads of block 3/4/5** (or `0x2F`), then 0 to 4 flower or fungus spokes, a 0 to 4 sprout row, and a 12-quad shrub |
| `0x4D39D0` | per-cell random `3` to `5` | a **4-fold pinwheel**, the smallest of the five at 657 bytes. **4 quads of block `3`** per arm, chirality from a second draw, with one probe-placed block per pass |
| `0x4D1E10` | per-cell random `>= 6` | a **square-bore shaft**: a 12-entry rib cage rotated into four orientations at each level stepped downward, body ids `0x0F`/`0x10`, ribs `3`/`4`/`, 0x2F`, and a **12-quad cap** |

The recurring ids `3`, `4` and `5` are the settled base-block material ids, so the
decoration brush is painting terrain material, not a separate decoration block.
`0x2F` is the override for high altitude, keyed on the same `0.75` float the
post-pass uses.

South of the emitters there are no separate "block" objects: the emitters write
mesh quads and blocks directly into the chunk, which is why there is no entity
list for them.

## Base block selection

The base block id is **not** computed from the density value, the heightmap
byte or the biome bytes. It is a fixed six-entry table, one byte per material
layer, set up at the start of `0x4CB930`:

| Layer | Block id | Stack slot |
|---|---|---|
| 0 | `0x01` | `rbp-0xC6C0` |
| 1 | `0x06` | `rbp-0xB2B0` |
| 2 | `0x33` | `rbp-0x9EA0` |
| 3 | `0x1B` | `rbp-0x8A90` |
| 4 | `0x34` | `rbp-0x7680` |
| 5 | `0x1A` | `rbp-0x6270` |

The six bytes are one array with a stride of `0x1410` (5136) bytes, because each
layer owns a sub-volume of that size whose header carries an occupancy bitmask
at `+0`, a y-min/y-max pair at `+8` and the block id at `+0xC`. The generator
walks `local_f3d8` from 0 to `0x7860 = 6 * 0x1410` and reads
`local_c6c0[iVar10]` for the current layer.

**What actually selects a layer is a flag, not a noise value.** The second
16-octave field is walked per cell, and wherever its value is above zero the
layer's flag is set:

```
if (0.0 < *pfVar15) {
  *(undefined1 *)((int)&local_2c + iVar10) = 1;
}
```

So a cell is filled with layer *k*'s id when material class *k* is positive at
that position. The id is then read straight from the table. Density, the
heightmap and the biome bytes decide **geometry** only, and no block-selection
code exists in any caller of `0x4CB930`.

The id is written by `0x416490(world, cell, id, 0)`, whose record constructor
stores `param_3` directly, and the sibling `0x416200` multiplies the id by
`0x34` to reach the block registry — so ids are raw byte handles.

### Secondary writes

All of these are constants or one-threshold tests, never formulas:

| Condition | Id |
|---|---|
| surface mesh, split by a depth test (`0x5B < y + something`) | `1` or `2` |
| pass 1 | `0x1E` |
| pass 2 | `0` |
| the cave/mesh second field | `0x1A`, hard-coded |
| above-sea fill for y in `[local_f414, 0x84D)` | `0` or `1`, with an `0x80` flag byte set when the cell's y is exactly `0x84C` |
| final sky reset | `0` and `1` |

The vertical bounds used across the generator are `0x84C` and `0x84D`. The
carve pass only subtracts 32.0 from the density field and does not touch ids.

The two `0x84C` values written into sub-volumes 3 and 4 at header offset `+0xE`
(lines 151320 and 151322) are **not block ids**. They are `undefined2`, a u16,
and 2124 does not fit a block-id byte — it is a **top-Y bound** for those two
sub-volumes, the same kind of wide slot as the y-min/y-max pair at `+8`. Both
are written exactly once, are never read by that name anywhere, and are never
overwritten: dead-but-set initialisers.

## Fluids: water exists, lava does not

The block-name function `0x484B70` names two fluids: **id `0x0D` is "water
geyser"** and **id `0x0E` is "lava geyser"**.

Water is real — `0x0D` is written by the decoration and feature emitters at four
sites (`0x416200(rec, 0, 0x0D)` at lines 9014, 9059, 9349 and 13636).

**Lava is dead code.** Id `0x0E` is never written anywhere in the server dump:
no emitter passes it to `0x416200` or `0x416AB0`, and no store puts the byte
into a block slot. A replacement server can skip lava entirely.

The full set of block ids the server ever writes:

| Id | Written at |
|---|---|
| `0` | air — line 151531, the second layer |
| `1` | lines 151488 and 151316, terrain layer 0 and the surface split |
| `2` | line 151491, the surface split |
| `6` | line 151321, terrain layer 1 |
| `7` | line 2488, "brown mushroom" |
| `9` | line 4046, "flower" |
| `0x0B` | lines 8953, 9235, 9289 |
| `0x0D` | lines 9014, 9059, 9349, 13636 — water geyser |
| `0x14` | lines 2272, 2614 |
| `0x19` | lines 2654, 2686, 2901 |
| `0x1A` | line 151323, terrain layer 5 |
| `0x1E` | line 151512, the first layer |
| `0x1F` | lines 2263, 3915 |
| `0x24`, `0x25` | lines 48211, 48216, 48221 |
| `0x33` | line 151318, terrain layer 2 |
| `0x34` | line 151321, terrain layer 4 |
| `0x1B` | line 151319, terrain layer 3 |
| `0xFA` | the tree emitter `0x4D3C70`, leaves and logs |
| `0xFF` | line 151855, the final sky cap |

Nothing writes `0x0E` (lava), `0x0C`, `0x12`, `0x13`, `0x1C`, `0x1D` (the name
"laservolt - NOT" exists but no emitter uses it) or `0x22`.

### The 1-vs-2 surface split

The two operands are both 0..15 counters, and the split is a vertical Y test:

- `local_f3fc` is the **plane/cell index**, from `local_f3c8` which counts 15
  down to 0. It strides a whole 9×17 plane of the density field (line 151384,
  `local_f3bc = local_f3f0 + (int)local_f3fc + 0x99`) and enters the packed Y
  with a 16× multiplier.
- `local_f3b4` is the **within-cell sub-index**, from `local_f3d8`, which steps
  the innermost 17-entry axis and is the 1/16 interpolation fraction.

The rule is `plane * 16 + subIndex >= 0x5C`, giving id 2, else id 1.

**The decompiled formula was wrong and is corrected here.** Ghidra rendered the
operand as `local_f3b4 + local_f3fc * 4`. The raw instruction sequence is:

```
004CC350  mov eax, [ebp-0xF3F8]
004CC363  shl eax, 4
004CC366  add eax, [ebp-0xF3B0]
004CC36E  cmp eax, 0x5c
004CC371  setge byte [ebp-0xF3A9]
```

So it is a left shift by 4 — a multiply by 16 — plus the sub-index, with no `2*ebx`
term at all. The threshold `0x5C` is 92.

The *stored* packed Y is a different expression again:
`(u16)(local_f3be + 16*local_f3c8 + word[local_f3d8] + word[base])`, where `base`
starts at `0x7F0` and decrements by one per pass.

### The ground block names

`0x484B70` is the hardcoded ground-name switch, and it is now fully decoded. The
byte at `+0x1A` of an item record indexes it:

| Id | Name | Id | Name |
|---|---|---|---|
| `0`, `9`, `10` | lit lantern | `7` | brown mushroom |
| `1` | grass | `8` | purple mushroom |
| `2`, `3`, `0x2A`, `0x2B` | flower | `0x0D` | **water geyser** |
| `0x0E` | lava geyser | `0x11`–`0x15` | laservolt NOT / OR / AND / XOR / SPLIT |
| `0x16` | unlit lantern | `0x17` | stick |
| `0x18` | fluid drain | `0x19` | laservolt FLUID |
| `0x1A` | ship light | `0x1B` | poison geyser |
| `0x1C` | rock | `0x1D` | red pomesor |
| `0x1E` | blue pomesor | `0x1F` | white pomesor |
| `0x20` | pomesor seed | `0x21` | bone |

**This does not name the six terrain base-block ids.** The six layers are `1`, `6`,
`0x33`, `0x1B`, `0x34` and `0x1A`; of those only `1` (grass) appears in this switch,
and it is the *ground name* rather than the material name. Lava geyser `0x0E` is
named but never written, which confirms the dead-code finding. Water geyser `0x0D`
is named and written, but by the feature emitters rather than the column fill.

## Permutation shuffle range

The shuffle in `0x4A8510` calls `0x4053B0` with **EAX = `0xFF` = 255**, set by a
literal `mov eax,0xFF` immediately before the call. The draw range is
`[0x00, 0xFF]`, matching the loop bound, and the result is masked with `0xFF`
before use.

## The block definition table

Block ids are not the index into anything. They are carried inside a **30-byte
definition record**, and it is that record which holds the material catalogue
indices — one per face. This is the table the docs previously described as
"id plus flag bytes plus a 6-slot material array", which was wrong on both the
slot count and the packing.

The table is a `std::vector` with stride `0x1E` (30 bytes), container
`begin/end/cap` at `+4/+8/+0xC`. The builder is `0x440630` (3014 bytes, not
`0x43BB70`, which is only the vector's resize/insert helper), and it makes
**28 entries**. The entry index is the *definition* index, padded with zeroed
defaults so it stays dense — **it is not the block id**.

| Entry offset | Field |
|---|---|
| `+0x00` | `u16` block id |
| `+0x02` | `u8` slot count, at most 4 |
| `+0x03` | `u8` registry key byte |
| `+0x04` | `u8` flags: bit 0 = follow the redirect chain, bit 1 = uniform |
| `+0x05` | `u8` flags, never written by the builder |
| `+0x06`..`+0x1D` | **4 slots of 6 bytes** |

Each of the four slots is one **face**:

| Slot offset | Field |
|---|---|
| `+0` | `u16` material index into the client material catalogue |
| `+2` | `u16` redirect target, an index into this same table (0..27) |
| `+4` | `u8` opaque argument for the world or chunk virtual query |
| `+5` | `u8` flags: bit 0 = slot valid, bit 1 = conditional, needs a world check |

Two bounds prove the 16/16 split: every redirect value in the shipped data is
at most 27, which only fits a 28-entry table, and every material value is at
most `0x37`, which only fits the 56-slot catalogue. The words that the builder
writes as single 32-bit locals, such as `0x140028`, are just these two adjacent
fields: material `0x28`, redirect `0x14`.

**Terrain blocks are 4-faced in this codebase, not 6-sided cubes.** The slot
index is bounded by 4 everywhere, the renderer fills a `u16[4]` with a 4-bit
validity mask, and the consumer keeps a per-face array of exactly four.

The redirect half is a connected-texture or variant chain: when a face is used,
the reader follows to definition entry N, capped at 16 hops.

The definition *set* is selected by `0x4015E0(world, key)`, which returns
`world + 0x10` when the key is zero and otherwise looks the key up in an
8-byte-stride array at `world + 0x24`. The key is the `+0x03` byte, carried on
the entity at `+0x7C`.

### The 28 entries

| Index | Id | Slots | Materials |
|---|---|---|---|
| 0 | 0 | 4 | dirt, grass, grassside, bark |
| 1 | 5 | 2 | sand, snow |
| 2 | 8 | 2 | wood, stonebricks |
| 3 | `0x0B` | 4 | stoneslabs, web, sandlip, grastuft |
| 4 | `0x0C` | 4 | crackoverlay, carpet, entities, entities2 |
| 5 | `0x11` | 0 | — |
| 6 | `0x12` | 0 | — |
| 7 | `0x13` | 4 | crackoverlay, carpet, entities, entities2 |
| 8 | `0x18` | 0 | — |
| 9 | `0x19` | 0 | — |
| 10 | `0x1A` | 1 | stub, redirects to 11 |
| 11 | `0x1B` | 1 | stub, redirects to 12 |
| 12 | `0x1C` | 1 | stub, redirects to 13 |
| 13 | `0x1D` | 3 | bordertile, grassside, leather |
| 14 | `0x1E` | 3 to 4 | sign, darksnowside, leather, metaldetail |
| 15 | `0x20` | 1 | stub, redirects to 16 |
| 16 | `0x21` | 3 | crushblock, leather, metaldetail |
| 17 | `0x24` | 3 | sign, leather, metaldetail |
| 18 | `0x25` | 3 | stonepillar, leather, metaldetail |
| 19 | `0x27` | 0 | — |
| 20 | `0x29` | 2 | blacktile, leather |
| 21 | `0x2C` | 2 | grassside, metaldetail |
| 22 | `0x2D` | 3 | grassside, metaldetail, fur |
| 23 | `0x30` | 1 | nobuild |
| 24 | `0x32` | 1 | stub, redirects to 25 |
| 25 | `0x33` | 2 | sandside, metaldetail |
| 26 | `0x35` | 2 | grassside, metaldetail |
| 27 | `0x37` | 2 | material `0x38` (one past the catalogue's last default key), grassside |

The base-material ids the terrain generator writes resolve through this table:

| Layer id | Entry index | Material |
|---|---|---|
| `1` | 0 | dirt |
| `6` | — | via the base set, not one of these 28 |
| `0x1A` | 10 | stub, redirects to 11 |
| `0x1B` | 11 | stub, redirects to 12 |
| `0x33` | 25 | sandside |
| `0x34` | — | via the base set |

Entry 27's material of `0x38` is one past the catalogue's last default key, so it
is either an extended slot or a sentinel; that is unexplained.

### The client has its own copy

`pgCore.dll` builds an identical table locally at `0x48D450`, 3017 bytes against
the server's 3014, with the same 28-entry cadence and the same local frame. Its
reader is a byte-identical mirror of the server's `0x4016B0` at the same
address, ending in the client accessor `0x488B00`. So the client does not read
the server's table: each side resolves face materials against its own copy, and
they agree by construction. A replacement server does not need to send anything
extra for this.

## Block ids and their names

There are two tables and only one of them carries names.

**The `0x34`-stride registry** at `world + 0x74B` is a live lighting and
occlusion cache. It holds no name and no string-table key — every field the code
touches is render state: a flags byte at `+0xC` (solid, sky-transparent,
passability), an occlusion byte at `+0x2C` and a light nibble at `+0x2D`.

**Names attach through the 30-byte definition table above**, whose per-face
material indices point into the **client's material catalogue**, filled by
`0x463B60` as a fixed list of `0x18`-stride slots at client-object `+0x6E0`, each
a 16-byte key plus a null:

```
0 stone      1 dirt      2 grass      3 grassside  4 bark      5 leaves
6 sand       7 snow      8 redrock    9 wood      10 stonebricks  11 water
12 lava     13 stoneslabs 14 web      15 sandlip  16 grastuft  17 digoverlay
18 grating  19 hud      20 crackoverlay 21 carpet 22 entities 23 entities2
24 waterfall 25 volrock  26 snowside  27 trim     28 face     29 mudbricks
30 metaltri  31 sign     32 darkbricks 33 darkslabs 34 crushblock 35 darksnowside
36 ice      37 title    38 stonepillar 39 metalfloor 40 bordertile 41 whitetile
42 blacktile 43 metal    44 stonetiles 45 gridoverlay 46 metaldetail 47 leather
48 skin     49 fur      50 scales    51 lumpy    52 sandside  53 cactus
54 nobuild  55 nobuildiron
```

Only two of the ids the generator writes resolve through `strings.xml`: `1` →
`dirt` and `6` → `sand`. The rest are internal texture keys with no `strings.xml`
entry at all:

| Layer id | Catalogue key | `strings.xml`? |
|---|---|---|
| `1` | `dirt` | yes |
| `6` | `sand` | yes |
| `0x1A` (26) | `snowside` | no |
| `0x1B` (27) | `trim` | no |
| `0x33` (51) | `lumpy` | no |
| `0x34` (52) | `sandside` | no |
| `0x0F` (15) | `sandlip` | no |
| `0x10` (16) | `grastuft` | no |
| `0x2F` (47) | `metaldetail` | no |
| `0xFA` (250) | — | no default name; the catalogue's fixed init stops at index 55 |

**Read that table with the caveat attached — and the caveat is now stronger
The `id → catalogue[id]` equation is **refuted** by the registry. The docs' id-to-name table
indexed the material catalogue by the block id and is wrong; the names live in a different table.

**The material registry is real, and so is its reader.** The reader pair `FUN_004865B0` (server)
and `FUN_004FAF10` (client) — identical 2966 bytes, the same function compiled twice — indexes a
256-slot, `0x34`-stride registry and takes its key from `slot*0x34 + 0x0E`, then resolves it
through `strings.xml`. The arithmetic is instruction-proven, four times over in the reader:

```
0x486D14  imul eax, eax, 0x34          ; slot * 0x34
0x486D17  lea ecx, [eax + ecx + 0xe]   ; base + slot*0x34 + 0x0E  <- the key
```

**The block id is the slot index directly**, and the 30-byte face-definition table is not on this
path. Every row of the table below is **store-verified**: each name literal is loaded into `esi`
immediately before the registry-initializer call at `0x493560`, with the target record base in the
preceding `lea eax,[edi+OFF]`, and every offset divides exactly by the `0x34` stride. The two that
were found first anchor the method: `volrock` at `edi+0x548` = 1352/52 = **slot 26 = `0x1A`**
(store at `0x48366A`) and `snow` at `edi+0x5b0` = 1456/52 = **slot 28 = `0x1C`** (store at
`0x4836ED`). Since `0x1A` is one of the six base block ids and volrock sits at exactly that slot,
the id→slot identity holds per-row as well.

| Layer | Block id | Registry slot | Name | `strings.xml` | Evidence |
|---|---|---|---|---|---|
| 0 | `0x01` | 1 | dirt | dirt | **store-verified** (`edi+0x34`) |
| 1 | `0x06` | 6 | sand | sand | **store-verified** (`edi+0x138`; literal is `0x528788`, not `0x528790`) |
| 2 | `0x33` | 51 | silt | silt | **store-verified** (`edi+0xA5C`) |
| 3 | `0x1B` | 27 | grass | none — key absent, falls back to "Unknown material" | **store-verified** (`edi+0x57C`) |
| 4 | `0x34` | 52 | grass | none — same fallback | **store-verified** (`edi+0xA90`) |
| 5 | `0x1A` | 26 | volrock | volcanic rock | **store-verified** (`edi+0x548`) |

Snow's two stores are slots 28 (`0x1C`, `edi+0x5b0`) and 53 (`0x35`) — so the old inferred table's
snow-at-`0x34` row was wrong twice over: block id `0x34` maps to *grass*, and snow's second slot
is 53, not 52. Four of the six names therefore disagree with the catalogue slot of the same
number: `volrock` (registry 26) vs `snowside` (catalogue 26), `grass` (27) vs `trim` (27), `silt`
(51) vs `lumpy` (51), `grass` (52) vs `sandside` (52). The catalogue at `ClientGUI + 0x6E0` and
the registry are simply two different tables.

- the byte offsets `0x6e0`/`0x6e4`/`0x6e8` — **zero matches in either dump**;
- every `* 0x18` client hit is a mesh or light buffer (`+0x19c`,
  `+0x8e204/+0x91204`, `+0xd1a38/+0xd4a38`), never `+0x6E0`;
- the block-definition readers (`0x4016B0`, `0x401910`) hand raw `u16` material
  indices to the engine object (`DAT_00683a98`, slot `0x164`), not to the GUI;
- the mesher cluster (`0x409CF0`, `0x40AE10`/`0x40AF60`, `0x41A570`, `0x41C540`,
  `0x427360`) never touches it.

So the `id → catalogue[id]` equation is **inferred and contradicted**. Where the
code does map one of the six ids to a material index, it is not the identity:
definition entry 25 for `0x33` consumes keys **52 `sandside`** and **46
`metaldetail`**, not `51 lumpy`; the `0x1A`/`0x1B` entries (indices 10 and 11)
consume key **0 `stone`**, not `26 snowside`/`27 trim`.

The catalogue is also not the source of truth: `FUN_00463B60` pre-sizes the
vector to 56 and writes its defaults only into slots a data file has not already
filled, and it fills a sibling `alpha/*` texture-name vector at `ClientGUI +
0x70C` — the whole family is a **GUI texture-name table**, file-driven, with the
 56-key list as the fallback.

**The "hidden reader in another module" risk is now closed.** An earlier version of this
page left open the possibility that a catalogue reader lived in an undecompiled module,
naming `Pangenesis.dll`, `PanLib.dll` and `OpenAL32.dll`. Those have been identified by hash:

| File | MD5 | Identical to |
|---|---|---|
| `GAME\PanLib.dll` (664 064 B) | `4BAA95CD46900E5D8A6128C9FD847351` | `.server\PanLib\bin\Release\net11.0\PanLib.dll` |
| `GAME\Pangenesis.dll` (199 680 B) | `90606A5AD7DBA204038CE1CEC6368CC3` | `.server\launcher\obj\Release\Pangenesis.dll` |

Both are managed assemblies and both are **build outputs of the local `.server` C#
solutions**, deployed into `GAME\` — not original game binaries. They therefore cannot
contain an original-game reader, and decompiling them would document the reimplementation
rather than the protocol. `OpenAL32.dll` is third-party audio; `libeay32`/`ssleay32` are
OpenSSL. None is game logic.

What remains genuinely unresolved is narrower than before: a reader could still hide behind
the `ClientGUI + 0x138` resource object's virtual methods, whose class body is absent from
the dump — a file-keyed loader reached through slots `+0x1C`, `+0x14`, `+0xC`, `+0x74` and
`+0x78`.

**And the definition table does not fill the gap.** Of the six ids only three
have entries at all — `0x33` (index 25, sandside + metaldetail), `0x1B` (11) and
`0x1A` (10), the last two being bare `stone` stubs. `1`, `6` and `0x34` have no
definition entry whatsoever. So the six classes stay unnamed in shippable
strings; only `dirt` (`strings.xml:4`) and `sand` (`strings.xml:6`) have display
text. The only `trim`-shaped string in the whole file is `dialogue22` "Your beard
could use a trim." A replacement server must pick its own class names for the six
layers.

Layer 3, `0x1B`, is the same block type the decoration pass keys on, which
confirms the two passes are reading one consistent block registry.

## Chunk object

A chunk is `0x1E9C` bytes server-side and `0x1EA0` when the client allocates
one, and both are initialised by the same code (`0x4131B0` server,
`0x41A570` client).

| Offset | Field |
|---|---|
| `+0x00` | X |
| `+0x04` | Z |
| `+0x0C` | `tileSize - 6 * tailCount` |
| `+0x10` | u16 tile-entry count |
| `+0x14` | pointer to the u32 offset table |
| `+0x24` | tile data pointer |
| `+0x28` | tile size |
| `+0x2C` | u16 tail-entry count |
| `+0x110` | derived 64×64 grid, low 8 bits of each block id, `0x1000` bytes |
| `+0x1110` | derived 64×64 grid, high 4 bits of each block id, `0x800` bytes |
| `+0x1D7C` | extra blob pointer |
| `+0x1D80` | extra blob size |
| `+0x1D84` | extra blob version, stride 24 |

Two earlier entries in this table were wrong: `+0x10` is the tile-entry count,
not the chunk id, and `+0x2C` is the tail-entry count, not a word saved in the
region file. The region file stores a chunk id elsewhere in its 21-byte header.
The derived grids are computed, not stored.

Three 81-byte biome strips and four summary dwords are computed at load by
`0x4D45C0` and written near the end of the object; they are not stored in the
file.

### Server and client chunk layouts differ by four bytes — resolved

This section previously recorded a conflict on `+0x110` and left it open. It is now settled, and
the resolution is that **there is no conflict: the two binaries lay the chunk out differently.**

The same function exists twice, both **1960 bytes**, once per binary:

- server `FUN_0042D7C0` (server dump line 34978) writes the grids at `+0x110` and `+0x1110`
- client `FUN_004385A0` (client dump line 41494) writes the identical grids at `+0x114` and `+0x1114`

```
35055:  local_630 = (uint *)(param_1 + 0x110 + ((uVar7 - 1 >> 2) * 0x40 + uVar10) * 4);   [server]
35057:  puVar6 = (uint *)(param_1 + 0x1110 + ((uVar7 - 1 >> 3) * 0x40 + uVar10) * 4);   [server]
41568:  local_630 = (uint *)(in_ECX + 0x114 + ((uVar4 - 1 >> 2) * 0x40 + uVar10) * 4);  [client]
41570:  puVar7 = (uint *)(in_ECX + 0x1114 + ((uVar4 - 1 >> 3) * 0x40 + uVar10) * 4);    [client]
```

Both take their base as a plain `uint`, so these are byte offsets, not dword-indexed ones. The
client constructor confirms the four-byte shift from the other direction: it nulls the dword at
`+0x110` and then zero-fills `0x600` dwords starting at `+0x114` (client dump lines 19422–19424:

```
param_1[0x44] = 0;              // +0x110 — a pointer field, null on construction
puVar3 = param_1 + 0x45;        // +0x114 — the start of the grid block
for (iVar2 = 0x600; iVar2 != 0; ...) { *puVar3 = 0; puVar3 = puVar3 + 1; }
```

`0x600` dwords is exactly `0x1000 + 0x800` — the two documented grid sizes added together — so the
client's grids run `+0x114 .. +0x1914`, and `+0x110` holds the **pointer to a separate `0x11D4`-byte
surface/layer descriptor** that `client/rendering.md` documents.

**So the table rows above are right for the server chunk, and shifted by four for the client
chunk:**

| Field | Server | Client |
|---|---|---|
| derived grid, low 8 bits of each block id, `0x1000` B | `+0x110` | `+0x114` |
| derived grid, high 4 bits of each block id, `0x800` B | `+0x1110` | `+0x1114` |
| surface/layer descriptor pointer | — | `+0x110` |

The packing also confirms which grid is which, from the shift arithmetic in the same writers: the
first packs **four cells per dword** (`<< (row & 3) * 8`, one byte each) across 16 row-blocks × 64
columns × 4 bytes = `0x1000`; the second packs **eight nibbles per dword** (`<< (row & 7) * 4`)
across 8 row-blocks × 64 columns × 8 nibbles = `0x800`. Together they hold 64×64 cells, each block
id split low-byte / high-nibble — which is what the table already said, and is now proved at the
writer rather than inferred from field sizes.

This also fits the documented size difference (server `0x1E9C`, client `0x1EA0`): the client carries
one extra pointer field ahead of the grids.

### Biome strips

`0x4D45C0` first resolves a **structure** out of an 8-slot cache vector at
`this + 0x470` — more precisely a vector at byte `0x70` with a slot stride of
`0x40C`, holding 64 entries plus a 12-byte header of count, LRU age, keyX and
keyZ.

**The key is a sign-safe floor division by 16, not a shift.** An earlier version
of this page said `param_1 >> 4`, which is wrong for negative coordinates: a
shift truncates toward zero while the code floors. That matters for any world
extending west or north of the origin.

The cache lookup is an unconditional hit on a key match, which resets the age to
0; a miss defaults to a "no structure" 1×1 record. Eviction is pure per-slot LRU:
age increments per visit, the victim is the maximum age, ties go to the lowest
index, and an age of -1 is frozen. The live maximum is 8 slots × 64 entries = 512
entry slots, over a second-tier instance list that evicts objects aged 24 or
more.

| Offset | Strip | Per-byte layout |
|---|---|---|
| `+0x1D88` | 1 | top 2 bits = table **row**, low 6 bits = blend weight 0..63 |
| `+0x1DD9` | 2 | top 2 bits = table **column**, low 6 bits = blend weight |
| `+0x1E2A` | 3 | palette selector: below `0x30` one 9-float constant set with a fade in over `0x1F`..`0x30`, at or above `0xD0` a second set with a fade over `0xD0`..`0xE1`, and the base record in between |

The two 2-bit selectors combine into one of **16 entries of a 4×4 table at
`world+0x2614`**, each entry 112 bytes, and the low-6-bit weights drive a
bilinear blend. The consumer is `0x4D5010`, which reads
`strip1[i] >> 6` for the row and `strip2[i] >> 6` for the column and then
`*(undefined4 **)(param_1 + 0x2614 + ((uint)bVar8 + (uint)bVar9 * 4) * 4)`.

**That table is hardcoded, and it was missed by grep.** It is written in the
world constructor `0x4CA880` at `server:150747`–`150762`, but through the dword
index `[0x985]` — `0x985 * 4` is `0x2614`. A literal search for the byte offset
finds nothing, the same failure mode that nearly lost the entity visibility
arrays. The 16 pointers reference 12 embedded 112-byte records at a `0x20D4`
stride of `0x70`, with four duplicated interior cells.

Within each 112-byte record: floats 0 to 5 are the **layer weights**, written
with a ±0.5 bitfield adjustment and used as pass gates at floats 3 and 4; floats
6 to 27 are palette and colour data only.

**The table is not labelled temperature × humidity, and that reading is
unproven.** There are zero name strings for it in either dump. The geometry does
fit a climate diagram — there is a `sandside` against `snowside` tradeoff — but
the safest description is field A × field B until something names the axes.

### The 9×9 to 4×4 mapping

There is **no global projection**. Each sample resolves independently: row from
`strip1 >> 6`, column from `strip2 >> 6`, and the low six bits of each as
sub-bin blend parameters. `stripIdx` is `xi * 9 + zi` over coordinates
`param * 64 + 8 * {0..8}`, so boundary samples are shared between adjacent
chunks.

Bilinear edge bleeding uses thresholds `w < 0x10` for the previous bin and
`w > 0x30` for the next, with bins 0 and 3 hard-clamped. The third strip is a
distance-modulated palette band — below `0x30` uses set A, at or above `0xD0`
fades into set B — and a structure vtable hook may override it inside the
structure's footprint.

The four dwords at `+0x1E7C`..`+0x1E88` are **(type/id, originX, originZ,
sizeX | sizeZ<<8)** — a structure descriptor, not biome data. The consumer uses
them to position the strips in world space, which means the strips are
per-**structure-cell** entries rather than per-world-chunk biome data.

The earlier note that these were "computed from the chunk coordinate" was too
simple: the coordinate is only the cache key, and the content comes from a
structure record.

## The fill thresholds

The docs described water as placed "where the fill is below a threshold", without
naming it. There is **no single water-level constant**. It resolves into four stacked
conditions, all verified in raw bytes.

**Gate 1 — chunk-level enable.** `local_f3ce` is set when any of the 81 cells has
material weight `[+4] > -0.999`, compared as a **double**. When no cell qualifies, the
whole fill block is skipped.

**Gate 2 — per-cell bitmask.** Built by an 8×8 nest of 64 calls to `0x4CCF30`, with
the threshold `-0.999` passed as a **float** in the seventh argument slot. This is the
same decimal as Gate 1 but a different precision and a different role — a
reimplementation must not collapse them.

**Gate 3 and the fill.** Per record, the loop fills upward while
`(u16)y < 0x84D`, that is **2125**, using an unsigned 16-bit compare. It writes block
id **1**, and writes the flag byte **`0x80` only on the row where `y == 0x84C`**, that
is 2124.

**Loop B — the companion fill.** Same bounds and same flag rule, but writes block id
**0** instead, with no mask.

### A labelling caveat

`0x416AB0` writes the id into the block record at byte +8 and the flag into +0x4E or
+0x51. So loop A writes id 1 and loop B writes id 0.

**The label "water" for this fill is not confirmed.** The block registry maps id 1 to
the name **"grass"**, while an earlier pass labelled this fill "water" on the strength
of the `0x80` flag and the id choice. The numeric facts above are certain; the label
is an inference and may be wrong. If a fluid system exists it is elsewhere — the
geysers `0x0D` and `0x0E` are feature-emitter ids and are never written by this column
fill.

Treat this as "the id-1 fill with a `0x80` flag at y 2124", and do not assume it is
water until something names it.

## The complete constant table

Every float constant in the generator is reachable only through `.rdata`, because the
function is entirely x87 — there is not one SSE opcode in its 5608 bytes. That makes
the enumeration exhaustive. Nine distinct pool slots:

| VA | Value | Type | Controls |
|---|---|---|---|
| `0x52B660` | **32.0** | double | the cave carve shift |
| `0x52B6E0` | **0.0625** | double | vertical interpolation fraction across the 17-step column |
| `0x52B708` | **0.125** | double | extra-surface noise scale, `v = v*0.125 + base` |
| `0x52B5C0` | **2.0** | float | `scaleX = scaleY` for the extra-surface 2D noise |
| `0x52BD44` | **0.001** | float | material weight `[+3] > 0.001` enables the cave volume and pass 1 |
| `0x52BE28` | **-0.999** | double | material weight `[+4] > -0.999` enables the `0x1A` overlay and the id-1 fill |
| `0x52BE24` | **-0.999000013** | float | the occupancy threshold of the mask build |
| `0x52B554` | **0.5** | float | chunk mask bits, positive side |
| `0x52BB50` | **-0.5** | float | chunk mask bits, negative side |

The output-affecting integers:

| Value | Controls |
|---|---|
| `{1, 6, 0x33, 0x1B, 0x34, 0x1A}` | the six-entry base block table |
| `0x84C` (2124) | top-Y bound in the sub-volume headers, and the row where the flag becomes `0x80` |
| `0x84D` (2125) | the fill ceiling, `y < 0x84D` |
| `0x5C` (92) | the 1-versus-2 surface split |
| `0x7F0` (2032) | packed-Y base, decremented by one per pass |
| `0xFF` | the final sky or cap id |
| `0x1E` | the pass-1 cave-material id |
| `0x1A` | the extra-surface overlay id |
| `0x80` | the fill flag byte |
| `0x1000` | guard on every packed-Y and min-max write |
| `9, 9, 17` | field dimensions and the cell grid |
| `8` | the 8×8 mask grid; border cells are excluded |
| `0x10` | only the first 16 cells contribute chunk-mask bits |

### A note on the function's reported size

Ghidra reports `0x4CB930` as 5430 bytes. **It under-reports.** A clean linear sweep
runs to a real epilogue at `0x4CCF0E`, giving a span of `0x15E8` = **5608 bytes**.

The difference matters: the final `0xFF` cap emit lives at `0x4CCE09`, **past** the
reported size. Any audit bounded by `size=5430` silently misses the tail.

## Landmarks and structures

Structures are placed by the pattern system described in
[`combat.md`](combat.md), not by the terrain pass.

An earlier analysis attributed `0x476780` to a campsite/cellar/labyrinth
world-type selector. That attribution now looks wrong: `0x476780` is
`MainQuest`'s `vtable +0x28`, a 7468-byte ten-stage quest state machine that
spawns and removes the named structures `campsite`, `stranger`, `raz`,
`stonestruc`, `town` and `itemring1`. Those are quest-set stage objects, not a
terrain world type. The world-type question is being re-checked separately.

### The town registry's kind byte — now written

The `town` structure's registry records carry a kind byte that had no
structured writer in any dump. It has one: the **TownManager constructor
`FUN_004E4CF0`** (4244 B) push_backs eight records with kind `0..7` and a null
quest pointer, and the client twin is `FUN_0059F210`. No other writer exists —
the byte is set at construction and never changed afterwards, so a coordinator
building the same registry emits kinds `0..7` once, in order, at town-manager
creation.

### Structure generation

**The generator is `0x4D4B70` and the runtime factory is `FUN_0048D640`, 62 bytes — not the multi-type dispatch an earlier report described.**

An earlier report claimed `0x4D680` was the factory with a dispatch table naming `CrashSite` (type 1) and `RespawnStructure` (type 10). `0x4D680` **does not exist** in the decompilation index — the address was mis-transcribed. The real path:

| Address | Function | Size |
|---|---|---|
| `0x4D4B70` | structure generator | 1170 |
| `0x48D640` | factory | 62 |

### `FUN_0048D640` — the entire factory

Six parameters, one unconditional store each:

| Record offset | Value |
|---|---|
| `+0x00` | `param_3` = the structure type |
| `+0x04` | X, chunk coordinate |
| `+0x08` | Z, chunk coordinate |
| `+0x0C` | sizeX, clamped to 16 |
| `+0x0D` | sizeZ, clamped to 16 |
| `+0x0E` | the flag from the module reference |

That is all it does — six stores and two clamps. There is no type dispatch, no
class construction and no per-type behaviour at this level.

### `0x4D4B70` — what it actually writes

Records are 16 bytes in the output array `param_1`:

| Offset | Size | Field |
|---|---|---|
| `+0x00` | 1 | structure type |
| `+0x04` | 4 | X, `param_2 * 0x10 + jitter` |
| `+0x08` | 4 | Z, `param_3 * 0x10 + jitter` |
| `+0x0C` | 1 | sizeX, clamped to 16 |
| `+0x0D` | 1 | sizeZ, clamped to 16 |
| `+0x0E` | 1 | flag, always 0 |

The seed is the module mask `~(module+0x40 & (param_2<<16 \| param_3)) &
(module+0x40 \| ...)`, MT19937-initialised by `0x4119D0`.

The sequence is:

1. **Copy pass.** If any existing structure in the module list at
   `module+0x2654` overlaps this 16×16 region, copy it verbatim into the output
   array — up to 0x40 entries. Spawning only happens when nothing overlaps.
2. **Coin flip.** A single `FUN_004053B0` draw selects one of two structures:
   type `10` at `module+0x6C`-driven position, or type `8` at an offset of 4 —
   both 8×8.
3. **Type-0xB special.** When the flip is non-zero, a 16-byte record of type
   `0xB` is written with sizes from `module+0x6E` and `module+0x6F`.
4. **Type-9 fillers.** Up to 32 more records of type `9`, sizes from
   `module+0x6A` and `module+0x6B`, each validated by `0x4D4B00`.

All sizes clamp to 16 and all positions are `param * 16 + jitter`. `param * 16` is
the region size — one region is 16×16 chunks — so these are region-local
coordinates.

`0x4D5010`, the strip consumer, then maps the two 2-bit selectors into one of 16
entries of the 4×4 table with edge bleeding: a weight below `0x10` bleeds toward
the previous row and above `0x30` toward the next, with rows 0 and 3
hard-clamped.

## Lighting

Light is propagated by a **level-synchronised four-neighbour BFS flood**. The
driver is `0x41F980`, with the spread helpers `0x421C90` and `0x422CB0`. Falloff
is exactly −1 per block.

The registry light nibble at `+0x2D` is **not the flood medium**. It holds two
separate saturating 4-bit channels — the low one for emitter ids `0xD`, `0xE`
and `0x29` incremented by 1, the high one for the `0x26` family plus `0x10` — and
it carries per-type stores. The actual flood levels live in the chunk cell grid
and the spread-node lists at `chunk + 0x1D3C`.

**Block edits never recompute server light.** This is the result worth knowing
before you build a replacement. Relight fires only on chunk *lifecycle* events:

| Trigger | Path |
|---|---|
| load or generation completion | `0x42DFF0` clears the gate byte at `+0xC8`, then floods; the tick drains the queue at `world + 0x2E8` |
| generation pipeline | `0x4CB930` → `0x41DA80`, six call sites |
| tile rebuild | `0x4F1F50`, three call sites |
| region activation | `0x4A0310` → `0x4F5310` → `0x4FA680`, three call sites |

An exhaustive caller scan found **no edge at all** from the block setters
`0x416200` or `0x4193D0` to any relight function. Placing or breaking a block
does not update lighting on the server.

### The per-face mask

The `u16` at registry `+0x30` is four 4-bit groups, where group *g* pairs with
the occlusion flag `0x10 << g` at `+0x2C`. The pairing is proved by the
`0x1111`/`0x2222`/`0x4444`/`0x8888` masks in `0x4F8FE0` and `0x5B8200`, and by
the dark tests in `0x46E6xx` and `0x4CBE...`.

`0x422CB0` writes the groups as: bit 0 = direct hit, bits 1 and 2 = near and far
classified by a travel counter against a limit, bit 3 = a companion-entry stamp,
with the group chosen as `(face + 2) & 3`. Each group is cleared wholesale per
call by `0x46E5E0` in the driver finaliser.

- The `id → catalogue[id]` lookup. **RESOLVED** in the "Block ids and their names" section above:
  the reader pair `FUN_004865B0`/`FUN_004FAF10` indexes the `0x34`-stride registry directly by block
  id and reads its key at `slot*0x34 + 0x0E`, so the id-to-catalogue equation is refuted and four
  of the six names differ from the catalogue slot of the same number.
- Which noise field produces the per-cell layer weights, so the six material
  classes can be identified rather than guessed.

### Closed in this pass

**Layer weights are not a noise field.** The six floats tested at `record + 0x34` (`0x4CBB7C`) are
hardcoded `+1.0`/`-1.0` signs in the 112-byte biome records, not sampled noise. Only layer 3
(`0x1B`) and layer 1 (`0x06`) are ever positive, chosen by `strip >> 6` into the 4×4 mapping table.

**The permutation shuffle's exact upper bound is `0xFF`** — verified at instruction level:
`0x4A85EB` loads the bound as an immediate, and the instructions immediately following are a
textbook Fisher-Yates byte swap (`mov cl,[edi+ebx]` / `mov dl,[eax+ebx]` / `mov [edi+ebx],dl` /
`mov [eax+ebx],cl`), while the helper `0x4053B0` returns a uniform integer on `[low, high]`
inclusive, taking the loop index from `[ebp+8]` and `0xFF` in `EAX`.

**Each biome strip byte is a clamped noise sample.** `0x4D45C0` writes 81 bytes — one per cell of
the 9×9 grid, 81 = 9² — as `clamp(round(noise * 64 + 128), 0, 255)`, reading from three noise
objects at `this+0x1C`, `+0x20` and `+0x24`.

**`0x526408` is a `BossQuest` class table**, and its `+0x2C` slot — a bare `mov eax,0x64; ret`
returning the constant 100 — is attributed to the reward percent. My earlier "type plausibly 100"
reading in the `0x40xxxx` section was an inference from the slot position; the getter carries no
clamp, so that attribution is not instruction-proven.
- The per-byte meaning of the three biome strips from `0x4D45C0`.
- The exact upper bound used by the permutation shuffle.