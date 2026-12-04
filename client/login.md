# Client login flow and the offline state

All of this happens in the client library `pgCore.dll`.

## Requests the client sends

| Request | Route | Body | Handler type |
|---|---|---|---|
| login | `/login/login.php` | `user=%s&pass=%s&ver=%s` | `1` |
| server list | `/login/servers.php` | none | `3` |
| server status | `/login/checkserver.php` | `user=%s&server=%s` | `4` |
| join server | `/login/joinserver.php` | `user=%s&sid=%s&server=%s` | `5` |
| keepalive | `/login/keepalive.php` | `user=%s&sid=%s` | `6` |

Requests use HTTP/1.0 with `Content-Type: application/x-www-form-urlencoded`.
The version sent is `1.2.5`.

## Reply handler `0x46AD30`

The handler takes two arguments: a request type byte and the reply text.

### Type 1: login

The reply is parsed by `0x46EB30`:

- A reply starting with `ok,` yields the username (letters, digits and `_`,
  up to 16 characters) and a status byte after the second comma.
- Status `'0'` is success.
- Status `'1'` means a new version is available.
- A reply starting with `no,` yields an error digit shown to the user.

On success the handler stores the username in the object at `+0x921` and
continues to the server list.

On any other result it takes the **offline branch**.

### Type 3: server list

The reply must end in `ok`. The handler splits the text on commas and reads
each entry as `%u.%u.%u.%u:%u`. An entry that is not a valid address ends the
list at that point.

### Type 4: server status

Only checked while the byte at `+0x8FD` is set. The reply must be exactly two
characters:

| Reply | Effect |
|---|---|
| `ok` | clears the pending flag at `+0x8FC` and sets a timer at `+0x8F8` about 9 minutes ahead |
| `dc` | calls `0x46E560` with argument `0`: the server went away |
| other | calls `0x46E560` with argument `1`: treat as an error |

### Types 5 and 6: join server and keepalive

If the reply is exactly `ok`, the game object's slot `+0x14` is called with
`(is keepalive, 1, 1)`. Otherwise it is called with `(is keepalive, 1, 0)`.

## The offline branch

When login does not succeed, the handler runs this sequence:

1. Clears a UI byte in the object held at `+0x88C` (offset `+0x40`).
2. Sets the byte at `+0x920` to `1`.
3. Clears the byte at `+0x8FC`.
4. Sets the byte at `+0x8F4` to `0`.
5. Writes `username` and `offline` keys into the client config.
6. Sets a byte in the object held at `+0x890` (offset `+0x40`) to `1`, which
   enables the UI.
7. If a debug flag is set, shows "Current user: <name>".

The result is that the client is left in a working state without a successful
login. Nothing after this point re-checks the login: the client goes on to
request the server list and connect over UDP as usual.

## Do we need to fake the logged-in state?

No. There are two workable options and neither needs a patch:

- **Answer the login with success.** A login service that replies
  `ok,<user>,0` takes the ordinary success path. This is what the existing
  local auth server does.
- **Let the login fail.** The client falls into its own offline branch and still
  reaches the server list.

The only hard requirements on a replacement login service are:

1. The server list reply must end in `ok` and contain at least one address,
   otherwise the client crashes.
2. The join server and keepalive requests should be answered with `ok`.

## Where the state lives

| Offset in the login object | Meaning |
|---|---|
| `+0x8F4` | cleared when going offline |
| `+0x8F8` | timer tick for the next status check |
| `+0x8FC` | pending status check flag |
| `+0x8FD` | status check enabled |
| `+0x920` | logged-in byte |
| `+0x921` | username, as text |

The object address is passed to the handler in `ECX`. Its base address at
runtime is not fixed; see [`../hooks/calling-conventions.md`](../hooks/calling-conventions.md).
