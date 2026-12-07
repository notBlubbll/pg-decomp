# Save files and config

The server writes four kinds of file: a world descriptor, per-region chunk
files, a global blob, and one file per player. All of them share a 40-byte
frame.

This page was read from the code and then checked against the real files in
`.server\SERVER1\worlds\world\`.

## Shared frame (40 bytes)

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | `KL` |
| 2 | 2 | version, stored big-endian |
| 4 | 4 | payload size, big-endian |
| 8 | 32 | lowercase hex MD5 of the payload |
| 40 | N | payload, stored raw |

A loader accepts a file when it reads 40 bytes, the magic is `KL`, the size is
non-zero, and the digest matches. The version word is not checked, except that
the player loader uses it for a migration.

This frame has been verified against **all fourteen shipped save files**, not just the
samples quoted below — magic, size field and MD5 all agree on every one.

## The digest

The two functions at `0x478750` and `0x478810` are **not a cipher and its
inverse**. They are an MD5 producer and a checker:

- `0x478750` builds a standard MD5 context (the RFC 1321 initial values
  `0x67452301`, `0xEFCDAB89`, `0x98BADCFE`, `0x10325476`), updates it over the
  payload with `0x493D20`, finishes it with `0x493DD0`, and formats the 16-byte
  digest as 32 lowercase hex characters using `%02x`.
- `0x478810` calls the same code into a stack buffer and compares all 32 bytes
  with the value stored in the header. A mismatch rejects the file.

So there is no key and no seed, and the payload is stored unchanged. Every
sample file matches `md5(payload)`.

## Player file `.klp`

Path is `worlds/<world>/<name>.klp`. The payload is produced by the player
object's virtual slot `+0x14`, which is `0x4A8F30`.

**The payload is exactly 3311 bytes, `0xCEF`.** There is no padding, no
alignment and no hidden fields — the writer advances its cursor by exactly that
much. The sample `Blubbll.klp` is 3351 bytes: a 40-byte header plus this payload.

Calling convention is `0x4A8F30(this, stream, mode, subop)`, where `stream+0x0C`
is the direction (1 = write, 2 = read), `stream+0x08` is the data pointer and
`stream+0x00` is the cursor.

| Payload offset | Size | Source on the player | Meaning |
|---|---|---|---|
| `0x000` | 12 | `vtable +0x5C` position getter | position X, Y, Z as three floats |
| `0x00C` | 392 | `+0x97`, loop of 56 | **56 item slots**, 7 raw bytes each |
| `0x194` | 1 | `+0x42` | flag byte, an in-game or active marker |
| `0x195` | 2 | `+0x58` | ushort |
| `0x197` | 2 | `+0x31C` | ushort |
| `0x199` | 2880 | `+0x2FC`, loop of 64 at 45 bytes | **nav waypoint list** |
| `0xCD9` | 4 | `+0x358` | dword |
| `0xCDD` | 4 | `+0x35C` | dword |
| `0xCE1` | 2 | `+0x360` | ushort, constructor default `0x1000` |
| `0xCE3` | 4 | `+0x364` | dword |
| `0xCE7` | 4 | `+0x328` | dword |
| `0xCEB` | 2 | `+0x368` | ushort |
| `0xCED` | 1 | `+0x36A` | byte, constructor sets 1 |
| `0xCEE` | 1 | the dword at `+0x18` | facing, quantized |

The facing byte is `round((angle / pi) * 128 + 256.5)`, so it covers a full turn
in 0 to 255 with 180 degrees at 128. On load it becomes `byte * pi * 0.0078125`
and is applied through `vtable +0xC8`.

The other modes of the same function are not used for files: mode 1 writes a
short partial record, and mode 2 writes a quantized sync form. Only mode 0
produces the file.

**The 64 records are the player's nav waypoint list**, not quest flags and not
an entity list. The array is 64 records of 48 bytes at `player + 0x2FC`,
allocated and maintained by `0x4AD330` from the `nav add <name>` and
`nav remove <n>` console commands. Each is stored as 45 of its 48 bytes; the
skipped bytes are the derived clean flag and two pad bytes. An earlier guess that
this block held quest flags is disfavoured: payload offset `0x199` has only two
readers in the whole server dump, both inside the `0xA4` item-combination
handler where it is item-record data.

One in-memory record of 48 bytes:

| Record offset | Size | Field |
|---|---|---|
| `+0x00` | 1 | in-use byte: 1 = occupied, 0 = empty |
| `+0x01` | 1 | derived clean flag, **not saved**; recomputed on load as `(byte0 == 0)` and set to 1 after the `0xAA` sync packet |
| `+0x02`..`+0x21` | 32 | waypoint name, copied from the chat argument's 32-byte buffer; a duplicate name overwrites in place |
| `+0x22`..`+0x23` | 2 | padding, never written and never saved |
| `+0x24` | 4 | position component |
| `+0x28` | 4 | position component |
| `+0x2C` | 4 | position component, plus half of the entity's `vtable +0x54` height on load |

The three skipped bytes per record are offsets `+1`, `+0x22` and `+0x23`, which
is exactly why the serializer stores 45 of 48. The block runs from payload
`0x199` to `0xCD9`, where the next field begins.

In the sample `Blubbll.klp` all 64 records are zero — that player has no saved
waypoints. Sanity anchors around the block: the bytes just before it are the
flag `+0x42`, the health `+0x58` and the stat `+0x31C`, and the bytes just after
it are the dwords at `+0x358`, `+0x35C` and `+0x360`.

### Packet `0xAA`, the waypoint sync

The builder is inside the network tick `0x4A0310`. It walks the array and emits
**one dirty entry per tick per player**, reliably, to that player's own
connection. The frame is a 16-byte header followed by the name:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | `0xAA` |
| 1 | 1 | `0x00` |
| 2 to 3 | 2 | connection sequence, `u16` |
| 4 to 7 | 4 | record `+0x24`, raw float — **X** |
| 8 to 11 | 4 | record `+0x2C`, raw float — **Z** |
| 12 to 13 | 2 | record `+0x28`, quantized `i16` — **Y** |
| 14 | 1 | record index |
| 15 | 1 | name length |
| 16 | n | the name |

**The `+0x28` dword IS sent.** An earlier version of this page said it was stored
but not transmitted. It is transmitted — just compressed, as `(i16)round(float)`,
where X and Z travel as raw float bits. Y is the one axis that gets quantized.

`0x51A030` is **not a hash**. It is a CRT x87 float-to-int64 round-to-int helper,
sitting between `__allshl` and `__aullrem`. The word at bytes 12 to 13 is the low
`u16` of that rounded conversion — the quantized Y coordinate.

On the client, `case 0xAA` in the dispatcher reassembles the three components,
bounds-checks the index below 64, and upserts a named-location node through
`0x478DF0` into a UI list backing widgets named `nav%ucheck%u` — a **checklist
waypoint panel**. An empty name deletes by index through `0x479650`.

So a waypoint is a checklist entry in the player's nav panel, not a map marker and
not a teleport target.

One caveat on the Y axis, now lifted: the decompiler dropped the `fld` for it, so an earlier pass
could not attribute the float source directly. **Resolved by re-read:** the Y value is
`fld dword ptr [edx+0x28]` on the nav record, then biased ±0.5 and converted with truncation —
the source field is real, the instruction sequence is confirmed, and the attribution stands.

There is **no health field** in the player save. The ushort at `0xCE1` with
default `0x1000` is the only value that looks like a pool.

In the sample `Blubbll.klp` the position is X 63.592, Y 2144.0, Z 66.513, the
facing byte is 245 (about 6.01 radians), and 47 of the 56 item slots are
non-zero.

### Load-time side effects

Reading the file is not a plain restore. Eight things happen beyond copying
bytes:

1. **Position** — the three floats are applied through `vtable +0xC4`, not stored
   raw at a fixed offset. The setter decides where they land.
2. **Item slots** — after each 7-byte record is read, `0x4ACAE0` is called when
   the item type byte is non-zero, recomputing derived item state.
3. **The `+0x42` flag and `+0x58`** go through `vtable +0x144` rather than a
   store, then `0x4AD180` runs a post-load recompute.
4. **Nav array allocation** — if `+0x2FC` is null the loader allocates the
   64×0x30 block and seeds each record with `byte0 = 0, byte1 = 1`.
5. **Nav array teardown** — if *no* record in the file was occupied, the array is
   freed and `+0x2FC` set to null. **A player with no waypoints ends up with a
   null pointer, not an empty array**, so a loader must handle that.
6. **`+0x328`** is the one field with explicit change detection: if it differs
   from the current value, bit 4 is set at `+0x32E` and the new value stored.
7. **Facing** is converted to radians and applied through `vtable +0xC8`.
8. **Version migration** — if the header version word is below `0x17`, several
   item type ids have byte 2 masked and `0x8C` is rewritten to `00 01`. Current
   files are version `0x0018`, so it does not run.

The dedicated server stores this blob but does not interpret it on load; the
hook that would apply it is a pure virtual call.

## Item records

A 7-byte record. Byte 0 is the item type; the other six are attribute bytes.
An earlier migration only runs when the version word is below `0x17`, and it
rewrites a few type ids. Current files are version `0x0018`, so it does not
run.

The constructor plants `05 00 3f 66 66 66 3f` in slot 30, which the sample file
matches.

## Region file `.klw`

Path is `worlds/<world>/x%dz%d.klw`. A region is an 8 by 8 grid of chunk
pointers. The payload starts with:

| Payload offset | Size | Field |
|---|---|---|
| 0 | 4 | region id, big-endian; must match the world's id |
| 4 | 1 | chunk count |
| 5 | per chunk | one entry |

Each chunk entry is a 21-byte prefix, then `tile_size` bytes, then a 4-byte
big-endian extra size and that many extra bytes:

| Entry offset | Size | Field |
|---|---|---|
| 0 | 1 | local X, 0 to 7 |
| 1 | 1 | local Z, 0 to 7; slot index is `x + z*8` |
| 2 | 1 | flag from `chunk + 0x33` |
| 3 | 4 | chunk id, big-endian |
| 7 | 2 | word, big-endian |
| 9 | 8 | four ushorts, big-endian |
| 17 | 4 | tile size, big-endian |
| 21 | tile size | tile bytes |

**The extra bytes are entity records, and they are now decoded.** They were previously
left opaque. Each one is framed as `[u16 type][u32 length][mode-0 serialiser body][u8 sub-count][3 × sub-count bytes]`,
and the writer gates on the object's dead flag being clear *and* its vtable slot `+0xC`
returning non-zero. On disk they live at `chunk + 0x1D7C`.

A census of the twelve shipped region files found **182 such records across 47 chunks**:
Monster ×140, an unnamed type `0x32` ×40, one CrashSite and one PomesorZone. There were
**zero dropped items, containers or fixtures**, which matches the code paths — those classes
are deliberately not persisted. `GrappleTarget` is excluded outright because its vtable slot
returns 0. So in practice the only persistent entities in a shipped world are monsters and
whatever the `0x32` class is.

Note also that wire sizes hide larger in-memory elements: the 10-byte global records sit on a
12-byte stride and the 47-byte ones on 72. A replacement server that allocates wire-sized
records will parse correctly but must still know the real stride when it holds objects in
memory.

The sample `x0z0.klw` first chunk at payload+5 carries coords 0,0, flag 1,
chunk id `0x0000025d`, the u16 `0x003f`, four u16s `{0,0,0,0xffff}` and a tile
size of `0x2b8e`.

Biome strips are not in the file. After a chunk loads, `0x4D45C0` computes them
from a structure lookup and writes three 81-byte strips plus four summary
dwords near the end of the chunk object, but only when a generator is present.
Both the strips and the summary dwords are now decoded — see
[`terrain.md`](terrain.md) under "Biome strips".

## world.klw

Same frame, but the version word is not the constant `0x0018`; it is built
from two descriptor bytes. The sample file is version `0x0008`.

Payload is a 4-byte big-endian cookie followed by the world name including its
null. The cookie is the region id that region files are checked against.

## global.klw

A normal KL header with a raw blob from the world object. The sample file is
218 bytes with a payload of 178. Reader `0x4F0820`, writer `0x4F09B0`; the
payload itself is produced by the directional serializer `0x4EFB90`, which
stores its cursor at `struct+0`, the base pointer at `struct+8` and a direction
flag at `struct+0xC` (2 = read, 1 = write).

The payload, in order:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | `world + 0x148`, the seed or world id |
| 4 | 4 | count A, then that many 10-byte records of `u32, u32, u16` from the vector at `world + 0x4B0` |
| next | 4 | count B, then that many 47-byte records of `u32, u32, u16, u8, u32, char[32]` from the vector at `world + 0x4C0` |
| next | 4 | count, then that many 20-byte records of `u32, u32, u8, u32, u32, u8, u16` from the list at `world + 0x3C0` |
| next | 4 | total over 16 buckets at `world + 0x3CC`, then per object a `u8` type (0 = `BlueprintMetadata`, 0x54 bytes; 1 = `PatternMetadata`, 0x5C bytes) serialized through vtable `+0x8` |
| next | 4 | count, then that many visible entities: `u16` type, `u16` arg, then an entity built by the factory `0x47B840` and serialized through its vtable `+0x24` |

Verified byte-for-byte against the sample: payload+0 is `ae 98 0a 00`, count B
is 1 and that record is `{80, 96, 0x0854, 0, 0, ""}`, the list count is 1, the
bucket total is 0, and the entity list count is 1 with a type-0 entity whose
83 bytes end with the NUL-terminated name `stranger` at payload+0x92.

**Loading is an atomic replace, not a merge.** The read path tears everything down
before it refills: it resets the end pointers of the two vectors at `world + 0x4B0`
and `+0x4C0`, frees every node of the `+0x3C0` list, walks all sixteen `+0x3CC`
buckets freeing each element, and finally frees and unlinks **every** quest on the
list at `world + 0x4A4`. So a file that loads cleanly wipes the live world's quests,
buckets and lists first — an emulator that merges instead will diverge the moment a
quest exists in both.

That last step matters for story state, because only part of a quest survives the round
trip. See [`combat.md`](combat.md) under "What survives a restart": the spine stage counter
is stored, but completion history, per-quest timeouts and every MainQuest-private gate are
not.

## bp and pa files

Single-chunk files at `worlds/<world>/bp%u.klw` and `pa%u.klw`. These are
per-world **Blueprint** and **Pattern** templates — one file per index, holding
that template's chunk tiles plus an 18-byte metadata header. They back the
`BlueprintMetadata` and `PatternMetadata` objects in the 16 buckets at
`world+0x3CC`, reached lazily by `0x438930`.

The loader `0x4F1310` requires `tile_size + 18 == payload_size`. The 18-byte
metadata block is:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | big-endian u32, the chunk constructor's flags or type argument |
| 4 | 2 | big-endian u16, the chunk constructor's id or subtype |
| 6 | 8 | **not read by the loader** — four big-endian u16s from `chunk+0x1912`; the constructor is passed 0 and no consumer stores them, so they are neither a name nor a name-length field |
| 14 | 4 | big-endian u32, the tile count |
| 18 | tile count | tile bytes |

The writer `0x4F14F0` produces a payload of `chunk+0x28` tiles plus `0x12`
bytes. No bp or pa sample files exist in the sample world, so these offsets come
from the code only.

## banlist.txt

`banlist.txt` sits in the server's working directory and is read before a
player file is opened.

- Tokens are separated by `\n`, `\r` or a null byte.
- Spaces and tabs are skipped inside a token and are not separators.
- A token is at most 16 characters; a 17th byte is overwritten by the
  terminator.
- Comparison is case-insensitive (`_stricmp`) for tokens ended by a line
  break.
- The trailing token after the last line break is compared with a
  case-sensitive walk, so a trailing entry that differs in case does not match.

## Config

The config parser is a tiny in-memory XML tree, not a general XML library. A
node holds:

| Offset | Field |
|---|---|
| 0 | name pointer |
| 4 | value pointer |
| 8 | name length |
| 12 | value length |
| 16 | parent |
| 24 | first child |
| 28 | last child |
| 40 | previous sibling |
| 44 | next sibling |

Lookup is an exact, case-sensitive name match. The writer emits
`<?xml version="1.0"?>` and the tree, and only when the document is dirty.

### Keys

| Key | Default | Validation |
|---|---|---|
| `serverworld` | `world` | non-empty and at most 16 characters. This is the directory name |
| `serverpassword` | empty | at most 20 characters, stored with a flag |
| `serverport` | 42777 | kept only if 1 to 65535, else reset to 42777 |
| `servermaxplayers` | 64 | kept only if 1..63 |
| `servername` | empty | non-empty and at most 32 characters |
| `visiblelan` | on | set only when the value is exactly `yes`; any other value clears it |
| `language` | `eng` | non-empty, at most 62 characters |

### `servermaxplayers` in the original build

In the **unpatched** binary the default is **64** and the validation range is
**1..63** — the store at `0x04DBA5` is `mov byte [ebp-0x228], 64` and the clamp at
`0x04DBE7` is `cmp edx, 0x3F` (63). That agrees exactly with the 64-slot player
table.

The patched build changed both to `100` and `cmp edx, 0x63` (99), which is what
produced the inconsistency described below. A replacement server should ship the
original numbers.

For reference, the patched behaviour that was documented here earlier:

The value was validated only to 1..100 and stored as a single byte at
`server + 0x10584`. No clamp to 64 existed. The consequences:

- Configured 65..100: the soft "server full" check could never fire, because the
  live count could never exceed 64. The hard cap was the 64-slot array alone.
- Configured exactly 64: the guard at line 117628 is
  `*(char*)(this+0x10584) != '@'`, and `'@'` is `0x40`, so the count check was
  skipped entirely.
- Configured 1..63: the check fired normally when the live count reached the
  value.

The slot scan itself is a hard 64: the connect handler loops `uVar8 < 0x40` over
the slot flags at `this+0x5444` and the name-taken flags at `this+0x5484`, and
the parallel per-slot arrays are all 64 entries. So a replacement server must
build 64 slots regardless of the configured number.

The client side is narrower and separate: it validates 1..64 with a default of
`0x40`.

## Login host

The server registers with the login host `pg-auth.znw-gam.es` every 10 minutes.
The registration is gated by the byte at `owner + 0x8009`, which the config loader
sets unconditionally — it is **not** gated by `visiblelan`. The `visiblelan` byte
gates only the LAN discovery broadcast. See
[`../protocol/lan-discovery.md`](../protocol/lan-discovery.md).

A replacement login service is documented in
[`../server/auth-flow.md`](../server/auth-flow.md).

## strings.xml

`data/strings.xml` holds one `<language>` element per language, each with
`<string name="...">value</string>` children.

The table is 64 buckets. A key is hashed by summing its bytes at even indices
and at odd indices and masking to 6 bits. Each bucket holds an array of 20-byte
entries: up to 16 bytes of key and a value pointer. Keys longer than 15
characters are rejected on insert and never found on lookup.

Creature names are looked up with `creaturename%u`, so only the first few
indices exist. The shipped file defines `creaturename2` (Arachnid),
`creaturename12` (Worm) and `creaturename13` (Peek); every other index leaves
the name empty.