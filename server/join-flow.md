# Joining a world — the complete sequence

This is the ordered set of things a replacement server must do to take a client from a
cold socket to playable world state, plus the gates that make an "almost right" server sit
on a screen instead. Assembled from both binaries' handlers rather than from captures.

Two facts shape everything below:

- **Transport is chosen by the opcode's high bit**, not by intent. `0x00`–`0x7F` go out raw
  and unacked; `0x80` and above are reliable and need a `0x7F` ack each. See
  [`../protocol/reliable.md`](../protocol/reliable.md).
- **The accept handshake is order-sensitive.** Skipping the first step breaks the second in a
  way that produces no error at all — see gate 3.

## The numbered sequence

| # | Server sends | Size | Transport | Trigger and effect | Status |
|---|---|---|---|---|---|
| 1 | `01 01 00 <slot> <rand15:u32>` | 8 | raw | Client's 42-byte `0x00` connect datagram arrives from an address with **no in-use slot**, passing the version (`short@+2 == 0x17`), not-initialising, not-shutting-down, password, duplicate-name and capacity gates. Marks the slot in-use, records the sockaddr, clamps the client version byte into `owner+0xB128+slot`, copies the 17-byte name to `owner+0x8968+slot*0x11`. | **required** |
| 2 | *(nothing)* | — | — | Client's 1-byte `0x02`. The dispatcher intercepts it **before** the ID switch: for every slot not in-use, whose state is `1`, and whose stored sockaddr equals the sender, it promotes state to `2`. No datagram is emitted. | **required input, no output** |
| 3 | *(nothing on the game socket)* | — | HTTP | The tick sees state `2` and posts `POST /auth/checkserver.pan` with `user=<name>&server=<id>`; transport failure sets state `3`, success re-arms `now + 500 ms`. An emulator wanting parity must answer it or short-circuit the state machine. | conditional (stock build always does it) |
| 4 | `01 02 00 <slot> <synced:dword>` | 8 | raw | The auth verdict arrives. Slot state → `4`. Client side this sets the connected latch, allocates its `0x928`-byte game object, stores the dword as a float at `obj+0x144`, phase word → `2`. | **required** |
| 5 | `0x9B` `[9B][pad][seq:u16][seed:u32]` — the seed is `world + 0x148`, the config word from `global.klw` field #0 | 8 | reliable | Join-sync finds the state-`4` slot whose stored name matches and is not banned, marks it in-use, constructs the Player (`0x36C` bytes), registers it, then pushes the full sync. | **required** |
| 6 | `0x8A` entity data **and** `0x9A` player info | variable / 21 | reliable | Immediately after step 5, loops all 64 slots and for every *other* in-use slot serialises the joiner's entity (measure then fill, guarded `< 0x1E9`) as `0x8A`, followed by `0x9A` carrying the slot byte and the 17-byte name. These go to the **other** players, not the joiner. | required once someone else is online |
| 7 | *(nothing to the joiner)* — client sends `0x97` | 4 | client→server | Spawn placement happens here, not in a packet: the handler resolves the player by slot, finds its chunk, walks up to `0x1000` candidate heights testing blocked/staged, and commits the free spot. | **required input** |
| 8 | chat sink `"<name> joined the game"` | — | via owner vtable `+0x50` | Once per join, guarded by a one-shot flag. **This does reach clients**: the sink is a real `0x88` broadcast to every in-use slot globally, and the leave message comes from the same function. | conditional |
| 9 | `0x80` plus one or more `0x81` fragments | ≤504 each | reliable, each fragment acked separately | The tick drains each player's pending chunk list. Records are a 16-byte header plus payload; under `0x200` bytes sent raw, at or above that zlib-deflated (static zlib 1.2.5) then split into `0x80` plus `0x81` continuations of ≤488 data bytes. First-fragment header carries count, final length and uncompressed length. | **required for a playable world** |
| 10 | `0x09` entity-batch snapshot | 4 + `u16@2` | reliable | Tick-driven batch of nearby entities. The `u16` at offset 2 is a **byte size**, not a count; each record is a `u16` entity id, a `u8` wrapping version, then a variant-2 body of at most 8 bytes. See [`../protocol/serialization.md`](../protocol/serialization.md) for the per-type matrix. | required for other players and mobs |
| 11 | `0x84` region enter/leave queue | variable | reliable | Entries are **region grid X/Y pairs**, count truncated into byte 4, sequence from the per-slot connection word, queue cleared after send. Early flush at 20 entries. | conditional (fires when regions leave view) |
| 12 | world-sync channels `0x05`/`0x06`/`0x07`/`0x08` | 16/24/24/32 | unreliable, one per player per tick pass | A slot receives a channel only if connected, has a Player object, passes the guard byte and has a valid peer address. Channel chosen by `player+0x43`, `+0x4E` and the `0x06`/`0x07` selector. Sequence byte is the single server-wide counter, +1 per pass. | **required for steady state** |

### What the client sends back, in order

| # | Client → server | Notes |
|---:|---|---|
| a | `0x00` (42 B, raw) | built inline in the connection tick; retry budget 3 attempts over 4000 ms |
| b | `0x02` (1 B) | the promote packet — without it the slot never leaves state `1` and the auth post never fires |
| c | `0x7F` ack per reliable packet | `[7F][0][seq:u16]`, sent immediately on receipt. Every `0x9B`, `0x8A`, `0x9A`, `0x80`, `0x81`, `0x09`, `0x84` needs one. An ack does **not** advance the chunk stream — the drain empties the whole pending list in one call |
| d | `0x97` (4 B) | spawn/join, gated on the client's armed flag. Server ignores bytes 1..3 |
| e | `0x9F` (8 B) | state byte plus state word |
| f | `0xAB` (6 B) | view distance; server clamps 6..8, echoes the **old** radius back reliably as `0xAC`, and marks newly visible chunks. This is what makes the initial chunk batch non-empty |
| g | `0x03`/`0x04` (6/7 B, raw) | per-key input state, bypassing the reliable sender |

Live traffic shows `0x97` before the first `0x06` and `0x9F` after it. Neither packet sets
the channel flags, so that ordering is a correlation rather than a mechanism — but honour it
anyway.

### Minimal replacement-server recipe

```
on 0x00 from unknown addr, all gates pass:
    sendto(raw) 01 01 00 <slot> <rand15 LE>          # state[slot] = 1
on 0x02 from that addr:
    state[slot] = 2                                  # emit nothing
    (optionally POST /auth/checkserver.pan; treat immediate "ok" as the verdict)
on verdict ok:
    sendto(raw) 01 02 00 <slot> <worldId dword>       # state[slot] = 4
on join-sync:
    in_use[slot] = 1 ; state[slot] = 0
    allocate Player ; register it
    reliable -> joiner      : 0x9B
    reliable -> each other  : 0x8A (entity) then 0x9A (player info + name)
on client 0x97:
    place the player at a free height in its chunk ; announce the join
on client 0xAB:
    clamp 6..8 ; reliable -> joiner: 0xAC (old radius) ; queue newly visible chunks
each tick pass:
    per-player chunk pending list -> 0x80/0x81 fragments (zlib iff >= 512 B)
    entity batch                -> 0x09
    region queue                -> 0x84
    one world-sync channel/player -> 0x05..0x08, shared seq byte +1
```

Anything omitted after step 4 shows up as one of the hangs below.

## The seven gates, in the order they bite

**1. Peer-address gate — hardest, earliest.** The client dispatcher's first statement compares
the datagram's source IP against a dword the constructor stored from `htonl(...)`. Every
datagram from a different source IP is dropped unopened, in *both* phases. The source *port*
is not compared. An emulator replying from a different socket, interface address, or behind a
NAT translation the client did not send to is invisible: the client retries `0x00` three times
on a 4000 ms timer and reports a disconnect.

**2. Phase gate — pre-connect handles exactly three IDs.** While the connected latch is clear
the dispatcher accepts only `0x01` (keyed on its subtype: `01` stage-1 ack, `02` final accept,
`00` refusal), `0x00` (passed to the UI notify path) and `0x0A` (disconnect, requires length
greater than 18). Everything else — including all world data — is ignored until the latch is
set.

**3. The two-step accept latch — order-sensitive, and the classic hang.** There is a "stage-1
seen" latch. Subtype `0x01` is honoured **only while that latch is clear**; it then sets the
latch, stores the trailing dword as a float and writes phase word 8. Subtype `0x02` is honoured
**only while the latch is set**; it raises the connected latch, allocates the game object and
writes phase word 2.

> An emulator that sends only `01 02 …` and skips `01 01 …` is ignored completely. The latch
> never gets set, the subtype-2 branch never runs, the connected latch stays clear, and the
> client sits in the pre-connect phase forever. Both packets are required, in that order.
> Neither checks the slot byte, so a bogus slot is harmless.

**4. The killed connection-state dispatcher is *not* the world gate.** The function patched at
`0x46B7E0` switched on a screen-state byte. Evidence for what it actually drove: its dead tail
enabled a **UI object**, the patch replaced a queued-message call with a direct store of `2` to
that byte, and a NOP removed one of its writers. In the surviving build the only two writers are
a constructor clear and one store of `2`. **It is a screen/UI state machine, not a world-load
gate** — do not model the hang on it. Its original case bodies are gone with the head patch and
would need the unpatched binary decompiled.

**5. The `0x97` join packet is itself phase-gated.** The builder reads *and clears* a client
flag, forces the phase byte to 3, and sends through the reliable sender. If the connection never
reaches the state that arms that flag, `0x97` is never sent, the server never spawns the player,
and no world data follows. **Resolved:** the flag is `conn + 0x38`, armed once by the `GameEngine`
constructor (`mov byte [eax+0x38], 1` at `0x5236C7`); the `0x97` builder only ever *clears* it, and
the send sits outside that `if` — so the gate is "engine built," not a per-state transition.

**6. Region liveness — `0x84` drives a branch, not a lookup.** The client's `0x84` handler reads
entries eight bytes at a time, buckets them, allocates a region object on a miss, then branches
on liveness: dead path versus live path, the latter setting the region's loaded flag. That is the
same flag the server's unload path clears. A region the client has never been told about stays
unmarked and the spawn/despawn branch picks the wrong arm.

**7. Chunk-stream completion — the buffer only frees on a *short* final fragment.** A `0x80`
whose total is ≥ 489 is not processed; it is staged into a connection-level buffer with a write
position starting at 488, and each `0x81` appends and advances by 488. Only when fewer than 489
bytes remain does the client copy the last piece, hand the buffer to the chunk processor and free
it. A stray `0x81` with no reassembly in progress is ignored.

> Send the compressed batch *and* its terminating short fragment. Send only long fragments and
> the client holds the buffer open indefinitely — no terrain, no crash, no timeout. Related trap:
> the client sizes `0x80` as `16 + byte@+11`, forced to 504 when the total field exceeds 487, so
> a length field that disagrees with the fragment sizing truncates the rest of the datagram.

Supporting gates that discard rather than hang: the world-sync sequence rule drops duplicates
(`delta == 0`) and stale packets (`delta > 0x80`) plus a secondary gap check, so reusing one
sequence value across players or ticks gets the sync silently thrown away; the client's resend
walker gives up after 10 resends and treats that as a disconnect; and the server-side reliable
window overflow is a drop, not a kick.

## Steady-state cadence after join

| What | Period | Transport |
|---|---|---|
| world-sync channel, one per player | **every tick pass** — no separate timer; the tick busy-spins uncapped | unreliable |
| `0x9B` full sync | 60 000 ms | reliable |
| `0x82` heartbeat | **4 000 ms** | reliable |
| region distance cull | 2 000 ms, one slot | internal, emits `0x84` |
| region keep-alive timer | 60 000 ms | — |
| `0xAA` nav sync | every 5th tick | reliable |
| `0xA2` / `0xA3` / `0xAF` | on dirty-mask set, checked each tick pass | reliable |
| `0xA9` | on change of the tracked player field | reliable |
| bounded send drains | 50 ms window — same `timeGetTime`-delta clock as the auth timeout | mixed |
| chunk fragments | whenever the pending list is non-empty | reliable |
| auth retry / deadline | 500 ms / 20 000 ms original (120 000 patched) | — |
| player save | 120 000 ms | disk |
| global autosave | 60 000 ms (2 000 ms under one flag) | disk |
| login-host register | 600 000 ms | HTTP |

The 4000 ms `0x82` heartbeat was not previously documented as a join-adjacent cadence.

## Corrections this page supersedes

- **Who sets the in-use bit.** Earlier pages listed five candidate writers and left it open. It
  is the join-sync function reached through owner vtable `+0x124`, which also retires the auth
  state to `0` in the same branch. None of the five named candidates was it.
- **The auth-timeout state write.** The stack-local that an earlier note couldn't tie to the
  state array is the same field: the timeout loop reads the in-use array and writes `0` on
  timeout.
- **An extra gate in the world-sync block.** The whole `0x05`–`0x08` selection sits inside one
  additional guard byte that [`world-sync.md`](world-sync.md) does not carry. Its byte identity is
  marked provisional below.
- **The spawn frame and `0x09` shapes** were corrected independently on
  [`../protocol/packets.md`](../protocol/packets.md); this page uses the corrected forms.

## Caveats, stated rather than hidden

- Field offsets taken from Ghidra's **bracket form** are int-indexed and differ from explicit
  byte casts by a factor of four. Where a citation comes from bracket form it is provisional;
  the cast form is authoritative. The world-sync guard byte above is one such case — read as an
  int index it would be `0x8C`, not `0x23`.
- **World sync has no timer of its own.** The tick busy-spins uncapped, so the effective rate is
  whatever the machine achieves. Measure it on real hardware rather than hard-coding an interval.
- Unverified and carried forward: the writer of the client flag that arms `0x97`; the original
  case bodies of the killed dispatcher; the gameplay semantics of the `0x82` payload and the
  `0x9B` dword; and the axis mapping for MovingPlatform coordinates.