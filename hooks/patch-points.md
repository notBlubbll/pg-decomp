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

The nine remaps change immediates feeding `0x56C2F0` (a format-string registry
lookup, 243 callers) and `0x46B6E0` (the message-box display). Those are **UI
message type ids**, not UDP game packet IDs. The game protocol — packet IDs
`0x00` through `0xBD`, their layouts and serialization — is untouched by this
patch.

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

**Seven** immediates changed from `{2, 3, 6, 8, 9}` to `0x0A`; the other two of the
"nine" sites were **deleted outright** rather than remapped, so the count of
sites neutralised is nine while the count of immediate remaps is seven:

| Original type | Site | Message |
|---|---|---|
| `3` | main tick | the authenticated "connecting to server" HUD name line |
| `6` | login screen | "Delete %s?" world-deletion confirmation |
| `8` | connect screen | `hudenteraddr` — empty address field |
| `8` | connect screen | `hudfavexists` — favourite already exists |
| `8` | connect screen | `hudnoresolve` — host will not resolve |
| `9` | `0x46E9C0` | direct-connect failure |
| `2` | `0x46E560` tail | `hudauthoffline` — and the tail is already dead code, so this remap is inert |
| `2` | `0x461C78` | `hudmultoffline` — **emitter NOP'd, message never posted** |
| `2` | `0x46E3D8` | `hudmultoffline` — **emitter NOP'd, message never posted** |

The user-visible effect is smaller than the byte count suggests: the HUD text and
box style come from the format-object key and the flag argument, not from the type,
so the same words appear in the same boxes. What collapses is the opcode tag —
previously distinct ids 3, 6, 8 and 9 all become `0x0A`, and the two "multiplayer
offline" warnings stop being posted at all.

**The full site census is 25 original emitters**, verified by scanning both binaries
for every `call 0x46B6E0`: 22 byte-visible in the patched file, plus `0x45F96B`
(overwritten by the manual state stamp — a 22-byte block including the call,
replaced by `mov byte [edi+0xA15],2` and NOPs) and `0x46BB8D` (byte-intact but
unreachable inside the killed `0x46B7E0` dispatcher tail, message `hudnoupdater`).

**The remap covered only the five ids in `{2,3,6,8,9}`. Types 7 and `0x0F` were
never touched** — their blocks are byte-identical in both binaries. Type 7 is the
create-world name validation pair (`hudworldexists`, `hudnoworldname`); type `0x0F`
is the VR-mode notice pair (`hudvrdirect`, `hudvrerror`), which shares one emit
tail with a silent skip path gated on `[conn+0x42E]`.

### The window constant, `0x51DA48`

`add ecx, 0x4E20` became `add ecx, 0xEA60` — **20000 to 60000**. A bounded loop
pushing 16-byte entries. The unit is **milliseconds, now verified**: the value is compared
against `GameEngine + 8`, an accumulator of `timeGetTime` deltas clamped to 1000 per call, and
the fail path is the "took too long" `sendto` (`0x51DA48`).

### Forced flags

`0x46084E` makes a block unconditional, forcing two child-object enable flags and two
more bytes on. `0x46BF78` forces `[obj+0x40]` to zero. `0x46C653` NOPs out one
enable-set.

## The server patch set

An unpatched dedicated server exists: **`C:\Users\User\Downloads\pangenesisserver.zip`**
contains `PangenesisServer.exe` (1,360,896 bytes, MD5 `8A13934B1F70A9BCBFEBDF8341EFDA00`)
plus `data/strings.xml`. It carries `pangenesisgame.com` and `/login/*.php`, and none of
the patched strings. **It differs from the patched `GAME\` copy in only 292 bytes across
13 runs — four of which are code.**

That difference *is* the server's patch set, so it is listed here rather than lost.

### The four code bytes

| VA | Original | Patched | Meaning |
|---|---|---|---|
| `0x04DBA5` | `C6 85 D8 FD FF FF 40` | `... 64` | `mov byte [ebp-0x228], 64` → `100` — **the max-players default**, 64 to 100 |
| `0x04DBE7` | `83 FA 3F` | `83 FA 63` | `cmp edx, 0x3F` → `cmp edx, 0x63` — **the max-players clamp**, 63 to 99 |
| `0x0A04E3` | `81 C2 20 4E 00 00` | `81 C2 C0 D4 01 00` | `add edx, 0x4E20` → `add edx, 0x1D4C0` — **20 000 to 120 000 ms** |

### The string and data runs

- `pangenesisgame.com` → `pg-auth.znw-gam.es`
- `login/regserver.php` → `auth/regserver.pan`
- `login/checkserver.php` → `auth/checkserver.pan`
- Two 76-byte runs that **add a `User-Agent: Pang...` header** the original does not send.
- A three-name whitelist in `.data` rewritten from `DuFfY`, `sunnyjum`, `ben` to
  `Blubbll`, `Admin` and empty. This is the `giveitems` name whitelist.

### Behavioural corrections this forces

Two values throughout this repo were taken from the patched binary and are wrong for
the original:

| Value | Documented | Original |
|---|---|---|
| `servermaxplayers` default | 100 | **64** |
| `servermaxplayers` range | 1 to 100 | **1 to 63** |
| Auth timeout | 120 000 ms | **20 000 ms** |

The 64-slot cap and the 100 limit are inconsistent *only because of the patch*. The
original shipped 64 slots and a 63 limit, which agrees. A replacement server should
use the original numbers, not the ones this repo carried before this page was written.

The bundled `data/strings.xml` differs by 30 lines; the patch adds `fav_znw` and
`hudok_znw`. It does **not** name the block ids, so that gap is unaffected.

## What is NOT patched

The game protocol. Packet IDs, their layouts, the reliable transport, chunk
streaming, entity serialization and the world-sync channels are all identical —
only 4 bytes of the server's 1.1 MB of code changed, and none of them touch
protocol handling.

The **client** patch is far larger: 31 `.text` runs and about 24 logical edits, plus
the auth-bypass hardpatch. See the section above.

## Caveats

Instruction semantics come from disassembly of raw bytes; no runtime validation was
performed. Any data-driven indirect dispatch reaching the rewritten `0x46E6C0` is
unverified. `0x45F6E0`, by contrast, is now accounted for: an immediate-and-rel32 scan
across all four shipped images finds exactly **one caller** — the **unpatched client**, a
rel32 `call` from `FUN_0046E560` at `0x46E5FD` passing the connection in EAX — while the
patched client and both servers carry zero references of either kind. The body walks
pointer slots at `eax+0x9b4…` and clears a `+0x40` byte on each, i.e. it is a HUD-slot
clearout whose only caller the splice above removed. Orphaned in every patched image,
and explained.