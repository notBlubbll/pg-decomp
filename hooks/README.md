# Jumping into `pgCore.dll`

The client game code is in `pgCore.dll`, a 32-bit x86 library with image base
`0x400000` and ASLR enabled. Every address in this documentation is a virtual
address at that base. At runtime add the module's real load address minus
`0x400000`.

## Finding the module base

```
base = (address in memory of a known function) - 0x400000
```

A convenient anchor is the network client global pointer at `0x6839B4`. The
network client object it points to is 52 bytes and holds a back-pointer at
`+0x34` to the game object.

## Calling conventions

| Function | Convention | Arguments |
|---|---|---|
| `0x46E9C0` | `__thiscall` | `ECX` = game object, one byte on the stack |
| `0x46E380` | `__thiscall` | `ECX` = game object, one 4-byte argument on the stack |
| `0x46B6E0` | caller cleans | `this` in `EBX`, two stack arguments |
| `0x46B7E0` | `__thiscall`, callee pops 4 bytes | `ECX` = screen object |
| `0x461AA0` | `__cdecl` | `(dispatcher, gameObj + 0x128, element)` |
| `0x524B70` | `__thiscall` | `ECX` = connection object |

`0x46B6E0` displays a message box. `0x46B7E0` is the real screen dispatcher.

## The two connection functions

### `0x46E380`: open a connection

This is the function that actually connects.

1. Closes the old socket if one is open (flag at `+0xAF8`, handle at `+0xAF4`).
2. Returns without connecting if the logged-in byte at `+0xA4C` is zero.
3. Allocates a connection object of `0x15234` bytes and initialises it with
   the host string at `+0xA16`, the two address structures at `+0x140` and
   `+0x36C`, and zeroed sequence counters.
4. Stores the object pointer at `gameObj + 0x130`.
5. Sets the phase at `+0x6C4` from the connection object.

It takes one 4-byte argument that is passed through to the initialiser.

### `0x46E9C0`: connect action

A wrapper that checks state first. It does nothing if a connection object
already exists (`+0x130` is not null) or the server is unavailable
(`+0x134` is zero). It shows a message box if the host string is empty or
starts with `:`.

Otherwise it sets the phase at `+0x6C4` to 10, parses the address at
`+0xA16`, and then:

- with argument `0`: calls `0x46E380`, which opens the connection;
- with any other argument: takes a different branch that updates UI elements
  at `+0x9A8` and `+0x9AC` and does not open a connection.

## Disconnecting

To end a session, close the socket and release the connection object. The
client does this by setting the flag at `+0xAF8` to zero and calling
`shutdown` and `closesocket` on the handle at `+0xAF4`, as `0x46E380` does at
its start. There is no separate disconnect function; `0x46E380` reuses the same
steps when it opens a new connection.

## Reconnecting to a different server

The sequence that worked in the earlier launcher work:

1. Re-resolve the game object address (it can move between sessions).
2. Set the host string at `gameObj + 0xA16` to the new server.
3. Call `0x46E9C0` with argument `0`. It opens a fresh connection with zeroed
   sequence counters.

Do not write game state bytes by hand. Earlier attempts to force the client
into a connected state by writing its fields directly all failed; the fields
are re-derived every frame.

## UI and screens

| Function | Role |
|---|---|
| `0x46B7E0` | dispatches a screen change; `ECX` = screen object |
| `0x46B6E0` | shows a message box; `this` in `EBX` |
| `0x461AA0` | button dispatcher used to fire the Connect button |
| `0x461710` | Connect button double-click handler |

The world-ready flag at `gameObj + 0x10` must be `0` before a new connection
is processed. If it is still `1` from an earlier session, the new accept packet
is routed to the wrong handler and silently dropped.

## See also

- [`calling-conventions.md`](calling-conventions.md): argument passing per function
- [`patch-points.md`](patch-points.md): byte-level patch locations
