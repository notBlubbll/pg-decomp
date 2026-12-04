# Chunk streaming

World data travels as a stream of fragments in packets `0x80` and `0x81`.

## When data is compressed

The server collects chunk records (16 bytes each) into a buffer.

| Buffer size | What is sent |
|---|---|
| 488 bytes or less | raw, in one `0x80` |
| more than 488 bytes | zlib deflated, then split into `0x80` plus one or more `0x81` |

The compressed stream begins with the usual zlib header `78 9C`. The zlib code
is linked statically into both binaries (version string `1.2.5`), which is why
no zlib import shows up in the import table.

## First fragment (0x80)

```
offset 0    0x80
offset 1    sub-type / flags
offset 2    seq, u16          reliable sequence number
offset 4    u32               record count / chunk ID
offset 8    u32               total size (compressed size when deflated)
offset 12   u32               metadata / uncompressed size
offset 16   488 bytes         first part of the data
```

The client allocates a buffer of `total size` bytes. If `total size` is 488
or less the data is taken as is; otherwise it is inflated after reassembly.

## Continuation (0x81)

```
offset 0    0x81
offset 1    3 bytes           header
offset 4    u32               fragment size, 488 or less
offset 8    fragment
```

## Reassembly

The client copies each fragment into its buffer and advances a write pointer
by 488. When the pointer reaches `total size` it processes the whole buffer
and frees it.

## Record format

Each record describes block data for one chunk:

```
i32   chunk X
i32   chunk Z
u32   flags (0)
u32   data size
      entity data: a u32 offset table, then one entry per offset
```

Each entry starts with a 6-byte header:

```
u8    f0
u8    f1
u8    f2
u8    block type
u8    data count
u8    flags (0x80 = has Y)
```

then `data count` 3-byte edges. The layer Y is `16 * f0 + (f1 >> 4)`.

Mask coordinates are `block coordinate * 4` on a 64 by 64 grid. Each entry
covers one axis-aligned rectangle of one block type on one layer.

## Practical notes

- A fragment is never larger than 488 bytes of data.
- Several fragments may arrive in one datagram.
- Every fragment is a reliable packet and needs its own ack.
