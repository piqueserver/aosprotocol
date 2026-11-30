# Extensions

Extensions allow adding new packets to the 0.75 protocol as well as querying the
support for client and server functionality. This page describes how extensions
are identified and negotiated; each extension itself is specified in its own file
in this folder, and the registry of ids lives in the
[0.75 documentation](../protocol075.md#extensions).

## ExtInfo Packet

| ----------: | ------------------ |
| Packet ID   | 60                 |
| Total size: | `2+2*length`       |

| Field name | Field type   | Notes                        |
| ---------- | ------------ | ---------------------------- |
| length     | UByte        | `length` entries will follow |
| entries    | ExtInfoEntry | see below                    |

**ExtInfoEntry**

| Field name | Field type | Notes                        |
| ---------- | ---------- | ---------------------------- |
| ext. ID    | UByte      | see [Extension IDs](#extension-ids) |
| version    | UByte      | Usually starts at 1          |

## Negotiation Flow

The server should send an `ExtInfo` packet (optimally) after the Version Info response has been received to compatible clients
(OpenSpades versions > 0.1.3, see https://github.com/piqueserver/piqueserver/issues/504),
assuming it supports any. The client can store the list of extensions for later use and should
reply with an `ExtInfo` packet that lists the extensions it supports (if it does actually support any).

The client can omit any extensions that the server does not support from its
reply, but this is not necessary as the server can simply ignore them itself.

Negotiation happens once, and covers the whole connection.
[Map Start](../protocol075.md#map-start-075) replaces the world, not the
connection: it does not re-run this exchange, and neither side should expect it
to. What an extension resets on a map change is its own state, which each
extension defines for itself.
