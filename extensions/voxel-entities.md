# Voxel Entities

Lets the server place voxel models in the world: it gives the client the
models while the map loads, then creates, changes and removes entities that
show them.

| ------------: | ------------- |
| Extension ID: | `0x3E`        |
| Packet ID:    | `0x7E`        |
| Version:      | 1             |
| Type:         | `HAS_PACKETS` |

### Sub Packets:

| Sub ID | Name          | Direction        | Size    |
|--------|---------------|------------------|---------|
| 0      | Model         | Server -> Client | `7 + n` |
| 1      | Entity        | Server -> Client | `58`    |
| 2      | Remove Entity | Server -> Client | `4`     |
| 3      | Entity Damage | Server -> Client | `5`     |
| 4      | Entity Hit    | Client -> Server | `4`     |

## Sequence

Between [Map Start](../protocol075.md#map-start-075) and
[State Data](../protocol075.md#state-data) the server sends one
[Model](#sub-id-0-model) per model the map uses. After State Data it sends one
[Entity](#sub-id-1-entity) per entity in the world, then the other packets as
things happen. Map Start removes every model and every entity.

## Sub ID 0: Model

| Field Name    | Field Type | Example | Notes                                   |
|---------------|------------|---------|-----------------------------------------|
| Packet ID     | UByte      | `0x7E`  | Always `0x7E`.                          |
| Sub Packet ID | UByte      | `0`     | Always `0` for this sub-packet.         |
| Model ID      | UByte      | `0`     |                                         |
| Voxel size    | LE Float   | `0.1`   | Length of one voxel's side, in blocks.  |
| KV6           | UByte[]    |         | A KV6 file, to the end of the packet.   |

The model's pivot is the KV6 file's.

## Sub ID 1: Entity

Creates the entity with this id, or replaces it whole if it exists: this is
how the server moves an entity or changes how it behaves.

| Field Name       | Field Type | Example | Notes                                   |
|------------------|------------|---------|-----------------------------------------|
| Packet ID        | UByte      | `0x7E`  | Always `0x7E`.                          |
| Sub Packet ID    | UByte      | `1`     | Always `1` for this sub-packet.         |
| Entity ID        | LE UShort  | `0`     |                                         |
| Model ID         | UByte      | `0`     |                                         |
| Flags            | UByte      | `0b011` | See below.                              |
| X position       | LE Float   | `256.0` | Of the model's pivot.                   |
| Y position       | LE Float   | `256.0` |                                         |
| Z position       | LE Float   | `32.0`  |                                         |
| X velocity       | LE Float   | `0.0`   | Blocks per second.                      |
| Y velocity       | LE Float   | `0.0`   |                                         |
| Z velocity       | LE Float   | `0.0`   |                                         |
| X rotation       | LE Float   | `0.0`   | Radians, about the world's x axis.      |
| Y rotation       | LE Float   | `0.0`   |                                         |
| Z rotation       | LE Float   | `0.0`   |                                         |
| X angular velocity | LE Float | `0.0`   | Radians per second.                     |
| Y angular velocity | LE Float | `0.0`   |                                         |
| Z angular velocity | LE Float | `0.0`   |                                         |
| Lifetime         | LE Float   | `0.0`   | Seconds. `0`: until removed.            |

### Flags

| Bit | Name       | Set                                                         |
|-----|------------|-------------------------------------------------------------|
| 0   | Gravity    | It falls like a grenade and stops on the blocks it meets.   |
| 1   | Collidable | It stops players and grenades.                              |
| 2   | Shootable  | It stops bullets and spades; the client sends Entity Hit.   |

The other bits are reserved: the server sends them at `0`.

The client moves the entity itself: each second the position gains the
velocity and each rotation its angular velocity. Without Gravity it keeps its
velocity and passes through blocks: at velocity `0` it floats where it is. When
the lifetime runs out the client removes it; the server sends nothing.

Collisions and hits use the model's bounding box, at the entity's position and
rotation.

## Sub ID 2: Remove Entity

| Field Name    | Field Type | Example | Notes                           |
|---------------|------------|---------|---------------------------------|
| Packet ID     | UByte      | `0x7E`  | Always `0x7E`.                  |
| Sub Packet ID | UByte      | `2`     | Always `2` for this sub-packet. |
| Entity ID     | LE UShort  | `0`     |                                 |

## Sub ID 3: Entity Damage

An entity was damaged: the client shows it. Health is the server's own; the
client keeps none.

| Field Name    | Field Type | Example | Notes                           |
|---------------|------------|---------|---------------------------------|
| Packet ID     | UByte      | `0x7E`  | Always `0x7E`.                  |
| Sub Packet ID | UByte      | `3`     | Always `3` for this sub-packet. |
| Entity ID     | LE UShort  | `0`     |                                 |
| Damage        | UByte      | `30`    |                                 |

## Sub ID 4: Entity Hit

The player's bullet or spade hit a Shootable entity. The server decides what
it does, from the tool the player holds.

| Field Name    | Field Type | Example | Notes                           |
|---------------|------------|---------|---------------------------------|
| Packet ID     | UByte      | `0x7E`  | Always `0x7E`.                  |
| Sub Packet ID | UByte      | `4`     | Always `4` for this sub-packet. |
| Entity ID     | LE UShort  | `0`     |                                 |

## Clients without the extension

They see no entity and pass through all of them.

See [Extensions](extension.md) for how the extension is negotiated.
