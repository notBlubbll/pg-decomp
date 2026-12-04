# Calling conventions

How to call client functions from outside the process, for example with
`CreateRemoteThread`. All functions are 32-bit x86 in `pgCore.dll`.

## The two ways `this` is passed

| Style | Where `this` goes | Who cleans the stack |
|---|---|---|
| `__thiscall` | `ECX` | the called function |
| `__cdecl` | first on the stack, left to right | the caller |

For a `__thiscall` function called remotely, put the object pointer in `ECX`
and push the arguments right to left. The thread function used with
`CreateRemoteThread` only supplies one stack argument, so a small stub is
needed to set `ECX` first.

## Functions

### `0x46E380` open a connection

- Convention: `__thiscall`
- `ECX`: game object
- Stack: one 4-byte argument, passed through to the connection initialiser

```
push <arg>
mov  ecx, <gameObj>
call base+0x46E380
```

### `0x46E9C0` connect action

- Convention: `__thiscall`
- `ECX`: game object
- Stack: one byte. `0` opens the connection, any other value does not.

```
push 0
mov  ecx, <gameObj>
call base+0x46E9C0
```

### `0x46B6E0` show a message box

- `this` is expected in `EBX`, not `ECX`
- Stack: two arguments

The caller must set `EBX` before the call. This differs from the other
functions here and is easy to get wrong.

### `0x46B7E0` screen dispatcher

- Convention: `__thiscall`
- `ECX`: screen object
- Pops 4 bytes of arguments on return

### `0x461AA0` button dispatcher

- Convention: `__cdecl`
- Stack: `(dispatcher, gameObj + 0x128, element)`

```
push <element>
push <gameObj + 0x128>
push <dispatcher>
call base+0x461AA0
add  esp, 12
```

Firing the Connect button through this dispatcher is how the earlier launcher
triggered a connect using the game's own state machine.

## Object layouts used above

| Object | Size | Notes |
|---|---|---|
| network client | 52 bytes | global pointer at `0x6839B4`, created once by `0x523690` |
| connection object | `0x15234` bytes | pointer at `gameObj + 0x130`, allocated by `0x46E380` |
| game object | about 2.8 KB | main state |

Fields of the game object that matter for connecting:

| Offset | Meaning |
|---|---|
| `+0x10` | world-ready flag; must be 0 before a new connection |
| `+0x130` | pointer to the connection object, or null |
| `+0x134` | server available flag |
| `+0x140`, `+0x36C` | address structures passed to the connection initialiser |
| `+0x6C4` | phase |
| `+0x724`, `+0x728` | passed to the connection object's slot `+0x6C` |
| `+0xA04`, `+0x9A8`, `+0x9AC` | pointers to UI elements |
| `+0xA16` | host string, up to 2582 bytes |
| `+0xA4C` | logged-in byte; if zero, `0x46E380` returns without connecting |
| `+0xAF4` | socket handle |
| `+0xAF8` | socket open flag |
