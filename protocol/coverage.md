# Protocol coverage audit

This page is an audit artifact: it records what the server's own receive path
accepts, so a replacement server can be checked against the real wire rules rather
than against prose. Everything here was extracted from the receive pump itself.

Source: `FUN_0049C710` (the network tick's recv loop), server dump lines
`:115597`–`:115838`. Citations are ripgrep line numbers, which the Read tool
agrees with; PowerShell and python line counters do **not** agree with either on
this dump.

## The three rules that matter for emulation

### 1. Datagrams may carry several packets, and a short one drops the rest

The pump does not assume one packet per datagram. It walks the received buffer:

```
do {
  word   = *(uint*)(buf + pos - 2);          // 4 bytes spanning the header
  opcode = (byte)word;
  size   = <computed below>;
  end    = pos + size;
  if (remaining < end) goto DROP_REST;       // :115817
  dispatch(buf + pos - 2, size, sockaddr…);  // :115819 / :115824
  pos    = end;
} while (pos < receivedLength);
```

Two consequences a replacement server must reproduce:

- **Coalescing is normal.** Several logical packets can arrive in one datagram.
- **Truncation is silent.** If the last packet in a datagram does not fit in the
  remaining bytes, the pump abandons the rest of the datagram (`caseD_c` at
  `:115835`) and keeps receiving. No error, no rejection packet.

### 2. Reliability is decided by the opcode's high bit, not by direction

At `:115818`:

```
if (local_238 < 0x80)                       // opcode < 0x80
    (**(code **)*callbackVtable)(buf, size, addrWords…);        // slot +0
else
    (*callbackVtable[1])(buf, size, addrWords…, seqWord);       // slot +4
```

Opcodes below `0x80` go to dispatcher slot **+0** with no sequence argument.
Opcodes `0x80` and above go to slot **+4** with an extra 16-bit word assembled
from the header bytes — that is the reliable channel, and it is why the reliable
receive handler (`FUN_0049F3A0`) carries the sequence bookkeeping described in
[`reliable.md`](reliable.md).

So the split is purely numeric: **`0x00`–`0x7F` unreliable, `0x80`–`0xBD`
reliable**. There is no per-packet reliability flag on the wire.

### 3. Every accepted opcode has a size rule, fixed or field-derived

The switch at `:115613` is the authoritative acceptance table. Fixed sizes:

| Opcode(s) | Size |
|---|---|
| `0x00` | 42 |
| `0x01`, `0x91`, `0x92`, `0x94`, `0x9B`, `0x9F`, `0xAF`, `0xB1`, `0xB9` | 8 |
| `0x02`, `0x0B` | 1 |
| `0x03`, `0x82`, `0x8B`, `0x8C`, `0x93`, `0x95`, `0xA1`, `0xA2`, `0xA3`, `0xA4`, `0xA7`, `0xA8`, `0xA9`, `0xAB`, `0xAC`, `0xAD`, `0xAE`, `0xB6`, `0xB8` | 6 |
| `0x04` | 7 |
| `0x05`, `0x96`, `0xA0`, `0xBB`, `0xBC` | 16 |
| `0x06`, `0x07`, `0x8E`, `0x9C`, `0xB2` | 24 |
| `0x08` | 32 |
| `0x0A` | 19 |
| `0x7D` | 2 |
| `0x7E` | 37 |
| `0x7F`, `0x97`, `0xBD` | 4 |
| `0x83` | 12 |
| `0x9A` | 22 |
| `0xB3` | 10 |
| `0xB5` | 34 |
| `0xB7` | 18 |

Field-derived sizes — the length comes from inside the packet, so these are the
only opcodes whose framing a replacement server must compute rather than hard-code:

| Opcode | Rule, as written in the switch |
|---|---|
| `0x09` | a `u16` near the header, plus 4 |
| `0x80` | validated against a bound of `0x1E7`; above it the size becomes `0x1F8` |
| `0x81` | a header `u16`, plus 8 |
| `0x84` | entry count × 8 + 6 |
| `0x87` | copied verbatim (33 dwords + a `u16`), length bounded by the datagram |
| `0x88` | same shape as `0x87` |
| `0x89`, `0x8A` | high word of a header dword, plus `0xC` |
| `0x8D` | a header `u16`, plus 10 |
| `0x90` | `(u16 & 0x1FF) + 6` |
| `0x98` | `0x14 + ((byte >> 8) & 0x3F) * 2` |
| `0x9E` | a header byte, plus 8 |
| `0xA5` | three dwords then `0x14 + a header byte` |
| `0xA6` | `u16 × 2 + 6` |
| `0xAA` | two dwords then `0x10 + (u32 >> 0x18)` |
| `0xB4` | `0x18 + ((u32 >> 8) & 0xFF)` |
| `0xBA` | `0x10 + (u32 >> 0x18)` |

An opcode outside this table reaches `caseD_c` and is dropped without reply.

## Cross-check against the published tables

Every fixed size the docs publish agrees with the validator, which is a useful
independent confirmation that [`packets.md`](packets.md) is not drifting:

| Opcode | `packets.md` | Validator |
|---|---|---|
| `0x7E` LAN reply | 37 | 37 ✓ |
| `0x83` target set | 12 | 12 ✓ |
| `0x9A` region data | 22 | 22 ✓ |
| `0xB3` world event | 10 | 10 ✓ |
| `0xB5` bulk entity state | 34 | 34 ✓ |
| `0xB7` quest/dialogue | 18 | 18 ✓ |
| `0x0A` disconnect | 19 | 19 ✓ |
| `0x98` blueprint outline | 20 + 2n | `0x14 + n*2` ✓ |
| `0x90` block inventory | `count×4 + 6` form | `(u16 & 0x1FF) + 6` ✓ |

## What the audit changed

**Server-to-client opcodes appear in the inbound acceptance table.** `0x82`,
`0x8B`, `0x8C`, `0x95`, `0x96`, `0x97`, `0x9A`, `0xA2`, `0xA3`, `0xA8`, `0xA9`,
`0xAB`, `0xAC`, `0xAD`, `0xAE`, `0xB2`–`0xB8` and `0xBA` are all validated on the
receive side even though the docs describe them as outbound. Combined with the
handler table — which acts on 25 IDs and sends everything else to a no-op handler —
the consistent reading is that these are **accepted and ignored**, not rejected. A
replacement server should therefore answer them with silence rather than with `0x95`;
responding differently is observable behaviour.

`0xAA` is the clearest case: [`packets.md`](packets.md) records it as "seen in
captures going client to server, no handler", and the validator confirms the server
does allocate a size rule for it and pass it onward. Accepted, then dropped.

## Remaining gaps, stated honestly

No opcode is undocumented at the framing level — every ID in the validator has a
size rule and a direction. What remains undecoded is **payload semantics**, and it
is worth naming precisely because a replacement server has to *emit* these:

| Opcode | Status |
|---|---|
| `0x94` | listed as "not yet decoded"; size 8 known |
| `0x9E` | built by `0x4A3CA0`; "full layout not yet decoded" |
| `0x96`, `0xA2`, `0xA5` | world/region init payloads named but only partly laid out |
| `0xB2`, `0xB3`, `0xBB` | emitted with generic names; field meanings unassigned |
| `0xAC`, `0xAD`, `0xAE`, `0xAF` | named `EntityActionXX`; argument semantics unassigned |
| `0x89`, `0x8A` | spawn/anim shapes known; the trailing name/anim fields are only partly resolved |

Those are the next useful targets for a full-server emulator, in that order:
`0x9E` (block updates the client must apply), then the world-init trio
(`0x96`/`0xA2`/`0xA5`), then the entity-action group.