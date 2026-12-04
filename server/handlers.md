# Inbound packet handlers

The server reads each datagram in `0x49C710` and hands every packet to the
dispatch at `0x49E0F0`. The dispatch looks the packet ID up in an index table
and jumps to one of 30 handlers.

| Table | Address | Contents |
|---|---|---|
| Handler jump table | `0x49F260` | 30 function addresses |
| Handler index table | `0x49F2D8` | 190 bytes, one per packet ID `0x03` to `0xBD` |

## Handlers

The server acts on about 25 packet IDs. Every other ID goes to handler 29,
which does nothing.

| Handler | Address | Packet ID | What it does | Decoded |
|---|---|---|---|---|
| 0 | `0x49E2BE` | `0x03`, `0x04` | player position update | no |
| 1 | `0x49E400` | `0x0B` | calls slot `+0x17C`, a no-op. Nothing happens here. | yes |
| 2 | `0x49E29E` | `0x7F` | ack: reads `u16` at offset 2, passes it to the ack tracker `0x4A7000` | yes |
| 3 | `0x49E41A` | `0x85` | chunk request: copies 20 bytes of coordinates; drops the request if its sequence byte is more than 40 from the expected value | partial |
| 4 | `0x49E53F` | `0x86` | chunk request variant | no |
| 5 | `0x49E5A7` | `0x87` | inventory transfer / chat | no |
| 6 | `0x49E613` | `0x8E` | move with animation | no |
| 7 | `0x49E77A` | `0x8F` | player position | no |
| 8 | `0x49E899` | `0x91` | player action | no |
| 9 | `0x49E8C7` | `0x92` | player action | no |
| 10 | `0x49E8EF` | `0x93` | player action | no |
| 11 | `0x49E91D` | `0x94` | player action | no |
| 12 | `0x49EA12` | `0x97` | small state update | no |
| 13 | `0x49EA29` | `0x98` | entity spawn update | no |
| 14 | `0x49EBA2` | `0x99` | entity data update | no |
| 15 | `0x49EC45` | `0x9C` | chunk data request | no |
| 16 | `0x49ED85` | `0x9D` | chunk data request variant | no |
| 17 | `0x49EE3A` | `0x9F` | player state: starts the world sync stream | no |
| 18 | `0x49EEA8` | `0xA0` | player state | no |
| 19 | `0x49EED9` | `0xA1` | small action | no |
| 20 | `0x49EF35` | `0xA4` | small action | no |
| 21 | `0x49EF07` | `0xA7` | small action | no |
| 22 | `0x49EF63` | `0xAB` | small action | no |
| 23 | `0x49EF8D` | `0xB0` | entity interact | no |
| 24 | `0x49F00E` | `0xB1` | player action | no |
| 25 | `0x49F076` | `0xB8` | player action | no |
| 26 | `0x49F0DB` | `0xB9` | player action | no |
| 27 | `0x49F143` | `0xBC` | player data (health) | no |
| 28 | `0x49F16E` | `0xBD` | connect probe: logs "Incoming connection from", calls `0x49F450` | yes |
| 29 | `0x49F239` | all others | does nothing | yes |

"Packet ID" follows the index table, which starts at ID `0x03`. The names in
the table come from earlier captures and have not all been confirmed against
the handler code.

## Notes on decoded handlers

### Handler 1: `0x0B`

The code loads slot `+0x17C` from the vtable and calls it with the slot
number. That slot holds `0x47D270`, which returns immediately. So a client
sending `0x0B` does not trigger the leave routine from here. The real leave
routine is `0x4A4810` at slot `+0x168`.

### Handler 2: `0x7F`

The sequence number is taken from bytes 2 and 3 of the packet. This confirms
the ack layout in [`../protocol/reliable.md`](../protocol/reliable.md).

### Handler 28: `0xBD`

The server formats the sender's address, logs it, and passes the packet to the
connect handler `0x49F450`. That handler checks version, password, duplicate
name and server full, then sends an 8-byte accept or refuse.

## Leaving the game

`0x4A4810` runs when a player leaves:

1. Asks the player object for its save buffer and writes it as a `.klp` file.
2. Sends packet `0x8C` to every other connected player so they remove the
   entity.
3. Frees the per-slot objects and clears the in-game flag.
4. Logs `<name> left the game`.

## Still to decode

The handlers marked "no" above, and the question of what actually triggers
`0x4A4810`, since the `0x0B` handler does not.
