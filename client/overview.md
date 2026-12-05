# Client function map

The client game code lives in `pgCore.dll` (image base `0x400000`). `Pangenesis.exe`
is a small launcher stub that loads it.

This page lists the client functions that pair with the server behaviour
described under [`../server/`](../server/).

## Key objects

| Object | Where | Notes |
|---|---|---|
| network client | global at `0x6839B4` | 52 bytes, created once at startup by `0x523690` |
| connection object | `gameObj + 0x130` | about 86 KB, allocated fresh on every connect by `0x46E380`, initialised by `0x5240A0` |
| game object | main state object | holds the connection pointer at `+0x130` and the world-ready flag at `+0x10` |

The network polling thread (`0x523650`) reads the network client global and
calls its slot `+0x3C` on every tick. It does not read the connection pointer
directly.

## Login and server list

| Function | Role |
|---|---|
| `0x46E6C0` | builds and sends the login request (reads user and password from config) |
| `0x51A100` | HTTP request sender |
| `0x46EB30` | parses the login reply (`ok,...` or `no,...`) |
| `0x46AD30` | reply handler: one branch per request type |
| `0x46AE6B` | login error display (maps errors 1 to 4 to messages) |

The reply handler `0x46AD30` branches on a request type byte:

| Type | Request | On reply |
|---|---|---|
| `1` | login | on success stores the username and marks the session as logged in; otherwise takes the offline branch |
| `3` | server list | requires the reply to end in `ok`, then parses `ip:port` pairs |
| `4` | server status check | `ok` keeps the session, `dc` or anything else calls the disconnect handler `0x46E560` |
| `5`, `6` | join server, keepalive | requires `ok`, then reports the result through the game object's slot `+0x14` |

## The "offline" branch

When the login reply does not parse as a success, `0x46AD30` takes a branch
that:

1. sets the byte at `+0x920` to 1 and clears the byte at `+0x8FC`,
2. writes `username` and an `offline` setting into the client config,
3. shows "Current user: <name>" if a debug flag is set,
4. enables the UI element at `+0x890`.

So the client has its own fallback when login fails, and it still ends up in a
usable state. There is no separate "logged in" check to imitate afterwards:
the next steps are the ordinary server-list and connect requests.

See [`login.md`](login.md) for details.

## Connecting

| Function | Role |
|---|---|
| `0x46E9C0` | connect action; does nothing if a connection object already exists |
| `0x46E380` | opens a connection: closes the old socket, allocates the connection object |
| `0x529310` | builds the 4-byte `0xBD` probe, not the connect packet |
| `0x524B70` | inbound packet dispatcher |
| `0x526A40` | ack handler |

The builder of the 42-byte connect packet (`0x00`) **has been found**: it is
assembled inline in the connection tick `0x526DC0` and sent raw through
`0x526D70`. See [`network.md`](network.md) and
[`../protocol/overview.md`](../protocol/overview.md) for the byte layout.

## Packet dispatcher

Inbound packets are handled in `0x524B70`. It uses two tables:

| Table | Address | Contents |
|---|---|---|
| ID to index | `0x526B24` | one byte per packet ID, indexed by ID minus 5 |
| handler jump table | `0x526A7C` | 42 function addresses |
| unhandled sink | `0x526A55` | default target, does nothing |

The dispatcher drops any datagram whose source address is not the configured
peer. Before the connection is established it handles packets `0x01`, `0x02`,
`0x00` and `0x0A`; after that it switches on the packet ID.

The client's inbound transport is described in
[`network.md`](network.md).

## See also

- [`login.md`](login.md): login flow and the offline branch
- [`../hooks/`](../hooks/): calling these functions from outside the process
