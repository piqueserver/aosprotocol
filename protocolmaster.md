## Connection
The protocol uses [ENet](http://sauerbraten.org/enet/).
Supply 31 as `enet_host_connect`'s data argument.

A few masterlists are avaiable, connect on port 32886:
<ul>
<li>`master.buildandshoot.com` (<em>de facto</em>, legacy masterlist; recommended)
<li>`notaburner.mooo.com` (newer one; recommended)
<li>`master1.aos.coffee` (less-used one)
<li>`master2.aos.coffee` (less-used one with more downtime)
</ul>

## Major update
Should be sent immediately upon connect, and upon map change.
Player count resets to 0 when sent.

UTF-8 strings are not prefixed by a `'\xff'` (unlike ingame strings),
and end in a NUL. Their length is in bytes, including the NUL.

| Max length |     Type |             |
| ---------: | -------: | ----------- |
|            |  uint8_t | max players |
|            | uint16_t | port        |
|         32 |  utf8str | name        |
|          8 |  utf8str | game mode   |
|         21 |  utf8str | map         |

## Count update
|    Type |                 |
| ------: | --------------- |
| uint8_t | current players |
