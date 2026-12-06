# Entity serialization

Every entity class serializes itself through one vtable slot, and **the same
function serves both encode and decode**. Which direction it runs in is not a
separate reader — it is a byte in the context struct.

This page is the wire format a replacement server has to match exactly.

## The serializer signature

`vtable + 0x14(entity, ctx, variant, subop)`:

| Argument | Meaning |
|---|---|
| `ctx` | writer/cursor context, see below |
| `variant` | 0 = full or authoritative, 1 = short or spawn-style, 2 = sync or delta |
| `subop` | class-private record selector |

The context struct:

| Offset | Field |
|---|---|
| `+0` | cursor offset into the buffer; every field advances it |
| `+4` | a word. Unused by most serializers, but the Creature full mode reads it — `if (*(ushort*)(ctx+4) > 0x15)` gates one `u16` |
| `+8` | base buffer pointer |
| `+12` | **direction**: 0 = measure, advancing the cursor only; 1 = emit object to buffer; 2 = consume buffer into object, including post-read side effects |

Field helpers have literal widths and no length prefix: `0x4BF7B0` writes one
byte, `0x4BF7E0` a little-endian `u16`, and `0x4BF810` a bare 7-byte record.

The spawn builder proves the pattern by building two contexts on the stack — a
direction-0 measuring pass, then a direction-1 emitting pass over the same code.

## Position encoding differs per class and per axis

The Creature core (`0x498030`) writes a 31-byte position block in variants 0 and
1: three floats from the `vtable + 0x5C` getter, then three more floats from
`this + 0x28`, `+0x2C`, `+0x30` in variant 0 only, then a heading byte.

Variant 2, the sync form, is 6 bytes and is **asymmetric**:

| Axis | Type | Resolution | Reference |
|---|---|---|---|
| 0 | `u16` | 1/32 | **delta** vs the entity's own last-known value |
| 1 | `u16` | 1/16 | **absolute** |
| 2 | `u16` | 1/32 | **delta** vs the entity's own last-known value |

The deltas are computed against values stored **on the entity**, not against what
was last sent on the wire. Heading resolves at 1/16 turn for Creature, 1/64 turn
plus a state bit for Monster, and 1/128 turn for the Player tail — three
different scales in one codebase.

## Per-class formats

| Class | `vtable + 0x14` | Variant 0 | Variant 1 | Variant 2 |
|---|---|---|---|---|
| Creature | `0x48A5C0` | 35 bytes | 2, 4 or 0 bytes by subop | 6 bytes |
| Monster | `0x494200` | 35 bytes of Creature plus a length and N pattern records, a 47-byte name, 8 bytes of DNA and 2 | subop-driven, `0x00` to `0x6E` | **8 bytes** — 6 position plus 2 flags |
| Player | `0x4A8F30` | about 3315 bytes | subop-driven, including the 56 slot records | **8 bytes** — three `u16` plus 2 flags |

**Player and Monster mode-2 records are not wire-compatible**, even though both
are 8 bytes. The Player splits them 3×`u16` plus 2×`u8`; the Monster splits them
6 position bytes plus 2 flags.

The Player's variant 0 is the full save image: three position floats, **56**
records of 7 bytes at `this + 0x97`, a flag, health, a stat, then **64** grid
records at 45 bytes each, then a tail. That totals roughly 3315 bytes, far above
the 489-byte spawn cap — which is why spawns can only ever use variant 1.

The Monster keeps nine 7-byte flag or pattern records at `this + 0xC6 + i*7`, and
`vtable + 0x18` returns how many are non-zero.

## Spawn packet `0x8A` / `0x89`

Built by `0x4A3F50`. The frame is an 11-byte header followed by a variant-1 body:

| Offset | Size | Content |
|---|---|---|
| 0 | 1 | `0x8A`, or `0x89` |
| 1 | 1 | **uninitialised padding byte** — never written |
| 2 | 2 | sequence number, from `conn + 0x10` |
| 4 | 2 | entity id, the `u16` at `entity + 4` |
| 6 | 2 | type id, the result of `vtable + 0x04` |
| 8 | 1 | variant or class byte, the result of `vtable + 0x18` |
| 9 | 2 | payload byte count, from the direction-0 measuring pass |
| 11 | n | the serialized body |

The body is accepted only while its size is below 489. At or above that the
packet is dropped silently, **and the visible-list append is still left in
place** — so an oversized entity becomes permanently invisible to that player.

**The fourth argument switches only the opcode.** Zero sends `0x8A`, non-zero
sends `0x89`, and both branches are otherwise byte-identical. It is a
soft or alternate-add flag, not a layout switch.

## World snapshot section `0x09`

The builder is `0x4A1F20`, inside the network tick. The snapshot buffer holds
0x200 bytes and the section reserves 4 bytes of header before writing records,
bailing when the cursor would exceed the cap.

The section header is a `u16` id `0x0009` followed by a payload byte count
back-filled after the entity loop. Each entity record is `3 + bodySize` bytes:
a `u16` entity id, then a version byte, then the body from `vtable + 0x14` with
variant 2.

**There are two version arrays, and they behave differently.** Both are laid out as
`owner + 0x90A8/0xA0A8 + slot*0x40 + viewer`, stride **0x40 per slot** — proved by the
explicit `iVar6 * 0x40 + 0x90a8` addressing in the builder. An earlier note here said
`slot*16`; that was an int-pointer-scale artefact and is wrong.

| Array | Behaviour | Compared? |
|---|---|---|
| `+0xA0A8` | the **emitted sequence**, incrementing by exactly 1 per record and **wrapping** 0xFF to 0 | **never** |
| `+0x90A8` | the **caught-up watermark**, **saturating** at 0xFF with no wrap | yes — strict unsigned `<` |

The wrapping array is read, stamped into the outgoing record's version byte, then
incremented with a 0xFF→0 wrap. It is never compared against anything; any note implying
a comparison on a version array was conflating it with the watermark. The saturating
watermark is the one tested: `watermark < tier` marks the pair dirty and advances it by
a step; `>=` falls through to emit. The same saturating add hits the per-visible-entry
byte at `visible[i] + 4` and a backlog counter near `+0xB0A8`.

### Two sub-paths, and neither one spawns

The builder selects between two parallel paths by the sign of a ring counter, and an
earlier note described them as spawn-versus-delta. **That framing is wrong: both emit
branches call `vtable + 0x14(ctx, variant = 2, subop = 0)`, the world-sync delta
format.** What differs is bookkeeping, not payload kind:

| | Sub-path A | Sub-path B |
|---|---|---|
| selected when | ring counter < 0 | ring counter ≥ 0 |
| unit worked on | a virtual viewer (`counter + 0x40`) | a real visible-list entry |
| dirty test | watermark `+0x90A8` | pending byte `visible[i] + 4` |
| version byte | `+0xA0A8` | `visible[i] + 5` |
| reset on emit | watermark → 0 | pending byte → 0 |

Both operators are identical in the two paths — strict unsigned `<` for dirty, implicit
`>=` for emit — so the earlier "one sub-path ambiguity" is moot once they are read side
by side. Raw bytes confirm path A: `cmp cl,al` / `jb` jumps to the dirty block, and the
fall-through is the emit block.

`<=` appears in exactly two places, and neither is a dirty test: they are **entry
gates** comparing a per-slot backlog against the accumulator, skipping a pair while the
slot's refused-update backlog has caught up with that pair's accumulated lag. Every
accumulator advance is saturating at 0xFF, and the adaptive step used to advance them is
the minimum outstanding lag observed.

A bonus section `0x7F` drains a ring: 4-byte entries packed as a payload word, a
ring index and `0x7F`, with head and tail at `owner + 0x7BC4 + slot` and
`owner + 0x7C04 + slot`, advancing modulo 64.

## Despawn `0x8B` / `0x8C`

The frame is 6 bytes: an opcode, an uninitialised padding byte, the sequence, and
the entity id. `0x8C` is chosen when `entity + 7` is zero, otherwise `0x8B`.

**`entity + 7` is a one-way "consumed or expired" latch, and both branches occur.**
Seventeen writers were catalogued in total; the four named here (`0x402410`,
`0x4557E0`, a function inside `0x467060`, and one before `0x469C10`) are only the
unresolved-region expiry sites, not the whole set. Each guards on `+7 == 0`, runs a
`vtable + 0x2C` predicate, hands off through the manager singleton `DAT_0053938C`, and
then sets `+7 = 1`. The full table — including the universal killer `FUN_004A5E40`,
both `+0x140` death hooks, every projectile and zone expiry, and the container and pot
dump-and-vanish paths — is in [`../game/entities.md`](../game/entities.md). Note that
players are never killed through this flag, and that the `vt+0x2C` gate passes for only
sixteen fixture classes.

So a marked entity despawns as `0x8B` and an unmarked live one as `0x8C`. An
earlier note here said the writer was unresolved; it is resolved, and the field is
not a "was temporary or being recycled" marker as speculated.

Note the id collision: `0x8C` is also the player-left broadcast built by
`0x4A4810`. The client has to disambiguate by payload semantics.

## The version arrays, resolved

The dirty and watermark comparison in `0x4A1F20` was flagged ambiguous in one
sub-path. It is now resolved from raw bytes:

```
0x4A20F2   cmp cl, al
0x4A20F4   jb  0x4A21DA
```

That is an unsigned strict `watermark < tier`. When true, the pair is marked dirty
and the watermark advances with saturation. When false — `watermark >= tier` — the
builder emits one mode-2 delta, wraps the version byte, and resets the watermark
to 0.

## The `vtable + 0x10` tier ladder

The snapshot builder reads the entity's current version through `vtable + 0x10`
with a getter context. That slot resolves differently per class:

| Class | `+0x10` | Returns |
|---|---|---|
| base Entity | `0x44D9A0` | **always 0** |
| Creature | `0x455A70` | a distance tier |
| Monster | `0x4941D0` | a distance tier |
| Player | `0x4A8F10` | a distance tier |

The tiers come from `0x4E7660`'s squared-distance thresholds — 1, 2, 4, 8, `0x10`,
`0x20` — with a flat `0x20` override when `+0x4E` is set, and for a Monster also
when `+0x95` is 6.

**The base Entity implementation always returns 0**, so a plain entity that does
not override the slot is never emitted into a snapshot.

## The operational hazard

**Mode 2 is stateful on both sides.** The decoder mutates `+0x42`, `+0x5C`,
`+0x5D`, `+0x84`, `+0x10`, `+0x14` and `+0x50` as it applies a record. Because
the deltas are relative to values stored on the entity, **a single dropped
snapshot corrupts every subsequent delta until a full sync arrives.**

A replacement server must therefore treat a lost reliable packet as a corruption
event, not a transient glitch, and re-send a full sync rather than hoping the
next delta self-corrects.

## The base Entity serializer is a no-op

`0x4BFA00` is a three-byte `ret 0xC`. It emits **zero bytes for every variant,
every subop and every direction**. The fallback wire payload is empty.

That matters because of what it implies about type 0. **Every factory class
overrides `vtable + 0x14` except type 0**, whose vtable is `0x529ADC`. So the empty
serializer applies only to a bare `Entity`.

Combined with the earlier finding that the base `vtable + 0x10` always returns 0 —
so a plain entity is never emitted into a snapshot — a type-0 entity is effectively
invisible on both paths. It can be constructed but it cannot be seen.

Two classes are worth naming because they do not follow the pattern: `MaterialGib`
reuses the Creature core `0x498030` directly, and the Rock and Pomesor projectile
vtables are **patched by the factory itself** at `0x52A7BC` and `0x527474` rather
than being static.

## Per-class payload sizes

Sizes are variant 0 / variant 1 / variant 2 unless noted:

| Class | Sizes |
|---|---|
| `DroppedItem` | 7 / 20 / 42 / 7 bytes |
| `Bomb` | 35 / 13 / 6 bytes |
| `MagicProjectile` | spawn 15 bytes, raw floats plus an owner word |
| `ArrowProjectile` | 14 bytes, a twin of the magic projectile |
| `RockProjectile`, `PomesorProjectile` | shared base, plus tails gated on `ctx + 4` |
| `Pot` | subop-driven: `0x11` and `0x12`, plus triggers `0x01` to `0x10` |
| `PatternFrame` | 15 bytes |

**Sixteen trap and door classes share a fixture head at `0x439880`**, writing a
`u32`, `u32` and `u16` at `+0x10`, `+0x14` and `+0x18`. They have **zero variant-2
sync** — they are only ever sent in full or spawn form, never as deltas.

### Variant-2 emission matrix

This is the table a replacement server needs to emit snapshot section `0x09` correctly.
Body sizes are the bytes *beyond* nothing — each record is `u16 entity id` + `u8 version`
+ this body, so a zero-body class costs 3 bytes on the wire.

| Type | Class | v2 body | What it carries |
|---|---|---|---|
| `0x01` | Player | **8 B** | Custom, not core-based: three `u16` positions (y-axis adjusted by the `+0x43` sign and `+0x44` magnitude), a flags byte (bit 0 `+0x42`, bit 1 `+0x93`, bits 2–4 `(+0x5C & 7) << 2`, bits 5–7 `+0x5D << 5`), then a heading byte. **Same size as Monster but not wire-compatible with it.** |
| `0x02` | Monster | **8 B** | Core plus a flags byte (`+0x42`, `(+0x5C & 7) << 2`, `+0x5D << 5`) and a heading byte at ×1/64 turn with a `π/2`-ish bias |
| `0x03` | DroppedItem | **7 B** | Core plus the per-tick sync byte `+0x5C` |
| `0x09` | Bomb | 6 B | Core only; subop ignored |
| `0x0A` | Egg | 6 B | Core only on v2 — its hatch triggers are zero-byte wire events; DNA travels on v0/v1 |
| `0x0B`–`0x0D` | MagicProjectile | 6 B | Core only |
| `0x12`–`0x15`, `0x1A` | ArrowProjectile | **7 B** | Core plus the landed/stuck byte `+0x5E` |
| `0x1B` | GrappleTarget | **0 B** | Static; its tail exists only on v0/v1 full passes |
| `0x26` | MovingPlatform | 6 B | Custom: `[u16 round(X·32)][u16 round(Z·32)][u16 phase@+0x58 raw]` — the last word is an orbit phase, not a third coordinate |
| `0x27` | RotatingPlatform | **0 B** | Shared base is v0/v1-only |
| `0x29` | MaterialGib | 6 B | Reuses the core directly — gibs are position-only movers |
| `0x2C` | RockProjectile | 6 B | Core only; its v0 quirks don't touch v2 |
| `0x2D` | PomesorProjectile | 6 B | Core only |
| `0x31` | Pomesor (boss) | 6 B | Core delta only; the state quad crosses solely on v0 full passes |
| `0x33` | PeekEye | **7 B** | Core plus a heading byte at ×1/64 turn |
| others | fixtures, statics, v0-only classes | **0 B** | Bare 3-byte records |

The maximum body is therefore **8 bytes**, which retires the earlier "up to 20 bytes"
claim. The two 8-byte classes are the trap: identical length, incompatible internal
layout, so a size check alone will not catch sending a Monster frame for a Player.

### The `0x26` display row, resolved

The variant-2 body of a MovingPlatform is three `u16`s, and the axis question is now
settled from the builder `0x49BA70` read at machine-code level:

| Wire slot | Source | Encoding |
|---|---|---|
| bytes 0–1 | `entity+0x1C` = **X** | `round(X · 32) & 0xFFFF` |
| bytes 2–3 | `entity+0x24` = **Z** | `round(Z · 32) & 0xFFFF` |
| bytes 4–5 | `entity+0x58` = **orbit phase** | copied raw, no quantisation |

Y (`entity+0x20`) **never appears on the v2 wire** — it rides the normal position setter
along with the reconstructed X and Z. The axis order is fixed by the movement validator
`0x4EF210`, whose sample triple is read as X, Z, Y against `+0x1C`, `+0x24`, `+0x20`
respectively.

The two position words are **deltas, not absolutes**: the consumer stores its own
quantised centre and re-derives the delta with a modular `cmp 0x8000` wraparound, scaling
back by `×1/32`. That makes the decode stateful — one dropped `0x26` record corrupts every
subsequent X and Z for that platform, the same hazard the Creature core carries.

`+0x58` is an angle in units of 1/65535 turn: the consumer computes `θ = 2pπ/65535`, then
places the platform at radius 3.0 around the transmitted centre (`cos θ · 3.0` into the
lift X slot, `sin θ · 3.0` into lift Z, zero into lift Y). The sentinel `0xFFFF` (−1)
**zeroes the lift**, so the platform sits at its centre instead of orbiting. The client
reproduces this exactly, with the whole entity layout shifted by four bytes
(`+0x58`→`+0x5C`, lift triple →`+0x2C`/`+0x30`/`+0x34`).

Emulation rule: emit `round(x*32) & 0xFFFF`, `round(z*32) & 0xFFFF`, and the phase word
verbatim; never send Y in this body.

## The Pomesor boss

The boss serializer is `0x4AE890`:

| Variant | Size | Content |
|---|---|---|
| 1, subop 1 | 0 bytes | silent — even the core call is skipped |
| 1 | 14 bytes | the 13-byte Creature core, plus the `u8` at `+0x5C` |
| 0, full | 44 bytes | the 31-byte Creature core, the `u8` at `+0x5C`, then the `u32` state words at `+0x50`, `+0x54`, `+0x58` |
| 2, sync | 6 bytes | delta only — the byte and all three dwords are never sent |

**Boss state crosses the wire only on full passes.** The 6-byte sync form carries no
boss state at all, so a client that only ever receives deltas never learns the
boss's internal state.

The four state words are now named. **`+0x50` is the phase timer**: it starts at
0, advances by 50 per tick, clamps at 30000, and its bands are the boss's state
machine — below 1000 is the settle phase, 1000 to 10999 suppresses drift, above
11000 is the drifting phase with a re-roll each time it crosses 1000, and exactly
30000 is terminal, where the tick emits a burst event `{0x3D, +0x5C, 1}` and
despawns. `+0x54` and `+0x58` are the drift offsets, random floats in ±160
re-rolled on each 1000-crossing and applied to the boss's target position only
outside the 1000-to-11000 band. **`+0x5C` is a live sub-state byte** carried into
that burst as the sub-variant of the scattered object; it is not advanced by the
tick, so it is a per-instance tag set from the quest side. None of the four is
health and none is a part mask — health lives in the Creature core, and the boss
has no parts.

## Not read in this pass

- The base Entity serializer `0x4BFA00`, which may matter for non-Creature
  entities. (Established elsewhere as a 3-byte no-op, with type 0 the only class that
  does not override `vtable + 0x14`.)

Both items formerly listed here are now closed: the writer of `entity + 7` is
catalogued in seventeen sites in [`../game/entities.md`](../game/entities.md), and the
dirty/watermark comparison polarity is settled — both sub-paths use strict unsigned
`<` for dirty and emit mode-2 deltas; the wrapping version array is never compared.