# Server object and vtables

The game server is one large object (the `NetworkServer`). It carries **two**
function-pointer tables:

| Table | Address | Installed at | Used for |
|---|---|---|---|
| owner vtable | `0x52993C` | object `+0` | game and session functions |
| dispatch vtable | `0x529AC0` | object `+0x5434` | packet receive functions |

The constructor installs both pointers:

```
0049CE97  mov dword ptr [ebx], 0x52993c
0049CE9D  mov dword ptr [ebx + 0x5434], 0x529ac0
```

Code that handles inbound packets runs on the second part of the object
(`owner + 0x5434`) and reaches the owner through `[this - 0x5434]`.

Calls in the code appear as `(**(code **)(*obj + 0xNN))(...)`, where `0xNN` is
the slot offset in the owner table unless stated otherwise.

## Object layout

Offsets are from the start of the owner object.

| Offset | Type | Meaning |
|---|---|---|
| `+0x1484` | pointer | world object (written by the setter at owner slot `+0x4C`) |
| `+0x1488` | pointer[64] | player object per slot |
| `+0x543C` | socket | UDP socket handle |
| `+0x5444` | `u8[64]` | per-slot auth state |
| `+0x5484` | `u8[64]` | per-slot in-game flag |
| `+0x55C4` | `sockaddr[64]` | per-slot remote address (16 bytes each) |
| `+0x5AC4` | pointer[64] | per-slot connection object |
| `+0x8004` | `u32` | next auth retry tick |
| `+0x8968` | `char[64][17]` | per-slot player name |
| `+0xB0E8` | `u8[64]` | per-slot byte, set to 0 on accept (meaning not yet known) |

Offsets in the dispatch part of the object are written `dispatch + 0xNN`:

| Offset | Meaning |
|---|---|
| `dispatch + 0x50` | 64-entry pending table for reliable packets (16 bytes each) |
| `dispatch + 0x192` | 64-entry sender table: source address and port per slot (16 bytes each) |
| `dispatch + 0x790` | recorded sequence numbers |
| `dispatch + 0x2790` | retry limit per pending entry |
| `dispatch + 0x27D0` | retry count per pending entry |
| `dispatch + 0x3430` | one server-wide inbound sequence byte |

## Auth states (per slot, at `+0x5444`)

| Value | Meaning |
|---|---|
| `0` | slot free |
| `1` | awaiting auth check |
| `2` | auth check failed, retry |
| `3` | awaiting master reply |
| `4` | joined |

## Owner vtable slots (`0x52993C`)

| Slot | Function | Role |
|---|---|---|
| `+0x14` | `0x49DBA0` | auth result: send accept or reject |
| `+0x20` | `0x49DDD0` | server stop |
| `+0x2C` | `0x49E060` | player join |
| `+0x3C` | `0x4A0310` | main network tick |
| `+0x4C` | `0x4C0E80` | writes the world pointer at `+0x1484` |
| `+0x58` | `0x4A4780` | returns the world object |
| `+0x5C` | `0x4C2E10` | returns the player object for a slot |
| `+0x84` | `0x4C33B0` | validates packet `0x85` (block placement) |
| `+0x88` | `0x4C3A70` | validates packet `0x86` (interact) |
| `+0x90` | `0x4C45B0` | validates packet `0x8F` |
| `+0x94` | `0x4C47F0` | writes `player + 0x316` (packet `0x8E`) |
| `+0x110` | `0x4A2A90` | chunk batch builder |
| `+0x124` | `0x49F8F0` | ban check on connect |
| `+0x134` | `0x4A3680` | inventory update: sends packet `0x90` |
| `+0x148` | `0x4A3CA0` | sends a `0x9E` block update for records of type `0x8D` or `0x8F` |
| `+0x17C` | `0x4A4810` | player left: save, notify others, free slot |

Many other slots hold either `0x44D9E0` or `0x47D270`. `0x47D270` is a 3-byte
function that just returns, so those slots do nothing. The other values at
unused slots have not been examined.

## Dispatch vtable slots (`0x529AC0`)

| Slot | Function | Role |
|---|---|---|
| `+0x00` | `0x49E0F0` | inbound packet dispatch |
| `+0x04` | `0x49F3A0` | reliable packet dispatch |
| `0x08` | `0x4909F0` | returns 1 and does nothing else |
| `+0x0C` | `0x47D270` | does nothing |

## Sending

Only seven functions call `sendto`:

| Function | What it sends |
|---|---|
| `0x49C640` | any buffer and length passed to it |
| `0x49DBA0` | 8-byte accept, 19-byte reject |
| `0x49DDD0` | 19-byte shutdown |
| `0x49E0F0` | 37-byte LAN discovery reply |
| `0x49F450` | 8-byte accept or refuse on connect |
| `0x49F8F0` | 19-byte ban notice |
| `0x4A0310` | 19-byte and variable-length packets |

Game packets with ID `0x80` and above are queued through the reliable sender
`0x4A6E70`. The function that builds each outbound packet is listed in
[`outbound.md`](outbound.md).

## Rejection reply

Packet `0x95` (6 bytes) is the server's shared rejection reply. It is built by
`0x4A45E0` and sent through the reliable queue. The byte at offset 4 says what
was rejected. See [`handlers.md`](handlers.md).

## Player object

Each player object is `0x36C` bytes with its own vtable at `0x529DCC`. Its
position is three 32-bit floats in blocks:

| Offset | Meaning |
|---|---|
| `+0x1C` | x |
| `+0x20` | y |
| `+0x24` | z |
