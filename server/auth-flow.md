# Connection and auth flow

A client that wants to play goes through four stages on the server side:
connect, auth check, accept, world load.

## Stage 1: connect

The first packet from an unknown address is the connect request. The handler
at `0x49F450` checks, in this order:

| Check | Refusal reason | Log line |
|---|---|---|
| protocol version is not 23 | `2` | Connection refused due to different client version |
| server still starting | none, see below | Connection refused due to server initialising |
| server shutting down | none | Connection refused due to server shutting down |
| password does not match | `1` | Connection refused due to incorrect/no password |
| name already in use | `5` | Connection refused connection due to name already existing |
| no free slot | `3` | Connection refused due to full server |

A refusal is 8 bytes: `01 00 <reason>` and then **five bytes the server never
writes**. The reason byte sits at offset 2, written as one of six fused word stores
(`0x100`, `0x200`, `0x300`, `0x400`, `0x500`, `0x600`).

An earlier note said the refusal is `00 00 <reason>` followed by five zero bytes.
**Both halves of that are wrong.** The ID is `0x01`, not `0x00`, and bytes 3 to 7 are
never written, so they carry whatever was on the stack. The client does not read
them — it tests the ID and byte 1, then maps the reason — so the garbage is
harmless, but a server that sends zeros is not reproducing what the original sends.

On success the server:

1. Picks a free slot (0 to 63).
2. Sends an 8-byte accept: `01 01 00 <slot> <rand15 LE:u32>`.
3. Sets the slot's auth state to `1`.
4. Stores the sender's address.
5. Takes the class byte from the packet at offset `0x28` and clamps it to the
   range 4 to 8.
6. Copies the player's name into the slot's name field and clears the slot's
   chunk-presence arrays.

**The last four bytes are a random number, not a tick.** They are `FUN_00501BE0`'s
LCG shifted right by 16 and masked with `0x7FFF`, so the value is 0 to 32767 with the
top half always zero. An earlier note called it a tick; that was wrong.

The name comparison ignores case: uppercase letters are lowered before the
comparison.

## Stage 2: auth check

While the slot is in state `2`, the server asks the login host to confirm the
player. It sends:

```
POST /login/checkserver.php
Host: <login host>
Content-Type: application/x-www-form-urlencoded

user=<name>&server=<id>
```

and moves the slot to state `3` while it waits for the reply. If the request
could not be sent it retries after 500 ms.

## Stage 3: accept

When the reply arrives, `0x49DBA0` finds the slot and acts on it:

| Reply | Action |
|---|---|
| success | sends `01 02 00 <slot> <id:dword>`, logs `<name> connected`, state becomes `4` |
| success but banned | sends a 19-byte `0A 05` disconnect, logs could not authenticate, state becomes `0` |
| deferred | **sends nothing** — state becomes `2` and a deadline of now + 500 ms is set |

**There are only two replies, not three.** An earlier note described a deferred
variant that sent a packet; it does not. The deferred path just moves the state back
to 2 and arms a 500 ms retry.

The accept packet carries a 32-bit id read from the server's world object
(`vtable +0x4C`, field `+0x144`). That id is the value the client later sends back
to the login host as `server=<id>`.

## Stage 4: world load

After the second accept the server begins sending world data to that slot.

If a slot sits in an auth state other than `0` for **20 seconds** in the original
build, the server gives up: it sends a 19-byte `0A 06` disconnect and logs that the
player took too long to load or to authenticate.

The deadline check is `add ecx, 0x4E20` — 20 000 ms. The patched build changed that
immediate to `0x1D4C0` — 120 000 ms — which is the 120 s figure this page carried
before the unpatched binary was found. Use 20 s.

## Heartbeats to the login host

The server itself also talks to the login host:

| Request | When | Body |
|---|---|---|
| `regserver.php` | every 10 minutes while visible on LAN | `port=<port>` |
| `checkserver.php` | once per connecting player | `user=<name>&server=<id>` |

These are the **server's** routes, and they are not the same set the client
speaks. The client talks to `/auth/*.pan` routes; see
[`../protocol/overview.md`](../protocol/overview.md) for the client side.

It expects a reply ending in `ok` for the registration and `ok` for each
player check. A replacement login service must answer both.

**The heartbeat is not gated by `visiblelan`.** It is gated by a separate byte at
`owner + 0x8009`, which the config loader sets to 1 unconditionally. The `visiblelan`
byte at `owner + 0x8008` gates only the LAN broadcast reply. See
[`../protocol/lan-discovery.md`](../protocol/lan-discovery.md).

## Summary of disconnect packets (19 bytes)

| First two bytes | Meaning | Sent by |
|---|---|---|
| `0A 02` | kicked by an admin, followed by the player name at offset 2 | `0x49D570` |
| `0A 03` | refused because of a ban | `0x49F8F0` |
| `0A 04` | server shutting down | `0x49DDD0` |
| `0A 05` | could not authenticate | `0x49DBA0` |
| `0A 06` | took too long; fires 120 s past the per-slot deadline | `0x4A0310` |

**Only bytes 0 and 1 are ever written.** The remaining 17 bytes of the 19-byte
datagram are never initialized by any sender — the raw store is a single fused word
write such as `mov word ptr [esp+0x64], 0x40A`. An earlier note that tried to give a
layout for the rest was reading a Ghidra esp-tracking artifact, not real fields.

There is nothing here to get wrong in a replacement server: send the two bytes, pad
to 19 if you want to match the length, and do not bother filling the rest. The client
reads only byte 1, plus the name at offset 2 for the `0A 02` kick subtype.

## Client side

The client's dispatcher is `0x524B70`.

**Refusals** arrive as packet ID `0x01` with byte `[1] == 0`. The reason byte is mapped
`0x01` to `1` and every other value to `0`, then handed to the notify function at
vtable `+0x20`. **The slot byte is never checked**, so a refusal does not need to
carry a valid slot.

**Disconnect notices** (`0x0A`) are handled by `0x526BF0`, which requires a length
above 18 and reads only byte `[1]`, plus the name at offset 2 for subtype 2.

The client's matching logic is in [`../client/login.md`](../client/login.md).
