# Sound

Sound is **entirely client-side**. The dedicated server makes no OpenAL calls,
references no Ogg or Vorbis, and defines no audio packet in the protocol. Every
sound the player hears is derived from state the client already replicates:
block updates, entity field changes, inventory moves, and the player's own
input. A replacement server does not need to send anything for this.

This page was read from `pgCore.dll` only.

## Engine

The client links `OpenAL32.dll` and wraps it by hand. Every OpenAL call in the
binary lives in one contiguous block, `0x5602C0` to `0x5616B0`:

| Address | Role |
|---|---|
| `0x5602C0` | system init — opens the device, creates the context, generates 15 round-robin one-shot sources plus one music source |
| `0x560520` | shutdown |
| `0x560610` | `loadSound(name)` — the only `alBufferData` caller |
| `0x560970` | play a positional one-shot |
| `0x560BF0` | play a keyed or looping sound, deduplicated by a short id |
| `0x560EB0` | stop a keyed sound |
| `0x560F00` | play a non-positional or relative sound, used for UI |
| `0x5610A0` / `0x5610D0` | music play and stop |
| `0x561100` | per-tick music fade update |
| `0x5613D0` | asynchronously load the next music track |
| `0x5614A0` / `0x5615D0` | pause or stop everything |
| `0x5616B0` | volume slider |

`alListenerfv(AL_ORIENTATION, ...)` is updated inside the per-frame world update
`0x44AB0`, so the listener tracks the camera each frame.

The enum values the code uses are standard OpenAL: `0x1004` position, `0x1003`
pitch, `0x100A` gain, `0x1009` buffer, `0x1007` looping, `0x1010` source state.

The sound-context object holds a master gain at `+0x4`, the device and context
at `+0x10`/`+0x14`, an array of 15 round-robin source ids at `+0x18`, a
round-robin cursor at `+0x128`, an enable flag at `+0x13A`, the listener
position at `+0x140`, and the music name, buffer and source at `+0x1D4`,
`+0x218` and `+0x21C`.

## What is played

Format is **Ogg Vorbis only**. `0x560610` builds `sound/%s.ogg` and decodes the
whole file with a **statically linked stb_vorbis** inside the client — no
external decoder, no embedded audio, and no procedural audio anywhere.

The buffer key is an index into a hard-coded list of **86 sounds**. Load order
equals play index:

```
 0.. 4  footstep_concrete_1..5     5.. 8  footstep_grass_1..4
 9..12  footstep_wood_1..4        13..15  footstep_water_1..3
16      jump_1                    17      jump_2
18      bugwalk_1                 19      bugwalk_2
20      monster_warn              21      monster_leap
22      monster_a                 23..26  duck_a..d
27      sword_swing_1             28      sword_swing_2
29      sword_impact_1            30      sword_impact_2
31      sword_draw                32      stick_swing
33      bow_fire                  34      fireball
35      explosion                 36      block_dirt_1
37      block_dirt_2              38..42  dig_dirt_1..5
43      dig_dirt_complete         44      block_stone_1
45      block_stone_2             46..50  dig_stone_1..5
51      dig_stone_complete        52      block_wood_1
53      block_wood_2              54..58  dig_wood_1..5
59      dig_wood_complete         60      pot_smash
61      pot_move                  62      fire_ambient
63      electricity_loop          64      lever_pull
65      lever_push                66      portcullis_open
67      portcullis_close          68      door
69      chest_open                70      chest_close
71      button_push               72      crushblock_loop
73      crushblock_impact         74      gold
75      gold_spend                76      hud_button
77      hud_dialogue              78      pomesor
79      pomesor_squish            80      aura
81      throw                     82      death
83      drop_metal                84      pickup_item
85      paper
```

These indices are cross-validated against call sites — for example index 68 is
`door`, 69 and 70 are `chest_open` and `chest_close`, 35 is `explosion`, and 79
is `pomesor_squish`. A few low-confidence entries remain.

Music and ambience use a **separate name-keyed slot**, not the 86-entry list:
`ctx+0x1D4` holds the name, `0x5613D0` loads the next track, and the on-disk
candidates are `ambience_cave`, `ambience_day_loop`, `ambience_dungeon`,
`ambience_hostile`, `ambience_night`, `ambience_wind` and `wind_loop`.
`strings.xml` names no sounds at all — only the UI labels `hudsound` and
`hudvrheadphones`.

## When sounds fire

No packet handler plays a sound. Sound fires on **client-side state
transitions**:

- **World tick** (`0x44AB0`) — water splash when a block is hit, jump, and a
  burning-block ambient.
- **Footsteps** (`0x54EEC0`) — a sound index per surface stored at `ctx+0xD`.
- **Levers** (`0x503660`) — `lever_pull` or `lever_push` on the on/off flag.
- **Portcullises** (`0x53E560`) — open or close on the state value.
- **Doors and chests** (`0x486610`) — open or close.
- **Mob and crusher AI** (`0x4A5250`) — `crushblock_impact` as a one-shot and
  `crushblock_loop` keyed with a per-entity token.
- **Explosions** (`0x4C5E90`) — also queues particles.
- **Pomesor** (`0x456940`) — see below.
- **UI** — the volume slider, login screen, gold pickup, and HUD clicks.

Every play is gated on a sound-enabled pointer at `DAT_006839A8 + 0x9608`, and
positional plays are additionally cut off at a squared distance of 2304, which
is 48 blocks.

## The Pomesor boss

**An earlier version of this page said the Pomesor has six body-part slots. That
is wrong and is corrected here.** The six slots are six `HUDButton`s inside the
`ClientBlockPlacementManager` embedded at client `+0x9794` — labelled
`build_slopeout`, `build_slope`, `build_slopein` and `build_auto` — and `+0x45`
is a button state byte initialised to 1. They are build-mode UI, not boss anatomy.

**The server has no per-part boss state at all.** The boss is a single `Monster`
(0x18C bytes, factory type 2) tagged at `+0x184`, which is what the quest layer
matches against. The boss fight is documented in [`../game/combat.md`](../game/combat.md).

## For a replacement server

Nothing. Send the block updates (`0x9E`), the inventory updates (`0x90`), the
entity spawn and state deltas, and let the client pick the buffers. A 1:1 server
needs no audio at all, and adding a sound packet would be inventing protocol
the real server does not have.