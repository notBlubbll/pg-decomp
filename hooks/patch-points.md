# Patch points

This page lists places where a byte-level change alters behaviour. Addresses are
virtual addresses at image base `0x400000`.

Section mapping, read from the PE headers of both files:

| File | Section | VA | File offset |
|---|---|---|---|
| both | `.text` | 0x1000 | 0x400 |
| server | `.rdata` | 0x120000 | 0x11F000 |
| client | `.rdata` | 0x221000 | 0x220000 |

So `.text` patches use **file offset = VA − 0x400C00**, and `.rdata` strings use
**file offset = VA − 0x401000**. Every "original bytes" below was hexdumped from
the file at that offset; none is guessed. `90` is a NOP.

Files: `GAME\PangenesisServer.exe` and `GAME\pgCore.dll`.

## Server: `PangenesisServer.exe`

### World seed

The seed is assembled from four `rand()` calls in `0x44D9F0`, each masked to a
byte. Replace each call with `mov eax, imm32` and the existing masking chain
keeps the immediate, pinning the seed deterministically.

| VA | File off | Original | Replacement | Seed byte |
|---|---|---|---|---|
| `0x0044DC95` | `0x0004D095` | `E8 46 3F 0B 00` | `B8 <b0> 00 00 00` | 0 |
| `0x0044DCA2` | `0x0004D0A2` | `E8 39 3F 0B 00` | `B8 <b1> 00 00 00` | 1 |
| `0x0044DCB1` | `0x0004D0B1` | `E8 2A 3F 0B 00` | `B8 <b2> 00 00 00` | 2 |
| `0x0044DCC3` | `0x0004D0C3` | `E8 18 3F 0B 00` | `B8 <b3> 00 00 00` | 3 |

For seed `0x04030201` the four replacements are `B8 01 …`, `B8 02 …`,
`B8 03 …`, `B8 04 …`.

### MD5 digest check `0x478810`

The digest checker compares 32 bytes and returns a byte. All four callers — the
`global.klw` loader, the region loader and two more world loaders — branch on
that byte, so one edit covers every save file.

| Patch | VA | File off | Original | Replacement | Effect |
|---|---|---|---|---|---|
| A (recommended) | `0x00478810` | `0x00077C10` | `55 8B EC 83` | `B0 01 C3` | `mov al,1; ret` at entry — always reports OK and skips the MD5 compute |
| B (minimal) | `0x0047885C` | `0x00077C5C` | `32 C0` | `B0 01` | only the mismatch path changes to return 1 |

### Auth result `0x49DBA0`

`0x49DC05` refuses ("could not be authenticated"); `0x49DBFC` defers to state 2.

| Patch | VA | File off | Original | Replacement | Effect |
|---|---|---|---|---|---|
| Always accept | `0x0049DC05` | `0x0009D005` | `0F 84 EB 00 00 00` | `90 x6` | refuse path unreachable |
| Also never defer | `0x0049DBFC` | `0x0009CFFC` | `0F 84 A2 01 00 00` | `90 x6` | never takes state 2 |

### Ban check `0x49F8F0`

Tests the ban flag at `byte ptr [ecx+8]`; a banned name normally falls through to
an `0A 03` refusal.

| Patch | VA | File off | Original | Replacement | Effect |
|---|---|---|---|---|---|
| Always admit | `0x0049F9A6` | `0x0009FDA6` | `0F 84 98 00 00 00` | `E9 99 00 00 00 90` | `je` becomes `jmp`, same target — banned names are admitted |

### Connect handler `0x49F450`

Three gates, in order: player cap, password, protocol version.

| Patch | VA | File off | Original | Replacement | Len | Effect |
|---|---|---|---|---|---|---|
| Player-cap bypass | `0x0049F4E0` | `0x0009E4E0` | `72 07` | `EB 07` | 2 | "server full" branch never runs |
| Password bypass | `0x0049F5FB` | `0x0009F9FB` | `C6 85 E1 FE FF FF 01` | `C6 85 E1 FE FF FF 00` | 7 | mismatch no longer sets the wrong-password flag |
| Version bypass | `0x0049F607` | `0x0009FA07` | `74 22` | `EB 22` | 2 | the `== 0x17` gate always passes |

The version gate is `66 83 7A 02 17` at `0x49F602`, so patching the version word
on the client without also patching this will still be refused.

### Reliable RTT sampler `0x4A7100`

An 8-sample ring at `+0x28[+0x4C*4]` averaged by `shr dword [eax+0x48],3`.

| Patch | VA | File off | Original | Replacement | Effect |
|---|---|---|---|---|---|
| No smoothing | `0x004A7152` | `0x000A7152` | `C1 68 48 03` | `C1 68 48 00` | RTT = 8-sample sum, a very patient retry timeout |
| Fixed floor | `0x004A7106` | `0x000A7106` | `B9 01 00 00 00` | `B9 32 00 00 00` | each sample floored at 50 ms |

## Client: `pgCore.dll`

### Login host strings

Seven occurrences, all `pg-auth.znw-gam.es`. The literal is 18 characters plus a
NUL, so a replacement must be at most 18 characters, with any remainder zeroed to
the string's own terminator. Each is the `Host:` line of a distinct auth
template.

| # | File off | VA | Template |
|---|---|---|---|
| 1 | `0x00259259` | `0x0065A259` | `POST /auth/keepalive.pan … user=%s&sid=%s` |
| 2 | `0x0025ACB6` | `0x0065BCB6` | `GET /auth/servers.pan` |
| 3 | `0x0025AEFD` | `0x0065BEFD` | `POST /auth/login.pan … user=%s&pass=` |
| 4 | `0x0025F5D4` | `0x006605D4` | bare standalone host string — the connect or resolve name |
| 5 | `0x0025F921` | `0x00660921` | `POST /auth/regserver.pan … port=%s` (hosting) |
| 6 | `0x0025FA23` | `0x00660A23` | `POST /auth/checkserver.pan … user=%s&serve` |
| 7 | `0x0025FFC2` | `0x00660FC2` | `POST /auth/joinserver.pan … user=%s&sid=%s&server=%s` |

The complete reference template for the join request is at file offset
`0x25FF8C`. Those seven strings are the full auth surface the client speaks.

**Two earlier notes are now wrong.** Searching the shipped binary for
`pangenesisgame` returns **zero hits**, so that host is not present to be
patched; and the shipped routes are already `/auth/` and `.pan`, so the string
rewrite described below is baked in rather than something a launcher still has to
do.

### Protocol version word in the 42-byte connect packet

Inside `0x526DC0`, `mov eax,0x17` then `mov [esp+0x3E],ax` writes the version
word at packet offset 2.

| Patch | VA | File off | Original | Replacement | Effect |
|---|---|---|---|---|---|
| Version word | `0x00527708` | `0x000126B08` | `B8 17 00 00 00` | `B8 <ver> 00 00 00` | the word written into the connect packet |

### Screen message suppression

The two edits whose offsets were never recorded are both still present in the
shipped binary as exact byte patterns.

**Edit 1** — the screen dispatcher `0x46B7E0` skips its switch. A 6-byte
overwrite `E9 2A 00 00 00 90` at **VA `0x0046B7FE`, file offset `0x0006ABFE`**
replaces the switch block's entry, jumping to `0x46B82D` and past the
`push esi; push edi; cmp al,1; je …; cmp al,2` tail at `0x46B804`.

**Edit 2** — the message-box write in `0x46B6E0` is killed. Six `90` bytes at
**VA `0x0046B7CC`, file offset `0x0006ABCC`**, between `mov eax,[ebx+0xa08]` at
`0x46B7C8` and `mov byte [eax+0x40],1` at `0x46B7D2`.

To replay on a clean binary, write `E9 2A 00 00 00 90` at `0x6ABFE` (recompute
the rel32 if you re-anchor the jump) and `90 90 90 90 90 90` at `0x6ABCC`.

### A note on `0x525E3C`

The dispatcher `0x524B70` site listed in the earlier version of this page is a
*proposed* location, not a pre-applied edit. The current bytes at
VA `0x525E3C` (file offset `0x12523C`) are `8B 93 FC F2 FE FF`
(`mov edx,[ebx-0xD04]`), unchained.

## String patches

The launcher work rewrote strings inside the client instead of patching code.
In the **shipped** binary these are already in place, and there is no
`pangenesisgame.com` left to change:

| Original | Replacement |
|---|---|
| `/login/` | `/auth/` |
| `.php` | `.pan` |
| `pangenesisgame.com` | `pg-auth.znw-gam.es` |

If you are working from a different client build, these are the replacements to
make in place.

## Count

Eighteen byte-level patch locations: thirteen server edits across eight sites
(the four seed calls, the MD5 check, two auth-result jumps, the ban jump, and the
cap, password, version and RTT edits), and client-side seven host strings, one
protocol-version word, and the two recovered message-box edits.