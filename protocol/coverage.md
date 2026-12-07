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

**Closed by a follow-up decode.** The framing-level gaps below were resolved by reading
the builders and the client handlers directly; the corrected names and layouts are now in
[`packets.md`](packets.md). What was wrong is worth keeping on record, because each was a
published name rather than a guess:

| Opcode | Was published as | Actually is |
|---|---|---|
| `0x9E` | BlockUpdate, layout unknown | **NamedRecordPush** — inline text record plus a viewer-mask subscription side effect |
| `0x96` | WorldInit, 310–509 bytes | **PositionNotice**, 16 bytes, sent on any server-side relocation |
| `0xA2` | WorldDataA2 | **PlayerStatChange**, 6 bytes, dirty bit 0 of `player + 0x32E` |
| `0xA5` | WorldRegionDataA5 | **AreaData** — three quantised coordinates plus a blob, region-viewer broadcast |
| `0xB2`/`0xB3` | WorldEventB2/B3 | two forms of one attribute setter, emitted when an event is claimed |
| `0xB4` | EntityState, generic layout | **NamedEntityState**, the only member carrying a name, with a removal arm |
| `0xB5`/`0xB6` | BulkEntityState / EntityEventB6 | mode-1 and mode-0 arms of one apply function |
| `0xBB` | WorldEventBB | **warp-destination removal** — payload `(u32, u32, u16)` keys one client warp-registry entry, which is then deleted and the `warp_N` HUD rebuilt |
| `0xAC` | 5 bytes from a capture note | **6 bytes**: previous radius then new clamped radius |
| `0xAD` | "low byte of the acting entity's id" | full `u16`, used as a client lookup key |

Still genuinely open, and stated as such rather than guessed:

- `0xBD`'s dispatch path, and the wider question it exposed, are now **resolved twice over** — first
  statically, then by live captures found on disk. Statically: the client emits exactly the
  documented client-to-server opcodes (four proved at machine-code level), and the analysed
  binaries' receive pump routes every opcode `>= 0x80` to sequence bookkeeping without an obvious
  dispatch. Empirically: seventeen pre-existing MITM-proxy logs (July 2026 sessions, real client
  against real dedicated-server instances through `.server\panproxy`) capture **live C→S traffic
  for `0x85, 0x86, 0x87, 0x8E, 0x8F, 0x91–0x94, 0x97, 0x9C, 0x9D, 0x9F, 0xB1, 0xB8, 0xB9, 0xBD`**
  with raw hex, and the S→C side answers with chunk continuations (`0x81` x3295 responding to the
  `0x9C`/`0x9D` requests) and 108 block modifies (`0x8D`) — behaviour that requires `>= 0x80`
  processing. One captured `0x9B` frame (`9bf50000a8360400`) confirms the layout, the
  uninitialised pad byte and the seed band (276,136 ∈ 250000..590000) simultaneously. **The wire
  formats for those opcodes are therefore capture-confirmed**, not merely documented. The static
  "no dispatch" reading is now **resolved**: inbound `>= 0x80` packets are queued by
  `FUN_0049F3A0` via the ack routine `FUN_004A6C30` and re-injected **on the next tick** through
  NetworkServer's secondary vtable slot 0 (`FUN_0049E0F0` = dispatch-vtable `0x529AC0 + 0x00`),
  whose jump table at `0x49F260` reaches the real handlers; the vcall an earlier pass read as
  "drop" at `[edx+0x17C]` is the overflow disconnect `FUN_004A4810`. All builds behave identically
  because they all implement the same two-stage delivery — no production-build hypothesis needed.
  See `server/handlers.md`'s corrected verdict and `research/.opencode-findings/dispatch-recheck.md`. Also newly learned: `0x87` carries a length-prefixed name string ("respawn" observed)
  and `0xBD` is a connect-time probe sent alongside the first position packet, still unanswered.
  Full inventory, samples and caveats: `research/.opencode-findings/capture-evidence.md`. Not seen
  in any capture: `0x98, 0x99, 0xA0, 0xA1, 0xA4, 0xA7, 0xB0, 0xBC` — a coverage gap, not a
  refutation.
- Two validator/builder size mismatches are documented rather than explained: `0x9A` (validator 22,
  builder emits 21) and `0xA9` (validator 6, builder emits 5). Match the validator when sending —
  and the reason is now on record: the client's per-opcode size table is a fixed constant for these
  two opcodes (`0x9A` hard-coded 22, `0xA9` in the shared fixed-6 group), and the receive pump
  **drops the rest of the datagram** when a packet's available bytes are fewer than the expected
  size. A short final packet is lost entirely; a short coalesced packet makes the client consume one
  byte of the next frame. Pad the name to 17 bytes for `0x9A` (the stride the handler uses) and keep
  the pad byte for `0xA9`.

**Closed since the first audit.** `0x9B`'s payload is named: it is the **world config seed word**
from `global.klw` field #0, copied raw from `world + 0x148`, not a tick counter or an uptime —
nothing increments it, and its only functional consumer is the 250000..590000 band gate in the
region sweep. `0x8D`'s key/tag/gap fields are assigned: the tag at offset 6 is the operation tag
doubling as the subject entity's variant-1 serializer subop, byte 7 is provably never written by
any builder branch (uninitialised padding that leaks into the client's subop argument, so send zero
there), and the length at 8–9 is the measured serialized-blob size gated `< 0x1E8`.
- `0x8D`'s key/tag/gap fields are structurally decoded but their semantics are not assigned.

**Closed since the first audit.** `0xB9`'s action gate is resolved, and the documented reading is
refuted. The target is owner vtable `0x52993C` slot `+0xDC` → `FUN_004C2690`, read straight from
the image. Inside it: an entity-type getter that must return `2` (`cmp ax,2`), then
`cmp al,4 / jae` to reject `action >= 4`, then a **direct `call 0x494E30`** — there is no
four-entry function table, and every action value takes the same code path. The action byte's real
role is an equality check against the entity's own byte at `+0x78` (the requested action must match
the entity's current one), followed by a stride-6 index into a sub-record array
(`FUN_00401910: iVar2 = iVar1 + param_5 * 6`). The bound is then tested a second time inside the
callee. The path records `5` to the entity's state byte at `+0x95` and emits with subop `0x4F` —
the same tag the `0x8D` emit side names for mount/dismount — and the client carries the identical
function as `FUN_00558420`, so the bound is not a client-side invention. Still open here: the
meaning of action values 0..3 and which class implements entity type 2.
`0x9E`'s two record kinds are named (0 = `BlueprintMetadata`,
1 = `PatternMetadata`, both proven by class-id getter stubs in each binary); `0xA5`'s
blob-offset asymmetry is explained: it is a genuine off-by-three **bug in the server builder**, not
version skew and not a differing header-size assumption. The builder writes the length byte at
offset 16 and enqueues `L + 20`, both consistent with the client's 20-byte header, but copies the
blob to offset **17** (`lea eax,[ebp-0x17]` where a correct build uses `ebp-0x14`). The client's
validator (`byte16 + 0x14`), its handler (`memcpy(…, param_1 + 5, byte16)`) and the server's own
send-size calculation all agree on a 20-byte header — only the server's payload copy deviates, so
the shipped server loses the first 3 blob bytes into the pad zone and the client ingests 3 bytes of
uninitialised stack as the blob tail. Framing is unaffected. Emit at **20**, per the layout in
`server/outbound.md`, and zero bytes 1, 6–7 and 17–19 for determinism. The three coordinates are
also corrected: they are three independent float arguments rounded via `FUN_0051A030`, **not**
chained digests, and their widths differ (Y `u16`, X and Z `u32`).
`0x9E`'s two record kinds are named (0 = `BlueprintMetadata`,
1 = `PatternMetadata`, both proven by class-id getter stubs in each binary); `0xA5`'s axes are
assigned (X, Y, Z); `0xA8`'s compare byte is settled as byte 5 by instruction address; and `0xB2`'s
eight-byte structure turned out to have no pairing at all — three parallel planes, with an earlier
description of this page corrected accordingly. `0x94`, `0x89`/`0x8A` and the `0x09` record shape
were closed earlier.

Closed since the first audit: `0x94` is a **client-to-server** activate-object packet
(`[94][pad][seq][targetIdLo:u16][action:u8][pad]`), handled for real by the server into a
per-slot interaction triple whose consumers are nowhere visible — so ignoring it with
bookkeeping is observationally safe. `0x89`/`0x8A` are one 12-byte-header frame with no
name or animation fields; names ride in-body as fixed-width records. And the `0x09` record
shape is settled: entity id plus version plus a body of at most 8 bytes.

One caveat that applies to all of it: every wire length here is inferred from the two
binaries' validators, which agree with each other, and from the builders' own size
expressions — the client's per-opcode size table and the receive-pump gate both confirm them
independently. No captured traffic was available to confirm any packet byte-for-byte. Two
earlier lines in this file that said the builders "emit" a different length than the validator
(`0x9A` 21 vs 22, `0xA9` 5 vs 6) are wrong: both builders match the size table exactly, so
`0x9A` is 22 and `0xA9` is 6.