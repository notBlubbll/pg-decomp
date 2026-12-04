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
What consumes that state was not found.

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
  which plants a nested `Conversation` at offset 0x10;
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

The exact ESI setup of the place handler is unverified, so the store is proven
only for the outline handler.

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
decompiler. Client behaviour for the whole stat group is unverified.

## Quests

Quest data reaches the client as packet `0xB7` (18 bytes) and as world events.
The command interpreter has `quest <id>`, `cancelquest`, `giveitems` and
`respawn`, and none of them has an admin check.

**`0x47A830` is the quest advance function.** It contains **no per-class
switch**. Everything class-specific is delegated to one virtual call,
`vtable +0x28` on the quest object, which is the per-class advance predicate.
The rest is generic bookkeeping: a reward percent clamped to 1..100, four
7-byte reward records written through the player's `vtable +0xCC`, four
`0x4AC820` calls, a free of the `+0x1F` slot entries, and the clearing of the
completion bit at `world+0x4D0 + (id>>5)*4` and `world+0x8D0 + id*4`. The
name gate is `0x47A800`, matching at most 16 bytes at quest `+0x60`.

Six quest subclass vtables exist — `BossQuest`, `CreaturePatternQuest`,
`DroppedItemsQuest`, `MainQuest`, `PatternQuest`, `RockThrowQuest`. Their
`vtable +0x28` bodies were not read, so **the per-class completion rules are
still unknown.**

**Who emits `0xB7`.** Exactly one call site exists, at line 572 of the server
dump, through owner vtable slot `+0x164` inside `0x4014C0`. That function
requires `*(char*)(entry+0x21) != 0`, snapshots `*(char*)(entry+0x22)`, nulls
the entry and hands the byte to owner vtable `+0xD0` as a bool.

The 45-byte records in the player save are a candidate quest-flag store, but
nothing labels them that way — see [`saves.md`](saves.md) for why the
`0x199` theory is now disfavoured.

## `0xA1`

The handler `0x4C45B0` takes two arguments. The first word is **completely
unused**; only the second byte is passed to the player's `vtable +0x160`,
the held-item getter. So the `0xA1` argument word is dead code in the
decompiled handler.

## Console commands

These come from the tokenizer for packet `0x87` and the interpreter at
`0x49D570`. Admin gate: the console slot check at `0x49E020` returns true only
for slot `-1`, so it is console-only.

| Command | Admin gate | Effect |
|---|---|---|
| `nopassword` | console | clears the password flag, prints a message |
| `password <pw>` | console | stores up to 20 characters, sets the flag |
| `visiblelan 0\|1` | console | writes the LAN flag |
| `kick <name>` | any slot | finds the player case-insensitively, sends a 2-byte kick, runs player-left, prints a message |
| `say <text>` | any slot | prefixes `Server: ` from the console or `%s: ` from a player and broadcasts |
| `listplayers` | console | lists the connected names |
| `save` | — | |
| `exit`, `quit`, `stop` | console | stops the server |
| `threaddebug` | — | |
| `blueprint`, `pattern` | any slot | |
| `nav add <name>`, `nav remove <n>` | any slot | |
| `quest <id>`, `cancelquest` | any slot | |
| `giveitems` | any slot | |
| `respawn` | any slot | |
| `warp` | any slot | |
| a move command | any slot | writes two floats to the player |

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
- No crafting table: the `0xA4` combination is a fixed two-slot recipe
  dispatcher, and the blueprint system is a geometry store, not a recipe list.