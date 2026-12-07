# Combat, quests and crafting

The "combination" system is not item crafting. It is the world pattern that
emits doors, levers and towns. This page was read from the code; none of it
has been checked against a running server.

## Combination pattern

`0x4E3DB0` takes a pattern object and a chunk cell. It only runs when the world
pointer is set.

**Mask and seed.** The cell is packed as `(x << 16) | (y & 0xFFFF)` and XORed
with the dword at `pattern + 0x18`. That value seeds an MT19937 in a 2504-byte
stack buffer (`0x4119D0` is the standard initialisation, not a table lookup).
The seed dword lives at `esp+0x14` and the 624-word state array at `esp+0x54`;
the two are distinct slots in one frame, which is why the decompiler aliases
them to separate local names and the consumer used to look missing.

**What consumes that state: the town-manager name picker `0x4E7140`.**
`0x4E3DB0` pushes the state pointer and calls `0x4E7140` at `0x4E439D` when the
cell is the pattern anchor (origin + 4, origin + 4), and `0x4E7140` draws from
it through `0x4053B0` eight or more times to pick names for the town manager.
So the seed is consumed, but only on the anchor chunk.

`0x4E7140` is the same local-name function documented in
[`entities.md`](entities.md): if 2 to 8 names exist it picks a start index with
`0x4053B0(count-1, seed, 0)` and walks forward modulo count.

**Pattern grid.** The bytes live at `pattern + 0x1C` with a stride of 26, so
the grid is 42 by 26. A byte below `0x6C` is empty; otherwise it is split into
a group and a remainder, the group selects a door subtype (`9`, `0x31`,
`0x32`), and the remainder decides whether a `Door` object is placed into the
cell. Z comes from a helper byte times 6 plus the layer short at
`pattern + 0x460`.

**Centre cell.** The centre test is `cellX == originX + 3` and
`cellY == originY + 5`. Two entities are inserted there:

| Entity | Size | Position |
|---|---|---|
| `Portcullis` | `0x28` | `X = (centreX+1)*64 - 6`, `Y = centreY*64 + 50`, word `0x0C0C0C01` |
| `Lever` | `0x20` | `X = centreX*64 + 0x35`, `Y = centreY*64 + 0x2C`, byte `3` |

**Other entities emitted for the same cell:**

- a counted list at `pattern + 0x4E4` copies records into the cell;
- a sub-object at `pattern + 0x4D0` gets its vtable slot `+0xC` called;
- a `PomesorZone` (`0x48` bytes) named from the string table;
- the cell at `origin+4, origin+4` builds a `TownManager` (`0x248` bytes),
  which plants a nested `Conversation` at offset 0x10. This is the anchor cell,
  and it is where the seeded MT19937 is consumed — see "Mask and seed" above.
- a point from `pattern + 0x860` gets an id allocated and a `0x1E9C` object
  built, named `Combination`, plus a `PatternFrame` with word `0x404`.

**Floor combination.** `0x48D380` is the twin that triggers on a floor. After a
trigger is accepted it builds the same `0x1E9C` object, names it
`Floor %u combination` with `%u = byte(this+0x4C) + 1`, and plants a
`PatternFrame` at fixed `(0x18, 0x11)` with Z `param + 13`.

## Item combination

The `0xA4` handler calls `0x4C5150`, which requires a live player
(`u16` at `player + 0x58` non-zero). It copies two 7-byte records from
`player + 0x193` and `player + 0x19A` and calls `0x484F80` with the mode byte
from the packet. On a match it writes the results back, sets bits `0x10` and
`0x20` in `player + 0x224`, may zero the swing byte at `+0x5C` and set
`+0x304 = 8`, and registers or drops the item in the world list.

Item maps type `0x8D` to id 0 and type `0x8F` to id 1.

## Blueprints

The two handlers store and rebuild a stored outline on the player:

| Packet | Handler | Target |
|---|---|---|
| `0x98` outline | `0x4C28C0` | stores the record at `player + 0x234` |
| `0x99` place | `0x4C2910` | rebuilds the same record |

**The place handler's store is refuted.** `0x4C2910` is a three-argument wrapper
with no store to `player + 0x234` anywhere in its body: `param_1` is unused,
`param_2` is a slot handed to owner vtable `+0x5C`, and `param_3` must be zero
before it calls owner vtable `+0xF4` and then `0x438EA0`. The store at
`player + 0x234` belongs to **`0x4C2950`**, which zeroes `+0x234`, `+0x238` and
`+0x23C` when freeing the outline pair. So the blueprint outline is proven only
for `0x4C28C0`, and the place path ends in a cleanup function, not a store.

## Health and stats

**Health lives on the entity or player at `+0x58`** as a `u16`, default `0xFF`.
Packet `0xA2` carries it. The stat group is driven by a dirty bitfield:

| Packet | Size | Source | Dirty bit |
|---|---|---|---|
| `0xA2` | 6 | `player + 0x58` | bit 0 of the byte at `player + 0x32E` |
| `0xA3` | 6 | `player + 0x31C` | bit 1 |
| `0xAF` | 8 | `player + 0x328` | bit 2 |
| `0xA9` | 5 | `player + 0x350` | sent when it differs from a cached copy |
| `0xB5` | 34 | a full snapshot over eight player offsets | — |

The `0xB5` snapshot spans `+0x14`, `+0x92`, `+0x93`/`+0x97`, `+0x99`,
`+0x9E`, `+0xA1`, `+0xA5` and `+0xA7`. An earlier grouping of `+0x8C`,
`+0x93`, `+0x9A` and `+0xA1` was wrong; the real span is `+0x92` to `+0xA7`.

None of the four stat sources or the eight `0xB5` fields is named by the code.

### Damage

**HP is not immutable, and there is exactly one reducer: `0x48B110`** (1068
bytes). It returns immediately if HP is already zero, clamps to the max-HP getter
at vtable `+0x134`, then subtracts. Its signature is
`(this, ushort damage, uint type, void* attacker, float x, float y, float z, uint flags)`.

It has exactly two callers, both entity vtable slots — confirmed by reading the
single `.rdata` occurrence of each pointer:

| Caller | Address | Role | Vtable slot |
|---|---|---|---|
| `0x4975D0` | 375 B | the monster "on hit" override | Creature vtable `0x5291E4` slot `+0x24` |
| `0x4ACF70` | 197 B | the player damage wrapper, sets dirty bit 0 on change | Player vtable `0x529DCC` slot `+0x74` |

So damage always enters through a virtual call on the entity, never by writing
`+0x58` directly.

Others write `+0x58` but are not combat: `0x48B080` heals, `0x48B010` revives and
broadcasts through world vtable `+0x160`, `0x4AD070` is a player stat setter that
sets dirty bit 0 and is what makes packet `0xA2` carry the new HP, and a family of
dword zeroes are constructor and destructor teardown.

### Death

When the subtraction lands on zero, `0x48B110` runs a three-step tail: it clears
effects through vtable `+0xF4` (which for the player is `0xAD040`, cancelling
effect slots 0 and 1 and clearing `+0x70` and the byte at `+0x42`), runs a
knockback branch unless the damage type is 7, and finally calls vtable `+0x140`.

**For a player that is the whole death reaction.** No despawn, no corpse, no
respawn, no death packet. Player vtable `+0x158` is a bare `return`.

The only respawn mechanic in the binary is the `respawn` console command, which
requires HP zero and the byte at `+0x8C` clear, restores a saved spawn point and
calls player vtable slots `+0xC8`, `+0x11C`, `+0x134` and `+0x13C`.

**Monster death is a separate, fully different path, and it does drop loot.**
`0x497750` (1461 bytes) is reached from the monster-tick and quest layer, not
from the damage function. It walks a 7-byte record list, builds a `0x200`-byte
item body and inserts it into the world through vtable `+0x154`.

### The boss fight

The boss is a single `Monster` (0x18C bytes, factory type 2) tagged at `+0x184`,
which is the id the quest layer matches against `quest + 0x14`. **There is no
per-part boss state on the server.**

An earlier note that the Pomesor has six body parts is wrong: those six slots
are six `HUDButton`s in the client's `ClientBlockPlacementManager`, labelled
`build_slopeout`, `build_slope`, `build_slopein` and `build_auto`. They are build
mode UI.

**The verdict is now proven, not just retracted.** `FUN_00497750`, the death
handler at vtable `+0x140`, contains no part loop of any kind. What it actually
iterates is three things: a **2-element** 7-byte loot table at `monster + 0xC6`
(magic byte `0x9A`), a **4-element** stack-local array of 7-byte spawn records at
`-0x38/-0x31/-0x2A/-0x23` handed to `FUN_004C59F0` as debris with a 300000-tick
lifetime — where the `rand() % 80` roll lands in the top 40 and **nothing spawns
at all** — and the single linked-list node at `+0x8`/`+0xC`, which exists so the
surviving neighbour can be notified. The only other multiplicity on the object is
a 10-entry ring of 12-byte position records at `+0x108`, a breadcrumb trail with
head `+0x180 = -1` that carries no state and no death path. So there is no
per-part HP, no per-part state and no per-part death event anywhere in the boss.

**The fight loop** is Monster vtable `+0xB8` = `0x4967E0`, and it is the single
driver of the fight: it advances the AI *and* posts the quest event. The byte at
`+0x186` is a 1-byte tick divider compared against `0x28` = 40, incremented only
for monsters whose `+0x184` quest tag is non-zero, reset to 0 when it reaches 40,
and the wrap is what posts `QuestEventMonsterTick`. Untagged monsters never touch
the byte and never post anything.

The event is posted through `FUN_004F6FC0`, which walks the active-quest list at
`world + 0x4A4`, matches the monster's tag against `quest + 0x14` on an unfinished
quest (`+0x21 == 0`), and calls the base advance. If no quest claims the monster,
the tick falls into a **despawn sweep** that scans all 64 player slots (world
`vt+0x60` is-live, `vt+0x5C` slot entity, entity `vt+0x5C` position) and would keep
the monster alive if any player were within 65536.0 squared units — 256².

**That survival check never succeeds.** The world object's vtable slot `+0x60` is a
hardcoded-zero stub: `FUN_0044D9B0` is `xor al,al; ret 8`, verified in raw bytes. So
the is-live call always returns 0, the distance comparison is unreachable, and a
quest-tagged monster whose quest advance fails is marked dead at the next 40-tick
divider wrap **regardless of player proximity**. The whole proximity computation is
dead code in this build. An earlier note here described it as functioning; that was
read from the decompiled structure without checking whether the callee does anything.

Two related stubs are worth knowing because they silence other documented behaviour:
world `vt+0x160` is the same zero-returning shape, so every manager-notify call
through it — including the one the projectile hit handler makes — is a no-op; and
world `vt+0x130`/`+0x134` are `__purecall`, so the zone sweep's slot-free notify
would crash if reached (it is guarded). The network server's own `vt+0x60` is real
and its connection-queue sweep works as designed — the stubs are on the *server*
object, not the network one.

On the normal path the tick runs `0x495530` (the state broadcast) and `0x48AEB0`
(the AI step), unless the byte at `+0x7F` is non-zero, in which case the
broadcast is suppressed and only that byte decrements — a 20-tick suppression the
broadcaster itself requests by writing `+0x7F = 0x14`. The boss's *own* tick is
separate: `FUN_004AEBD0` at vtable `+0xB8` runs the same shared physics mover and
then advances the phase timer below.

**Arena props** are 0x48-byte quest marker records written into a vector at
`quest + 0x7C` by `0x47B270` and `0x47B490`. A record carries a 32-byte name at
`+0x20`, a type byte at `+0x15`, flags at `+0x0A` and an entity link at `+0x0C`,
and writing one dirties `quest + 0x50`. `BossQuest` uses marker slots 0
(`0x85D`), 1 (`0x86D`), 8 (`"itemring1"`) and 0x10 (the boss).

**Event 2** comes from that 40-tick divider and makes `BossQuest` re-bind the
boss marker when it drifts more than 48 units. **Event 4** comes from `0x497750`,
the death path at vtable `+0x140`, and makes `BossQuest` spawn the next arena
entity.

**Death and rewards.** `0x497750` drops loot from the 7-byte record table at
`monster + 0xC6` (type `0x9A`) and rolls `rand() % 80` into four 7-byte
world-spawn records; the roll is bottom-heavy, with the top 40 (a 60% chance)
leaving all four records zero and spawning nothing. Each spawned record gets a
random heading, a velocity of 10.0 plus the boss's own, and a 300000-tick
lifetime through `FUN_004C59F0`. The quest payout is in `0x47A830`: the percent
comes from quest vtable `+0x2C` clamped to 1..100 (`BossQuest` returns 100), four
records at `quest + 0x8C` are handed to Player vtable `+0xCC` — which is a no-op
stub — and then four `0x4AC820` give-item calls run with a ground-drop fallback.

**Attributes.** `0x482E90` initialises an attribute table with 256 slots of
52 bytes, and **no slot is named anywhere in the binary**. The five
`attr*` strings — `attrsuffix`, `attrarmor`, `attrdamage`, `attrto`,
`attrfiredam` — belong to `0x4865B0`, the item-name formatter, not to the
table or any accessor, so they must not be read as slot names. The
`+0x3400` strings (`ston`, `wood`, `soft`, `meta`, `inde`, `fire`) name the
six material tiers at record offset `+0x0E`, which is a material, not an
attribute.

**Death and respawn.** The `respawn` command exists in the command
interpreter. No other respawn mechanic was found.

**Client-side.** The client dump contains **no handler** for `0xA2`, `0xA3`,
`0xAF`, `0xA9`, `0xB5` or `0xB7`. A search of those IDs plus their
negated-byte forms found only struct-field offsets and socket code. Either the
client uses a different ID scheme or those handlers were not exported by the
decompiler. **Client behaviour for the whole stat group is now verified**: all six handlers
exist behind the client dispatcher's `0x526B24` index, `0xA2` writes HP at entity `+0x5C`
(the client layout's `+4` shift of the server's `+0x58`), `0xB5` completes a quest, and `0xB7`
opens dialogue.

## Quests

Quest data reaches the client as packet `0xB7` (18 bytes) and as world events.
The command interpreter has `quest <id>`, `cancelquest`, `giveitems` and
`respawn`, and none of them has an admin check.

### There is no separate task system

Town dialogue assigns what earlier pages called a "job" or "task", and those are
**the same objects as quests**, proven three ways: the factory `0x47B840` builds
instances of exactly the six quest subclasses; every created object is inserted by
`FUN_004F6E10` into **`world + 0x4A4`**, the list the dialogue resolver, the event
fan-out and `cancelquest` all walk; and the fields both descriptions use (`+0x14`
id, `+0x21` finished, `+0x22` result) are the same fields. The manager's ≤8-slot
registry is only a *handle* on a quest plus per-slot cooldown bookkeeping.

| Type | Size | Constructor | Class | Dialogue tree |
|---|---|---|---|---|
| 0 | 0xC8 | `0x476500` | **MainQuest** | **none** — pure data, the story spine |
| 1 | 0xB0 | `0x4560F0` | DroppedItemsQuest | eight nodes |
| 2 | 0xB0 | `0x4791E0` | PatternQuest | two nodes |
| 3 | 0xD0 | `0x40F360` | BossQuest | four nodes plus terminals; one state dword preset to 1 |
| 4 | 0xC0 | `0x4BDAB0` | RockThrowQuest | five nodes |
| 5 | 0xB0 | `0x4464A0` | CreaturePatternQuest | several nodes |

Any other type returns NULL and the creator treats that as failure. Town dialogue
requests **only types 1, 3, 4 and 5**; type 0 is created solely by world init as the
spine quest with id 0, and type 2 only by other spawners or save-load. All six share
a base constructor `FUN_0047A550` planting `Quest::vftable` at `0x527688`, which lays
out the id at `+0x14`, the name buffer at `+0x60` (17 bytes), the spawned-object
vector at `+0x7C`/`+0x80`, the timer deadline at `+0x28`, and four reward-record
enable flags at `+0x8C`/`+0x93`/`+0x9A`/`+0xA1`.

### Completion has exactly two triggers

Only two functions in the image set the finished byte outside the serializer:

1. **`0x47A830`, the evaluator** — its terminal branch writes `+0x22` = the success
   bool and `+0x21` = 1.
2. **`0x47AD50`** — force-finish, reached only from `cancel-by-id`, i.e. the admin
   `cancelquest` command. It forces the result to 0.

There is no wall-clock timer and no per-quest thread. Progress is **event-driven**:
the global tick posts event types 0, 1 and 5, monster/block/object events post the
rest, and everything fans out through `FUN_004F6F60`, which walks `world + 0x4A4`
and evaluates every unfinished quest.

**The time limit is 300 global ticks.** On event type 0 only, the evaluator
increments the counter at `+0x78`; when it reaches 300 and the quest's id is
non-zero, the quest fails. The spine quest (id 0) is therefore exempt — it can never
time out.

When neither success nor fail results, the quest stays open: the attempt counter at
`+0x24` is stored, a retry deadline is set to `(vtable + 0x14 duration & 0xFFFF) *
1000` ms, and a scheduling hook runs.

### Rewards are paid during evaluation, not collection

This is the part an emulator most often gets wrong. On success the evaluator:

1. clamps a percent from quest vtable `+0x2C` to 1..100;
2. has the class fill **four 7-byte resolved reward records at `quest + 0x8C`**;
3. for each enabled record calls `0x4AC820`, which scans the player's **38 inventory
   slots of 7-byte records at `player + 0x1A1`** for a free or mergeable stack and
   adds via `0x4847D0`;
4. if the item cannot be carried, drops it into the world beside the player at
   `z + 0.1` through `0x4C58E0`;
5. notifies through world vtable `+0x134`;
6. clears the latch flags so the reward is one-shot.

Collection does none of this. `0x401250` (collect-all) and `0x4014C0` (collect-one)
require `+0x21`, clear `+0x20`, null the registry slot and call the manager's vtable
`+0xD0` with the result byte — and the quest object itself is **not freed**, it stays
in the world list as a finished husk until serialization prunes it. What `+0xD0` does
per manager:

| Manager | Slot `+0xD0` | Effect |
|---|---|---|
| TownManager | `0x4E7120` | on success, zeroes that member's assign-cooldown dword immediately, so it can be offered again at once; on failure, nothing |
| CrashSiteManager | `0x44D9E0` | a 3-byte empty stub — **result dropped** |
| World object | `0x4C29C0` | consumes the byte as a blueprint copy count, placing that many "Untitled" blueprints (item type `0x8F`) — the only real delivery semantics the result byte ever receives |

Collect-all is opened by the town tick, the crash-site tick and the wildlife-area
tick; collect-one runs from dialogue execute hooks through the peek-retire helper.

### The story spine

One quest object carries the world's narrative state: **`MainQuest`, factory type 0,
id 0**, 200 bytes, vtable `0x52726C`. It is created once during world/server
initialisation by `FUN_0047B840(0, 0, "")` and inserted through `FUN_004F6E10`, and
only if none already exists.

**Id 0 is structurally reserved.** The id allocator counts up from **1**, never
handing out zero, and `cancelquest` begins by rejecting id 0 — so the spine quest can
never be cancelled, and the 300-tick timeout cannot touch it either (that timeout only
applies to non-zero ids).

Every consumer resolves it the same way: `FUN_004F70D0` walks `world + 0x4A4` for the
unfinished quest whose id matches, and **all thirteen call sites pass id 0** — each is
preceded by `xor esi, esi` in the machine code. There is no parameterisation, and
nothing about it is per-player. Dialogue availability, town routing, the crash-site
tree and the town tick all read this one dword.

The field is `quest + 0x24`, and it has **exactly one writer**: `+0x24 = local` in
`FUN_0047A830`, executed only when the per-class advance handler returns non-zero. No
packet, item or block handler writes it directly — those reach the counter only by
posting quest events.

```
world tick / player action / damage / death / block place / object pickup
   -> post a QuestEvent (nine types)
   -> FUN_004C5C30 -> FUN_004F6F60 (walk world+0x4A4, skip finished)
   -> FUN_0047A830:  local = stage + 1
                     vt+0x28 = FUN_00476780(quest, &local, event, &result, &timeout)
                     handler returns 0 -> clear +0x50, return, NO advance
                     otherwise        -> +0x24 = local, re-arm timer
```

So advancement is **+1 per accepted quest event**. Two literal exceptions exist — the
only direct stage writes anywhere in the image — and both are position gates that jump
the stage regardless of events:

| Jump | Condition |
|---|---|
| stage → **7** | inside ±320 / ±256 of the tracked point at `+0xBC`/`+0xC0` |
| stage → **10** | inside a tighter ±172 / ±108 box |

The legal domain is **0..18**: the save codec rejects anything above `0x12`, and value
18 is allowed by the bound but has no `switch` case, so it is reachable and inert. Values
19 and 20 are never produced intentionally.

| Stage | What the code does there |
|---|---|
| 0 | constructor default; start state |
| 1 | shares a switch arm with 3 |
| 2 | consumes item type `0x03` sub `0x2E`; **the only stage where the edge-detector `vt+0x1C` returns false**; availability `==2` opens node 4 |
| 3 | shares an arm with 1; availability and execute `==3` open node `0xd` |
| 4 | spawns named `"raz"` / `"campsite"` |
| 5 | spawns `"stonestruc"` (world ids `0x855`/`0x857`) |
| 6 | searches chunk cells for pattern byte `0x2D` |
| 7 | forced-jump target; position gate ±320/±256 |
| 8, 9 | handled, no spawn recorded |
| 10 | forced-jump target; tighter gate ±172/±108; uses `+0xAC`/`+0xB4` floats with squared distance 256 |
| 11 | execute case 2 acts here; town routing `>11` opens node 13 |
| 12 | execute case 3 acts here; `>12` opens node 19 |
| 13 | `>13` opens node 22 |
| 14 | **availability `==14`**; consumes item type **`0x8C`**, spawns the thing named `"cellar"` (world id `0x862`); event 7 compares squared distance against 2145.0 (≈46.3 units) |
| 15 | **availability `==15`**; gates on squared distance 144.0 (12 units) from `(+0xAC,+0xB4)`, captures a target point into those fields, sets `+0xA9 = 1` |
| 16 | spawns `"labyrinth"` (`0x861`); on `WorldUpdate` requires the block cell `(c*0x40+0x20)` within squared 6400 (80 units), then scans for an entity with `(+0x22 & 1) != 0` |
| 17 | same spawn as 16 behind the `vt+0x1C` gate; the town tick flips its greeting pool above this |
| 18 | reachable, inert — no switch case |

Stages 11, 12 and 13 advance through the default +1 plus the dialogue re-arm at execute
cases 2 and 3, which latch `+0x2C`, clear `+0x30`/`+0x34` and set `+0x50`.

Two things worth stating plainly rather than dressing up:

- **Two dialogue trees read the same dword with different numbers.** The town tree keys
  on 11..18 while the crash-site tree keys on 2..4. Both resolve the same id-0 object,
  so they are readings of one counter by two trees — not separate counters.
- **The narrative mapping is only partly proven.** The labyrinth beats line up with the
  dialogue tree (stage 14 consuming `0x8C` and spawning the cellar, stage 15 demanding
  proximity, 16/17 spawning the labyrinth), but mapping the story's items — lit stick,
  paper, combination note — onto item type bytes is *not* established. Only `0x8C` at
  stage 14 and `0x03`/`0x2E` at stage 2 are proven consumption. Do not invent the rest.

The counter survives save and load because it lives inside the per-class state blob
written and read by vtable `+0x24` (`0x47AE90`, shared by `Quest::vftable` and
`MainQuest::vftable`).

### What survives a restart

Partially — and the gaps are specific enough to matter.

Stored per quest: the id at `+0x14`, the two constructor dwords `+0x18`/`+0x1C`, the
**stage counter `+0x24`**, the deadline `+0x28`, the four latch bytes `+0x2C..+0x2F`, the
name, and the spawned-object vector contents. Each subclass prepends its own fields and
chains into the shared base, which adds 45 bytes per tracked object.

Lost:

| Field | Why |
|---|---|
| `+0x20` timed/armed flag | never written by the loader. It *reads* the field to decide whether to re-arm the deadline, then leaves whatever the constructor put there — a class constant, not the pre-shutdown value |
| `+0x21` finished, `+0x22` result | never written. Completion is expressed by **omission**: finished quests are excluded from the saved list entirely, so a reloaded world has no memory they existed |
| `+0x30..+0x4F` four `{int,int}` pairs | reset to the constructor's `(-1,-1)` sentinels — these are the dialogue re-arm latches used by stages 11–13 |
| `+0x50` predicate-flip bit | always 0 after load |
| `+0x78` timeout counter | not stored, so **every reloaded quest gets a fresh 300-evaluation budget** — the time limit effectively resets on restart |
| reward-record enable flags | always 0; harmless, since rewards are paid during evaluation rather than collection |
| name bytes `+0x70..+0x73` | only 16 of 17 buffer bytes are stored and `+0x70` is force-zeroed, so names up to 15 characters round-trip exactly |
| **MainQuest `+0xA8..+0xC7`** | MainQuest uses the base blob with no private prefix, so none of its own state is stored: the stage-10 target floats, the done flag, and the tracked point behind the ±320/±256 and ±172/±108 position gates all return to constructor defaults |
| RockThrowQuest `+0xA8..+0xB1` | only `+0xB2..+0xB6` are stored, so a reloaded rock-throw quest loses its target id list while keeping its hit counter |

World-level too: the completion bits at `world + 0x4D0 + (id>>5)*4` and `world + 0x8D0 +
id*4` appear nowhere in the container payload map, so they are not persisted either.

**Net effect:** a restarted world keeps its narrative *stage* but loses spatial gating and
completion history. A player mid-way through a proximity-gated beat finds the gate coordinates
back at their constructor values.

One correction carried forward: an earlier note here said the save loader stamps `+0x20 = 1`
on loaded quests. No such store exists in the loader — it reads the field and writes nothing.

**`0x47A830` is the quest advance function.** It contains **no per-class
switch**. Everything class-specific is delegated to one virtual call,
`vtable +0x28` on the quest object, which is the per-class advance predicate. The
rest is generic bookkeeping: a reward percent clamped to 1..100, four
7-byte reward records written through the player's `vtable +0xCC`, four
`0x4AC820` calls, a free of the `+0x1F` slot entries, and the clearing of the
completion bit at `world+0x4D0 + (id>>5)*4` and `world+0x8D0 + id*4`. The
name gate is `0x47A800`, matching at most 16 bytes at quest `+0x60`.

**Who emits `0xB7`.** Exactly one call site exists, in the server dump,
through owner vtable slot `+0x164` inside `0x4014C0`. That function requires
**Who emits `0xB7`.** `0xB7` is the **dialogue** packet, not a quest packet — an
earlier note here filed it under quests, which was a misfiling. Its builder is
world vtable slot `+0x164` = `0x4A2630`, called by the conversation emitter
`0x4016B0`. It carries a node id at bytes 4 to 5, an available-reply bitmask at
byte 6, and four reply value words at bytes 10 to 17. The full dialogue system is
documented in [`dialogue.md`](dialogue.md).

### The quest event taxonomy

The event object's virtual type query returns ids 0 through 8, and every rule in
the table below is written against these:

| Id | Event | Emitted by |
|---|---|---|
| 0 | Tick | the global tick |
| 1 | PlayerTick | the per-player tick |
| 2 | MonsterTick | a monster's presence or AI tick |
| 3 | MonsterDamage | a player damaging a monster |
| 4 | MonsterDied | a monster dying |
| 5 | WorldUpdate | a world tick |
| 6 | PlacedBlocks | a player placing a block |
| 7 | CapturedPatternFrame | a pattern frame being captured |
| 8 | PlayerCaughtObject | a player catching an object |

Item combination (`0xA4`) and item use (`0xA1`) emit no quest event at all.

**BossQuest's two events are now named.** Event 2 is the boss *present* tick: the
id read at `monster + 0x184` must equal the id stored at `quest + 0x14`, and the
boss's coordinates are tracked with a squared-distance gate of 2304. Event 4 is
the boss *died* path, matched on the same id plus controller coordinates against
the cached boss.

**CreaturePatternQuest's log is the player's inventory.** The 56-entry 7-byte
buffer at `player + 0x97` — the same 56 slot records the save file stores — is a
rolling buffer the quest reads, and the markers `0x97` and `0x98` are
crafted-item type bytes produced by the recipe function `0x484F80`. Entries are
consumed and rotated by `0x4AC760` and `0x4AC6E0`. So that quest is checking what
the player has crafted, not what has happened in the world.

### The six quest classes

Each overrides `vtable +0x28`. All of them take an event object with a virtual
type query and run their progress counters through the quest's own
`vtable +0x1C`.

| Class | Vtable | `+0x28` | Size | Rule |
|---|---|---|---|---|
| `BossQuest` | `0x526408` | `0x40FE80` | 2859 | mode-keyed boss-fight state machine on events 2 (boss present, id at `monster+0x184` matched against `this+0x14`, 2304² arena gate) and 4 (boss died); spawns arena props, tracks `this+0x2C` against the `+0x1C(0)` count, keeps a done flag at `this+0xC5`; on completion writes `*param_4 = 1` and clears `0xC5` |
| `CreaturePatternQuest` | `0x526894` | `0x4475F0` | 516 | on event type 1 compares required count `this+0x2D` against `+0x1C(1)` and sets `*param_3 = 1` when reached; otherwise scans the player's inventory records for crafted types `0x97` and `0x98` |
| `DroppedItemsQuest` | `0x526EB4` | `0x456410` | 539 | on event type 0 completes when `this+0x28 == 0` or the done flag `this+0xA9` is set; until then mirrors a dropped item's position at `this+0x7C/+0x80` until it is collected |
| `MainQuest` | `0x52726C` | `0x476780` | 7468 | ten-stage state machine on the stage byte `this+0x24`; spawns and removes named NPCs and structures (`campsite`, `stranger`, `raz`, `stonestruc`, `town`, `itemring1`), with distance gates of 1024.0, 144.0 and 36.0 squared |
| `PatternQuest` | `0x527414` | `0x479340` | 5 | **trivial: `return 0;`** — no rule of its own, an always-not-complete stub |
| `RockThrowQuest` | `0x52A8E4` | `0x4BE040` | 1630 | counts hits on event type 8: requires mode `this+0x24 == 2` and projectile type `0x2C`, matches against the id list at `this+0xA8`, clamps the hit counter `this+0xB4` to the `+0x1C(1)` required count, and completes on the check event when armed |

The base `Quest` vtable is at `0x527688`, and its `+0x28` slot is the shared
base the six override. `PatternQuest` being a 5-byte `return 0` means its
progress is driven entirely by the base machinery, not by its own rule.

The 45-byte records in the player save are a candidate quest-flag store, but
nothing labels them that way — see [`saves.md`](saves.md) for why the
`0x199` theory is now disfavoured.

## Attribute names

The four candidate functions that might name an attribute slot were all read,
and **none of them maps a slot index to a name string**:

- `0x46B790` is a *name builder*: `sprintf("%s_%c%u", base, twoLetterTable[param_2], param_3 % n + 1)`. It builds generated names, it does not look a slot up.
- `0x46B5A0` is pure integer scaling off fields at `+0x28`..`+0x34`. No strings.
- `0x46B600` does a hash lookup into a name table at `unaff_EDI+8` and formats `"%d %s"` or `"%d%% %s"`. Generic, not tied to the 256-slot table.
- `0x485B20` maps a packed type byte to one of eleven per-type record tables and returns a record pointer. Indexed data, not a name.

So the 256 attribute slots are unnamed in this binary, full stop. The naming,
if a replacement server needs it, has to come from `strings.xml` or from the
client.

## `0xA1`

The handler `0x4C45B0` takes two arguments. The first word is **completely
unused**; only the second byte is passed to the player's `vtable +0x160`,
the held-item getter. So the `0xA1` argument word is dead code in the
decompiled handler.

## Console commands

Chat text arrives on packet `0x87` and goes through the tokenizer `0x4A6290`,
then the interpreter `0x49D570`. **The tokenizer splits on space only.** Quotes
are stripped everywhere, there are 8 argument slots of 128 bytes each, an
over-long word spills into further argument slots, an unterminated quote
discards that argument, and garbage after a closing quote **drops the whole
command silently**.

The admin gate is `0x49E020`, which is owner vtable slot `+0x16C` and returns
`slot == -1`. Only the stdin console path passes −1, so **no in-game player can
ever pass it** — with one exception noted under `giveitems`.

Everything `0x49D570` does not handle falls through to the extended interpreter
`0x4BFCE0` at a single call site.

| Command | Gate | Effect |
|---|---|---|
| `nopassword` | console | clears the password flag, prints a message |
| `password <pw>` | console | stores up to 20 characters, sets the flag |
| `visiblelan 0\|1` | console | writes the LAN flag |
| `kick <name>` | console | finds the player case-insensitively, sends a 2-byte kick, runs player-left, prints a message |
| `say <text>` | **ungated** | prefixes `Server: ` from the console or `%s: ` from a player and broadcasts |
| `listplayers` | console | lists the connected names |
| `save` | console and world | calls `0x4EF480` and logs; the log format string was not recovered |
| `exit`, `quit`, `stop`, `shutdown` | console | four distinct strings sharing one handler that does nothing when not console |
| `threaddebug` | console | |
| `blueprint <name>`, `blueprint erase` | any slot | |
| `pattern <name>` | any slot | |
| `nav add <name>`, `nav remove <n>` | any slot | `nav add` stores a 32-byte name plus the player position in the 64-entry waypoint list at `player + 0x2FC`; `nav remove` zeroes one record. See [`saves.md`](saves.md) |
| `quest <id>`, `quest none`, `cancelquest` | any slot | |
| `giveitems` | **name whitelist** | takes no arguments |
| `respawn` | any slot | |
| `warp <name> <target>` | any slot | see below |

**A `move` command does not exist.** An earlier table listed one; there are zero
`"move"` literals anywhere in the dump, so that row was wrong.

### `giveitems`

Takes no arguments and admits the names `Blubbll`, `Admin` and the empty string
from chat — which is the one way an in-game player can reach a gated path. It
grants five fixed items of type `0x03` with subtypes `0x1D` through `0x21`, then
syncs the inventory.

### `warp`

`warp <name> <target>` queries a radius of **16.0** — a constant at
`0x52B5B4`, verified — streams the entities within range through the cell
enumerator, and selects the **farthest** entity whose byte at `+0x1D` equals 2.

The maximum-selection is proven at machine-code level rather than read off the
decompiler: the `fcomp`, `test ah,5` and `jp` instructions decode as a max, not
an artifact. It then **renames that entity** to `<target>` through
`0x47A530` writing at `best + 0x24`, and registers or refreshes a 0x48-byte
named-destination record in the world list at `world + 0x4C0` via `0x4EEE80`.

So `warp` does not move the player. It picks a distant entity, renames it to the
requested name, and records it as a destination. The `/2 +` operands that looked
like distances in an earlier reading are extent outputs of the entity's
`vtable + 0xC0`, not distances at all.

`save`, `exit`, `quit`, `stop`, `threaddebug`, `blueprint`, `pattern`, the nav
commands, quest, giveitems, respawn, warp and the move command are all handled
by a second interpreter at `0x4BFCE0`. They require only a valid slot, so any
player can run them.

## What is not implemented server-side

- No creature AI: no wandering, pathing or chasing. Creatures are placed once
  at a waypoint and then only follow the physics tick, gravity, wall
  collision, an inert anchor pull and net-commanded moves. See
  [`entities.md`](entities.md) under "Creature behaviour".
- No combat state machine beyond the stat bitfield.
- Player death has no despawn, no corpse and no respawn — see "Death" above.
- No crafting table: the `0xA4` combination is a fixed two-slot recipe
  dispatcher, and the blueprint system is a geometry store, not a recipe list.