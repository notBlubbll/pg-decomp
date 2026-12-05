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
| `+5` | 1 | gate flags: bit 0 enabled, bit 1 requires the `+0x08` check, bit 2 already chosen (persisted), bit 4 "special" |

Bounds-checked predicates: `0x44E6D0` tests bit 1, `0x44E6B0` bit 2,
`0x44E6F0` bit 4. Vector helpers: push `0x43BD10`, grow `0x43BD80`, clear
`0x43BE00`, reserve `0x43BE50`, get entry `0x43BCE0`.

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
the two conversation callbacks — `+0x04` becomes `0x4E4CC0` (`return 35`, so the
chain always succeeds) and `+0x08` becomes `0x401C30` (`return 0`, so replies
with gate bit 1 set are never auto-available for towns).

| Offset | Field |
|---|---|
| `+0x04` | `u16` id |
| `+0x08`, `+0x0C` | the kind-to-object registry the resolver walks |
| `+0x10` | nested Conversation with **36 hardcoded entries** — a builder or trade menu |
| `+0x24`..`+0x2C` | vector of 8-byte `{kind byte, object pointer}` records, 8 slots |
| `+0x40`..`+0x1B8` | **8 NPC name slots, 0x30 bytes each** |
| `+0x1C0` | the 0x30-byte town name |
| `+0x1F0`..`+0x20C` | 8 dwords of per-member state |
| `+0x210`..`+0x220` | the town bounds box: X and Y extents plus a layer word |
| `+0x228`..`+0x230` | town centre |
| `+0x3C` | a refcounted 0x200-byte side object |
| `+0x238`..`+0x244` | four derived coordinates from the pattern |

**Names are picked by `0x4E7140`**, the same function that fills the local-name
slots. It reads the locale strings `"local"` for the town name at `+0x1C0` and
`"name1"`..`"name8"` for the eight slots at `+0x40`. Exactly one name fills all
eight slots; 2 to 8 draws a random index per slot; more than 8 draws 8 distinct
names. The emitter passes the pattern's MT19937 state buffer as the RNG, which is
why that seed turned out to be consumed after all.

The town emits nothing by itself. All dialogue output is the shared emitter's
packet `0xB7`, and because the town's node-execution callback is constant-true,
a town conversation node is a pure "show menu" — its reply values are ids the
client interprets.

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

## An unresolved conflict on `0x494AB0`

Two separate passes reached the same function, `0x494AB0`, and labelled it
differently. This is recorded rather than silently resolved.

- The **mount** reading: packet `0x94` is a mount request, which reaches
  `0x4C5480`, which calls the entity's vtable `+0x9C` = `0x494AB0`. That agent
  read `+0x78` as a rider slot and `+0x7E = 0x0502` as a mounted state.
- The **dialogue** reading: packet `0x93` reaches the same `0x4C5480` and the
  same `vtable +0x9C` = `0x494AB0`. That agent read the body and found it
  resolves a conversation object through `0x4A5F30`, runs the emitter, plays
  sound 79, and sets `+0x95 = 5` while talking.

Both readings agree on the function, on the entry dispatcher `0x4C5480`, and on
the exact state changes — `+0x78`, `+0x7E = 0x0502`, and a broadcast. They
disagree only on the semantic label. The dialogue reading has the stronger
evidence, because it read the body and found the conversation resolution call,
which the mount reading did not account for. But packet `0x94` versus `0x93` and
the action byte at packet offset 6 are still unexplained, so treat `0x494AB0` as
an "engage with this creature" entry point whose behaviour branches on the action
byte, and confirm before building on either label.