# Protocol overview

Pangenesis uses two channels:

1. **HTTP** to a login host for account checks and server listing.
2. **UDP** directly to a game server for everything in game.

The game client is pointed at the login host by a string inside the binary.
The shipped client used `pangenesisgame.com`; the server registers with
`pg-auth.znw-gam.es`. A replacement login service can answer the same routes
under a different path prefix. The client requests `/login/*.php`.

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

One 42-byte UDP datagram to the game server:

```
offset  size  field
0       1     packet ID 0x00
1       1     0x00
2       1     protocol version, low byte  (0x17 = 23)
3       1     protocol version, high byte (0x00)
4       16    player name, null padded
20      4     world seed, u32 LE
24      18    world name, null padded
```

The world seed field must be present. Without it the server sends a short
16-byte world init and never starts world sync.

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
