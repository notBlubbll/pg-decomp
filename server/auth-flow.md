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

A refusal is always 8 bytes: `00 00 <reason>` followed by five zero
bytes. The reason byte sits at offset 2.

On success the server:

1. Picks a free slot (0 to 63).
2. Sends an 8-byte accept: `01 00 01 <slot> <random:u32>`.
3. Sets the slot's auth state to `1`.
4. Stores the sender's address, the current tick and a random number per slot.
5. Takes the class byte from the packet at offset `0x28` and clamps it to the
   range 4 to 8.
6. Copies the player's name into the slot's name field and clears the slot's
   chunk-presence arrays.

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

When the reply arrives, `0x49DBA0` finds the slot in state `3` and acts on it:

| Reply | Action |
|---|---|
| success | sends `01 02 <slot> 00 <id>`, logs `<name> connected`, state becomes `4` |
| success but banned | sends a 19-byte `0A 05` disconnect, logs could not authenticate, state becomes `0` |
| failure | state becomes `2`, retry in 500 ms |

The accept packet carries a 32-bit id read from the server's world object
(`vtable +0x4C`, field `+0x144`). That id is the value the client later sends
back to the login host as `server=<id>`.

## Stage 4: world load

After the second accept the server begins sending world data to that slot.

If a slot sits in an auth state other than `0` for 20 seconds, the server
gives up: it sends a 19-byte `0A 06` disconnect and logs that the player took
too long to load or to authenticate.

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

## Summary of disconnect packets (19 bytes)

| First two bytes | Meaning |
|---|---|
| `0A 03` | refused because of a ban |
| `0A 04` | server shutting down |
| `0A 05` | could not authenticate |
| `0A 06` | took too long |

## Client side

The client's matching logic is in [`../client/login.md`](../client/login.md).
