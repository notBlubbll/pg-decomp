# Patch points in `pgCore.dll`

This page lists places in the client where a byte-level change alters
behaviour. All addresses are virtual addresses at image base `0x400000`.

## Status

The full list of patch locations was not preserved. An earlier mapping of
"WorldInit loading screen transition" patch points exists only as a truncated
note, which stops before recording any addresses. The entries below are the
ones that are confirmed.

## Confirmed patch points

| Address | Kind | Effect |
|---|---|---|
| `0x525E3C` | 6 bytes of code | NOPping these six bytes changes how the dispatcher routes a packet when the world-ready flag is already set |

This location was used by one of the launcher variants to make a server
switch take the loading path. The surrounding behaviour is described in
[`README.md`](README.md) under "Reconnecting to a different server".

## Binary string patches

The launcher work also rewrote strings inside the client instead of patching
code:

| Original | Replacement | Why |
|---|---|---|
| `/login/` | `/auth/` | point the client at a replacement login service |
| `.php` | `.pan` | match that service's route names |
| `pangenesisgame.com` | new host | reach the replacement service |

These are plain string replacements of equal length, done on the file.

## Screen message suppression

Two code changes were used together to hide the message box that appears
during a server switch:

- the screen dispatcher `0x46B7E0` was patched to skip the switch, and
- the write that shows the message box (`0x46B6E0`) was replaced with no-ops.

The exact byte offsets of these two edits were not recorded.

## Rebuilding the list

To recover the missing addresses, disassemble these functions in a fresh
Ghidra project and follow the references to `gameObj + 0x10` (the world-ready
flag):

- `0x524B70`, the inbound packet dispatcher
- `0x525E3C`, the six bytes named above
- `0x46B7E0`, the screen dispatcher

Each read of `+0x10` in the dispatcher is a place where a stale flag sends a
packet down the wrong branch.
