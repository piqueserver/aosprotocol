## HELLO
Send a UDP datagram with `HELLO` to the server's port, and supporting servers
will respond with a `HI` datagram. This is intended to be used to determine
round-trip time to the server.

## HELLOLAN
Send a UDP datagram with `HELLOLAN` to the server's port, and supporting
servers will respond with a (UTF-8) JSON object datagram, containing some
details that might otherwise be obtainable from a master serverlist.

An old version of piqueserver responds with something like this:
```JSON
{
	"name": "piqueserver instance",
	"players_current": 5,
	"players_max": 32,
	"map": "classicgen",
	"game_mode": "ctf",
	"game_version": "0.75"
}
```

Or, try it yourself with netcat:
```sh
printf 'HELLOLAN' | nc -uW 1 127.0.0.1 32887 | cut -c 1-
```
