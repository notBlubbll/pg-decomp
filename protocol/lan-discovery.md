# LAN discovery

A server can be found on the local network **without the login host**. The client
broadcasts a query, any listening server replies, and the client fills its server
list from the replies. There is also a unicast liveness probe.

This protocol is separate from both the game protocol and the HTTP login routes, and
it is the one path where a replacement server is discoverable with no auth service
running at all.

## The query, `0x7D`

Exactly **2 bytes**: `{0x7D, flags}`.

Only byte 1 is read. The client broadcasts `{0x7D, 0xFF}` to `255.255.255.255:42777`
— the default game port — from a socket with `SO_BROADCAST`.

## The reply, `0x7E`

**37 bytes, every byte initialized.** The server replies unicast from its main
socket.

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | `0x7E` |
| 1 to 32 | 32 | server name, from `owner + 0x8010` |
| 33 | 1 | max players, from `vtable + 0x170` |
| 34 | 1 | current player count, from `owner + 0x10584` |
| 35 | 1 | password flag, from `owner + 0x8031` |
| 36 | 1 | **echo of the query's byte 1** |

**There is no port field and no version field.** The client takes the port from the
UDP source port of the reply, so a server listening on a non-default port is
discovered correctly anyway. An earlier note called this a "37-byte LAN discovery
reply" without a layout; it is now fully specified.

The name field is copied with eight `movsd` dword stores, so it is always 32 bytes,
NUL-padded on the right.

## What gates the reply

Three conditions, all required:

1. The sender is **resolved**: `sendto` at `0x49E293`, on the listen socket at
   `owner + 0x543C`, writing back to the `recvfrom` sockaddr of the query. It fires only after
   the 64-slot in-use scan misses, which is the same
   fallback path the connect handler uses.
2. `owner + 0x38 == 0` and `owner + 0x1440 == 0` — the server is neither starting nor
   shutting down.
3. When the query's byte 1 is `0xFF`, the `visiblelan` byte at `owner + 0x8008` must
   be set.

**`visiblelan` defaults to on.** It is parsed from the config key `visiblelan`, which
is set only when the value is exactly `yes`; any other value clears it. But the
default when the key is absent is **1**, so a stock config file discovers.

That means a replacement server on a default install is discoverable on the LAN with
no login host, no auth service and no HTTP listener at all.

## The client side

The client implements full discovery, not just the reply parser:

- A `SO_BROADCAST` socket, created in `0x46B4F0`.
- The broadcaster `0x46B5F0`.
- A response parser `0x46A920` that fills a list of records with a **0xBC stride**.
- A **20-second unicast liveness probe**, matched by echoing a nonce stored at
  record `+0xB8`, with a 3-second timeout.

Each record holds the name at `+0x80`, the IP at `+0xA2`, the port at `+0xAA`, a ping
at `+0xB0`, and a state byte at `+0xB7`. So the list the user sees is a live table,
not a snapshot.

The HTTP route `/auth/servers.pan` (and `/login/servers.php` on an unpatched client)
is a **parallel** list source. A client fills its list from both: the broadcast scan
and the login-host query.

## What `visiblelan` does not do

**It does not gate the registration heartbeat.** An earlier note here said the server
registers with the login host "every 10 minutes while visible on LAN". That is wrong.

The heartbeat is gated by a different byte, `owner + 0x8009`, and the config loader
sets it to 1 unconditionally. So registration and LAN visibility are independent
flags that happen to sit near each other.

## Practical notes for a replacement server

- Reply to `{0x7D, *}` from an unknown address on the game port with a 37-byte
  `0x7E` while starting and stopping flags are clear.
- Set byte 36 to the query's byte 1; the client may match on it.
- Do not send a port field — there isn't one.
- The name field is fixed at 32 bytes; pad it.
- If your config sets `visiblelan` to anything but `yes`, you will still be
  discoverable only when the query byte is `0xFF` and the flag is set. Default is on.