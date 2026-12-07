# Protocol overview

Pangenesis uses two channels:

1. **HTTP** to a login host for account checks and server listing.
2. **UDP** directly to a game server for everything in game.

The game client is pointed at the login host by a string inside the binary.
The shipped client uses `pg-auth.znw-gam.es`; searching it for
`pangenesisgame.com` returns nothing. The client speaks seven distinct HTTP
routes, all under `/auth/` with a `.pan` suffix:

| Route | Direction |
|---|---|
| `POST /auth/login.pan` | log in with `user` and `pass` |
| `GET /auth/servers.pan` | fetch the server list |
| `POST /auth/keepalive.pan` | keep the session alive |
| `POST /auth/checkserver.pan` | check a named player against a server |
| `POST /auth/regserver.pan` | register this machine as a host |
| `POST /auth/joinserver.pan` | join a server, carrying `user`, `sid` and `server` |
| plus one bare standalone host string used for the connection or resolve |

The seven `Host:` strings sit at file offsets `0x259259`, `0x25ACB6`,
`0x25AEFD`, `0x25F5D4`, `0x25F921`, `0x25FA23` and `0x25FFC2` of `pgCore.dll`,
and the full join template is at `0x25FF8C`. A replacement login service can
answer the same routes under a different path prefix.

Note that the **server's** own traffic to the login host uses a different
convention; see [`auth-flow.md`](../server/auth-flow.md) for the server-side
routes. The two are not the same set.

## Is the protocol encrypted?

**No. The wire protocol is plaintext UDP.**

There is no cipher in either binary. The client does link OpenSSL, but it is used
only by its HTTPS web-request class for the login and server-list routes — never on
the game socket. The server has no crypto imports at all beyond MD5, which is used
solely for save-file digests.

The two places that looked like obfuscation are not:

- The `0x8F` and `0x9D` "XOR" is a **symmetric bit-packing artefact**, not a cipher.
  Treating it as security would be a mistake.
- Chunk streams of 512 bytes or more are **zlib-deflated**, which is compression, not
  encryption.

Every queue and socket layer passes bytes verbatim. The only transformations applied
to packet data anywhere are build-time field packing and that zlib step.

So a replacement server can speak the protocol in the clear, and a packet capture from
the real game is directly readable.

## Are the analysed binaries patched?

**Yes, and both of them.** The original host was `pangenesisgame.com` and the original
routes were `/login/*.php`.

**An unpatched dedicated server exists**: `C:\Users\User\Downloads\pangenesisserver.zip`
contains `PangenesisServer.exe` (1,360,896 bytes, MD5 `8A13934B1F70A9BCBFEBDF8341EFDA00`)
plus `data/strings.xml`. It differs from the patched `GAME\` copy in only 292 bytes
across 13 runs — four of which are code. That difference is the server's patch set, so
the server layer is now fully known. See [`../hooks/patch-points.md`](../hooks/patch-points.md)
for the decode, which reverses two values this page carried earlier.

An unpatched copy of the client also exists in the tree as **`temp_verify.exe`** — the
same 2,762,240 bytes as `GAME\pgCore.dll`, containing `pangenesisgame.com`, `/login/` and
`.php`. Diffing the two recovers the client's entire patch set.

The full list is in [`../hooks/patch-points.md`](../hooks/patch-points.md). In summary
the `.text` edits force offline-mode UI flags, suppress the `hudmultoffline` and
`hudauthoffline` messages, kill the post-login connection-state dispatcher while
stamping state `2` manually, switch network requests from HTTP objects to raw sockets,
hardcode success where the request factory gated, remap nine UI message-type ids, and
neutralise a `klupdate` integrity probe.

### The game protocol is unaffected

**The nine opcode remaps are UI message type ids, not game packet IDs.** They feed the
message builder `0x56C2F0` into the post-or-enqueue function `0x46B6E0`. The UDP game
protocol — packet IDs `0x00` through `0xBD`, their layouts, the reliable transport,
chunk streaming, entity serialization and world sync — is untouched.

So the protocol documentation in this repo does not need revisiting, and a packet
capture from the real game is directly readable.

### The string patch

| Original | Patched |
|---|---|
| `pangenesisgame.com` | `pg-auth.znw-gam.es` |
| `/login/keepalive.php` | `/auth/keepalive.pan` |
| `/login/servers.php` | `/auth/servers.pan` |
| `/login/login.php` | `/auth/login.pan` |
| `/login/regserver.php` | `/auth/regserver.pan` |
| `/login/checkserver.php` | `/auth/checkserver.pan` |
| `/login/joinserver.php` | `/auth/joinserver.pan` |

The host swap is same-length, 18 characters each. The routes are **not** — `/login/` is
7 characters and `/auth/` is 6 — so they were rewritten rather than swapped.

**The practical consequence:** anything in this repo that describes the login routes
describes the *patched* build. A replacement login service that must also serve
unpatched clients has to answer **both** route sets.

### One gap

The server binary carries the same host and route patch, and **an unpatched server now exists
to diff**: the original extracted from the shipped zip (MD5 `8a13934b…`) differs from the patched
binary by 13 runs / 292 bytes, of which **five `.text` bytes are the whole code patch**; the rest
is the host and route strings plus PE padding. So its code patches are known and small.
Everything documented here about the server comes from the patched binary, and the UDP protocol
is unaffected by the patch.

## Connection sequence

```
Client                                Login host                 Game server
  |                                      |                          |
  |  POST login   user, pass, ver  ----->|                          |
  |<---- "ok,<user>,<status>"             |                          |
  |                                      |                          |
  |  GET  servers                 ------->|                          |
  |<---- "ip:port,ip:port,...,ok"         |                          |
  |                                      |                          |
  |  UDP connect packet (42 bytes) ------------------------------->|
  |<------------------------------------------------ ConnectAccept  |
  |                                     ...                          |
```

## Connection sequence

```
Client                                Login host                 Game server
  |                                      |                          |
  |  POST login   user, pass, ver  ----->|                          |
  |<---- "ok,<user>,<status>"             |                          |
  |                                      |                          |
  |  GET  servers                 ------->|                          |
  |<---- "ip:port,ip:port,...,ok"         |                          |
  |                                      |                          |
  |  UDP connect packet (42 bytes) ------------------------------->|
  |<------------------------------------------------ ConnectAccept  |
  |                                     ...                          |
```

### 1. Login

`POST /login/login.php`, body `user=%s&pass=%s&ver=%s`.

Reply is either `ok,<username>,<status>` or `no,<error>`.

| Status | Meaning |
|---|---|
| `0` | success |
| `1` | new version available |

| Error | Meaning |
|---|---|
| `0` | could not log in |
| `1` | invalid username |
| `2` | no permission |
| `3` | new version available |
| `4` | too many bad logins |

The client reads the status byte after the second comma. Only `0` counts as
success.

### 2. Server list

`GET /login/servers.php`.

Reply: `<ip1>:<port1>,<ip2>:<port2>,...,ok`. The reply **must** end with `ok`
or the client treats it as a failure. The client crashes if the list is empty,
so a replacement login service must always return at least one address.

### 3. UDP connect

One 42-byte UDP datagram to the game server. It is assembled inline in the
client connection tick `0x526DC0` and sent raw with `sendto` through
`FUN_00526d70`:

```
offset  size  field
0       1     packet ID 0x00
1       1     0x00
2       2     protocol version LE (0x17 = 23)
4       16    credential blob, four dwords from conn+0x10F05..0x10F16
20      20    player name from conn+0x43BC..0x43C0
40      1     client version byte from conn+0x30E6, clamped to 4..8
41      1     0x00
```

The server's accept handler `0x49F450` reads it the same way: the version word
at `+2`, the 17-byte blob at `+4`, the 20-byte name at `+0x14` and the
version byte at `+0x28`.

**An earlier version of this page was wrong.** It placed a 16-byte player name
at offset 4, a world seed at offset 20 and an 18-byte world name at offset 24.
The client writes none of those: offset 4 holds the credential blob and offset
20 holds the 20-byte name, which is what the server compares for duplicates
and the password.

The credential blob is a string copied into the connection object by the
constructor `0x5240A0` from the game object, alongside the name.

### 4. Server reply to a new connection

| Reply | Size | Meaning |
|---|---|---|
| `01 00 01 <slot> <random>` | 8 | connection accepted, slot assigned |
| `01 01 <slot> 00 <id:u32>` | 8 | first session accept |
| `01 02 <slot> 00 <id:u32>` | 8 | auth approved, server loading the world |
| `00 00 <reason> <5 zeros>` | 8 | connection refused |
| `0A 05 ...` | 19 | could not authenticate, disconnecting |

Refusal reasons: `1` wrong password, `2` version mismatch, `3` server full,
`5` name already in use, `6` server shutting down.

### 5. World start

The server sends `0x96` (world init), then begins entity data with `0x8A`.
The client must ack each reliable packet and send two small state packets
(`0x97`, then `0x9F`) before the server starts the continuous world sync
stream (`0x05` to `0x08`).

The client must **not** send `0x0B` after the world init. Sending it makes the
server take a broken path that produces the short 16-byte world init.

## Sizes on the wire

Several logical packets can travel in one UDP datagram. A datagram of about
500 bytes usually holds 16 to 32 world-sync packets back to back. The packet
sizes in [`packets.md`](packets.md) are per packet, not per datagram.

## Port

The default game port is `42777`. LAN discovery uses the same port.
