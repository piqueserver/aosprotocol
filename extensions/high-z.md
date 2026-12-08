# High Z

Lets players build and destroy above the top of the map.

| ------------: | ------------- |
| Extension ID: | `0x3D`        |
| Packet ID:    | `0x7D`        |
| Version:      | 1             |
| Type:         | `HAS_PACKETS` |

### Sub Packets:

| Sub ID | Name        | Direction        | Size     |
|--------|-------------|------------------|----------|
| 0      | High Blocks | Server -> Client | `2 + 8n` |

## Coordinates

The map keeps its z `0` to `63`. Above it, block positions run from z `-1` down
to z `-191`, the highest: a column is 255 blocks tall. A z from `-191` to `-1`
is valid wherever a packet carries a block position as an integer, in both
directions: [Block Action](../protocol075.md#block-action) and
[Block Line](../protocol075.md#block-line) in the base protocol.

A block above z `0` is a block like any other: it is built next to another
block, has the builder's colour, stops players, grenades and bullets, and is
destroyed the same ways. After a destroy it stays while solid blocks touching
by faces connect it to z `63`, and falls otherwise.

The server drops any block it does not allow, as it does below z `0`.

## Sub ID 0: High Blocks

The blocks standing above z `0`, for a client that joins.

| Field Name    | Field Type | Example | Notes                           |
|---------------|------------|---------|---------------------------------|
| Packet ID     | UByte      | `0x7D`  | Always `0x7D`.                  |
| Sub Packet ID | UByte      | `0`     | Always `0` for this sub-packet. |
| Blocks        | Block[]    |         | To the end of the packet.       |

Each Block is:

| Field Name | Field Type | Example | Notes                         |
|------------|------------|---------|-------------------------------|
| X position | LE UShort  | `256`   | `0` to `511`.                 |
| Y position | LE UShort  | `256`   | `0` to `511`.                 |
| Height     | UByte      | `1`     | `1` to `191`: z is `-Height`. |
| Blue       | UByte      | `0`     |                               |
| Green      | UByte      | `0`     |                               |
| Red        | UByte      | `255`   |                               |

After [State Data](../protocol075.md#state-data), the server sends the client
every block standing above z `0`, each one once, in as many High Blocks packets
as it likes. It sends none when there is none. The client adds each block to
its map; nothing falls while it does.

A Block Action or Block Line the server sends after State Data applies after
these blocks, in the order sent.

## The map

The map data of [Map Start](../protocol075.md#map-start-075) carries nothing
above z `0`, and neither does a map file: these blocks exist only while the map
is played. Map Start removes them all.

A client's overhead map shows the map without them.

## Clients without the extension

The server never sends a client that did not negotiate High Z a block position
above z `0`. Such a client would walk through these blocks, so a server that
allows them does not let it play: it disconnects it, or keeps it on the
spectators, and may tell it in chat to update.

See [Extensions](extension.md) for how the extension is negotiated.
