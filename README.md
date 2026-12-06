# pg-decomp

Documentation of how **Pangenesis** (Alpha 23, v1.2.5, 2014) speaks on the wire
and how its game server behaves, recovered by reverse engineering the shipped
binaries.

This repository holds **documentation only**: packet layouts, state machines,
function maps and hook points. It contains no game code, no decompiled source
and no binaries.

## What is here

| Folder | Contents |
|---|---|
| [`protocol/`](protocol/) | HTTP login routes, the UDP packet table, reliable transport, chunk streaming, entity serialization |
| [`server/`](server/) | Server function map: vtables, inbound handlers, outbound packets, auth flow, world sync, and the ordered join sequence a replacement server must reproduce |
| [`client/`](client/) | Client function map and the client functions that match each server behaviour |
| [`hooks/`](hooks/) | How to jump into `pgCore.dll`: addresses, calling conventions, patch points |
| [`game/`](game/) | Terrain generation, entities and creatures, combat and quests, dialogue and towns, save files and config |

Start with [`protocol/overview.md`](protocol/overview.md) for the full
connection sequence from login to world sync.

## Binaries

| Binary | Role | Size |
|---|---|---|
| `PangenesisServer.exe` | dedicated server, native PE32 (x86), image base `0x400000` | 1,360,896 bytes |
| `pgCore.dll` | client game library, native PE32 (x86), image base `0x400000` | 2.7 MB |
| `Pangenesis.exe` | client launcher stub | 126 KB |

## Conventions

- Addresses are virtual addresses with image base `0x400000` and no relocation.
  At runtime add the module's load address minus `0x400000`.
- The first byte of every UDP packet is the packet ID.
- Packet IDs below `0x80` are unreliable and never acked. IDs `0x80` and above
  are reliable and must be acked with `0x7F`.
- Multi-byte fields are little-endian unless a field is marked big-endian.

## How this was produced

- Ghidra 12.2 headless decompilation of both binaries
  (server: 3,296 functions, client: 7,070 functions, none failed).
- Cross-checked against captures of a real client talking to the real server.

## Status

The protocol and the connection sequence are documented in full. The server's
inbound handlers are decoded one by one; [`server/handlers.md`](server/handlers.md)
records which ones are done.
