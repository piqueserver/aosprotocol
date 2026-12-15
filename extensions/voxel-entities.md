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
| 0      | Model         | Server -> Client | `3 + n` |
| 1      | Entity        | Server -> Client | `64`    |
| 2      | Remove Entity | Server -> Client | `5`     |
| 3      | Entity Damage | Server -> Client | `5`, `6` or `8` |
| 4      | Entity Hit    | Client -> Server | `5`     |

## Sequence

The server sends a [Model](#sub-id-0-model) before the first
[Entity](#sub-id-1-entity) that uses it: for the models a map starts with,
between [Map Start](../protocol075.md#map-start-075) and
[State Data](../protocol075.md#state-data). After State Data it sends a joining
client one Entity per entity in the world. Map Start removes every model and
every entity.

## Sub ID 0: Model

Gives the model with this id, or replaces it.

| Field Name    | Field Type | Example | Notes                                 |
|---------------|------------|---------|---------------------------------------|
| Packet ID     | UByte      | `0x7E`  | Always `0x7E`.                        |
| Sub Packet ID | UByte      | `0`     | Always `0` for this sub-packet.       |
| Model ID      | UByte      | `0`     |                                       |
| KV6           | UByte[]    |         | A KV6 file, to the end of the packet. |

The KV6 file is Voxlap's: the `Kvxl` magic, the header (three LE UInt sizes,
three LE Float pivots, the LE UInt voxel count), the voxels, then the x and xy
offset tables. Anything after them is ignored. A model is at most 256 voxels
along each axis; a client drops a Model it cannot read.

The model's x, y and z are the world's when the entity has no rotation, and its
pivot is the file's.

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
| Scale            | LE Float   | `1.0`   | Above `0`. See below.                   |
| X position       | LE Float   | `256.0` | Of the model's pivot.                   |
| Y position       | LE Float   | `256.0` |                                         |
| Z position       | LE Float   | `32.0`  |                                         |
| X velocity       | LE Float   | `0.0`   | As a grenade's: blocks per 1/32 second. |
| Y velocity       | LE Float   | `0.0`   |                                         |
| Z velocity       | LE Float   | `0.0`   |                                         |
| X rotation       | LE Float   | `0.0`   | See below.                              |
| Y rotation       | LE Float   | `0.0`   |                                         |
| Z rotation       | LE Float   | `0.0`   |                                         |
| X angular velocity | LE Float | `0.0`   | See below.                              |
| Y angular velocity | LE Float | `0.0`   |                                         |
| Z angular velocity | LE Float | `0.0`   |                                         |
| Lifetime         | LE Float   | `0.0`   | Seconds left. `0`: until removed.       |
| Spawn effect     | UByte      | `1`     | See [Effects](#effects).                |
| End effect       | UByte      | `1`     | Played when the lifetime runs out.      |

### Flags

| Bit | Name       | Set                                                         |
|-----|------------|-------------------------------------------------------------|
| 0   | Gravity    | It falls, and rests on the blocks under it.                 |
| 1   | Collidable | It stops players and grenades, as a block does.             |
| 2   | Shootable  | It stops bullets and spades; the client sends Entity Hit.   |

The other bits are reserved: the server sends them at `0`.

A client drops an Entity whose model it does not have or whose scale is not
above `0`.

Scale `1.0` makes a voxel's side `0.1` block, the size of a player model's
voxel; the size goes with the scale.

Rotation and angular velocity are each one vector: its direction is the axis,
in the world's coordinates, and its length the angle in radians, or the radians
per second. A vector of length `0` is no rotation.

The client moves the entity itself, as it moves a grenade: the position gains
the velocity, the rotation turns by the angular velocity. With Gravity the z
velocity also gains `1` per second (32 blocks per second squared); where the
entity's box would enter a block the entity stops, velocity and angular
velocity at `0`, and it falls again when that block goes. Without Gravity it
passes through blocks: at velocity `0` it floats where it is.

The entity's box is the smallest box along the world's axes that holds the
model at the entity's scale and rotation. Collisions and hits use that box and
nothing finer. A player can stand on a Collidable entity and is not carried by
it. Entities do not collide with each other.

When the lifetime runs out the client removes the entity with the End effect;
the server sends nothing. To a joining client the server sends the time left.

The Spawn effect plays when the packet creates the entity, not when it replaces
one. The server sends `0` for the entities a joining client is told of.

## Sub ID 2: Remove Entity

| Field Name    | Field Type | Example | Notes                           |
|---------------|------------|---------|---------------------------------|
| Packet ID     | UByte      | `0x7E`  | Always `0x7E`.                  |
| Sub Packet ID | UByte      | `2`     | Always `2` for this sub-packet. |
| Entity ID     | LE UShort  | `0`     |                                 |
| End effect    | UByte      | `3`     | See [Effects](#effects).        |

## Sub ID 3: Entity Damage

How much damage a hit did to an entity, sent to the player who dealt it, one
packet per hit: the client floats the number over the entity. Health is the
server's own; the client keeps none.

| Field Name    | Field Type | Example | Notes                           |
|---------------|------------|---------|---------------------------------|
| Packet ID     | UByte      | `0x7E`  | Always `0x7E`.                  |
| Sub Packet ID | UByte      | `3`     | Always `3` for this sub-packet. |
| Entity ID     | LE UShort  | `0`     |                                 |
| Hit Amount    | see below  | `30`    | Damage the server applied.      |

The packet length selects the type of Hit Amount, as in
[Damage Markers](damage-markers.md):

| Packet length | Hit Amount type   |
|--------------:|-------------------|
| 5 bytes       | UByte             |
| 6 bytes       | LE Short (signed) |
| 8 bytes       | LE Int (signed)   |

The client drops a packet of any other length. A negative Hit Amount is a heal.

## Sub ID 4: Entity Hit

The player's bullet or spade hit a Shootable entity. What it does is the
server's call.

| Field Name    | Field Type | Example | Notes                                    |
|---------------|------------|---------|------------------------------------------|
| Packet ID     | UByte      | `0x7E`  | Always `0x7E`.                           |
| Sub Packet ID | UByte      | `4`     | Always `4` for this sub-packet.          |
| Entity ID     | LE UShort  | `0`     |                                          |
| Tool          | UByte      | `2`     | `0` spade, `2` weapon, as in Set Tool.   |

The server drops an Entity Hit for an id that names no entity. It applies one
to whatever entity has the id when the packet arrives, so it leaves an id
unused for a moment before it gives it to another entity.

## Effects

An effect is how an entity appears or goes. It changes nothing else: an entity
collides and is hit from the packet that creates it until it is removed or its
lifetime runs out.

Spawn effects:

| Value | Name    | The entity                    |
|-------|---------|-------------------------------|
| 0     | None    | is there at once.             |
| 1     | Fade in | goes from clear to solid.     |

End effects:

| Value | Name     | The entity                                                            |
|-------|----------|-----------------------------------------------------------------------|
| 0     | None     | is gone at once.                                                      |
| 1     | Fade out | goes from solid to clear.                                             |
| 2     | Crumble  | turns into particles that keep its velocity and fall.                 |
| 3     | Explode  | turns into particles thrown away from its pivot.                      |
| 4     | Collapse | falls whole and then turns into particles, as the client shows a cut-off piece of the map. |
| 5     | Rise     | rises, spinning about the vertical, and fades out.                    |

How long an effect lasts, how fast it moves and how many particles it makes is
the client's call. A client that does not know a value uses `0`.

## Clients without the extension

The server sends them none of these packets: they see no entity and pass
through all of them. Whether such a client may play is the server's call.

See [Extensions](extension.md) for how the extension is negotiated.
