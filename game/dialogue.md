# NPC dialogue and the town system

Dialogue is one shared system. A `Conversation` object holds a chain of 30-byte
node records, a single emitter walks that chain and sends packet `0xB7`, and a
reply from the client advances the walk. Everything below was read from the
server binary.

## The Conversation object

Constructor `0x43BB10` (44 bytes). **Conversation vtable is at `0x526748`**, read
straight from the constructor bytes (`mov [esi], 0x526748`). It has only **three
vtable slots**:

| Slot | Function | Role |
|---|---|---|
| `+0x00` | `0x43BB10` | deleting destructor |
| `+0x04` | `0x43BB60` (`return 1`) | "execute this entry" — default always OK |
| `+0x08` | `0x410B30` (`return 1`) | "is this reply available" — default always OK |

Layout: `+0x00` vtable, then `+0x04`/`+0x08`/`+0x0C` are a `std::vector` of
conversation entries with a **stride of 0x1E (30 bytes)**.

### The entry record

Built by the set-entry function `0x43BB70`:

| Offset | Size | Field |
|---|---|---|
| `+0` | 2 | node id — the word sent to the client in packet `0xB7` bytes 4 to 5 |
| `+2` | 1 | reply count, 0 to 4 |
| `+3` | 1 | action byte, passed to vtable `+0x04` when auto-chaining |
| `+4` | 1 | flags: bit 0 = auto-chain, bit 1 = single-reply mode |
| `+6` + i*6, i = 0..3 | 6 each | the four replies |

Each reply is 6 bytes:

| Reply offset | Size | Field |
|---|---|---|
| `+0` | 2 | value — the choice's id, sent in packet bytes 10 to 17 |
| `+2` | 2 | next node index, written into the caller's node index when this reply is picked |
| `+4` | 1 | gate argument, passed to vtable `+0x08` |
| `+5` | 1 | gate flags — see the bit table below |

**The gate-flag bits, corrected.** An earlier version of this page numbered them
off by one and invented a persisted "already chosen" state. The predicates are:

| Helper | Mask | Real meaning |
|---|---|---|
| `0x44E6D0` | `& 1` | **bit 0 — enabled / valid choice** |
| `0x44E6B0` | `& 2` | **bit 1 — ask the availability hook (`+0x08`)** |
| `0x44E6F0` | `& 4` | **bit 2 — "special" annotation flag** |

There is no "already chosen" predicate anywhere in the image, and there is no
fourth bit. Gate flags are written once at build time by the tree constructors and
**never mutated**: exhaustive search finds exactly five readers of a reply gate byte
(the chooser's inline bit-0 test, the three predicates, and one unrelated string
copy), and the entry vector is reached through a get-entry helper with a single
caller — the emitter. No per-player or per-NPC "taken" storage exists.

Vector helpers: push `0x43BD10`, grow `0x43BD80`, clear `0x43BE00`, reserve
`0x43BE50`, get entry `0x43BCE0`.

**What the emitter sends — packet `0xB7`**

This byte map has now been verified from **both** sides: the server emitter's bitmask construction
and the client handler's consumption agree on every field.

The emitter builds **three parallel bitmasks over the four reply slots**, and they
go out on consecutive bytes:

| Byte | Content |
|---|---|
| `[0]` | `0xB7` |
| `[1]` | uninitialized stack — nothing ever writes it |
| `[2..3]` | connection sequence word |
| `[4..5]` | node id |
| `[6]` | offered-reply mask (availability: index < count AND (bit 1 clear OR hook ≠ 0)) |
| `[7]` | gate bit 0 "enabled" mask |
| `[8]` | gate bit 2 "special" mask |
| `[9]` | uninitialized stack |
| `[10..17]` | the four reply **value** words — next-node indices are not sent |

In single-reply mode (entry flags bit 1) the masks collapse to scalars: `[7]` and
`[8]` become 0/1 for reply 0, and `[6]` stays 0.

So bit 2 is a **static per-reply output flag**: when the emitter offers that reply
it sets the reply's index in a third bitmask destined for byte `[8]`. Server-side it
changes no control flow — availability is decided solely by bit 1 plus the hook,
selection solely by bit 0. It is also never set alone; every observed use ORs it
onto bit 0, and it appears in none of the 28 CrashSite entries. In the town tree
only two replies carry it: `0x51` "Let's trade." (gate `0x07`) and `0x72` "Follow
me." (gate `0x05`) — which are exactly the two that trigger execute-hook actions 5
and 7. What the client renders differently cannot be answered from server code.

## The emitter

`0x4016B0` (601 bytes) walks the entry chain from the caller's current index, at
most 16 tries. While an entry's flag bit 0 is set it calls
`conversation->vtable[+0x04](player, conversation, entry[+3], &index, &state, extra)`;
a zero return aborts and an unchanged index plus state stops the walk. It then
emits the final node.

**Packet `0xB7` is the dialogue packet.** Its builder is world vtable `+0x164`
= `0x4A2630` (395 bytes, 18 bytes, reliable):

```
[0]      0xB7
[2..3]   connection sequence
[4..5]   node id
[6]      available-reply bitmask
[10..17] the four reply value words
```

Bytes 1 and 9 are never written. An earlier note in `combat.md` filed `0xB7`
under quests; that was a misfiling — it is the dialogue packet.

Reply enumeration: when an entry's bit 1 is clear, up to four replies are
tested. A reply is available when its gate bit 1 is clear, **or** when
`conversation->vtable[+0x08](player, conversation, replyGateArg)` returns
non-zero. Available replies set a bit in the mask, and all four value words go
into the packet's trailing dwords. Single-reply mode uses reply 0's value word.

Choosing a reply is `0x401910` (234 bytes): it validates the chosen index against
the reply count and gate bit 0, optionally through vtable `+0x08`, then writes
the reply's next-node word into the caller's node index and returns 1.

Target resolution is `0x4015E0` (200 bytes). With a zero second argument it
returns `caller + 0x10`, the owner's nested Conversation. Otherwise it walks a
kind table — a `u8` count at `+8` and a pointer array at `+0xC`, plus a parallel
list of 8-byte `{kind, pointer}` records at `+0x24` — and returns the
conversation of the entry whose paired object matches.

## The TownManager

Allocated by `0x4E4BB0` (258 bytes), taking the id from `server + 0x1588`,
allocating **0x248 bytes**, constructor `0x4E4CF0` (4244 bytes). The pattern
emitter inserts it at cell `origin + 4, origin + 4` through world vtable
`+0x154`.

**TownManager vtable is at `0x52B0A4`**, with 53 slots. It **derives from
Conversation**: the constructor first plants the Conversation vtable at `+0x10`,
then overwrites both `+0` and `+0x10` with the TownManager vtable. It overrides
the two conversation callbacks with `0x4E62A0` (execution) and `0x4E6860`
(availability) — both decoded below. An earlier pass reported these as
`0x4E4CC0` and `0x401C30` with constant return values; that was wrong, and the
"replies with gate bit 1 are never available" conclusion it produced is wrong
with it.

| Offset | Field |
|---|---|
| `+0x04` | `u16` id |
| `+0x08`, `+0x0C` | pair-table **count** and **array pointer**: each array entry is a pointer to an 8-byte `{ptrA, ptrB}` record, one side being the manager. Sized by the world add-entity path, not the constructor |
| `+0x10` | nested Conversation with **36 hardcoded entries** — the labyrinth/quest dialogue |
| `+0x24`..`+0x2C` | vector of **≤8 quest handles** (8-byte records: kind byte at `+0`, quest pointer at `+4..+7`). The payloads are quest objects, not NPCs and not a separate task type — see [`combat.md`](combat.md) "There is no separate task system" |
| `+0x40`..`+0x1B8` | **8 NPC name slots, 0x30 bytes each** |
| `+0x1C0` | the 0x30-byte town name |
| `+0x1F0`..`+0x20C` | **per-member job cooldown dwords**, decremented every tick by the town tick `0x4E6910`; case 6 requires one to be zero before assigning a job |
| `+0x210`..`+0x220` | the town bounds box: X and Y extents plus a layer word |
| `+0x228`..`+0x230` | town centre |
| `+0x234` | busy flag set by execute-hook case 1 (**hook frame**: the hooks' `this` is the Conversation sub-object at `town+0x10`, so hook-relative `+0x224` is town-relative `+0x234`) |
| `+0x3C` | a refcounted 0x200-byte side object |
| `+0x238`..`+0x244` | four derived coordinates from the pattern |

**The registry is not an NPC list.** Exhaustive search for writes into the record
vector returns exactly four writers and no others: `0x401120` (save-load, matching
a 16-bit id against the world entity list), `0x401380` (create, storing a freshly
built task into a free slot), `0x401250` (collect-all) and `0x4014C0` (collect-one).
**No code anywhere writes the record's kind byte or grows the vector** — the stride-8
element type has no push-back counterpart, since the conversation helpers are hard-coded
to stride `0x1E`. So the eight records and their kind values are established outside the
structured paths, by the save/entity loader writing raw records; the runtime system only
fills and empties them. The pair-table skeleton at `+0x08`/`+0x0C` is likewise sized by
the world add-entity path `0x4C2480` calling `FUN_004A5EB0` with a count taken from the
object's own vtable slot `+0x20` — the constructor provably zeroes all three fields.

What *does* distinguish "slot 0" from "slots 1–7" is the **vector index** returned by
`0x4012D0`, which walks the registry, resolves each record's kind through the pair
array, keeps the side that is not the manager (rejecting one whose `+7` "gone from
play" flag is set, written by `FUN_004A5E40`), and on a match with the talking NPC
writes its index. Index 0 is the quest-giver/tradesman; 1–7 are the rest.

**Names are picked by `0x4E7140`**, the same function that fills the local-name
slots. It reads the locale strings `"local"` for the town name at `+0x1C0` and
`"name1"`..`"name8"` for the eight slots at `+0x40`. Exactly one name fills all
eight slots; 2 to 8 draws a random index per slot; more than 8 draws 8 distinct
names. The emitter passes the pattern's MT19937 state buffer as the RNG, which is
why that seed turned out to be consumed after all.

The town emits nothing by itself. All dialogue output is the shared emitter's
packet `0xB7`, and because the town's node-execution hook is a scripted router
rather than a constant-true stub, a town node is a live dialogue step.

### What the values mean

**The node id and the reply values are `dialogue<N>` string ids in `strings.xml`.**
`dialogueN` is the only numbered string family spanning ids 3 to 130 — items are
`item*`/`arrow*`/`pomesor*`, quests are `quest*`/`questfind*`, HUD labels are
`hud*` — so no item or block-record interpretation applies. The node id is the
NPC's line and the value is the player's reply line, sharing one interleaved id
space from `0x37` to `0x82`.

The 36 entries are the **"bearded stranger" labyrinth quest**, not a shop:

- nodes `0x39`-`0x65` = the stranger's labyrinth exposition (`dialogue55` "There is an old
  labyrinth below the town…")
- nodes `0x69`-`0x6E` = the five greeting variants ("Don't sneak up on me like that!",
  "Hello there.", "Greetings.", "Good day.", "Nice night we're having, isn't it?")
- nodes `0x70`/`0x71` = the town-job refusals ("I have everything under control…",
  "Thank you, but someone is already helping me out.")
- nodes `0x73`, `0x81`, `0x82` = the sick NPC pair ("I'll wait here.", "I don't feel so
  great.", "Feel better soon.")

The only trade-related line in the whole tree is `0x51` (`dialogue81`, "Let's
trade.") and it is a gated terminal action, not a shop menu.

### The two hooks replace the base defaults

Base Conversation is `+0x04 → return 1` (always execute) and `+0x08 → return 1`
(every reply always visible). The town overrides both, on the Conversation
sub-object at `town + 0x10` (vtable `0x52B17C`), with `this - 0x10` recovering the
TownManager.

**`0x4E6860` — availability.** A four-state switch on the reply's gate argument;
everything else returns 0, i.e. hidden. Only **4 of ~40** replies are conditional:

| Gate arg | Condition | Reply |
|---|---|---|
| 0 | the spine quest's stage counter (`quest + 0x24`) **== 14** | `0x66` "How can I note down the combination?" |
| 1 | same int **== 15** | `0x69` "About that, where is the labyrinth entrance?" |
| 2 | registry index returned by `0x4012D0` **== 0** | `0x51` "Let's trade." |
| 3 | same index **!= 0** | `0x6F` "Is there anything I can help you with?" |

So town menu entries *are* gated, but sparingly — index 0 is the quest-giver/tradesman
and 1–7 are townsfolk, which is how the same reply list serves both.

**What the "stage counter" actually is.** An earlier version of this page called `+0x24`
a player-state field. It is not. Both hooks resolve an object through `0x4F70D0`,
which walks the active-quest list at `world + 0x4A4` and returns the unfinished quest
whose 16-bit id at `+0x14` matches — and the value passed is **0**, so it always returns
the single **spine quest** (`MainQuest`, type 0, created by world init and never
id-minted). There is exactly one per world, it is not per-player, and it is not the
Player entity. Every dialogue gate that "routes on the counter" reads that one dword.
See [`combat.md`](combat.md) for the quest system these objects belong to.

**`0x4E62A0` — execution.** An 8-case dispatcher on the entry's action byte that
rewrites `*nodeIndex` and performs side effects, returning 0 only when the NPC
cannot be resolved:

| Case | Effect |
|---|---|
| 0 | route by registry index: **0** → #9 if the town busy flag (`town+0x234`) is set, else the spine quest's stage counter 12 → #13, 13 → #19, 14-17 → #22, ≤11 → #0; **≠0** → the townsfolk branch. Shared tail: waiting player → #34, hurt player → #35, then `FUN_004E7810` → #26 if the NPC is not facing the player, else a random greeting #27-#30 |
| 1 | set the town busy flag at `town + 0x234` (hook-relative `+0x224`) |
| 2, 3 | transitions on the spine quest: if its stage counter `+0x24` is 11 or 12, toggle the bool at `+0x2C`, clear `+0x30`/`+0x34`, and set `+0x50 = 1` |
| 4 | placement check plus a player sound, `*extra = 6`. Note it does **not** call `FUN_004E7810` — that function has exactly one call site in the image, in case 0's tail |
| 5 | `FUN_00401A00` end-of-conversation cleanup including the 30-item inventory sync — **this is where "Let's trade." opens the trade UI** |
| 6 | town job: require registry index ≤ 7, refuse if `FUN_00401490` reports a task already pending, require the per-member cooldown dword (`town+0x1F0 + slot*4`) to be zero, pick a type from `rand() & 0x80000003` normalised to 0..3 mapped to **types 1, 3, 4, 5**, build it through `FUN_00401380`, and set the cooldown to **600** |
| 7 | `FUN_00497440` — the "Follow me." close-out: parks the NPC in follow/wait mode (`+0x7E = 4`, `+0x7F = 0x14`, copies `+0x88/+0x8C/+0x90`), which is precisely the state case 0 later detects for "I'll wait here." |

CrashSiteManager's hook (`0x441310`, 5 actions) is the same design with fewer steps.

### The five helpers, resolved

Previously inferred from call sites only; all five bodies are now read:

| Function | Actual behaviour |
|---|---|
| `0x47A800` | A pure predicate: fail if its first operand is null, succeed immediately if `vtable+0x10` says so, otherwise compare up to **16 bytes** of `obj+0x60` against a blob, succeeding on a full/prefix match or at a NUL. In case 0 it follows the world's "get name string" vcall — success routes to node #1, the beard menu |
| `0x401490` | Peek/retire the task in a slot: retires it only if its `+0x21` finished flag is set, then returns whatever is left. So a non-zero return means **an unfinished task occupies the slot** — case 6 uses that to print "someone is already helping me out" |
| `0x401380` | Mint a numbered job: validate the slot exists and is free, validate the target, mint a fresh short id, fetch the target's name string, build the task via factory `0x47B840(type, id, name)`, stamp `target+0x368/+0x36A` with the id, store into the registry slot |
| `0x497440` | Follow/wait parking, gated behind `vtable+0x12C`; installs the state case 0 recognises |
| `0x4E7810` | **Shortest angular difference in radians, not a distance.** Folds two headings into `[0, π]`. Its single call site compares against **2.9670596 rad ≈ 170°**: above that, the townsman is not looking at the player and the line is "Don't sneak up on me like that!" |

That last one corrects an earlier note here which described the #26 branch as a
distance-to-town-centre test. There is no distance computation involved.

### The 36 town entries

Exactly 36 entries, vector indices `0` to `0x23`, each a 30-byte record
`{node u16, reply count u8, action u8, flags u8, then four 6-byte replies
{value u16, next index u16, gate arg u8, gate flags u8}}`. The reply slots are
re-zeroed before every entry, and Ghidra's `CONCAT22` reads carry over from a
word-wise store: where a store fills only one half, the other half is a runtime
zero, not a decompiler artefact.

| # | Node | Replies | Action | Flags |
|---|---|---|---|---|
| 0 | `0x39` | 3 | — | auto-chain |
| 1 | `0x3C` | 3 | — | — |
| 2 | `0x40` | 1 | — | — |
| 3 | `0x42` | 1 (value 0) | — | single-reply |
| 4 | `0x43` | 1 (value 0) | — | single-reply |
| 5 | `0x44` | 3 | — | — |
| 6 | `0x48` | 1 (value 0) | — | single-reply |
| 7 | `0x49` | 2 | — | — |
| 8 | `0x4C` | 3 | — | — |
| 9 | `0x50` | 3 | **1** | auto-chain |
| 10 | `0x52` | 2 | — | — |
| 11 | `0x55` | 3 | — | — |
| 12 | `0x56` | 1 | — | — |
| 13 | `0x5A` | 3 | **2** | auto-chain |
| 14 | `0x5E` | 2 | — | — |
| 15 | `0x5F` | 1 | — | — |
| 16 | `0x60` | 1 | — | — |
| 17 | `0x5F` | 1 (value 0) | — | single-reply |
| 18 | `0x60` | 1 (value 0) | — | single-reply |
| 19 | `0x61` | 1 | **3** | auto-chain |
| 20 | `0x63` | 1 (value 0) | — | single-reply |
| 21 | `0x64` | 0 | — | terminal |
| 22 | `0x65` | 3 | — | — |
| 23 | `0x68` | 0 | — | terminal |
| 24 | `0x37` | 0 | **4** | pure action |
| 25 | `0xFFFF` | 0 | **5** | terminal action |
| 26 | `0x6A` | 3 | — | — |
| 27 | `0x6B` | 3 | — | — |
| 28 | `0x6C` | 3 | — | — |
| 29 | `0x6D` | 3 | — | — |
| 30 | `0x6E` | 3 | — | — |
| 31 | `0x70` | 0 | **6** | pure action |
| 32 | `0x71` | 0 | — | terminal |
| 33 | `0xFFFF` | 0 | **7** | terminal action |
| 34 | `0x73` | 0 | — | terminal |
| 35 | `0x81` | 2 | — | — |

What the tree says:

- **Root** is index 0, node `0x39`. Reply `0x3B` opens submenu `0x3C`; reply value
  `3` goes to `0x40`.
- **Action nodes** carry action bytes **1 to 7** at indices 9, 13, 19, 24, 25, 31
  and 33 — every one of them with flags bit 0, so the emitter invokes the town
  execute hook `0x4E62A0` with that byte. Indices 24 (`0x37`) and 33 (`0xFFFF`)
  are pure action nodes with zero replies. The town runs **7** scripted steps,
  where CrashSiteManager runs 5.
- **`0xFFFF` terminal nodes** appear twice, at indices 25 and 33 — the
  "conversation over" id.
- **Single-reply nodes** (flags bit 1: `0x42`, `0x43`, `0x48`, `0x5F`, `0x60`,
  `0x63`) all carry value word **0** and only a next index — label-less
  "chain to the next menu" nodes, the same shape CrashSiteManager uses.
- **Duplicate node ids**: `0x5F` and `0x60` each appear twice (indices 15/17 and
  16/18) with different flags. The emitter walks by index, so these are two
  different nodes that merely share the id word shown to the client.
- **Gated replies** (gate flag bit 1, so the availability hook `0x4E6860` decides):
  values `0x66` (arg 0) and `0x69` (arg 1) on node `0x65`; values `0x51` (arg 2)
  and `0x6F` (arg 3) on nodes `0x6A`-`0x6E`. These are the only replies whose
  visibility depends on player or town state — everything else is unconditional.
- Replies with gate flag `0x05` (bit 0 enabled, bit 2 "special", no `+0x08` check):
  value `0x72`, always pointing at the terminal `0xFFFF` at index 33. Bit 2 changes
  no server-side control flow — it only sets the reply's index in packet byte `[8]`.
- Replies with gate flag `0x00` and next index 0 (`0x3A`, `0x4B`, `0x67`, `0x82`)
  are **disabled exit or back slots**: bit 0 clear means the chooser rejects them
  outright and they appear in none of the three outgoing masks. Node #22's reply
  `0x67` ("Not yet.") is therefore disabled, not "hidden until the quest".

## Starting and ending a conversation

Conversation state lives **on the NPC creature**, not on the player:

| Offset | Field |
|---|---|
| `+0x78` | the interacting player's id byte |
| `+0x7A` | current node index |
| `+0x7C` | state byte |
| `+0x7E` | status word; `0x0502` means talking |
| `+0x80` | flag cleared on start |
| `+0x95` | 5 while talking |

The monster AI tick `0x495530` auto-ends the conversation when the player slot is
empty or the player leaves range, using a squared-distance test against 196.0, and
sets the AI state byte `+0x7F` to 5.

End-of-conversation cleanup is `0x401A00` (294 bytes): when `+0x7E` is 2 it sets
state 3, clears a `0x1D` by 7 buffer through the object's vtable `+0xC0` (a
30-item inventory sync), broadcasts through world vtable `+0x160`, and sends the
per-slot packet through world vtable `+0x14C`.

## The four manager subclasses

**An earlier version of this page said four separate classes carry the name
`Conversation`. That is wrong.** These are four *managers* that implement the
Conversation interface through a second vtable:

| Type | Class | Size | Constructor |
|---|---|---|---|
| `0x20` | `DungeonManager` | 0xA4 | `0x466990` |
| `0x23` | `TownManager` | 0x248 | `0x4E4CF0` |
| `0x32` | `WildlifeManager` | 0x48 | `0x4E8F20` |
| `0x37` | `CrashSiteManager` | 0x44 | `0x440630` |

**Each carries two vtables**: a 53-slot primary at `+0x00`, and a 3-slot
Conversation interface at `+0x10`. The interface vtables are `0x527004`,
`0x52B17C`, `0x52B264` and `0x52686C` respectively.

Only `TownManager` and `CrashSiteManager` override the two conversation callbacks.
`DungeonManager` and `WildlifeManager` keep the base defaults and build **zero**
entries — they are managers that happen to satisfy the interface, not dialogue
carriers.

**Correction to the TownManager hooks.** Its overridden callbacks are `0x4E62A0`
and `0x4E6860`, not `0x4E4CC0` and `0x401C30` as an earlier pass reported.

### CrashSiteManager

`0x440630` (3014 bytes) builds **28** entries, not 13 — nodes `0x00` through
`0x37`. Action bytes 1 to 5 feed the hook `0x441310`, and replies carrying gate
flag `0x03` with values 46, 47 or 49 route through `0x441690`.

An earlier note here said 13 entries with node ids 4, 5, 8, `0xB` and `0xC`. That
count and those ids were both wrong.

### What triggers each one

These are structure and cell emitters, not packet-driven:

| Manager | Emitter |
|---|---|
| `CrashSiteManager` | `0x43FEA0`, the alternative to a campsite |
| `WildlifeManager` | `0x4EA500`, gated on the bitmask at `DAT_00536E00` plus the place-check `0x42AE80`, then spawns N creatures |
| `DungeonManager` | `0x458F20`, once, at the footprint centre cell |

The factory route `0x4F2860` → `0x46ABF0` also constructs them.

### The DungeonManager's extra state

Decoded through its serializer `0x466BD0` and destructor `0x466A70`. Beyond the
base Conversation layout, the 0xA4-byte object holds three positioned refcounted
children at `+0x3C`..`+0x44`, eight persisted dwords at `+0x48`..`+0x64`, a scalar
block at `+0x68`..`+0x90` (where `+0x7C` is a record count and `+0x7A` is seeded
to 1), an owned item-record array at `+0x94`, and two `n*16` masks at `+0x98` and
`+0x9C`.

## `0x494AB0` is resolved: a conversation-menu opener

**The conflict is settled, and the "mount" reading is retracted.** `0x494AB0` is a
single interaction and conversation-menu opener. It resolves a pair through
`0x4A5F30`, emits packet `0xB7` through the emitter `0x4016B0`, sets `+0x78`,
`+0x7E = 0x0502` and `+0x95`, and broadcasts `0x8D` with tag `0x4F`.

**The action byte at packet offset 6 is forwarded but never read.** The function is
`ret 8` with zero references to `[ebp+0xc]`, so it does not branch on it. Any earlier
suggestion that it chooses between mount and talk by that byte was wrong — there is
no branch.

Packet `0x93` never reaches `0x494AB0` at all. It calls owner vtable `+0xB8` =
`0x4C5450`, a distinct 38-byte hotbar-slot selector. Packet `0x94` uses `+0xBC` =
`0x4C5480`. Two adjacent functions, not a misread.

**There is no mount system in this game.** The rider-slot and dismount labels were
inferences from field names, not readings of behaviour, and they are now withdrawn.
See [`../game/entities.md`](../game/entities.md).