# Entities, creatures and items

The server has no single "entity" size. A type factory allocates a concrete
object per type, and the classes inherit from each other. This page was read
from the code; the class sizes and vtables were confirmed against the PE RTTI
complete-object locators.

## Class layout

| Class | Size | Vtable | Notes |
|---|---|---|---|
| `Entity` | 16 | `0x529ADC` | base: vtable, id, two flags, a pointer |
| `Creature` | through `+0x70` | `0x528D34` | adds position, name, flags |
| `Monster` | `0x18C` | `0x529194` | the creature that actually spawns |
| `Player` | `0x36C` | `0x529DCC` | a Creature plus inventory and session |
| `Door` | `0x20` | — | |
| `Lever` | `0x20` | — | |
| `Portcullis` | `0x28` | — | |
| `PomesorZone` | `0x48` | — | |
| `PatternFrame` | `0x24` | — | |
| projectiles | 100 | — | `RockProjectile`, `PomesorProjectile` |

The factory at `0x46ABF0` switches on a type id, allocates and constructs. Type
1 is the player (0x36C) and type 2 the monster (0x18C); other confirmed sizes
run from 40 to 256 bytes, and several type ids have no branch and return null.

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
| `+0x1C`, `+0x20`, `+0x24` | **position**, three floats |
| `+0x28`, `+0x2C`, `+0x30` | zeroed, *not* the position |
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
| `+0x300` | index of the held record |
| `+0x316` | byte, compared against an item byte |

The fields at `+0x100` and `+0x366` have no known reader.

Monster-specific:

| Offset | Field |
|---|---|
| `+0x74` | a second vtable (container interface) |
| `+0x96` | inline name |
| `+0xC6` | first of nine flag bytes spaced 7 apart, up to `+0xFE` |
| `+0x108` | 10 records of 12 bytes |
| `+0x188` | pointer freed by the destructor |

## Vtable slots

| Slot | Meaning |
|---|---|
| `+4` | type id, used in spawn packets |
| `+0x14` | serializer, called with a mode: 0 full, 1 short, 2 sync |
| `+0x18` | small flag byte (on a monster, the count of set `+0xC6` bytes) |
| `+0x5C` | copies the three position floats |
| `+0xC0`, `+0xC4` | set position |
| `+0xC8` | set facing |

## Spawn and despawn

`0x4A3F50` sends an entity to a player. The first argument is the player slot.
It grows the player's visibility array by one 8-byte record, serializes the
entity, and sends packet `0x8A` (or `0x89` when the fourth argument is
non-zero). If the serialized size is 489 or more it does not send.

The visibility arrays are:

| Array | Address |
|---|---|
| pointer | `owner + slot*4 + 0x8DA8` |
| count | `owner + slot*4 + 0x8EA8` |
| cursor | `owner + slot*4 + 0x8FA8` |

Each record is 8 bytes: the entity pointer and two flag bytes.

The removal path shrinks the array and sends `0x8C` when `entity + 7` is zero,
otherwise `0x8B`, carrying the entity id. It does not reserialize.

`0x4F2470` does not allocate a creature. It draws a random `u16` id and
allocates a 92-byte pattern record; the allocator for a live monster is
`0x410A20`, which requires a world and a free id.

**Movement validation.** The `0xBC` movement handler requires `player + 0x43`
set, `player + 0x42` clear, `player + 0x8C` clear and `player + 0x58`
non-zero, then calls a reachability check that walks a history of 72-byte
samples with step limits of 2.0 and 4.0 blocks.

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
all 8 slots get it. If 2 to 8 exist, it picks a start index with
`0x4053B0(count-1, seed, 0)` and walks forward modulo count. If more than 8
exist, it picks 8 distinct indices with avoidance against previously chosen
ones. When the 2-to-8 branch fills, the bytes show slots 1 to 7 taking `name2`;
whether that is intentional is unverified.

**Possessive rule** for a placed object named after a player. If the host name
contains an `s` or `S` in the first 16 characters the format is
`%s' %s`, otherwise `%s's %s`.

## Wildlife spawning

`0x4E94B0` spawns wildlife through the same allocator. A spawn area keeps a
waypoint count clamped to 6 at `+0x42`. No AI was found: no wandering, no
pathing, no combat movement. The only server-side creature behaviour is the
distance bucket at `0x4E7660`, which returns a bucket of 4, 8, `0x10` or
`0x20` from squared distance, and is skipped when `+0x4E` is set and `+0x95`
is 6.

## Items

Records are 7 bytes. Byte 0 is the item type; the other six are attributes
that functions copy without interpreting. Item lookups go through `0x4FB740`,
which checks a cache slot keyed by a byte, then scans every connected slot's
inventory for an id match, hiding an object with `+7 != 0` when its second
argument is non-zero.

**Using an item.** `0xB8` and `0xB9` carry a `u16` item id at offset 4, with
`0xB9` adding an action byte at offset 6 that must be below 4. The vehicle
handler requires the held item's first byte to be `0x8C` and reads the item id
from byte 2 (or `byte2 * 100 + byte3` when byte 0 is 1).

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