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
offset 1    one byte, meaning not confirmed
offset 2    u16   sequence number
offset 4    u32   low byte is passed to the chunk processor; full meaning not confirmed
offset 8    u32   total length of the data being sent
offset 12   u32   uncompressed length of the record buffer
offset 16   up to 488 bytes of data
```

Total wire size is at most 504 bytes.

| Offset | Confirmed by | Meaning |
|---|---|---|
| 8 | server and client | length of the data: the client allocates this many bytes |
| 12 | server and client | uncompressed size: the client allocates this for the inflated output |
| 4 | client only | low byte is handed to the chunk processor; its meaning is not known |
| 1 | neither | not known |

## Continuation (0x81)

```
offset 0    0x81
offset 1    3 bytes, meaning not confirmed
offset 4    4 bytes, not read by the client
offset 8    data
```

There is **no fragment-size field**. The client copies 488 bytes, or only the
bytes that remain if fewer than 489 are left.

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

Each record has a 16-byte header followed by a variable amount of data.

| Offset in record | Size | Use |
|---|---|---|
| 0 | 4 | key; the special value `0x7FFFFFFF` selects a different construction path |
| 4 | 4 | key |
| 8 | 4 | split into two 16-bit values; one of them gives the length of the record's data |
| 12 | 4 | length or metadata |

The client looks up or creates a chunk object for each record and applies the
data to it.

The finer layout of the data inside a record (an offset table, 6-byte entries,
a layer formula and a 64 by 64 mask) was described in an earlier analysis but
has not been confirmed from either binary. Treat it as unverified.

## How chunks are chosen

The server decides which chunks to send. When a player's view distance changes,
the handler for packet `0xAB` marks the chunks that come into view and calls
the batch builder. No client request for a missing chunk has been found, but
this has not been proven either way.

## Acks

Both fragments are reliable packets. `0x4909F0`, once thought to advance the
stream on an ack, is a 5-byte function that only returns 1. How an ack moves the
stream forward is not yet known.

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

## Practical notes

- A fragment never carries more than 488 bytes of data.
- Several fragments may arrive in one datagram.
- Every fragment is a reliable packet and needs its own ack.
