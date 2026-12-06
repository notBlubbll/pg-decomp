# UDP packet table

Packet ID is byte 0. Sizes are the logical size of one packet.

For the acceptance rules a replacement server must reproduce — coalesced
datagrams, silent truncation drops, and the `0x80` high-bit split between the
unreliable and reliable dispatch slots — see [`coverage.md`](coverage.md), which
audits every opcode against the receive pump's own size table. For the ordered
handshake, the client-side gates that cause hangs, and the steady-state
cadence, see [`../server/join-flow.md`](../server/join-flow.md).

"Dir" shows the direction the packet travels in normal play: C to S is sent by
the client, S to C by the server.

## Connection and session

| ID | Dir | Size | Name | Layout |
|---|---|---|---|---|
| `0x00` | C to S | 42 | Connect | see [`overview.md`](overview.md) section 3 |
| `0x00` | S to C | 8 | Refuse | `[00][00][reason][5 zero bytes]` |
| `0x01` | S to C | 8 | Accept | `[01][00][01][slot][random:u32]` on connect; later accepts use `[01][01][slot][00][id:u32]` and `[01][02][slot][00][id:u32]` |
| `0x02` | both | 1 | Ping | `[02]` |
| `0x0A` | S to C | 19 | Disconnect | `[0A][reason][17 bytes]`, reason 5 = auth failed |
| `0x0B` | C to S | 1 | Disconnect | `[0B]` |
| `0x7D` | C to S | 2 | LAN discovery request | `[7D][flags]`, flags `02` or `03` |
| `0x7E` | S to C | 37 | LAN discovery reply: name 32, max players, current count, password flag, query echo | see [`lan-discovery.md`](lan-discovery.md) |
| `0x7F` | both | 4 or more | Ack | `[7F][flags][seq:u16]`, see [reliable.md](reliable.md) |
| `0xBD` | C to S | 4 | Connect probe | `[BD][00][verLo][verHi]` |

The LAN discovery reply must be exactly 37 bytes. Any other length and the
client shows the server as "Not responding" in its browser.

## World sync (server to client)

| ID | Size | Name | Layout |
|---|---|---|---|
| `0x05` | 16 | WorldSyncCh0 | `[05][seq][posX:f32][posZ:f32][yaw:u16]` |
| `0x06` | 24 | WorldSyncCh1 | `[06][seq][posX:f32][posZ:f32][camX:f32][camZ:f32][yaw:u16]` |
| `0x07` | 24 | WorldSyncCh2 | same shape as `0x06` |
| `0x08` | 32 | WorldSyncCh3 | `[08][seq][posX:f32][posY:f32][posZ:f32][camX:f32][camY:f32][camZ:f32][flags][light]` |

Each channel has its own one-byte sequence counter. The client drops a packet
whose sequence number is more than 128 behind the last one it accepted.

`yaw` packs the facing angle with three flag bits:

```
yaw = (angle & 0xFFF)
    | 0x1000 if flag147
    | 0x2000 if flag66
    | 0x4000 or 0x8000 for state
```

## Client state (client to server)

| ID | Size | Name | Layout |
| ID | Size | Name | Layout |
|---|---|---|---|
| `0x03` | 6 | PlayerState3 | `[03][key:u8][flags:u8][valA:u8][valB:u8][packed:u8]` |
| `0x04` | 7 | InputUpdate | `[04][key:u8][flags:u8][valA:u8][valB:u8][packed:u8][extra:u8]` |
| `0x8E` | 24 | PlayerAction | action value; the server stores a derived byte at the player |
| `0x8F` | 20 | PlayerAction with target | the server reads only bytes 14 to 17 as two small bit fields |
| `0x97` | 4 | PlayerJoin | only the packet ID is used by the server |
| `0x9F` | 8 | StateUpdate | `[9F][3 bytes][state:u8][pad][state:u16]` |
| `0xA0` | 16 | BlockPlace | `[A0][3 bytes][coords:u32][dist:u32][coords:u16][flags:u8]` |
| `0xBC` | 16 | Movement | `[BC][3 bytes][X:i32][Z:i32][extra:u16]` |

`0x03` and `0x04` are the raw per-key input-state updates, not heartbeats. The
client builds them inline in the connection tick `0x526DC0` and sends them with
`sendto`, bypassing the reliable sender. `0x03` is 6 bytes and `0x04` is 7, with
the same field shape plus one extra byte. Byte 0 is the opcode; byte 1 is a key
index the server compares against its own base at `dispatch + 0x3430` and masks
with `0x3F`; byte 2 is a modifier flag byte; bytes 3 and 4 are two clamped
input values; byte 5 packs their high bits plus one flag.

The server writes them per slot into four parallel arrays at
`slot*0x150 + 0x5D34`, `+0x5DF4`, `+0x5DB4` and `+0x5E34`, indexed by the key,
and a fifth byte at `+0x5D74` is generated server-side by `0x4E7730` rather
than read from the packet. The 7-byte `0x04` variant also rewrites the opcode
to 4 internally, and the server's handler for both is
`FUN_0049e0f0`'s `case 3` / `case 4`.

The reliable heartbeat is a different packet: `0x93`, which does go through the
client's reliable sender `0x52E5F0`.

## Player actions (client to server)

The server acts only on the IDs listed here and in the section above. See
[`../server/handlers.md`](../server/handlers.md) for what each one does.

| ID | Size | Name | Fields the server reads |
|---|---|---|---|
| `0x85` | 20 | Block placement | two coordinates in units of 1/64 block |
| `0x86` | 20 | Interact | same coordinate form as `0x85` |
| `0x87` | up to 134 | Chat or console command | `[87][3 bytes][len:u8][text]` |
| `0x91` | 8 | Move inventory item | `[91][3 bytes][count:u16][src:u8][dst:u8]` |
| `0x92` | 8 | Drop item | `[92][3 bytes][count:u16][slot:u8]` |
| `0x93` | 6 | Select hotbar slot | `[93][3 bytes][slot:u8]` |
| `0x94` | 8 | PlayerAction94 | not yet decoded |
| `0x98` | 20 + 2n | Blueprint outline | base X i32 @4, base Z i32 @8, two 12-bit values across bytes 14–16, count `p17 & 0x3F`, then n delta pairs |
| `0x99` | 20 | Blueprint place | same 14–16 packing repacked as `[u16 B][u16 A]`; bytes 17–19 must all be zero |
| `0x9C` | 24 | Block request | `[9C][3 bytes][chunk:8][record:12]` |
| `0x9D` | 20 | Block request, second form | `[9D][3 bytes][chunk:8][record:8]` |
| `0xA1` | 6 | Use held item | `[A1][3 bytes][arg:u16]` |
| `0xA4` | 6 | Equipment or item combination | `[A4][3 bytes][mode:u8]` |
| `0xA7` | 6 | Set player byte | `[A7][3 bytes][value:u8]` |
| `0xAB` | 6 | View distance | `[AB][3 bytes][distance:u8]`, clamped to 6 to 8 |
| `0xB0` | 20 | Blueprint paste | box origin + 6-bit extents, 2-bit orientation; **not** a vehicle packet |
| `0xB1` | 8 | Move item into container | `[B1][3 bytes][destContainerId:u16][srcSlot:u16]` |
| `0xB8` | 6 | Use item | `[B8][3 bytes][item:u16]` |
| `0xB9` | 8 | Use item with action | `[B9][3 bytes][item:u16][action:u8]` |

The ID `0xAA` was seen in captures going from client to server. The server has
no handler for it, so it is ignored.

## World data (server to client)

The server function that builds each of these packets is listed in
[`../server/outbound.md`](../server/outbound.md).

| ID | Size | Name | Layout |
|---|---|---|---|
| `0x09` | variable | EntityBatchUpdate | `[09][flags][entryBytes:u16][entries]` |
| `0x80` | 504 max | ChunkData, first fragment | see [chunks.md](chunks.md) |
| `0x81` | 496 max | ChunkData, continuation | `[81][7 bytes][data]`, no fragment-size field; see [chunks.md](chunks.md) |
| `0x96` | 16 | PositionNotice | `[96][00][seq:u16][newX:i32][newZ:i32][flag:u8][yaw:u8][2 pad]` |
| `0x9A` | 22 (21 emitted) | JoinPlayerInfo | `[9A][00][seq:u16][slot:u8][name:16]` |

`0x9A` was listed as "WorldRegionData". It is the **join player-info** packet: a slot byte gated
below `0x40`, then a 16-byte name taken from the stride-`0x11` name array. It goes to the *other*
slots, and the client stores it at `ctx + slot*0x11 + 0x212`.

Note the validator expects **22** bytes while the builder emits **21** — pad the frame, and the
mechanism is now known: the client's per-opcode size table hard-codes 22 for `0x9A` (exactly
`5 + 17`, the frame with the name at its full stride including a terminator the builder never
sends), and the receive pump **drops the rest of the datagram** when a packet's available bytes are
fewer than the expected size. So a 21-byte `0x9A` at the end of a datagram is lost outright, and a
coalesced one makes the client eat a byte of the next frame. Emit 22 bytes: the name field is 17
wide in the handler (`ctx + slot*0x11 + 0x212`), so the 16-byte copy is the side that truncates.
That is one
of two such mismatches found in this sweep; the other is `0xA9`, where the table assigns the shared
fixed-6 size class (`0xa1`–`0xa4`, `0xa7`, `0xa8`, `0xab`–`0xae`, `0xb6`, `0xb8` are all 6) and the
builder emits 5 — keep the pad byte. Both are silent in normal operation because the client reads
only what it needs, but a strict sender should match the table rather than the builder.
| `0xA2` | 6 | HealthPush | `[A2][00][seq:u16][health:u16]` from `player + 0x58` |

The stat's identity is now known: `player + 0x58` is the **health word** — the same field the block
validators reject on when it is zero ("dead"). The client applies it through the local player's
`vtable + 0x148` setter, which is what earlier notes could only describe as "a virtual setter". Its
sibling `0xA3` carries a regenerating resource current-value from `player + 0x31C`, clamped by the
client against a maximum at `+0x322` and stored at `+0x324` — the regenerate-toward-cap signature.
Do not conflate that server-side `+0x31C` with the client's own two state bytes at the same offset,
which `0xA8` writes.
| `0xA5` | 20 + L | AreaData | `[A5][00][seq:u16][Y:u16][pad:2][X:u32][Z:u32][len:u8][pad:3][blob:L]` |

Axis order is settled: the `u32` at offset 8 is **X**, the `u16` at offset 4 is **Y / up** (a
blended middle coordinate, excluded from all grid math), and the `u32` at offset 12 is **Z**.
Values are rounded floats, so emit `round(coord)` in each slot — and the rounding is
half-away-from-zero, not to-nearest-even, because the builder adds or subtracts `0.5` from
`0x52B4E0` according to the sign before calling `FUN_0051A030`.

**The shipped server misplaces this blob.** Its own length field (offset 16), its send-size
calculation (`L + 20`) and the client's parse all agree on a 20-byte header — but its blob copy
destination is offset **17**, three bytes early, so the first three blob bytes are lost into the
pad zone and the client ingests three bytes of uninitialised stack as the blob tail. The
layout row above is the *correct* one and is what an emulator must emit; see `server/outbound.md`
for the instruction-level proof and the arithmetic.

**One asymmetry to be aware of rather than reproduce blindly:** the server builder copies its
blob to offset 17 while both clients' validators and the receiver read offset 20. Emit at 20 —
that is what a client accepts — but do not assume the two sides agree about where the payload
starts.
| `0xB2` | 24 | AttributeBulk | `[B2][00][seq:u16][key:u32 as two u16][seconds:u16][plane1 ×4][plane2 ×4][flags:u8][finalise:u8]` |
| `0xB3` | 10 | AttributeSingle | `[B3][00][seq:u16][key:u32][valueA:u8][valueB:u8]` |

`0xB2` and `0xB3` are two forms of one setter, `FUN_00481380(mgr, key, valueA, valueB, ctx)`.
`0xB3` proves the shape unambiguously: its key is the `u32` at offset 4 and its two value bytes
are the low and high halves of the `u16` at offset 8 — **two separate bytes, not an interleaved
pair**.

**A correction to this page.** An earlier version described `0xB2`'s eight record bytes as pairs
`(byte 12+i, byte 16+i)`. That is wrong. The client stages packet bytes 14–17 into one buffer and
reads the second operand four bytes further, giving **three parallel planes**: state/mode, then
four `valueA` bytes at 14–17, then four `valueB` bytes at 18–21, under one shared key. Byte 22 is
the finalise flag; the `u16` at offset 8 is staged but never read by the client. The server's
emit site is pinned raw at `0x4A163F`–`0x4A176F`.
| `0xBB` | 16 | WarpDestinationRemove | `[BB][00][seq:u16][u32 keyA][u32 keyB][u16 keyC][u16 pad]` — the triple keys one entry in the client's warp registry; the client deletes it and rebuilds its `warp_N` HUD buttons. `pad` is unused |

**Three names on this page were wrong and are corrected here.** An earlier version
called `0x96` "WorldInit, 310 to 509 bytes", `0xA2` "WorldDataA2" and `0xA5`
"WorldRegionDataA5". None of them is world initialisation:

- **`0x96` is a per-player position notice**, 16 bytes, sent on any server-side
  relocation — spawn placement, teleport, or an accepted movement update. The flag byte
  means "this moved you, re-run visibility". The yaw byte is
  `round(angleRad / π * 128 + 256.5)` truncated, and **the client drops the `+256.5`
  bias** — replicate the server formula verbatim rather than "fixing" it.
- **`0xA2` is a player stat change**, driven by the dirty-mask byte at `player + 0x32E`.
- **`0xA5` is area data**: three quantised coordinates plus a blob, broadcast to every
  player watching the region through the same viewer gate `0xA6` uses. Which axis each
  coordinate is could not be settled; send `round(coord)` in each slot.

**The real join-time initialisation path is chunk data (`0x80`/`0x81`), snapshot
section `0x09`, player info `0x9A` and the region queue `0x84`.** There is no join-only
burst packet.

`0xA2`, `0xA3` and `0xAF` are three arms of that one dirty byte, cleared after the
checks: bit 0 → `0xA2` from `player + 0x58`, bit 1 → `0xA3` from `player + 0x31C`
(clamped against a companion bound on the client, the signature of a regenerating
resource), bit 2 → `0xAF` from `player + 0x328`. The stat names are not recoverable from
these dumps — the client only routes them through virtual setters.

## The `0x84` region-crossing queue

`0x84` is **not** an entity visibility queue. It is a region enter/leave
notification, and each entry is a **pair of region-grid coordinates**, not an
entity id.

`0x4A33A0` sends it, draining a per-player queue whose begin pointer is at
`owner + slot*0x10 + 0x8448` and whose end is at `+0x844C`. That base is a
64-element array of 0x10-byte vector headers, one per slot. Entry count is
`(end - begin) / 8`, truncated to packet byte 4 and copied verbatim from offset
5; the sequence comes from `owner + slot*4 + 0x5AC4`. The queue is cleared after
the send, and the sender bails out when the slot at `owner + slot + 0x5484` is
inactive.

`0x4A3240` pushes, storing exactly `(param_1, param_2)` as the two 32-bit halves
of an entry, with a dedupe check against existing entries and an early flush
through owner vtable slot `+0x12C` when the queue reaches 0xA0 bytes (20
entries).

**The two halves are region X and region Y.** A region is 64 world units per
side, so these are grid coordinates, not block coordinates. Two callers push,
both through owner vtable slot `+0x128`:

| Caller | When |
|---|---|
| `0x4EC1F0` | **region unload** — this function destroys its argument, freeing the record and evicting it from the hash. It is not an entry path |
| `0x4EEC50` | a periodic distance cull — entries beyond squared distance `0x86` are dropped from the viewer count and pushed |

Neither caller is reachable by name; both dispatch virtually off the same owner
object that carries `+0x12C`.

On the client, the handler loops the entries and passes each pair unchanged to
`0x5A8760`, the region lookup and create, which buckets by
`((x & 7) * 8) + (y & 7)` — the same 64-bucket hash the server uses. On a miss it
allocates a 0x1EA0-byte region object; the server's equivalent allocates 0x1E9C.
The client then branches on region liveness into a spawn or despawn path.

So a replacement server must emit `0x84` when a region leaves a player's view,
carrying that region's grid X and Y.

An earlier version of this page said `0x4EC1F0` was the region *entered* path.
That is wrong: it frees its argument.

### The region object

A region record is `0x1E9C` bytes server-side and `0x1EA0` on the client, built
by `0x412D80(obj, X, Y, mode)`:

| Offset | Size | Field |
|---|---|---|
| `+0x00`, `+0x04` | 4 each | grid X and Y |
| `+0x20` | 1 | loaded flag, cleared by the unload path |
| `+0xC8` | 1 | transient or reserved gate, initialised to 1. Unload, the distance cull and the lookup all require it to be zero |
| `+0xC9`, `+0xCA` | 1 each | a grace countdown pair, reset to 1 and 1 by the sweep |
| `+0xCD`..`+0x10C` | 64 | per-slot viewer counts, one byte per slot |
| `+0x10D` | 1 | region-wide viewer counter |
| `+0x110`..`+0x190F` | 0x1800 | 1536 block or tile entries |
| `+0x191A`..`+0x1B19` | 0x200 | a 64×64 occupancy or dirty bitmap |
| `+0x1D2C`, `+0x1D30`, `+0x1D34` | 4 each | a vector of 0x34-byte shared-edge entity records linking to the four orthogonal neighbours |
| `+0x1D6C`, `+0x1D70` | 4 each | the viewer-sync list pointer and its pending count |
| `+0x1E94` | 4 | deferred-respawn table present |

Regions are created only by `0x4EBD90` — capped at 255 entries per hash bucket,
with no LRU eviction — or adopted and replaced by `0x4EC080`. Unload is real and
has three tiers, including a sweep that unloads everything in `0x4F2860` over a
per-slot array at `mgr+0x984`. Keep-alive is driven by the viewer counts, an 8×8
window check against the player's own grid cell, and a 60000 ms timer in
`0x4EC540`.

The distance cull runs from the network tick `0x4A0310` against each player's own
grid cell at `player + 0x74`/`+0x78`, keeps the immediate neighbouring ring
visible by measuring `|Δ| - 1`, and drops regions beyond squared distance
`0x86` — a radius of about 12 regions, or 768 world units.
seed, or `0x0B` was sent).

## Entities (server to client)

| ID | Size | Name | Layout |
|---|---|---|---|
| `0x82` | 6 | Keepalive | `[82][00][seq:u16][connWord:u16]` — **not a despawn** |

`0x82` was listed as "EntityDespawn" here. It is not. It is the **4000 ms reliable keepalive** the
tick emits per connected slot, carrying a word from the connection object. The client's handler is
a single instruction that stores the `u16` into its own connection state, with **no sequence check**
— so it is a liveness ping, not world data. An emulator that omits it may see peers time out; one
that treats it as a despawn will delete entities every four seconds.
| `0x83` | 12 | EntityTargetSet | `[83][id:3][target1:u32][target2:u32]` |
| `0x89` | 12 + body | EntitySpawnBroadcast | `[89][pad][seq:u16][entityId:u16][type:u16][class:u8][pad][bodySize:u16][body]` |
| `0x8A` | 12 + body | EntityEnterView | identical frame to `0x89` |
| `0x8B` | 6 | Despawn | `[8B][id:3][u16]` |
| `0x8C` | 6 | Despawn / player-left | `[8C][00][seq:u16][payload:u16]` — payload is an **entity id** for a destroy, but a **slot number** when a player leaves |

The despawn selector is `entity + 7`: clear sends `0x8C` for a plain destroy, set sends `0x8B`,
where the client additionally calls two vcalls on the entity before destroying it. Note the
overload on `0x8C` — the same opcode carries an entity id in one case and a slot number in the
other, so a receiver must disambiguate by context, not by payload shape.
| `0x90` | variable | InventoryUpdate | sent after an inventory change |
| `0x95` | 6 | Reject / request-cancel | `[95][uninit][seq:u16][tag][uninit]` — byte 4 **echoes a byte from the originating client packet**, it is not a server-assigned reason code |

**`0x95` is not a reason-code channel.** The server never invents a reason: every emitter
copies a byte out of the packet that triggered it, and the client consumes it as a
**pending-request tag** to cancel the matching outstanding request. The echo positions are:

| Incoming packet | Byte echoed into `0x95[4]` |
|---|---|
| `0x85` block place, immediate path | **packet byte 16** |
| `0x85` deferred path (tick revalidation) | record byte 12, which holds the same packet byte 16 |
| `0x86` interact / harvest | packet byte 16 |
| `0x8E` action with held item | packet byte 18 |
| `0x8F` place / target action | packet byte 14 |
| `0x9C` block hit/break | last byte of the block record (byte 23) |
| `0x9D`, second form | last byte of its record (byte 19) |

**Correction:** an earlier version of this table gave packet byte 12 for both `0x85` paths.
That came from reading `param_1[3]` as the echo source; the dispatcher actually passes
`local_1e0 = param_1[4]`, i.e. bytes 16–19, and casts it to a char — so the echoed byte is 16
on both paths. The same dword supplies the deferred path's predicted-sequence compare, which
takes its high byte (byte 17).

So an emulator must echo the *same byte position* the real server does, or the client will
fail to match and cancel the wrong outstanding request. Two emitter origins exist in total:
the shared builder at five call sites, plus one inline site in the tick for the deferred
`0x85` revalidation path.
| `0x9B` | 8 | WorldSeedSync | `[9B][pad][seq:u16][seed:u32]` — byte 1 is uninitialised padding, bytes 2–3 are the connection sequence word, not an id |
| `0x9E` | 8 + L | NamedRecordPush | `[9E][00][seq:u16][len:u8][kind:u8][key:u16 echo][text:L]`, L ≤ 47 |

The kind byte now has meanings: **0 = `BlueprintMetadata`** (sent when the player asked with
`0x8D`) and **1 = `PatternMetadata`** (asked with `0x8F`). It is not an arbitrary tag — it is the
record's class-id getter, verified as `xor eax,eax; ret` and `mov eax,1; ret` in both binaries
(client `0x4C3EC0` / `0x4B2170`, server `0x401C40` / `0x47C020`).

The `0x9B` payload is the **world config seed word**, not a tick or an uptime. The builder
`0x4A31B0` copies `world + 0x148` raw — and the sole writer of that field is the `global.klw`
load (field #0, described in `game/saves.md` as the seed / world id; the shipped save carries
`0x000A98AE` = 694,446). No runtime writer advances it, so it is near-constant per world. Its only
functional consumer is a 250000..590000 band gate in the region sweep, and the client mirrors it
raw to session `+0x148` and reads nothing else from it. An emulator can treat it as an opaque
world-seed word; any in-band value preserves the reference behaviour.

The `0x8D` tag byte is the **operation tag doubling as the subject entity's serializer subop**: the
builder writes it at offset 6 after the fill call, and it is the same value passed as the
`vtable+0x14(entity, ctx, variant=1, subop)` argument that produces the blob. Byte 7 is
**uninitialised padding** — no producer writes it in any branch of the builder — but it leaks into
the client's subop argument, which is formed from packet bytes 6–7 as one `u16`. A strict emulator
should send the tag in byte 6 and **zero in byte 7**, which is the deterministic equivalent and
matches every serializer arm that compares small constants.
| `0xA3` | 6 | PlayerStatChange | `[A3][00][seq:u16][value:u16]` from `player + 0x31C` |
| `0xA6` | 6 + 2N | EntityList | `[A6][00][seq:u16][count:u8][pad:u8][N x u16]`, N between 2 and 9 inclusive |

Both ends gate identically on that range, the ids come from `entity + 4` starting at offset 6, and
the recipient gate is `vtable + 0x60(slot, 1)` **and** `region + 0xCD[slot] == 1`. As with the
snapshot section, a bad id aborts the whole list rather than skipping that entry. Validator and
builder agree exactly.
| `0xA8` | 6 | IndexedStateSet | `[A8][00][seq:u16][value:u8][selector+compare:u8]` |

Byte 4 is the stored value. **Byte 5 does double duty**: its bit 7 selects which of the client's
two state bytes to write, and its low 7 bits are what the client compares against its own field
before applying anything. That was ambiguous in pseudocode and is now settled by raw
disassembly — the compare reads byte 5 (`movzx ecx,[esp+0x1d]` at `0x526313`, masked `& 0x7F`,
with a `+0x26` bias applied on both sides so it cancels), the index comes from `shr ecx,7` at
`0x526332`, and byte 4 is only stored (`0x52633E`).
| `0xA9` | 6 or more | ServerQuery | `[A9][id:3][type:u8][pad:u8]` |
| `0xAC` | 6 | ViewRadiusAck | `[AC][00][seq:u16][oldRadius:u8][newRadius:u8]` — replies to `0xAB` |
| `0xAD` | 6 | EntityActed | `[AD][00][seq:u16][entityId:u16]` — the full `u16`, used as a client lookup key |

One wording correction from verification: the **recipient slot is an explicit builder argument**,
not derived from the entity. The payload id resolves on the client through the same accessor the
entity list uses, and feeds a reaction pass that is suppressed when the entity is already the local
player's focus.
| `0xAE` | 6 | OwnerStateSet | `[AE][00][seq:u16][value:u8]` applied to the receiver's own player |
| `0xAF` | 8 | StatNudge | `[AF][00][seq:u16][value:u32]` — **payload ignored by the client** |
| `0xB4` | 24 + L | NamedEntityState | `[B4][00][seq:u16][state:4][coordA:u32][coordC:u32][coordB:u16][handles:2][flags:u8][nameLen:u8][tail:2][name:L]` |

**A real builder/receiver skew exists on this packet and is documented rather than smoothed over:**
the server writes the name at offset 22, while the client stages its copy from offset 24 but then
*displays* from offset 22. Both ends agree on the length byte and on where the visible text comes
from, so behaviour matches in practice — but an emulator that copies the server's offsets blindly
will place the name differently from the reference implementation.
| `0xB5` | 34 | StateRecordsBulk | `[B5][00][seq:u16][4 x 7-byte records][u16]` |
| `0xB6` | 6 | StateRecordsClear | `[B6][00][seq:u16][arg:u16]` — mode-0 arm of what `0xB5` does in mode 1 |

The payload word is **entirely dead client-side**: the handler stores the header and calls the same
apply function `0xB5` ends with, in mode 0 with no data. On the server it also carries a handler
word and arms a 10-second timer. Send anything; nothing reads it.
| `0xB7` | 18 | QuestEvent | `[B7][3 bytes][u32][u32][u32][u16]` |

**`0x9E` was named "BlockUpdate" and is not one.** Neither of its two builders writes a
coordinate, a float, a block id or a chunk reference, and the client handler contains no
world-mutation code. It pushes a **variable-length inline text record** addressed by a
16-bit key and a kind byte (`0` if the player asked with `0x8D`, `1` if with `0x8F`).
Total size is `8 + L`, agreed independently by both binaries' validators, and `L` must
stay under 48 because the server's own scan stops at 48 while the client truncates at
47. Sending it has a side effect an emulator must reproduce: the record carries a
**16-bit viewer mask**, and delivering `0x9E` subscribes the receiving slot to that
record. Skip the registration and later updates go to the wrong players.

**`0xB4` is the only member of this family that carries a name**, and it is not a batched
`0x09` entry — different offsets, different format. Its flag byte has five exercised bits:
bit 0 present (clear means *removal*, and no coordinates or name are read at all), bit 1
linked update through the entity resolver, bit 2 forwarded as a boolean, bits 3 and 4 mark
coords A and C as fractional (add 0.5). `0xB5` and `0xB6` are one mechanism with two arms
— four state records, or a reset — and both route through the same apply function.

`0xB2` and `0xB3` are likewise two forms of one attribute setter: the four-record bulk form
with a packed identity word and a finalise flag, and the single-record form. They are
emitted when a quest event gets **claimed** by a handler; an unclaimed event is retained in
a 64-bit pending bitmap at `owner + 0x950`/`+0x954` and retried rather than dropped. An
earlier note here attributed that selection to the network tick reading a per-player queue
type, which is not where the selector lives.

`0xAD` resolves its recipient from `u16 @ entity + 4` and carries that same `u16` as a
client-side lookup key; an earlier note called it "the low byte of the acting entity's id",
which understates it. `0xAF` is live but payload-dead: the client ignores the dword and only
sets a status bit.

In `0x09` the `u16` at offset 2 is the size in bytes of the entry area, not a count.
Each record is a **`u16` entity id** — not a type id, an earlier version of this page had
it wrong — followed by a **`u8` wrapping version byte**, then the variant-2 body for that
entity's class.

**The largest variant-2 body is 8 bytes.** An earlier claim of "3 to 20 bytes depending on
the entity type" is disproved: core movers are 6 bytes total, Monster and Player are 8 with
incompatible internal splits, DroppedItem/ArrowProjectile/PeekEye are 7, MovingPlatform is
a custom 6, and every fixture, static or v0-only class emits a bare 3-byte record with no
body at all. The full per-type emission matrix is in
[`serialization.md`](serialization.md).

Two transport facts matter for an emulator. The section rides coalesced inside datagrams of
at most 512 bytes, either behind `0x7F` ring acks or appended to world-sync packets, on a
roughly 50-tick burst cycle. And the client has an **abort rule**: if an entity id fails to
resolve through its lookup accessor, it breaks out of the *whole* section rather than
skipping that record — so one stale id silently drops every subsequent entity in the batch.

## Inventory, chat, events (server to client)

| ID | Size | Name | Layout |
|---|---|---|---|
| `0x84` | variable | InventoryData | `[84][3 bytes][count:u8][pad:u8][count x 8 bytes]` |
| `0x88` | variable | Chat | `[88][uninit][per-receiver seq:u16][len][text]`, len ≤ 126, fixed 128-byte copy |

Chat has **no plain-message path**: the inbound `0x87` case is inlined in the dispatcher and
every payload goes through the command tokenizer, so unrecognised text dies silently and only
the `say` command broadcasts. The broadcast sink sends to **every in-use slot globally**, with a
per-receiver sequence number and a fixed 128-byte copy of the text. Join and leave messages are
real `0x88` packets from that same sink — "<name> joined the game" and "<name> left the game" —
so they are not merely cosmetic console output.

**One fidelity trap:** the length byte sits at offset 4 but the client renders its text starting
at offset **6**. Stock clients therefore eat the first character of anything sent with the
"obvious" layout. A replacement server must pad the frame so the visible text lands at byte 6 —
total frame 134 bytes for a full-length message — or every chat line will be one character short.
| `0x8D` | variable | EntityStatePush | `[8D][pad][seq:u16][key:u16][tag:u8][pad:u8][len:u16][blob ≤ 0x1E8]` — blob at offset 10 |

`0x8D` was listed as "BlockModify" carrying an XYZ coordinate word. **That is wrong on both
counts.** It is an entity state-change push: a `u16` key taken from `entity + 4`, a tag byte, a
gap byte, a length and a blob, serialised through the entity's `vtable + 0x14`. It goes to
observers **excluding the owner**, and the validator's `u16 + 10` rule matches cleanly. The
XYZ packing described earlier belongs to a different packet and does not apply here.
| `0x90` | variable | InventorySync | `[90][uninit][seq:u16][ctrl:u16][TLV stream from offset 6]` |

`0x90` carries inventory changes as a **TLV stream**, not fixed-size entries. The `u16` at
offset 4 is a **payload byte count**, and both binaries' validators compute the size as
`(u16 & 0x1FF) + 6`; earlier notes here describing `count × 4 bytes` entries, and the client
page's `6 + 7 × count`, are both refuted — neither multiplier appears anywhere. Control bits:
bit 9 (`0x200`) forces the send, and bits 10–15 carry a context word the block-place validator
fills from the client's own packet bytes 12–15. Each TLV is a slot index byte followed by that
slot's data, length taken from a tag→length table, emitted in slot order over the player's 56
dirty-masked 7-byte records. The stream flushes at 488 bytes, so a large batch becomes several
packets. It goes **only to the acting player** — no broadcast, no region gating — the masks are
cleared afterwards so each change is reported exactly once, and every changed slot additionally
triggers a parallel `0x9E` metadata push.
| `0xBA` | 16 + L | NamedDefinitionNotice | `[BA][uninit][seq:u16][id:u32][word1:u32][rec8][rec9][seconds:u8][nameLen:u8][name:L]` |

`0xBA` is the tick's **fallback for entity-detail updates no handler claimed**. The every-5-tick
walk tries to claim an update through the quest chain, which picks `0xB2`–`0xB6` by type; when
nothing claims it, the named-definition record is sent instead. The client registers it by id,
using `seconds × 1000` ms as a duration and firing a notification event when the seconds field is
zero. The two dwords at offsets 4–11 are staged into the packet but the flags dword is
observably ignored by this client build. An earlier note here described the tail as a
count-prefixed sub-block; the mechanic was right but the reading was wrong — the "count" *is*
the name length and the trailing block *is* the name string.

In `0x8D` the coordinate word packs X in bits 0 to 9, Y in bits 10 to 19 and Z
in bits 20 to 31.

In `0x88` the text starts at offset 5.

## Not used by the server

The server ignores every packet ID not listed above. Its inbound handler
table maps all other IDs to a handler that does nothing. See
[`../server/handlers.md`](../server/handlers.md).
