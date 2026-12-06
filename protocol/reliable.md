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

## Resend timing and the drop condition

**The drop in `0x49F3A0` is not a retry counter, and there is no ring pointer.**
The reliable-sequence tracker (base = the callback sub-object at `owner + 0x5434`)
is three contiguous arrays:

| Offset from base | Size | Meaning |
|---|---|---|
| `+0x790` | `0x2000` | ack window: 64 slots × 64 sequences × `u16`, indexed `slot*0x40 + seq` |
| `+0x2790` | `0x40` | per-slot **ack-window read pointer** (6-bit) — how far the drain has emitted |
| `+0x27D0` | `0x40` | per-slot 6-bit receive counter — how far reception has advanced |

`0x790 + 0x2000 = 0x2790` and `0x27D0 - 0x2790 = 0x40`, so the three arrays abut
exactly: this is one block. In owner-relative form (the way the code reaches it)
they are `+0x7BC4` and `+0x7C04`.

The handler is `FUN_0049F3A0` (171 bytes; the client twin `FUN_0051C880` is
byte-identical), called from the receive pump `0x49C710` through callback-vtable
slot `+4`:

```
bVar2 = *(byte*)(this + slot + 0x27D0) + 1 & 0x3F;      // per-slot counter, 6-bit
*(byte*)(this + slot + 0x27D0) = bVar2;
if (bVar2 == *(byte*)(this + slot + 0x2790)) {          // read pointer lagged → window full
    (**(code**)(*(int*)(this + -0x5434) + 0x17C))(slot); // → drop the peer
    return;
}
*(short*)(this + (slot*0x40 + bVar2)*2 + 0x790) = param_7;  // ack-window store
if (1 < param_2) FUN_004A6C30(param_1, param_7);            // queue the ack owed
```

The read pointer is advanced on the send side by `FUN_004A1F20`, the per-slot
reliable packet builder that the network tick `FUN_004A0310` calls once per slot
(`server:118507`, `server:118845`):

```
if (readPtr[slot] != counter[slot]) {
  do {
    seq  = readPtr[slot];
    rec  = (u32) (ackWindow[slot*0x40 + seq] | slot | 0x7f0000);   // 4-byte ack record
    if (0x200 < size + 4) break;                                    // 512-byte payload cap
    readPtr[slot] = (readPtr[slot] + 1) & 0x3F;                     // ← THE WRITE
    append(rec); size += 4;
  } while (readPtr[slot] != counter[slot]);
}
```

**So the drop is a window-overflow guard, not a lifetime.** It fires when 64
received reliable packets have gone undrained on a slot — because `FUN_004A1F20`
never ran for that peer, or could not keep up under the 512-byte cap. The peer is
never dropped merely for receiving 64 reliable packets.

**An earlier note called `+0x2790` a "peer pointer", then a "limit byte" with an
unverified source. Both readings were wrong, and the second one carried the false
conclusion that a peer is dropped on its 64th reliable packet.** The field is
written by exactly one site — `FUN_004A1F20`'s `ptr = (ptr + 1) & 0x3F` at
`server:119352` (client twin `client:209756`) — and it is reached through the
owner pointer as `owner + 0x7BC4`, which is why a base-relative grep finds only
the reader. Its initial value is the sub-object's zero-init; nothing a peer sends
can influence it, so the guard cannot be provoked from the network.

**The reliable peer address is not stored as a pointer anywhere.** It is a value
cached in two places: the `sockaddr` at `owner + 0x55C4 + slot*0x10`, recorded by
the connect handler `0x49F450`, and its copy in the 0x14-byte queue node at
`queue + 0x14 .. +0x20`, latched on the first message queued to that peer. The
emitter `FUN_004A6E70` rebuilds the datagram from those four dwords and hands it
to the tick's `sendto`; the raw emitter is `FUN_0049C640` with exactly one caller,
the admin kick broadcast.

## Retry limit

The reliable-send retry counter is the byte at `+0xF` of the 0x14-byte queue node,
the same layout used by `0x4A6E70` and `0x4A7000`. The function `0x4A6F60` pumps that
list and returns a low byte of `0` when a node's retry count reaches **10**.

Retries are spaced at least 100 ms apart, plus twice the value at `queue[0x48]` — the
RTT estimate. When the limit is hit, `0x4A1F20` drops the slot.

**An earlier note described `0x4A6F60` as an auth or login-strike check. That is
wrong.** It is the reliable-send retry pump, and the byte it counts is a send retry,
not a failed login.

## Rate limiting: there is none

**The server has no per-packet rate limiting at all.** The receive pump `0x49C710`
and both dispatchers `0x49E0F0` and `0x49F3A0` contain no counter, no timestamp and
no budget. The only caps are structural: the 0x200-byte `recvfrom`, the ID-length
switch, and stopping on a truncated packet.

**There is no send-side flood control either.** `0x4A6E70` has no cap, no
drop-oldest policy and no disconnect. Its sole guard is the `std::list` maximum-size
abort at `0x3FFFFFFE`, which throws `"list<T> too long"`, plus an incidental
null-dereference on allocation failure. The real bound is that one datagram of at
most 0x201 bytes is drained per flush.

**There are no connection-level abuse limits.** No per-address limit, no ban list,
no failed-login counter and no backoff — a repo-wide string search returns zero
hits. What does exist is the global max-players byte at `+0x10584` (where `'@'` means
uncapped), the 64 slots, name uniqueness, the shared secret, the version check
against `0x17`, and refusal codes `0x01` through `0x06`.

A public server built to match this behaviour would have no flood protection. That is
a deliberate finding, not an omission — but it is also the one place where matching
the original exactly would be a bad idea.

## Why this matters for a server

A replacement server must:

1. Ack every reliable packet the client sends, using bytes 2 and 3 as the
   sequence number.
2. Accept that the client acks the same way; a missing ack means the client
   will resend, so duplicates must be tolerated.
3. Put a fresh sequence number in bytes 2 and 3 of every reliable packet it
   sends, and advance it by one each time.
