# Reliable transport

Packets with ID `0x80` or higher are reliable: the receiver must ack them or
the sender resends.

## Sequence number

The sequence number is a `u16` at bytes 2 and 3 of the packet (little-endian).
Byte 1 is a sub-type or flags byte and is not part of the sequence.

```
offset 0   ID (0x80 or higher)
offset 1   sub-type / flags
offset 2   seq, low byte
offset 3   seq, high byte
offset 4   payload
```

## Ack packet (0x7F)

A single ack is 4 bytes:

```
offset 0   0x7F
offset 1   flags, 0 for a single ack
offset 2   seq, low byte
offset 3   seq, high byte
```

The receiver of the ack looks only at the `u16` at offset 2.

### Batch acks

An ack with flags `1` acknowledges several sequence numbers at once:

```
offset 0   0x7F
offset 1   0x01
offset 2   first seq, u16
offset 4   then for every further seq: [seq:u16][status:u8]
```

Status is `0` for received and `1` for duplicate. A 349-byte ack carries 116
sequence numbers. The server uses batch acks to answer a burst of client
packets in one datagram.

## Duplicate handling

The server keeps a table of recent reliable packets per connection. When a
reliable packet arrives it looks the sequence number up in that table:

- Not found: the packet is processed and recorded.
- Found and the retry count is below its limit: the packet is marked as a
  duplicate and skipped.
- Found and the retry count has reached its limit: the packet is processed
  again.

After recording, the server calls the connection's virtual method at slot
`+0x17C` when the retry count equals the limit. That slot holds a function that
does nothing, so no action is taken there.

## Resend timing

Retries are counted per sequence number in a 64-entry table. The limit per
entry is stored alongside it. The exact timeout values are read from the
connection object and are not yet decoded.

## Why this matters for a server

A replacement server must:

1. Ack every reliable packet the client sends, using bytes 2 and 3 as the
   sequence number.
2. Accept that the client acks the same way; a missing ack means the client
   will resend, so duplicates must be tolerated.
3. Put a fresh sequence number in bytes 2 and 3 of every reliable packet it
   sends, and advance it by one each time.
