# UDP packet table

Packet ID is byte 0. Sizes are the logical size of one packet.

"Dir" shows the direction the packet travels in normal play: C to S is sent by
the client, S to C by the server.

## Connection and session

| ID | Dir | Size | Name | Layout |
|---|---|---|---|---|
| `0x00` | C to S | 42 | Connect | `[00][00][verLo][verHi][name:16][seed:4][world:18]` |
| `0x00` | S to C | 8 | Refuse | `[00][00][reason][5 zero bytes]` |
| `0x01` | S to C | 8 | Accept | `[01][00][01][slot][random:u32]` on connect; later accepts use `[01][01][slot][00][id:u32]` and `[01][02][slot][00][id:u32]` |
| `0x02` | both | 1 | Ping | `[02]` |
| `0x0A` | S to C | 19 | Disconnect | `[0A][reason][17 bytes]`, reason 5 = auth failed |
| `0x0B` | C to S | 1 | Disconnect | `[0B]` |
| `0x7D` | C to S | 2 | LAN discovery request | `[7D][flags]`, flags `02` or `03` |
| `0x7E` | S to C | 37 | LAN discovery reply | `[7E][name:32][00][max:u8][00][current:u8]` |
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
|---|---|---|---|
| `0x03` | 6 | PlayerState3 | `[03][seq][4 bytes]` |
| `0x04` | 7 | PlayerState4 | `[04][3 bytes][u16][u8]` |
| `0x8E` | 24 | MoveAnim | movement plus animation bits |
| `0x8F` | 20 | PlayerPosition | `[8F][seq:u32][x:u32][y:u32][z:u32][yaw:u32]` |
| `0x97` | 4 | SmallStateUpdate | `[97][61][00][00]` |
| `0x9F` | 8 | PlayerState9F | `[9F][00][01][00][01][FA][8A][08]` |
| `0xA0` | 16 | PlayerStateA0 | player state |
| `0xBC` | 16 | PlayerData | `[BC][seq][slot][hp:i32][maxHp:i32][u32]` |

The `0x03` heartbeat starts only after world sync begins, about once a second.

## Player actions (client to server)

| ID | Size | Name |
|---|---|---|
| `0x85` | 20 | Chunk request |
| `0x86` | 20 | Chunk request variant |
| `0x87` | variable | Inventory transfer, text starts `say "..."` |
| `0x91` | 8 | PlayerAction91 |
| `0x92` | 8 | PlayerAction92 |
| `0x93` | 6 | PlayerAction93 |
| `0x94` | 8 | PlayerAction94 |
| `0x99` | 20 | EntityDataUpd |
| `0x9C` | 24 | ChunkDataReq |
| `0x9D` | 20 | ChunkDataReq variant |
| `0xA1` | 6 | `[A1][seq:u32][arg:u16]` |
| `0xA4` | 6 | SmallActionA4 |
| `0xA7` | 6 | SmallActionA7 |
| `0xAA` | variable | `[AA][3 bytes][u32][u32][u32][count = u32[0x0C] >> 24][count bytes]` |
| `0xAB` | 6 | `[AB][seq:u32][arg:u16]` |
| `0xB0` | 20 | EntityInteractB0 |
| `0xB1` | 8 | PlayerActionB1 |
| `0xB8` | 6 | `[B8][seq][id:u16]` |
| `0xB9` | 8 | `[B9][seq][id:u16][action][arg]` |

## World data (server to client)

| ID | Size | Name | Layout |
|---|---|---|---|
| `0x09` | variable | EntityBatchUpdate | `[09][flags][entryBytes:u16][entries]` |
| `0x80` | 504 max | ChunkData, first fragment | see [chunks.md](chunks.md) |
| `0x81` | 496 max | ChunkData, continuation | `[81][3 bytes][fragSize:u32][fragment]` |
| `0x96` | 310 to 509 | WorldInit | world and region data |
| `0x9A` | 22 | WorldRegionData | `[9A][3 bytes][index:u8][3 bytes][u32][u32][u32][u16]` |
| `0xA2` | variable | WorldDataA2 | world and region data |
| `0xA5` | variable | WorldRegionDataA5 | `[A5][3 bytes][u32][u32][u32][count:u32][count bytes]` |
| `0xB2` | 24 | WorldEventB2 | `[B2][3 bytes][u32][u32][u32][u32][u32]` |
| `0xB3` | 10 | WorldEventB3 | `[B3][3 bytes][u32][u16]` |
| `0xBB` | 16 | WorldEventBB | `[BB][3 bytes][u32][u32][u32]` |

A world init of only 16 bytes means the handshake went wrong (missing world
seed, or `0x0B` was sent).

## Entities (server to client)

| ID | Size | Name | Layout |
|---|---|---|---|
| `0x82` | 6 | EntityDespawn | `[82][id:3][field:u16]` |
| `0x83` | 12 | EntityTargetSet | `[83][id:3][target1:u32][target2:u32]` |
| `0x89` | variable | EntitySpawn | `[89][id:3][u32][u16][nameLen:u16][name]` |
| `0x8A` | variable | EntityAnim | `[8A][id:3][u32][u16][animLen:u16][anim]` |
| `0x8B` | 6 | Despawn | `[8B][id:3][u16]` |
| `0x8C` | 6 | Despawn | `[8C][id:3][field:u16]`, low 6 bits of field = slot |
| `0x95` | 6 | EntityDamage | `[95][id:3][value:u16]` |
| `0x98` | variable | EntitySpawnUpdate | `[98][3 bytes][u32][u32][u32][count:u8][count x u16]` |
| `0x9B` | 8 | EntityAction9B | `[9B][id:3][value:u32]` |
| `0x9E` | variable | QuestData | `[9E][id:3][len:u8][3 bytes][data]` |
| `0xA3` | 6 | EntityCounter | `[A3][id:3][counter:u16]` |
| `0xA6` | variable | EntityList | `[A6][id:3][count:u8][pad:u8][count x u16]` |
| `0xA8` | 6 | EntitySlotUpdate | `[A8][id:3][slot:u8][flags:u8]` |
| `0xA9` | 6 or more | ServerQuery | `[A9][id:3][type:u8][pad:u8]` |
| `0xAC` | 6 | EntityActionAC | `[AC][id:3][action:u8][arg:u8]` |
| `0xAD` | 6 | EntityActionAD | `[AD][id:3][arg:u16]` |
| `0xAE` | 6 | EntityActionAE | `[AE][id:3][arg:u16]` |
| `0xAF` | 8 | EntityActionAF | `[AF][id:3][arg:u32]` |
| `0xB4` | variable | EntityState | `[B4][id:3][u32][x:i32][y:i32][u32][flags:u8][nameLen:u8][name]` |
| `0xB5` | 34 | BulkEntityState | `[B5][id:3][4 x 7 bytes][u16]` |
| `0xB6` | 6 | EntityEventB6 | `[B6][id:3][arg:u16]` |
| `0xB7` | 18 | QuestEvent | `[B7][3 bytes][u32][u32][u32][u16]` |

In `0x09` the `u16` at offset 2 is the size in bytes of the entry area, not a
count. Each entry is a `u16` type ID, a `u8` counter, then 3 to 20 bytes that
depend on the entity type.

## Inventory, chat, events (server to client)

| ID | Size | Name | Layout |
|---|---|---|---|
| `0x84` | variable | InventoryData | `[84][3 bytes][count:u8][pad:u8][count x 8 bytes]` |
| `0x88` | variable | Chat | `[88][seqLo][seqHi][00][len][text]` |
| `0x8D` | variable | BlockModify | `[8D][3 bytes][xyz:u32][len:u16][data]` |
| `0x90` | variable | BlockInventoryUpd | `[90][3 bytes][count:u16 & 0x1FF][count x 4 bytes]` |
| `0xBA` | variable | Notification | `[BA][3 bytes][u32][flags:u32][count = u32[0x0C] >> 24][count bytes]` |

In `0x8D` the coordinate word packs X in bits 0 to 9, Y in bits 10 to 19 and Z
in bits 20 to 31.

In `0x88` the text starts at offset 5.

## Not used by the server

The server ignores every packet ID not listed above. Its inbound handler
table maps all other IDs to a handler that does nothing. See
[`../server/handlers.md`](../server/handlers.md).
