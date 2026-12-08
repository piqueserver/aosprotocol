# aosprotocol
Documentation and development of extensions to the Ace of Spades
v0.75/v0.76 protocol.

## Implementations
Active means a commit has been made in approximately the last three months.
Last updated December 2026.

### Clients

| Name                                                         | Based on     | Language | Status   |
|--------------------------------------------------------------|--------------|----------|----------|
| Voxlap (classic) v0.75/v0.76                                 |              | C/MASM   | Inactive |
| [OpenSpades](https://github.com/yvt/openspades)              |              | C++      | Inactive |
| [IV of Spades](https://github.com/VierEck/openspades/tree/4) | OpenSpades   | C++      | Inactive |
| [ZeroSpades](https://github.com/zerospades/zerospades)       | OpenSpades   | C++      | Active   |
| [BetterSpades](https://github.com/xtreme8000/BetterSpades)   |              | C        | Inactive |
| [ButterSpades](https://github.com/utf-4096/butterspades)     | BetterSpades | C        | Archived |
| [TigerSpades](https://github.com/rzrn/tigerspades)           | BetterSpades | C        | Active   |
| [KyroSpades](https://github.com/Kyrope01/KyroSpades)         | ButterSpades | C        | Active   |
| [ace](https://github.com/10se1ucgo/ace)                      |              | C++      | Inactive |

### Servers

| Name                                                      | Based on    | Language | Status   |
|-----------------------------------------------------------|-------------|----------|----------|
| Voxlap (classic) v0.75/v0.76                              |             | C/MASM   | Inactive |
| pyspades                                                  |             | Python   | Inactive |
| [PySnip](https://github.com/NateShoffner/PySnip)          | pyspades    | Python   | Inactive |
| [piqueserver](https://github.com/piqueserver/piqueserver) | PySnip      | Python   | Inactive |
| [horseradish](https://github.com/rzrn/horseradish)        | piqueserver | Python   | Active   |
| [SpadesX](https://github.com/SpadesX/SpadesX)             |             | C        | Inactive |
| [LSd](https://notaburner.mooo.com/lsd/)                   |             | C/LuaJIT | Active   |

### Libraries

| Name                                                | Language   | Status   |
|-----------------------------------------------------|------------|----------|
| [libspades](https://notaburner.mooo.com/libspades/) | C          | Inactive |
| [AoS.js](https://github.com/DryByte/AoS.js)         | JavaScript | Inactive |

## Workflow
You want to add a packet to AoS? Great!

First check whether a [chat command](commands.md) would do: it needs no
dedicated packet, and every client can already send one.

## Protocols
* [0.75/0.76](protocol075.md)
* [1.0 alpha](protocol100a1.md)
* [Master server](protocolmaster.md)
* [Ping](protocolping.md)

## Other resources
* [VXL file format](mapformat.md) &ndash; A description of the .vxl file
  format, the format used for AoS maps.
  ([original](http://silverspaceship.com/aosmap/aos_file_format.html))
* [KVX file format](
  https://web.archive.org/web/20100102023608/http://mystaddict.tlayeh.com/Computer%20Camp/Slab6/slab6.txt
  ) &ndash; archived mirror of Slab6's readme, which contains the .kvx
  file format, the format that the AoS model format is based on.
