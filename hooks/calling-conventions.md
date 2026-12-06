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
- Stack: `(key=ecx, buf, flag, type)` — **four** stack slots, though Ghidra's body
  keeps only two parameters and never mentions the fourth
- The `type` immediate is the fourth slot. It is passed down towards
  `FUN_004e8cc0` and is never read inside `0x46B6E0` itself, which is why it
  survives as an immediate and why the patch could rewrite it at seven sites.

The caller idiom is `push <type>; push 0; push <buf>; mov esi,<keylen>;
mov ecx,<key>; call 0x56C2F0; push rax; call 0x46B6E0`. `flag` selects the box
style (0 → small, 1 → large).

**The message-type table.** Types seen across all 22 emit sites:

| Type | Flag | Meaning |
|---|---|---|
| `1` | 0 | generic info/OK box |
| `2` | 0 | small connection-status HUD line; the two deleted `hudmultoffline` emitters |
| `3` | 0 | authenticated variant of the tick name line — **remapped to `0x0A`** |
| `5` | 0 | graphics/settings-applied notice |
| `6` | 1 | prominent confirm box, e.g. world deletion — **remapped to `0x0A`** |
| `8` | 0 | connect-screen error family (`hudenteraddr`, `hudfavexists`, `hudnoresolve`) — **remapped to `0x0A`** |
| `9` | 0 | direct-connect failure — **remapped to `0x0A`** |
| `0x0A` | 0 | post-patch catch-all that absorbed 3, 6, 8 and 9 |
| `0x0B` | 0 | new-world name field empty |
| `0x0C` | 1 | big box: sign-in failure |
| `0x0D` | 0 | fatal "Model %s is missing or corrupt" — aborts the tick |
| `0x0E` | 1 | big box: direct-connect reply result 3 |

### `0x56C2F0` format-string registry lookup

- Convention: `__fastcall`-style with `ecx` = the format-object key, `esi` = its
  length in bytes, table = `[conn+0x10]`
- `esi` is **not** a size class or a mode selector — it is `strlen(key)`, bounded
  by `0xF`. Keys longer than 15 bytes never resolve. `0xC` is a 12-character key
  (`hudenteraddr`, `hudfavexists`, `hudnoresolve`); `0xE` is 14
  (`hudmultoffline`, `hudauthoffline`).
- The slot is `FUN_0056c100(key, len)` — a byte-sum of the key taken modulo 64,
  `(sum) & 0x8000003f` with sign correction
- The table is 64 slots × 8 bytes; each slot holds a pointer to its entries and a
  count. Entries are `0x14` bytes with the name at `+0` and the format string at
  `+0x10`, scanned linearly with a `strcmp`-style compare
- Returns the format string (e.g. `"%s ?"`, `"%s %s?"`) or zero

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
