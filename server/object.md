# Server object and vtable

The game server is one large object (the `NetworkServer`). Everything it does
is reached through a table of function pointers at virtual address `0x529950`.
Calls in the code appear as `(**(code **)(*obj + 0xNN))(...)`, where `0xNN` is
the slot offset in that table.

## Layout

| Offset in object | Type | Meaning |
|---|---|---|
| `+0x543C` | socket | UDP socket handle |
| `+0x5444` | `u8[64]` | per-slot auth state |
| `+0x5484` | `u8[64]` | per-slot "in game" flag |
| `+0x55C4` | `sockaddr[64]` | per-slot remote address (16 bytes each) |
| `+0x8004` | `u32` | next auth retry tick |
| `+0x8968` | `char[64][17]` | per-slot player name |
| `+0xB0E8` | `u8[64]` | per-slot byte, set to 0 on accept (meaning not yet known) |

Player names are 16 characters plus a null terminator, one per slot.

## Auth states (per slot, at `+0x5444`)

| Value | Meaning |
|---|---|
| `0` | slot free |
| `1` | awaiting auth check |
| `2` | auth check failed, retry |
| `3` | awaiting master reply |
| `4` | joined |

## Vtable slots

| Slot | Function | Role |
|---|---|---|
| `+0x000` | `0x49DBA0` | auth result: send accept or reject |
| `+0x00C` | `0x49DDD0` | server stop |
| `+0x018` | `0x49E060` | player join |
| `+0x028` | `0x4A0310` | main network tick |
| `+0x0FC` | `0x4A2A90` | chunk batch builder |
| `+0x110` | `0x49F8F0` | ban check on connect |
| `+0x168` | `0x4A4810` | player left: save, notify others, free slot |
| `+0x170` | `0x49E0F0` | inbound packet dispatch |
| `+0x174` | `0x49F3A0` | reliable packet dispatch |
| `+0x178` | `0x4909F0` | chunk processing |
| `+0x17C` | `0x47D270` | empty function (no-op) |

Many other slots hold either `0x44D9E0` or `0x47D270`. `0x47D270` is a 3-byte
function that just returns, so those slots do nothing. `0x44D9E0` is the
dedicated server constructor and its presence there is unexplained; treat those
slots as unused until checked.

## Sending

Only seven functions call `sendto`:

| Function | What it sends |
|---|---|
| `0x49C640` | any buffer and length passed to it |
| `0x49DBA0` | 8-byte accept, 19-byte reject |
| `0x49DDD0` | 19-byte shutdown |
| `0x49E0F0` | 37-byte LAN discovery reply |
| `0x49E0F0` to `0x49F450` | 8-byte accept or refuse on connect |
| `0x49F8F0` | 19-byte ban notice |
| `0x4A0310` | 19-byte and variable-length packets |

Exactly how game packets reach the socket is not yet traced. The function
`0x49C640` sends any buffer it is given, but only one caller of it was found by
name; the rest are reached through the vtable. The reliable sender used for
packets `0x80` and above is described in [handlers.md](handlers.md) once its
entry point is confirmed.
