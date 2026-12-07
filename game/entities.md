# Entities, creatures and items

The server has no single "entity" size. A type factory allocates a concrete
object per type, and the classes inherit from each other. This page was read
from the code; the class sizes and vtables were confirmed against the PE RTTI
complete-object locators.

## Class layout

The entity factory is `0x46ABF0`, which switches on a type id and allocates a
concrete object with that constructor. **Entity vtable slot `+0x04` is the
factory type id** — a Player constructor check reads it as `== 1` and the Monster
path as `== 2`. The full 38-branch map is now decoded, with class names verified
against the `::vftable` inventory of both dumps:

| Type | Size | Constructor | Class |
|---|---|---|---|
| 0 | 0x10 | inline | `Entity` |
| 1 | 0x36C | `0x4A8B40` | `Player` |
| 2 | 0x18C | `0x493F80` | `Monster` |
| 3 | 0x60 | `0x455A00` | `DroppedItem` |
| 4 | 0xFC | `0x4826A0` | `ContainerInterface` |
| 5 | 0x28 | `0x4AF220` | `Portcullis` |
| 7 | 0x150 | `0x4EA7B0` | `WorkArea` |
| 9 | 0x5C | `0x40E920` | `Bomb` |
| 0x0A | 0x5C | `0x4691E0` | `Egg` |
| 0x0B, 0x0C, 0x0D | 0x6C | `0x4901C0` | `MagicProjectile` |
| 0x12–0x15, 0x1A | 0x70 | `0x401C60` | `ArrowProjectile` |
| 0x1B | 0x20 | `0x4817E0` | `GrappleTarget` |
| 0x1C | 0x144 | `0x40DDC0` | `BlockLock` |
| 0x1D | 0x20 | `0x48E170` | `Lever` |
| 0x1E | 0x20 | `0x4B9C20` | `PushButton` |
| 0x1F | 0x24 | `0x4B43F0` | `PressurePlate` |
| 0x20 | 0xA4 | `0x466990` | `DungeonManager` |
| 0x21 | 0x28 | `0x4B97E0` | `ProjectileTrap` |
| 0x22 | 0x28 | `0x402780` | `BeamTrap` |
| 0x23 | 0x248 | `0x4E4CF0` | `TownManager` |
| 0x24 | 0x20 | `0x4552E0` | `Door` |
| 0x25 | 0x24 | `0x44E730` | `DisappearingPlatform` |
| 0x26 | 0x5C | `0x49B9E0` | `MovingPlatform` |
| 0x27 | 0x2C | `0x4BF1D0` | `RotatingPlatform` |
| 0x28 | 0x30 | `0x4BD060` | `RespawnZone` |
| 0x29 | 0x5C | `0x481720` | `MaterialGib` |
| 0x2A | 0x3C | `0x4B2DC0` | `Pot` |
| 0x2C | 0x64 | `0x4C7DA0` | `RockProjectile` |
| 0x2D | 0x64 | `0x4C7DA0` | `PomesorProjectile` |
| 0x31 | 0xDC | `0x4AE720` | `Pomesor` |
| 0x32 | 0x48 | `0x4E8F20` | `WildlifeManager` |
| 0x33 | 0x68 | `0x4A7180` | `PeekEye` |
| 0x34 | 0x24 | `0x4C80B0` | `SpikeTrap` |
| 0x35 | 0x28 | `0x447860` | `CrushBlock` |
| 0x36 | 0x24 | `0x478D60` | `PatternFrame` |
| 0x37 | 0x44 | `0x440630` | `CrashSiteManager` |
| 0x38 | 0x48 | `0x479A10` | `PomesorZone` |

Missing ids — 6, 8, `0x0E`–`0x11`, `0x2B`, `0x2E`–`0x30` and anything above
`0x38` — return null.

Four of these — `DungeonManager`, `TownManager`, `WildlifeManager` and
`CrashSiteManager` — carry **two** vtables: a 53-slot primary at `+0x00` and a
3-slot Conversation interface at `+0x10`. Only Town and CrashSite override the two
conversation callbacks; Dungeon and Wildlife keep the base defaults and build zero
entries. See [`dialogue.md`](dialogue.md).

## Engaging a creature — there is no mount and no vehicle

**There is no class named `Vehicle`, no vehicle branch in the factory, and no mount
system at all.** An earlier note here described a mount sequence with a rider slot,
a dismount packet and mounted movement. **That entire reading is retracted.** It came
from labelling `0x494AB0` a "mount" function, and the label is now refuted.

What actually exists:

- **Type `0x8C` is the blueprint or pattern item.** Its placement path is packet
  `0xB0` through owner vtable `+0xD0` (`0x4C29C0`), which requires the held item
  type to be `0x8C`, reads the pattern id from byte 2, and allocates a
  `PatternMetadata` of 0x5C bytes directly rather than through the factory.
- **Packet `0x94` opens a conversation menu** on a creature. There is no riding.

### The `0x94` path

The handler at `0x49E91D`:

1. Gets the world through owner vtable `+0x4C`, which is `0x4C0E90` — a pure
   world getter. This settles the "unverified `+0x4C` setter" left open earlier.
2. Gets the player through owner vtable `+0x5C` and clears three per-connection
   fields at `conn + slot*2 + 0x2A10`, `conn + slot*4 + 0x2A90` and
   `conn + slot + 0x2B90`.
3. Looks the entity up by the `u16` at packet offset 4 through `0x4FB740`, using
    a 128-entry cache at `world + 0x188 + (id & 0x7F)*4` and scanning 64 per-slot
    lists.
4. Runs a proximity gate at Monster vtable `+0x80` (`0x4C7A00`), which passes
    only within the entity's size plus 6.0 units.
5. On success calls owner vtable `+0xBC` (`0x4C5480`), which calls Monster
   vtable `+0x9C` = `0x494AB0`.

### `0x494AB0` is a conversation-menu opener

Resolved by reading the body: it resolves a pair through `0x4A5F30`, emits packet
`0xB7` through the emitter `0x4016B0`, sets `+0x78`, `+0x7E = 0x0502` and `+0x95`,
and broadcasts `0x8D` with tag `0x4F`.

**The action byte at packet offset 6 is forwarded but never read.** The function is
`ret 8` and has zero references to `[ebp+0xc]`, so it does not branch on it. Any
earlier suggestion that `0x494AB0` branches on that byte to choose between mount and
talk was wrong — there is no branch.

`0x494AB0` also gates on the target being a Player, on a cooldown query at Monster
vtable `+0x12C`, and on the creature's `+0x7E` state.

### Packet `0x93` is unrelated

`0x93` (`case -0x6d`) calls owner vtable `+0xB8` = `0x4C5450`, a distinct 38-byte
**hotbar-slot selector** that bounds-checks with `cmp al, 9 / ja` and forwards to
`0x4ACC20`. It never reaches `0x494AB0`.

`0x94` (`case -0x6c`) uses `+0xBC` = `0x4C5480`. These are two adjacent but distinct
functions, not a misread of one another.

### The creature fields, relabelled

The offsets are real; only the earlier labels were wrong.

| Offset | Field |
|---|---|
| `+0x78` | the interacting player's id |
| `+0x7A`, `+0x7C` | current node index and state byte, for the conversation |
| `+0x7E` | status word; `0x0502` while a conversation is open, `0x140C` when it ends |
| `+0x7F` | AI state byte |
| `+0x80` | proximity gate implementation |
| `+0x95` | mode byte, 5 while talking |

Closing a conversation clears `+0x7A`, `+0x78` and `+0x95`, sets `+0x7E` to
`0x140C`, and broadcasts `0x8D`. See [`dialogue.md`](dialogue.md) for the full
conversation system.

## Base fields

| Offset | Field |
|---|---|
| `+0` | vtable |
| `+4` | `u16` id |
| `+6` | `u16`, cleared at construction |
| `+8` | byte, cleared |
| `+0xC` | heap buffer, freed in the destructor |

`+4` is the entity id used on the wire. The despawn packet choice depends on
the byte at `+7`.

## Creature fields

| Offset | Field |
|---|---|
| `+0x10` | float, default `0.85` |
| `+0x14` | float, default `3.9` |
| `+0x16` | `u16`, default `0xFF` |
| `+0x1C`, `+0x20`, `+0x24` | **position**, three floats. Proven three ways: the getter `vtable +0x5C` reads them, the setter `vtable +0xC4` writes them, and the net-move setter `0x4986C0` writes them |
| `+0x28`, `+0x2C`, `+0x30` | **secondary motion vector**, velocity-family. The physics tick commits velocity-derived values here and never reads them back as input |
| `+0x34`, `+0x38`, `+0x3C` | previous position, three floats; the interpolator blends these with `+0x1C/+0x20/+0x24` |
| `+0x42` | byte; on a player, movement is rejected unless it is 0 |
| `+0x43` | byte; movement requires it non-zero |
| `+0x4E` | byte; non-zero forces the interest bucket to a flat value |
| `+0x58` | `u16`, default `0xFF`; sent as the 1-byte stat update and required for a container move |
| `+0x96` | inline name, 64 bytes |

Player past `+0x18B`:

| Offset | Field |
|---|---|
| `+0x97` | 56 inventory records of 7 bytes |
| `+0x1A1` | held-item record (inventory slot 38) |
| `+0x2FC` | pointer to the 64-record nav waypoint list, 48 bytes per record. See [`../saves.md`](saves.md) |
| `+0x300` | index of the held record |
| `+0x316` | byte, compared against an item byte |

The fields at `+0x100` and `+0x366` have no known reader.

Monster-specific:

| Offset | Field |
|---|---|
| `+0x34`, `+0x38`, `+0x3C` | previous position, three floats; the interpolator blends these with `+0x1C/+0x20/+0x24` |
| `+0x40` | rounded height, set by the net-move setter |
| `+0x42` | byte used as a size/mask gate by the net-move setter |
| `+0x74` | a second vtable (container interface) |
| `+0x88`, `+0x90` | anchor floats for the static leash pull; unset by the spawn paths inspected |
| `+0x96` | inline name |
| `+0xC6` | 7-byte species block, first of a run of flag bytes |
| `+0x108` | 10 records of 12 bytes |
| `+0x188` | pointer freed by the destructor |

## Vtable slots

These are the base `Entity` slots. The `Monster` vtable is 120 slots and is
mapped in [Creature behaviour](#creature-behaviour) above.

| Slot | Meaning |
|---|---|
| `+4` | type id, used in spawn packets |
| `+0x14` | serializer, called with a mode: 0 full, 1 short, 2 sync |
| `+0x18` | small flag byte (on a monster, the count of set `+0xC6` bytes) |

## Spawn and despawn

`0x4A3F50` sends an entity to a player. The first argument is the player slot.
It grows the player's visibility array by one 8-byte record, serializes the
entity, and sends packet `0x8A` (or `0x89` when the fourth argument is
non-zero). If the serialized size is 489 or more it does not send.

The visibility arrays are described as:

| Array | Address |
|---|---|
| pointer | `owner + slot*4 + 0x8DA8` |
| count | `owner + slot*4 + 0x8EA8` |
| cursor | `owner + slot*4 + 0x8FA8` |

Each record is 8 bytes: the entity pointer and two flag bytes.

**Confirmed, after an adjudication.** A later pass searching the dump by literal
string found only one reference to `0x8DA8` and none to the other two, and
concluded the triple belonged to a different feature. That reading was wrong, and
the description above stands. The failure had two causes worth recording:

- Ghidra renders these offsets as **dword indices** — `0x236A`, `0x23AA` and
  `0x23EA`, each multiplied by 4 — so a literal grep for the byte offset misses
  them entirely. There are 57 indexed hits across three functions.
- `0x4A3A90` reaches the count field arithmetically, as `puVar4[0x40]` from an
  array base, rather than naming the offset.

The player-leave teardown explicitly clears all three at lines 121369–121373,
which is the confirmation.

See also [`../protocol/packets.md`](../protocol/packets.md): the `0x84` queue at
`0x8448` is a separate structure again, carrying region X/Y pairs.

The removal path shrinks the array and sends `0x8C` when `entity + 7` is zero,
otherwise `0x8B`, carrying the entity id. It does not reserialize.

`0x4F2470` does not allocate a creature. It draws a random `u16` id and
allocates a 92-byte pattern record; the allocator for a live monster is
`0x410A20`, which requires a world and a free id.

### Marking dead versus freeing

**`entity + 7` is a one-way latch, and marking never frees.** Seventeen distinct
writer sites were catalogued, all using the same idiom `if (+7 == 0) { … ; +7 = 1 }`:

| Trigger | Site |
|---|---|
| explicit kill — the universal killer | `FUN_004A5E40` |
| Creature-base death hook (pure latch, no drops) | `FUN_0048B870`, Creature vtable `+0x140` |
| Monster death handler (loot + debris + quest fan-out, then latch) | `FUN_00497750`, Monster vtable `+0x140` |
| magic projectile age expiry (age 160) and hit-consume | `FUN_004906D0`, `FUN_00490780` |
| rock / pomesor projectile hit-consume | `FUN_004BD6C0` |
| bomb timer expiry (3500 ticks) | `FUN_0040EAB0` → the universal killer |
| peek-eye saturating age (2400 ticks) | `FUN_004A7560` |
| work-area orphan | `FUN_004EACE0` |
| container "dump and vanish" — scatters its 30 × 7-byte item records as world objects, then sets the vanish latch | `FUN_00482B10` |
| pot burst — scatters its two 7-byte serializer slots | `FUN_004B3E00` |
| pomesor-zone / respawn-zone completion | `FUN_00479EA0`, `FUN_004BD190` |
| zone-sweep orphan reap | `FUN_004FC7B0` |
| four region expiries — **now named**: ArrowProjectile tick age 1200 (`0x402410`), Door consume (`0x4557E0`), DungeonManager killing a leashed Monster past 176² (`0x467060`), and Egg counter `+0x56` reaching 0 (`0x469AE0`) | fixed |

**Players are never killed through `+7`.** Several typed-pointer `+7` "stores" in the
dump are not this field at all — they resolve to fixture state-byte initialisations at
`+0x1C` or to wire records, and should not be re-chased.

An entity is freed only by deferred paths: the reap sweep `FUN_004F5310` → server
`vt+0x158` → `FUN_004FB850` → the class deleting-destructor at `vt+0(1)` → `_free`;
full removal `FUN_004A3E50` (a 64-viewer strip plus the same destroy); slot
recycling `FUN_004C22D0`; or container teardown `FUN_00413710` mass-deleting. The
registry owning the lists is the server object at `+0x1484`, a 0x2664-byte block
holding id-slot pointers at `+0x188`, the pair list at `+0x3C0`/`+0x3C4`, a tracking
bitmap at `+0x4D0`/`+0x8D0` and the cell list at `+0x3A8`; cells own their per-container
entity vectors at `+0x1D6C`/`+0x1D70`/`+0x1D74`, and the companion counter at
server `+0x158A` tracks entities with id > 63.

**One correction to this page's earlier record.** The network tick's inline
unlink-free-decrement at `:118527`–`:118538` was described as reclaiming entities from
the entity list. It is real code, but the list is the **pending-connection queue**, not
entities: nodes are 20 bytes `{next, prev, slotKey, namePtr, id}` — too small for any
entity — matched by name and id against live connections, with the count at
`NetSrv + 0x884C`. `FUN_005016C7` itself is a bare `_free` thunk shared by that sweep
and every deleting-destructor.

Finally, the latch's reap hand-off is **fixture-only**. Its `vt+0x2C() != 0` gate passes
for exactly the sixteen fixture, trap and container classes whose override returns 1 —
BeamTrap, BlockLock, CrushBlock, DisapPlat, Door, PatternFrame, PomesorZone,
ContainerIface, Lever, Portcullis, Pot, PressurePlate, ProjTrap, PushButton, RespawnZone
and SpikeTrap. For every other class the override returns 0, so the latch only sets
`+7` and skips the cell-grid hand-off entirely. The same gate starves the reap sweep's
alive-branch and the loot-release step of everything non-fixture, so loot and equipment
release on remove fires only for containers and fixtures — monster drops happen earlier,
in the `+0x140` death handler, so nothing is lost.

**Movement validation.** The `0xBC` movement handler requires `player + 0x43`
set, `player + 0x42` clear, `player + 0x8C` clear and `player + 0x58` non-zero.

The reachability check `0x4EF210` is **not a motion trail**. An earlier note here
described it as walking "a history of 72-byte samples". It walks a **dynamic,
world-scoped ring** of 72-byte *named registry entries* — the list at
`world + 0x4C0`/`+0x4C4`/`+0x4C8`. An entry is accepted when some entry lies
within 2.0 or 4.0 blocks of the committed position, per an entry flag at `+0x10`,
**and** the claimed X, Z and Y exactly equal an entry.

All five writers of that ring are **dropped-object registrations**. No
player-trail writer exists anywhere in the dump, so the check validates a
claimed position against registered objects, not against the player's own past.

A failed check is a **silent drop**: no packet, no kick, no counter, no
correction. `0x96` is a separate cell-change sync, not a rejection. See
[`../server/handlers.md`](../server/handlers.md).

## World snapshot

The world-sync builder writes a `0x09` section: the id `0x0009`, a byte count,
then per entity a `u16` id, a version byte that increments per viewer and wraps
past `0xFF`, and a mode-2 serialization. The version byte lives at
`owner + slot*16 + 0xA0A8`.

## Naming

**Species name** (`0x445980`). A bitfield is taken from a DNA dword using the
shift and width stored in a global word, then the key `creaturename%u` is
looked up. On a hit at most 47 bytes are copied. Only `creaturename2`,
`creaturename12` and `creaturename13` exist in the shipped `strings.xml`, so
other indices leave the name empty.

**Local names** (`0x4E7140`). Loads the string `local` and up to 256
`name1`..`name256` keys and fills 8 slots from them. If only one name exists,
all 8 slots get it. If more than 8 exist, it picks 8 distinct indices with
avoidance against previously chosen ones.

**The 2-to-8 branch is broken in the shipped binary.** The loop tail at
`0x4E72CD` is `mov ecx, [ebp-0x34]`, which reloads the loop-invariant *step*
(computed as `1 % count`, so always 1) instead of the running index, and the
loop head's `inc ecx` then always yields `step + 1 = 2`. The first slot gets
`name{start+1}` and every later slot gets `name2`, filled only when that key
happens to exist. The "walk forward modulo count" is entirely absent — there is
no modulo and no accumulator. So slots 1 through 7 all take `name2`, which is
the behaviour previously flagged as suspicious. It is a genuine bug, not a
misreading, and the 9+ branch is correct by comparison.

**Possessive rule** for a placed object named after a player. If the host name
contains an `s` or `S` in the first 16 characters the format is
`%s' %s`, otherwise `%s's %s`.

## Creature behaviour

**There is no AI on the monster itself.** No target selection, aggro, chase,
pathing, wander or heading re-aim exists for the `Monster` on either side. What
exists for a monster is a physics tick, a broadcast, and a spawn placement.

**The spawn area does have a director** with a three-state machine and a random
walk — see "The spawn-area director `0x469620`" at the end of this section.

### Physics tick `0x498920`

`0x498920` (11409 bytes) takes a delta time and is called from many update
wrappers. It:

1. Commits the integrated position at `+0x1C`, `+0x20`, `+0x24` — the only
   place those floats advance between spawn and a net move — and mirrors the
   previous position into `+0x34`, `+0x38`, `+0x3C` for interpolation.
2. Reads a static anchor pull (`vtable +0xF4`, `0x494F50`) that seek-steers a
   velocity toward `+0x88`/`+0x90` when squared distance is at least 0.25, with
   speed from `[+0x50] + 0x14`, halved in state 1 and capped at 40. **The pull is
   inert for every server-spawned monster, now confirmed rather than inferred:**
   the constructor `0x493F80` zeroes the anchor, and no constructor, factory,
   spawn caller, or dump-wide search finds any writer of `+0x88`/`+0x90` or of
   `+0x50` itself.
3. Adds the move vector (`vtable +0xD4`) **only inside an idle branch that is
   gated by `vtable +0x100`, which is `return 0`**. So self-directed motion
   never executes for a monster.
4. Applies wall collision and friction. Collision is an **attachment push-out
   loop**: a 2-bit mask at `player + 0x34C` selects int triples at
   `+0xCC + i*12`, gated on squared distance at least 16, with strength `+20` or
   `−40` from a flags byte at `+0x8E` and a vertical launch of ±50. Friction is a
   packed velocity pair scaled `×0.1` when idle, `×0.5` or `×0.6` by `+0x43` and
   whether `+0x4C` is 2 or 3. Integration is at `dt = 0.05`, with a vertical bias
   of ±0.01 per tick, push-out `×0.75`, residual halving three times, and a
   rest-snap at `|v| < 0.01`.

   **Velocity commits to `+0x28`/`+0x2C`/`+0x30`, and that field is a secondary
   motion vector, not a position.** An earlier conflict flag here is resolved: the
   physics tick commits integrated position to `+0x1C`/`+0x20`/`+0x24` and
   velocity-derived values to `+0x28`/`+0x2C`/`+0x30`, and never reads the second
   triple back as input. The committed values are heterogeneous — one slot
   carries `v·dt` plus the push-out accumulator, another a raw friction-scaled
   component — so "velocity" is right in family but loose in detail.

   The spawn-area director `0x469620` steps `+0x28`/`+0x2C`/`+0x30` by a random
   walk, but that does **not** make the field a position. `0x469620` is the
   `vtable + 0xB8` tick of a third entity class that shares the identical core
   layout and runs the shared physics tick on itself first. It merely injects a
   periodic wander impulse into the same field, which friction then damps.

   The vtable proof: `0x469620` sits at `0x5270FC`, and that vtable has the same
   slot map as the monster and player families — `+0x5C` = `0x4C7C90` (getPos),
   `+0xC4` = `0x4985C0` (setPos), `+0xD0` = `0x4986C0` (net-move setter). Slot
   `+0xB8` is the per-class tick, so `0x469620` is the wildlife class's version of
   the same slot the monster fills with `0x4967E0`.

The other motion input is a net-commanded move (`0x4986C0`, `vtable +0xD0`),
which writes `+0x1C/+0x20/+0x24` directly and is only reachable from a
movement packet sent by a player or a script — not from creature logic.

Headings (`+0xC8` set, `+0xCC` turn) only re-orient a creature to an
externally supplied angle. Nothing computes an angle toward a player or a
marker.

The broadcast (`0x49B5D0`, `vtable +0xF0`) sends a move tick to each nearby
player using current and previous position. That is replication, not
behaviour.

### The spawn-area director `0x469620`

This is the one creature-side function with a state machine, and it sits on the
`WildlifeSpawnArea`, not on the `Monster` — which is why the Monster vtable
sweep found no AI. It is called with a delta time and switches on the byte at
`this+0x58`:

| State | Timer | Behaviour |
|---|---|---|
| `0` to `2` | `+0x54` steps by `0x32` up to 60000 | draws a random heading `(rand() % 360) * π / 180`, builds a direction, scales it by `5.0`, steps `+0x28/+0x2C/+0x30`, clears `+0x4E`, then calls `0x498470` |
| `3` | up to 2000 | loops the 64 slots, reads each player's position and heading via world vtable `+0x5C`, computes squared 3D distance, and when it is at most `256.0` runs a line-of-sight ray at world vtable `+0x104`; if blocked, calls `0x469C10` |
| `4` | up to 60000 | allocates a monster, copies the position and `+0x28/+0x2C/+0x30` into it, sets its `+0x43`, registers it at world vtable `+0x154`, broadcasts it, increments the state byte |

So the server **does** have creature logic — a three-state spawn-area director
with a random walk and a player-proximity line-of-sight query. The monster
itself still has no behaviour beyond physics, collision and net-commanded moves.

### Monster vtable `0x529194`

120 slots. A monster carries a second vtable at `+0x74`
(`ContainerInterface`), written by the constructor `0x493F80`.

| Slot | Function | Role |
|---|---|---|
| `+0x54` | `0x4C7A90` | radius, returns the float at `+0x14` |
| `+0x58` | `0x4A5FA0` | size, forwards to `+0x54` |
| `+0x5C` | `0x4C7C90` | getPosition, copies `+0x1C/+0x20/+0x24` |
| `+0xC0`, `+0xC4` | `0x485F10`, `0x485C0` | raw setPosition |
| `+0xC8` | `0x494F30` | setHeading |
| `+0xCC` | `0x498640` | turnHeading, wraps 0..2π |
| `+0xD0` | `0x4986C0` | net-move setter |
| `+0xD4` | `0x495260` | move vector from heading, speed 12/24/32 by kind, ×0.125 |
| `+0xD8` | `0x495190` | vertical offset ±50 by morphology |
| `+0xDC` | `0x495390` | grid snap |
| `+0xE4` | `0x4950F0` | canMove |
| `+0xEC` | `0x4988A0` | interpolator: `cur·t + prev·(1−t)` |
| `+0xF0` | `0x49B5D0` | spawn/despawn broadcast serializer |
| `+0xF4` | `0x494F50` | anchor/leash vector toward `+0x88/+0x90` |
| `+0xF8`, `+0xFC` | `0x495250`, `0x495140` | flag queries |
| `+0x100` | `0x401C30` | **`return 0`** — the self-motion gate, disabled |
| `+0x104` | `0x401C40` | neighbour/clearance query |

### The shared `0x40xxxx` defaults

The `0x40xxxx` functions that recur across `.rdata` are not a cluster of their
own — they are the shared default getters every class table borrows. Five of
them account for nearly everything:

| Address | Body | Role |
|---|---|---|
| `0x401C30` | `xor al,al; ret` | return 0, no args |
| `0x401C40` | `xor eax,eax; ret` | return 0 |
| `0x401010` | `mov al,1; ret 4` | return 1, one arg |
| `0x410B30` | `mov al,1; ret 0xc` | return 1, three args |
| `0x40E8F0` | `mov eax,3; ret` | constant 3 |

Fourteen of the fifteen pointer runs into `0x40xxxx` in server `.rdata` are the
identical four-slot pattern `{0x401C30, 0x401C30, 0x401C30, 0x401C40}` — vacuous
class tables whose first four slots are all "return 0" getters. So an apparent
"support-cluster vtable" in this range is nothing of the kind: it is the default
set, and any class whose table is nothing but those slots has no behaviour of
its own in them.

The one table that mixes the stubs with real functions is `0x526408` (12
slots), installed by two constructors in the `0x40F380`/`0x40F6D0` range. Its
`+0x00` slot is a construct/reset method that calls the ctor at `0x40F6D0`, its
`+0x04` is a three-way switch on an argument rather than a getter, and its
`+0x2C` is a constant getter returning `0x64` = 100 — a bare `mov eax,0x64; ret`
with no clamp, since attributed to a **reward percent** on a `BossQuest` class
table. My earlier "type plausibly 100" reading was an inference from the slot
position and is superseded; the reward-percent attribution is not itself
instruction-proven.

### Spawning

`0x410A20` is the live-monster allocator. It is refused when
`*(u16*)(world+0x158A) + 0x40 >= 0x10000`, so the global live cap is about
`0xFFC0`. The next-id counter is at `world+0x1588`.

Five call sites spawn a monster: allocator, then `vtable +0xC4` setPosition,
register at `world+0x154`, broadcast. Each is a one-shot placement inside a
trigger, dialog, quest or timed spawner.

`0x4E94B0` (716 bytes) is the wildlife spawner. It is called once per local
waypoint and:

- requires the area descriptor, the world, `world+0x4C` non-zero, and a
  waypoint count within 9 of `*(u16*)(area+0x42)`;
- rejects a spot when any sampled neighbour is closer than `64^2` in squared
  distance, or in the `64^2`..`256^2` band when the line-of-sight ray
  (`vtable +0x104` on the world) is blocked;
- allocates a `0x18C` monster, sets it at the waypoint, bumps the area counter
  at `child+0x10`, registers it and broadcasts it.

Position is `(float)(int)X, (float)(groundAt + 3), (float)(int)Z` and the
heading is random: `rand * 0.00390625 * 2π`, which is one byte of `rand()`
over a full turn.

The waypoint count at `area+0x42` is clamped to 6 and bounds the number of
wildlife spots, so this path places at most six monsters per area.

Species are not chosen here. The spawn resource or `CreatureDNA` carries the
kind; only the shipped names exist (`creaturename2` Arachnid,
`creaturename12` Worm, `creaturename13` Peek).

### Distance bucket

`0x4E7660` maps squared 3D distance to a relevance bucket:
`<32^2→1`, `<64^2→2`, `<128^2→4`, `<256^2→8`, `<384^2→0x10`,
`<512^2→0x20`, at or beyond `512^2` → none. It decides how near a player must
be before a creature is sent to them. It is not behaviour. The earlier claim
that the buckets are 4, 8, `0x10` and `0x20` was wrong.

## Projectiles

**Rock and Pomesor projectiles are one class with two vtables.** `0x4C7DA0` is
the shared constructor (112 bytes) — it installs `SolidProjectile::vftable` and
zeroes `+0x0C..+0x48`, and the factory then overwrites the vptr with the final
table (`RockProjectile` `0x52A7BC`, `PomesorProjectile` `0x527474`, both ~80
slots, identical except the destructor, slot 72 and slot 75). So nothing is
projectile-type specific except those three slots.

The layout is `0x64` bytes:

| Offset | Field |
|---|---|
| `+0x04` | `u16` entity id (constructor argument) |
| `+0x10`, `+0x14` | radius A `0.4` and radius B `0.8` |
| `+0x1C/+0x20/+0x24` | position x/y/z (getter = vtable `+0x5C`) |
| `+0x28/+0x2C/+0x30` | velocity x/y/z |
| `+0x34/+0x38/+0x3C` | previous position |
| `+0x40` | `u16` block-step / contacted tile Y |
| `+0x42`, `+0x43` | facing mirror and grounded flags |
| `+0x44`, `+0x48` | bounce energy and its previous copy |
| `+0x4C` | contact-state byte |
| `+0x50` | owner entity pointer |
| `+0x58` | owner id (shooter) |
| `+0x59` | countdown fuse (decremented each tick) |
| `+0x5A` | `u16` age in ticks, saturating at `0xFFFF` |
| `+0x5C`, `+0x5D` | stuck flag and persist flag |
| `+0x60` | extra per-class state byte |

**Movement** runs through vtable `+0xB8` = `FUN_004C7FF0`, the same slot the
Monster tick uses, so the world tick `FUN_004A0310` drives every projectile once
per tick. The real work is `FUN_00498920` (11 409 bytes, shared with the player
physics): semi-implicit Euler with a fixed `dt = 0.05` —
`y += vy*0.05 + 0.5*g*0.05²`, `vy += g*0.05` — where gravity comes from the
class's own vtable slots `+0xD8` and `+0x10C`, so it is a per-class constant
rather than a world setting. A swept step is only processed once its squared
length exceeds `16.0`; collision response projects the velocity along the
surface normal twice, damps the bounce to `×0.75`, and resets the bounce energy
to `1.0`. A settled projectile (`+0x4E` set with zero derived velocity) takes a
rest fast-path that costs nothing.

**Hit detection** is a column-march DDA over the integer Y range between the old
and new positions (`FUN_004FCE70` / `FUN_004FD0F0` / `FUN_004FD1D0` /
`FUN_004FDAD0`), yielding up to 8 entity handles per cell. Both sides must
consent through vtable `+0x48`, which reads the stuck flag, the owner pointer,
and requires the owner alive and not the target — **so a projectile can never
hit its own shooter**. A proximity pre-gate (`FUN_004C7A00`, ~6 units) filters
candidates before the swept segment test.

**On a hit** the contact class is written to `+0x4C` (1 block contact, 2 or 3
entity or side contact), grounded to `+0x43`, the hit tile Y to `+0x40`, and
`vt+0xDC` (`FUN_00498740`) fills a 3-float flash colour chosen from the hit
flags — hit feedback, not damage. Against an entity, vtable slot 72 (`+0x120`)
is called: for both projectile classes that slot is `0x4BD6C0`, the
**`QuestEventPlayerCaughtObject` (type 8)** emitter, so every rock hit and every
boss-projectile hit feeds the same quest event.

**Despawn** is the 29-byte retire test at vtable `+0x44` (`FUN_004C8080`): a
projectile dies once its age `+0x5A` exceeds 19 — a 20-tick, roughly one-second
lifetime — unless the persist flag `+0x5D` is set, in which case it lives until
the `u16` age saturates at `0xFFFF`. The independent fuse at `+0x59` counts
down separately, and a stuck projectile (`+0x5C`) freezes integration while
still aging toward the retire. Removal itself is the generic world-entity
unlink plus `FUN_005016C7`; there is no projectile-specific destroy function.

## Items

Records are 7 bytes. Byte 0 is the item type; the other six are attributes.
An earlier note here said those six "are copied without interpreting" — that was
true of the storage paths, but `0x4865B0` does read them as named semantics, and
it is the only place in the binary that does.

### The equipment byte map

For types `0x0A`–`0x0D`, `0x13`–`0x16`, `0x7C`–`0x81` and `0x84`:

| Byte | Field |
|---|---|
| 0 | type, mapped by `0x485660` to a family index 1 to 12 |
| 1 | power or level |
| 2 bits 3 to 5 | visual or style variant |
| 2 bits 6 to 7 | the weapon spread divisor — 16, 12, 8 or 4 |
| 3 to 6 | up to four attached modifiers |

The thirteen family records at `table + 0x3D70` are dagger, sword, hammer, mace,
bow, helmet, magehat, bodyarm, cloak, pants, boots, ring and wand, keyed
`item<family><n>`.

**The weapon classifier `0x485760` accepts exactly six type bytes.** Any other
type returns 0 with both damage outputs zeroed:

| Type | Family | Damage rule |
|---|---|---|
| `0x0A` | dagger | `byte1 + 1`, then halved |
| `0x0B` | sword | `byte1 + 1` |
| `0x0C` | hammer | `byte1 + 1` |
| `0x0D` | mace | `(byte1 + 1) * 10 >> 3`, i.e. ×1.25 |
| `0x13` | bow | `byte1 + 1` |
| `0x14` | wand | `byte1 + 1` |

The spread divisor is `(4 - (byte2 >> 6)) * 4`, giving 16, 12, 8 or 4. Minimum
damage is `uVar4 - (spread >> 1)` clamped to at least 1, and maximum is
`min + spread`.

### The ground-name switch `0x484B70`

The byte at `+0x1A` of an item record indexes a hardcoded 34-case name switch,
now fully decoded:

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

**This does not name the six terrain base-block ids.** Only `1` (grass) overlaps,
and it is the ground name rather than the material name. Lava geyser `0x0E` is
named but never written, which confirms the dead-code finding; water geyser
`0x0D` is named and written, but by the feature emitters rather than the column
fill.

**Each modifier byte splits into an id and a level:** `id = byte & 0x1F`,
1-based, and `level = byte >> 5`. The count loop walks bytes 3 to 6 and stops at
the first byte whose low five bits are zero, so a zero byte is an empty slot and
not a terminator for the ones before it. The id indexes a *per-family* modifier
map at `table + 0x3C10 + family * 0x1A`, bounded by a count at
`table + 0x3D62 + family`, returning a 0x48-stride definition at `table + 0x34C0`.

Byte 1 and byte 2 together also seed the modifier *word* choice:
`byte1 XOR byte2 + 1`, passed to `0x46B790`, which formats a key of the form
`"%s_%c%u"` and looks it up. The `_s` and `_p` word lists exist in
`strings.xml`.

Name assembly is `[suffix word] [family name] of [prefix word]`, with the trailing
space trimmed and the first letter upper-cased. The first filled modifier slot
supplies the prefix, a later one the suffix, and `attrsuffix` — the word "of" —
prints only when both exist.

### The five display strings

`0x4865B0` looks up exactly five keys, and nothing else in the binary reads
attributes as names:

| Key | Value | Used for |
|---|---|---|
| `attrsuffix` | "of" | joins a prefix modifier to the family name |
| `attrarmor` | "armor" | the armor stat line |
| `attrdamage` | "damage" | the weapon stat line |
| `attrto` | "to" | the word between min and max damage |
| `attrfiredam` | "chance of burning target" | the burning-stick line |

The six material tiers — `ston`, `wood`, `soft`, `meta`, `inde`, `fire` — are
written by the table constructor `0x482E90` at table offset `+0x3400`, as pairs
`ston/wood`, `wood/soft`, `soft/meta`, `meta/inde`, `inde/fire`, `fire/ston`.
They are **not** read inside the formatter. They are the upgrade-chain material
grammar for equipment, passed to `0x493560`, not a per-byte lookup.

### Stat lines

- **Weapons** print `0 to <max> damage`. The decompiler shows a literal `0` for
  the lower bound, which is almost certainly a min slot Ghidra folded; the max is
  derived from byte 1.
- **Armor** prints `<byte1 + 1> armor`, halved for the magehat and cloak.
- **Modifier lines** scale the modifier's value from byte 1 through the modifier's
  factors at `+0x28`/`+0x2C`/`+0x30`/`+0x34`, clamped to a range, then render as
  either a percent or a plain value depending on flags in the definition.
- The burning stick, type `0x3C`, prints `40% chance of burning target (when lit)`.

### The block and placeable byte map

For these the family records are not used. **Byte 1 is an index into the 256-slot
table itself**, which is the connection the attribute table was missing:

| Type | Byte 1 means |
|---|---|
| `0x01`, `0x98`, `0x9B` | a slot index; the name is the string at `slot + 0x0E`, falling back to `unknownmat` |
| `0x01`, second line | the category pointer at `slot + 0x20`, printed as `<category>: <name>` |
| `0x03` | a tile id, decoded by the hardcoded switch `0x484B70` |
| `0x33` | an arrow index, key `arrow%u`, must be below 100 |
| `0x3D` | a pomesor index, key `pomesor%u`, using byte1 + 1 |
| `0xC8` | a quest-find tier, key `questfind%u`, masked with 7 |
| `0xFF` | a gold count; prints `<count> gold` — **this is the currency stack, not an empty slot** |

Level 0 names the kind, level 1 the variant: `0x98` is a chest ("chest", then the
slot name), `0x9B` is a door ("door", then the slot name), and `0x01` adds a third
line, `<category>: <name>`, at level 2. The plan item `0x8E` mirrors this at level 1:
`byte1 == 0` names a chest and `byte1 == 1` names a door.

So the 256-slot attribute table is not unnamed after all — it is unnamed *as an
attribute table*, and it is indexed directly as a material or block-name table by
the placeable item family. The earlier conclusion that no slot carries a name was
too strong.

### The complete type table

`0x4865B0` switches on the type byte across five families. Everything not listed
falls through to a null string lookup and leaves the caller's buffer untouched.

**Equipment — 15 type bytes**, gate `0x0A, 0x0B, 0x0C, 0x0D, 0x13, 0x14, 0x15,
0x16, 0x7C, 0x7D, 0x7E, 0x7F, 0x80, 0x81, 0x84`:

| Type | Family | Byte 1 drives |
|---|---|---|
| `0x0A` | dagger (family index 0, unarmed) | `byte1 + 1`, halved |
| `0x0B` | sword | `byte1 + 1` |
| `0x0C` | hammer | `byte1 + 1` |
| `0x0D` | mace | `(byte1 + 1) * 10 >> 3`, ×1.25 |
| `0x13` | bow | `byte1 + 1` |
| `0x14` | wand | `byte1 + 1` |
| `0x15`, `0x16` | no family record (index 0) | — |
| `0x7C` | helmet | `byte1 + 1` armour |
| `0x7D` | magehat | `byte1 + 1`, **halved** |
| `0x7E` | bodyarm | `byte1 + 1` armour |
| `0x7F` | cloak | `byte1 + 1`, **halved** |
| `0x80` | pants | `byte1 + 1` armour |
| `0x81` | boots | `byte1 + 1` armour |
| `0x84` | ring | — (modifier lines only) |

Only magehat `0x7D` and cloak `0x7F` halve their armour value.

**Fixed-name tools and placeables** — localisation status is the point:

| Type | Name | In `strings.xml`? |
|---|---|---|
| `0x02` | pickaxe | yes |
| `0x32` | bomb | yes |
| `0x33` | `arrow<byte1>`, `byte1 <= 99` | key absent (one key per count) |
| `0x3C` | stick — line 1 `1 damage`, line 2 `40% fire damage (stick_alt)` | yes |
| `0x3D` | `pomesor<byte1 + 1>` | key absent |
| `0x05` | dig, line 1 `digability` | yes |
| `0x96` | halfegg | yes |
| `0x97` | egg | yes |
| `0x9A` | peekeye | yes |
| `0x99` | blocklock | yes |
| `0x7B` | grapple | yes |
| `0x7A` | **Monster spawner — hardcoded literal, never localised** | absent by design |
| `0xFA` | **Leggy spawner — hardcoded literal, never localised** | absent by design |

The two spawner names are the only non-localised display names in the switch.

**Plans and patterns:**

| Type | Level 0 | Level 1 |
|---|---|---|
| `0x8C` | paper | — |
| `0x8D` | blueprint | — |
| `0x8F` | pattern | — |
| `0x90` | mobpattern | — |
| `0x8E` | itemplan | `byte1 == 0` chest, `byte1 == 1` door, else nothing |
| `0xA0` | mimicgoop — key absent from `strings.xml`, prints through untouched | — |

**Counters:** `0xFF` prints `<count> gold` (resolved from `.rdata` `DAT_00528798`),
and `0xC8` prints `questfind<tier> rock` (`DAT_00528B24`). The tier mask reads as
`byte1 & 7`; Ghidra renders it `& 0x80000007`, the same signed-modulo artefact as
the surface-split misreading in `terrain.md`.

**Detail levels.** `param_5` is a level, not a count: 0 = name, 1 = first stat
line, 2 = second stat line or category. A level with no stat falls through and
writes nothing, so the caller's prior buffer survives.

**Name colour.** The three output bytes default to white `(0xFF, 0xFF, 0xFF)`. The
modifier path rewrites two of them to `0xBF` — a tinted name for modified
equipment. Channel order is reported as R, G, B, from a decoder reading of the
`HUDLabel +0x50/+0x51/+0x52` write into the `colorBase` attribute, but the byte-pattern
evidence it offered for the colour triple is rejected — the cited `(0xBF, 0xFF, 0xBF)` bytes at
client `0x4F6C38` are actually `mov edi, 0x00BFFFFF`, a 32-bit immediate containing that pattern.
So the order stands as reported, not verified.

### Item lookups

Item lookups go through `0x4FB740`, which checks a cache slot keyed by a byte,
then scans every connected slot's inventory for an id match, hiding an object with
`+7 != 0` when its second argument is non-zero.

**Using an item.** `0xB8` and `0xB9` act on a **target entity**, not on mounts. Both carry a
`u16` at offset 4 (the target id) and `0xB9` adds an action byte at offset 6. The gate behind
the old "below 4 selects a four-entry table" report is now fully resolved in
[`handlers.md`](../server/handlers.md): the target is owner vtable `0x52993C` slot `+0xDC` →
`FUN_004C2690`, whose bound leads to a **direct call** (`cmp al,4 / jae` then `call 0x494E30`) —
there is no function table of any kind. Entity type 2 is **`Monster`** (`.?AVMonster@@`, server
vtable `0x529194`, slot `+4` → `mov eax,2; ret`), and the latest pass attributes actions 0..3 to
dialogue-response buttons `response_0..response_3`, with entity `+0x78` read as the player's id low
byte (set by packet `0x94`) rather than the action. The labels themselves still await a named
writer, but the class identity, the direct-call structure and the `+0x78` reinterpretation are
instruction-proven. Neither packet is a dismount or a rider action — those readings were leftovers
from the retracted mount theory.

The `0x8C` requirement belongs to **`0xB0`, the blueprint paste**: that handler needs the held
item to be type `0x8C` with `byte2 != 0` and pastes cells into the world. There is no mount
system and no vehicle path.

**Container move.** `0xB1` carries a `u16` item id at offset 4 and a
container slot at offset 6. The item is looked up, then the receiving object's
vtable slot `+0xA0` is called with the slot, an index, a 7-byte record and a
zero.

## String table

The string table holds 64 buckets. A key is hashed by summing its bytes at
even and odd indices and masking to 6 bits. Each bucket is an array of 20-byte
entries: up to 16 bytes of key, and a value pointer at entry+16. Keys longer
than 15 characters are never found.

Details of the XML file itself are in [`saves.md`](saves.md).