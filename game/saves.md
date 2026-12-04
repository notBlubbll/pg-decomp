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

| Payload offset | Size | Source |
|---|---|---|
| 0 | 12 | three floats, position X Y Z |
| `0x00C` | 392 | 56 item records of 7 bytes |
| `0x194` | 1 | flag byte |
| `0x195` | 2 | ushort |
| `0x197` | 2 | ushort |
| `0x199` | 2880 | 64 records of 45 bytes |
| `0xCD9` | 4 | dword |
| `0xCDD` | 4 | dword |
| `0xCE1` | 2 | ushort, constructor default `0x1000` |
| `0xCE3` | 4 | dword |
| `0xCE7` | 4 | dword |
| `0xCEB` | 2 | ushort |
| `0xCED` | 1 | byte, constructor 1 |
| `0xCEE` | 1 | facing byte |

The facing byte is `round((angle / pi) * 128 + 256.5)`, so it covers a full
turn in 0 to 255 with 180 degrees at 128.

The 64-record block is stored per record as 45 of 48 bytes; the skipped byte is
reconstructed on load. Nothing in this serializer names it.

An earlier guess that this block holds quest flags is now **disfavoured**.
Offset `0x199` — the only save offset any quest code touches — has exactly two
readers in the whole server dump, both inside `0x4C5150`, the `0xA4` item
combination handler. There it is the seventh byte of a 7-byte item record,
written straight back unchanged. No quest function reads it. The byte at
`0x199` in the sample file is an item attribute, not a quest flag.

There is **no health field** in the player save. The ushort at `0xCE1` with
default `0x1000` is the only value that looks like a pool.

In the sample `Blubbll.klp` the position is X 63.592, Y 2144.0, Z 66.513, the
facing byte is 245 (about 6.01 radians), and 47 of the 56 item slots are
non-zero.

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
| 2 | 1 | flag from `chunk + 0xCC` |
| 3 | 4 | chunk id, big-endian |
| 7 | 2 | word, big-endian |
| 9 | 8 | four ushorts, big-endian |
| 17 | 4 | tile size, big-endian |
| 21 | tile size | tile bytes |

The chunk object is `0x1E9C` bytes. Its tile pointer and size are `+0x24` and
`+0x28`, and the extra blob is `+0x1D7C` (pointer), `+0x1D80` (size) and
`+0x1D84` (version).

Biome strips are not in the file. After a chunk loads, `0x4D45C0` computes them
from the chunk coordinate and writes three 81-byte strips plus four summary
dwords near the end of the chunk object. The per-byte biome encoding inside a
strip was not decoded.

## world.klw

Same frame, but the version word is not the constant `0x0018`; it is built
from two descriptor bytes. The sample file is version `0x0008`.

Payload is a 4-byte big-endian cookie followed by the world name including its
null. The cookie is the region id that region files are checked against.

## global.klw

A normal KL header with a raw blob from the world object. The sample file is
218 bytes with a payload of 178, and the payload contains the string
`stranger` near the end. The blob's internal layout was not mapped.

## bp and pa files

Single-chunk files at `worlds/<world>/bp%u.klw` and `pa%u.klw`. The payload is
an 18-byte metadata block plus the tile bytes, and the loader requires
`tile_size + 18 == payload_size`.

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
| `servermaxplayers` | 100 | kept only if 1 to 100 |
| `servername` | empty | non-empty and at most 32 characters |
| `visiblelan` | on | set only when the value is exactly `yes`; any other value clears it |
| `language` | `eng` | non-empty, at most 62 characters |

Whether a `servermaxplayers` above the size of the 64-slot player table is
clamped was not checked.

## Login host

The server registers with the login host `pg-auth.znw-gam.es` every 10 minutes
and checks each player against it. The registration is gated by a byte set at
startup; the `visiblelan` byte is separate and no reader of it was found.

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