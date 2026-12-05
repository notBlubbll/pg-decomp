# Patch points

This page lists every byte-level difference between the **unpatched** `pgCore.dll`
and the **patched** one shipped in `GAME\`.

The unpatched reference is **`temp_verify.exe`** in the project root — the same
2,762,240 bytes, containing the original `pangenesisgame.com` host and `/login/*.php`
routes. Diffing the two gives 1007 differing bytes in 64 contiguous runs:
**31 runs in `.text`, about 24 logical code edits**, plus 7 string edits and 1 domain
edit in `.rdata`.

VA = file offset + `0x400C00` for `.text`, and + `0x401000` for `.rdata`.

## What this patch actually is

**It is an auth-bypass hardpatch, not a host rename.** The host and route strings are
the visible part. The `.text` edits do eight things:

1. Force UI and state flags so the offline-mode HUD paths light up.
2. Suppress every emitted `hudmultoffline` and `hudauthoffline` message that would
   betray an online dependency.
3. Kill the post-login state dispatcher while stamping connection state `2` manually.
4. Switch network requests from HTTP objects to raw sockets.
5. Hardcode success where the request factory `0x51A100` previously gated.
6. Remap UI message-type ids `{2, 3, 6, 8, 9}` to `0x0A`.
7. Neutralise the `klupdate` integrity-probe call chain and rewrite its target into a
   file probe.
8. Widen a 20-second window to 60 seconds.

## The opcodes are NOT game protocol packets

This is the single most important thing to know before reading the rest.

The nine remaps change immediates feeding `0x56C2F0` (the packet or message builder,
243 callers) into `0x46B6E0` (post or enqueue message). Those are **UI message type
ids**, not UDP game packet IDs. The game protocol — packet IDs `0x00` through `0xBD`,
their layouts and serialization — is untouched by this patch.

Anyone worried the protocol documentation is invalid because of these remaps can stop
worrying. It isn't.

## The string patch

| Original | Patched |
|---|---|
| `pangenesisgame.com` | `pg-auth.znw-gam.es` |
| `/login/keepalive.php` | `/auth/keepalive.pan` |
| `/login/servers.php` | `/auth/servers.pan` |
| `/login/login.php` | `/auth/login.pan` |
| `/login/regserver.php` | `/auth/regserver.pan` |
| `/login/checkserver.php` | `/auth/checkserver.pan` |
| `/login/joinserver.php` | `/auth/joinserver.pan` |

The host swap is same-length, 18 characters each, so it is a clean in-place overwrite.
The routes are **not** same-length — `/login/` is 7 characters and `/auth/` is 6 — so
they were rewritten rather than swapped.

## The code patches

### Dispatcher kill-switch, `0x46B7CE`–`0x46B81C`

**An earlier version of this page described these as "message box suppression" at
file offsets `0x6ABFE` and `0x6ABCC`. That was wrong** — neither offset differs beyond
what the diff shows. The real edits are:

- `0x46B7CE` (6 bytes): the tail of the previous function, `mov byte[rbx+0xA15], dl`,
  NOPed out. One writer of the connection state byte is removed.
- `0x46B800` (4 + 1 bytes): the dispatcher head `mov al,[rbx+0xA15]` is overwritten
  with `jmp 0x46B82F` plus NOP padding. `0x46B82F` is the balanced epilogue, so the
  whole switch-on-state machine becomes dead — **the dispatcher returns immediately**.
- `0x46B81B` (1 byte): a rel32 fixup inside the now-dead region, retargeting
  `jmp 0x46BBCC` to `0x46BBD0`. Dead-code cleanup.

Function `0x46B7E0` is the connection-state dispatcher, switching on `[conn+0xA15]`
with cases 1, 2 and 3. It is paired with the patch at `0x45F95B`, which now stamps
state `2` directly instead of branching and queueing a message.

### Packet suppression, `0x461C78` and `0x46E3D8`

Two 38-byte and 30-byte runs delete the two `hudmultoffline` type-2 message
emitters. At `0x46E3D8` the leading `jne` displacement is retargeted so both outcomes
land past the NOPed block, making the suppression unconditional.

A third run at `0x46E5FB` splices an early return into `0x46E560`, killing its
`hudauthoffline` tail and orphaning `0x45F6E0`, which then has zero references in the
patched build.

### Request-kind flips, `0x4604A1` and `0x527890`

Both flip the second stack argument of `call 0x51A100` from `0` to `1`. Parameter 2
selects the request kind: `0` builds a `NetworkRequestHTTP`, `1` takes the raw-connect
branch through `0x4D8480`. So both network requests were switched from HTTP objects to
raw sockets toward `pg-auth.znw-gam.es`.

### Hardcoded success, `0x46E917`

The call to `0x51A100` is replaced by a literal `mov al, 1` plus NOPs. The following
`test al, al / jne` always succeeds and the failure path is dead.

### The klupdate probe, `0x46E6C0`

Function `0x46E6C0` was originally a strlen-helper forwarding to a send API. It is
rewritten to `fopen` and read **`klupdate.klu`** and **`klupdate.exe`** — a licence or
update-file presence probe — gated on `[ecx+0xA20]`, before falling into retained
original code keyed on `login_username`.

**But all three stock call sites were excised**, so the patched binary contains zero
calls or jumps to `0x46E6C0`. The rewrite is inert in isolation. A completion flag was
also migrated from `+0xA20` to `+0xA4C`.

### UI message-type remaps

Nine immediates changed from `{2, 3, 6, 8, 9}` to `0x0A`, feeding the message builder
with format objects `hudenteraddr`, `hudnoresolve` and others. These are UI message
types.

### The window constant, `0x51DA48`

`add ecx, 0x4E20` became `add ecx, 0xEA60` — **20000 to 60000**. A bounded loop
pushing 16-byte entries. The unit is inferred as milliseconds from magnitude alone and
was not verified.

### Forced flags

`0x46084E` makes a block unconditional, forcing two child-object enable flags and two
more bytes on. `0x46BF78` forces `[obj+0x40]` to zero. `0x46C653` NOPs out one
enable-set.

## What is NOT patched

The game protocol. Packet IDs, their layouts, the reliable transport, chunk
streaming, entity serialization and the world-sync channels are all untouched. The
patch is confined to the auth and UI layer.

The **server** binary also carries the host and route patch, but no unpatched server
was available to diff, so its code patches are unknown. That is a real gap.

## Caveats

Instruction semantics come from disassembly of raw bytes; no runtime validation was
performed. Any data-driven indirect dispatch reaching the rewritten `0x46E6C0` or the
orphaned `0x45F6E0` is unverified — a static direct-reference scan found none.