# World sync stream

After a player has joined, the server sends a steady stream of small
unreliable packets describing nearby players. There are four channels,
`0x05` to `0x08`.

## Where they are sent

All four are built and sent from the main network tick, `0x4A0310`. The tick
loops over the 64 player slots and sends with `sendto`. A slot receives the
stream only if it is connected, has a player object and has a valid peer
address. There is no separate timer: every run of the tick processes the loop.

## Which channel a player gets

The channels are one decision tree, tested in this order for each player:

| Condition on the player object | Channel |
|---|---|
| `player + 0x43` is clear | `0x08` |
| `player + 0x43` is set, `player + 0x4E` is clear, `player + 0x25` is clear | `0x06` |
| `player + 0x43` is set, `player + 0x4E` is clear, `player + 0x25` is set | `0x07` |
| `player + 0x4E` is set | `0x05` |

So each player is sent on exactly one channel per tick, and moves from `0x08`
to `0x06` or `0x07` to `0x05` as its state bytes change.

## Packet layouts

Every channel begins with the channel ID and one sequence byte. The sizes are
confirmed from the code. The meaning of the payload fields is taken from an
earlier analysis of the client and is not confirmed by the server code, which
only shows which player fields are copied.

| Channel | Size | Layout |
|---|---|---|
| `0x05` | 16 | `[05][seq][posX:f32][posZ:f32][yaw:u16]` |
| `0x06` | 24 | `[06][seq][posX:f32][posZ:f32][camX:f32][camZ:f32][yaw:u16]` |
| `0x07` | 24 | same shape as `0x06`, built with a different 4-byte value |
| `0x08` | 32 | `[08][seq][posX:f32][posY:f32][posZ:f32][motionX:f32][motionY:f32][motionZ:f32][flags][light]` |

**Channel `0x08` carries six floats, not three.** It calls *both* getters and
packs the true position triple from `vtable + 0x5C` (`+0x1C`/`+0x20`/`+0x24`)
followed by the secondary motion triple from `0x498470` (`+0x28`/`+0x2C`/`+0x30`),
then the state flag bytes. An earlier version of this page said the three floats
come from `+0x28`/`+0x2C`/`+0x30` and are position — that was wrong, and it was
wrong because Ghidra's text rendering of the branch lost the second buffer's
copies. The disassembly is authoritative:

```
004A10DF  call edx                          ; vt+0x5C: A = [+0x1C,+0x20,+0x24]
004A10EA  call 0x498470                     ; B = [+0x28,+0x2C,+0x30]
004A10EF  fld [esp+0xbc] -> fstp [esp+0x108]   ; pos.x
004A111B  fld [esp+0x164] -> fstp [esp+0x114]  ; motion.x
```

The sibling channels differ in width:

- **`0x06` and `0x07`** (moving, `+0x43` set, `+0x4E` clear, split by `+0x94`)
  send **four** floats: `pos.x`, `pos.z`, `+0x28` and `+0x30`. The Y components
  ride the ushort and flags path rather than these floats.

Three further facts came out of verifying each channel against its client handler:

- **`0x06` has a builder/receiver skew.** Bytes 16–19 are never written by the server builder,
  but the client reads them into `conn + 0x668`. The bytes also sit in a region the builder
  composes from two non-adjacent scratch pairs, so their intended meaning is **unresolved and
  flagged rather than guessed**. An emulator should zero them and not claim to know what they
  carry.
- **`0x08`'s light byte has no clamp.** It is computed as `round(v * 255 + 0.5)` and stored, so
  out-of-range values **wrap** rather than saturate. Reproduce the wrap if you want identical
  visuals; clamping is a visible difference.
- **`0x07` is unreachable in normal play**, which independently corroborates the `+0x25` finding
  elsewhere in these docs: that selector byte is never set on a Player, so the channel that
  depends on it never fires. The only client-side difference `0x07` would make is setting
  `conn + 0x66E`, a bit no other channel sets.
- **`0x05`** (rest, `+0x4E` set) sends a single getPos float plus a ushort and
  flags, and makes **no** call to `0x498470` at all.

### The two triples are different quantities

Position is `+0x1C`/`+0x20`/`+0x24`, proven three independent ways: the position
getter `vtable + 0x5C` reads them, the position setter `vtable + 0xC4` writes them,
and the net-move setter `0x4986C0` writes them. None of the three touches
`+0x28`/`+0x2C`/`+0x30`.

`+0x28`/`+0x2C`/`+0x30` is a **secondary motion vector**, velocity-family. The
physics tick commits integrated position to `+0x1C`/`+0x20`/`+0x24` and
velocity-derived values to `+0x28`/`+0x2C`/`+0x30`, and the tick never reads the
second triple back as input.

The spawn applier settles it outright: it sets position through `vtable + 0xC4`
*first*, then decodes two packet floats into `+0x28`/`+0x2C` and zeroes `+0x30`.
If those offsets were position, that store order would overwrite the position it
had just written.

See [`../game/entities.md`](../game/entities.md) for the full field map.

## Packed yaw word

The 16-bit word at the end of `0x05`, `0x06` and `0x07` is built the same way
in each:

```
word = (player[0x10] & 0x0FFF)
     | 0x1000 if player + 0x93 is set
     | 0x2000 if player + 0x42 is set
     | 0x4000 or 0x8000 for per-slot state 1 or 2
```

Bits 14 and 15 hold a two-bit state. The low 12 bits are believed to be the
facing angle; that comes from the earlier client analysis.

## Sequence byte

The sequence byte is **one server-wide counter** at `owner + 0x2219`, not one
per channel or per player.

- It starts at 0 when the stored value is `0xFF`.
- Otherwise each tick stores the old value and sets the counter to old + 1.
- It wraps from `0xFF` to 0.

So every sync packet sent in the same tick carries the same sequence byte, and
the byte advances by one per tick.

**The client's acceptance rule is now verified, not assumed.** It computes
`(rx - last) & 0xFF` and drops the packet when that value is **zero or greater
than `0x80`**:

```
(rx - last) & 0xff
drop iff (== 0 || > 0x80)
```

Two things follow that the earlier "more than 128 behind" description missed.
A repeat of the *same* sequence value is dropped, so the client rejects
duplicates as well as stale packets. And the accepted value is stored at
`conn + 0x1DD`, so the comparison is against the last accepted sequence rather
than a window. A secondary channel-gap check also runs.

## State bytes on the player object

| Offset | Role |
|---|---|
| `+0x10`, `+0x11` | source of the yaw word and of the `0x08` light byte |
| `+0x25` | selects `0x06` or `0x07` |
| `+0x28`, `+0x2C`, `+0x30` | position values sent in `0x08` |
| `+0x42`, `+0x93` | two flag bits in the yaw word |
| `+0x43` | clear: the player is sent on `0x08` |
| `+0x4E` | set: the player is sent on `0x05` |

## What starts the stream

The client sends two small packets after it receives the first entity data:

1. `0x97`, a 4-byte packet. On the server this is the **player join** handler.
   It calls `0x49E060`, which spawns the player and announces
   `<name> joined the game`.
2. `0x9F`, an 8-byte packet carrying a state byte and a state word. The server
   appends it to a list at `dispatch + 0x3414`.

The order seen in live traffic is:

```
server: first entity data
client: 0x97
server: begins sending 0x06
client: 0x9F
server: begins sending 0x05 continuously
```

**Neither packet sets the channel flags.** That correlation in live traffic is
not the mechanism:

- `player + 0x43` is cleared by the player constructor (`0x48A450` clears the
  dword at object offset `0x40`, covering bytes `0x40`..`0x43`). The auth
  completion `0x49DBA0`, the player attach path `0x49F8F0`, the view handler
  `0x4A4CC0`, the entity spawn sender `0x4A3F50` and the join path
  `0x49E060` → `0x4C0D50` contain **no store to `+0x43`**.
- The only reachable `+0x43 = 1` writer is the physics tick `0x498920`,
  reached from the network tick by
  `0x4A0310 → player vtable +0xB8 → 0x4ABCF0 → 0x48AEB0 → 0x498920`. It is set
  in two collision branches, and each also clears `+0x4E` first.
- The `0x9F` list at `dispatch + 0x3414` does **not** feed either flag. The
  list is referenced only inside the dispatcher — initialised at line 98024,
  read and compared at 117333 and 117484 — and there is no reference to
  `+0x3414` anywhere in `0x4A0310`, `0x4ABCF0`, `0x48AEB0` or `0x498920`. It is
  a dispatcher-side structure, not a world-sync input.

### The real latch

`+0x4E` is set to `1` at the very end of `0x498920`, and only when all three
hold:

```
*(undefined1 *)((int)this + 0x4e) = 0;
if (((*(char *)((int)this + 0x43) != '\0') && (uStack_478._3_1_ != '\0')) &&
    ((fStack_498 == *(float *)((int)this + 0x34) &&
      (fStack_494 == *(float *)((int)this + 0x38) &&
       (uStack_490 == *(float *)((int)this + 0x3c)))))
{
  *(undefined1 *)((int)this + 0x4e) = 1;
}
```

Just before the test the tick stores the newly computed position into
`+0x34/+0x38/+0x3C` and the integrated position into `+0x1C/+0x20/+0x24`. So
`+0x4E = 1` means **the player has been through the physics tick, an internal
byte is non-zero, and the recomputed position still equals the current
position** — that is, the player is standing still. That is why the server
switches a stationary player onto the cheap 16-byte `0x05` channel and a moving
one onto the larger `0x06`/`0x07` channels.

`+0x4E` is cleared at four places in the same function, so the latch is fresh
each tick rather than sticky.

### `0x06` vs `0x07`

The network tick picks `0x06` or `0x07` on `player + 0x25`:

```
else if (*(char *)((int)piVar17 + 0x4e) == '\0') {
  if ((char)piVar17[0x25] == '\0') {
    ... channel 6
  } else {
    ... channel 7
  }
}
```

The player constructor clears both bytes at `+0x25`
(`*(undefined2 *)(param_2 + 0x25) = 0;`, inside `FUN_004A8B40`, whose
`Player::vftable` store is the identification). **Channel `0x07` is unreachable in
normal play, and that is now an exhaustive enumeration rather than an absence of
evidence.**

**The full census.** A store-form sweep for any assignment targeting `+ 0x25)`
finds 29 sites, and reading each one's actual code assigns them all to something
other than the Player:

| Site | Object | What it is |
|---|---|---|
| S:109417 | Monster ctor | identified by its neighbours: a 10 × 12-byte trail ring at `+0x108`, `[0x60] = -1` as the ring head at `+0x180`, the `+0x186` tick divider, and the nine flag bytes spaced 7 apart |
| S:110717 / 110722 / 110959 / 111307 / 111315 | Monster AI | co-write the Monster state bytes `+0x7E`/`+0x7F`, call the raycast probe `FUN_00496FD0`, query `vt+0x50` radius and `vt+0x12C`; one branch also writes launch velocity. The `= 2` write is gated by `rand() % 5 == 0` |
| S:55582…55606 (`FUN_00447BB0`) | foreign class | a `+0x1C` state setter mapping `param_2` 1..5 to states {4,3,1,2,5}, each writing `+0x20 = 0` |
| S:55653–55654 (`FUN_00447C90`) | foreign class | the paired clearer; toggles `+0x26`, zeroes `+0x24` |
| S:130118–130120 | not a Player | the object with u16 ids at `+0x20`/`+0x22` and mirror booleans at `+0x24`/`+0x25` |
| S:88532 | unrelated | address-taking only, no store |
| S:214518–214874 | array walk | indexed counters, not fields |
| S:125040 | **Player** | the constructor clear — the only Player-side site, and it sets 0 |

The foreign pair sits in vtables at `0x52A14C` and `0x526978`/`0x526994`, outside
the Player vtable range `0x529DCC`..`0x529F38`. `FUN_00495530` and `FUN_004967E0`
are Monster-only by construction.

So a moving player is always sent on `0x06`, never `0x07`. The reader takes its
`== '\0'` branch every time.

One residual risk, stated rather than hidden: a `+0x25` store folded into an
inlined or register-renamed access would not match a textual store sweep. This
census covers store forms present in the dump, not machine code.

## Server timing

**There is no textual caller of the network tick `0x4A0310` in either
decompilation** — no reference, no call-graph edge and no undecompiled code ranges.
The reason is now known: it is reached by **two computed virtual hops**, the GUI
vtable `+8` slot into an owner vtable slot, so no static cross-reference can exist.
See [`runtime.md`](runtime.md).

`WinMain` `0x4B9DC0` calls `timeBeginPeriod(1)` and runs a sleep-less
`PeekMessage` loop — the server **busy-spins**, uncapped. The only `Sleep()` in
the image, `Sleep(5)` in `0x44E570`, never reaches the tick.

So the tick is not driven by a frame loop at a fixed rate. The real pacing is a
set of internal timers:

| Timer | Interval |
| clock | `owner + 8`, delta clamped to 1000 ms |
| keepalive | 4000 ms |
| full sync | 60000 ms |
| distance cull | **one slot per 2000 ms**, so about 128 s for all 64 |
| player save | 120000 ms |
| register with the login host | 600000 ms |
| check-server retry | 500 ms |
| auth deadline | 20000 ms in the original, 120000 ms in the patched build |

The cull being one slot per 2000 ms is the one that surprises: a full pass over
every player takes roughly two minutes, not one tick.

## Saving and autosave

**The `save` command touches no player and no slot.** It is console-only, the
first branch of `0x4BFCE0`, and calls `0x4EF480` plus a log line reading
`"Saving world."`. It copies idle-region tasks from `world + 0x3A8` into the
queue at `+0x968`/`+0x96C`, sets the save-requested latch at `+0x93C`, and zeroes
the autosave countdown at `+0x940`. There is no serializer call in it at all —
`0x4EF7D0`, the player-save enqueue, is absent from its call list.

Autosave has **two** periodic writers, both driven from the tick:

- The **global** `global.klw` path, from a countdown at `world + 0x940`,
  re-armed at **60000 ms** — or **2000 ms** when the owner byte at `+0x510` is
  set — after which a latch is cleared, `+0x95E` is set to 1, and the pump calls
  `0x4F09B0`.
- A **per-player** loop inside the tick at **120000 ms**, which serializes every
  connected slot plus host slot 0 and enqueues jobs on `world + 0xF00`/`0xF04`.

The pump has eight branches and a drain predicate at `0x4C0CE0`.

## Shutdown

`0x49DDD0` guards on `+0x1440`, logs `Stopping server...`, then for each occupied
slot: probes the player save size through `vtable +0x14`, allocates, enqueues the
player save via `0x4EF7D0`, sends a 19-byte unreliable farewell datagram from
socket `+0x543C`, and runs player-left through `+0x17C`. It then calls
`0x4EF480` for the region queue and sets the stop latch, state and message at
`+0x1441`.

**Nothing reaches disk synchronously** — exit is gated on the queues draining.
The farewell datagram is the same generic 0x13-byte disconnect notice the timeout
path sends; its fields are now verified without disassembly ambiguity: the payload is
**19 bytes** carrying the word `0x040A` (`0A 04`, "Server shutting down"), and the
other 17 bytes are never written by the sender.

## The auth timeout is 120 seconds, not 20

An earlier version of this page said a slot in a non-zero auth state for 20
seconds is given up on. **That is wrong.**

The counter is a set of per-slot deadline dwords at `owner + 0x54C4 + slot*4`,
compared against the state bytes at `+0x5444 + slot`, and checked in the tick as
`clock <= deadline + 120000U`. The interval is **120000 ms**. State 4 produces
"too long to load", any other non-zero state produces "too long to authenticate".

`0x49F3A0` is not time-based at all — it is a 64-deep reliable-queue overflow
drop.

Run the physics tick on every connected player before choosing the channel;
the channel flags are produced by the tick, not by the client's packets.

- Do not send `0x05` until the client has sent `0x9F`. In live traffic the
  client only sends `0x9F` after it has received `0x06`, so honour that order
  even though `0x9F` is not what sets the flag.
- Do not send `0x06` until the client has sent `0x97`, for the same reason.
- Send each player on one channel per tick, following the table above.
- Advance one sequence counter by one per tick and put it in every sync packet
  sent in that tick.
- Set `+0x43` from the collision branches, and latch `+0x4E` only when the
  player is stationary: `+0x43` set, the tick's internal byte non-zero, and
  the recomputed position equal to the current position.
