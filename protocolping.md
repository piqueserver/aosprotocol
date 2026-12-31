## HELLO
Send a UDP datagram with `HELLO` to the server's port, and supporting servers
will respond with a `HI` datagram. This is intended to be used to determine
round-trip time to the server.

## HELLOLAN
Send a UDP datagram with `HELLOLAN` to the server's port, and supporting
servers will respond with a (UTF-8) JSON object in one datagram. It works for
any server whose address is known, on a LAN or from a master serverlist, and
tells what the serverlist does not: the answer comes from the server itself.

| Key               | Type   | Notes                                         |
| ----------------- | ------ | --------------------------------------------- |
| `name`            | string |                                               |
| `players_current` | number |                                               |
| `players_max`     | number |                                               |
| `map`             | string |                                               |
| `game_mode`       | string |                                               |
| `game_version`    | string | `"0.75"`                                      |
| `extensions`      | array  | The [extensions](extensions/extension.md) the server offers, each as `[id, version]` |

Every key is optional, and a client ignores those it does not know. A server
with nothing to tell responds with `{}`. Without `extensions` the client does
not know what the server offers; `[]` says it offers none.

`extensions` holds what the server sends in its `ExtInfo` packet. It is a
hint, for a client to show or filter on before joining: what is used is still
what the two negotiate once connected.

```JSON
{
	"name": "piqueserver instance",
	"players_current": 5,
	"players_max": 32,
	"map": "classicgen",
	"game_mode": "ctf",
	"game_version": "0.75",
	"extensions": [[192, 1], [193, 1]]
}
```

The response is many times the size of the request, and the sender's address
is not verified. A server may limit how often it responds to one address.

Or, try it yourself with netcat:
```sh
printf 'HELLOLAN' | nc -uW 1 127.0.0.1 32887 | cut -c 1-
```
