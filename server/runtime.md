# Server runtime model

How the dedicated server actually runs: its threads, its socket, its loop, and how
the network tick gets invoked. This answers a question the rest of the repo left
open — the tick `0x4A0310` has no caller anywhere in either decompilation.

## Threads

**Game logic is single-threaded.** The only `CreateThread` in the image is in
`0x49D520`, and it starts a **disk-save worker** at `LAB_004A6180`. That worker's
body was not decompiled, so its internals are unknown, but its role is clear: file
writes happen off the main thread.

Everything else — the message pump, the network tick, the world tick, the save
queueing — runs sequentially on the `WinMain` thread. Cross-thread handoff is done
with request bytes plus an event, not with shared mutable state.

For a replacement server this means you do not need a thread pool to be faithful.
One thread for the game, one for disk I/O.

## Socket

**One UDP socket**, created with `socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP)` and
stored at `owner + 0x543C`. It binds `INADDR_ANY:42777` and is set non-blocking with
`FIONBIO`.

There is **no** `WSAAsyncSelect` and no `WSAEventSelect`. The only `select` call is a
discarding zero-timeout probe. So the server **polls** for datagrams rather than
being woken by the stack.

TCP sockets exist but are transient, used only for the auth HTTP requests on port 80.
They are not the game transport.

## Main loop

`WinMain` `0x4B9DC0` runs:

1. An inner `PeekMessage(PM_REMOVE)` drain.
2. A quit test through vtable `+4`.
3. A frame through vtable `+8`.
4. A console drain.

**There is no `Sleep` and no wait anywhere in the loop.** The server busy-spins, and
the spin is uncapped. `timeBeginPeriod(1)` is called once at startup, which affects
the system timer resolution but does not throttle this loop.

That is a deliberate or incidental property worth knowing before you copy it: a
faithful port would burn a core at 100%. You probably do not want to.

## Why the tick has no caller

The tick `0x4A0310` is reached by **two computed virtual hops** — the GUI vtable
`+8` slot, which then calls an owner vtable slot. Because both hops are indirect
through vtables whose targets are resolved at runtime, there is no textual
cross-reference to `0x4A0310` anywhere in the dump.

That closes the question left open in `world-sync.md`. The tick is not called from
a loop body in the code; it is dispatched through the vtable chain.

## The send drain

The drain happens **inside the tick**. `0x4A1F20`, whose sole caller is `0x4A0310`,
calls `0x4A6F60` to pack due records from the send object at
`owner + 0x5AC4 + slot*4` into the datagram.

| Parameter | Value |
|---|---|
| RTO | 100 ms + 2 × SRTT |
| Attempt ceiling | 10, after which the player is dropped |

`0x4A1F20` then appends type-9 entity deltas while the buffer stays under 512 bytes,
and issues **one `sendto`** per flush.

On the ack side, `0x7F` goes to `0x4A7000`, which releases the contiguous acked head
of the queue and feeds an 8-sample mean RTT into `0x4A7100`.

This also identifies the function that `rate-limiting.md` flagged as missing: the
drain that advances the reliable queue is `0x4A6F60`, called from `0x4A1F20` inside
the tick. What remains unexplained is the per-slot *peer pointer* at `+0x2790`, which
no code was found advancing.