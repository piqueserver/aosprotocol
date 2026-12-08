<p>Please see <a href =
https://notaburner.mooo.com/masterlistarchive/clidoc_latest.html
>the latest version of the AoS 0.75.015 Canon Client Doc</a>
for the base Ace of Spades 0.75 protocol. For 0.76, see PySnip's
<a href =
https://github.com/NateShoffner/PySnip/compare/master...protocol076#diff-c7e98c27b7a8487e64a02cfbf7ddb94b0f40966c9171c36a8ce620a7506a9dc5
>contained.pyx</a>.

# Extensions
The 0.75 protocol supports extensions, which allow adding new packets as well as
querying the support for client and server functionality. Each extension is given
a unique ID when it is first registered, and is negotiated with the `ExtInfo`
packet (ID 60).

Extensions are further described in [Extensions](extensions/extension.md).

Each extension is specified in its own file next to it.
The table below is the registry of the extension IDs registered so far.

| ID   | Name                                                 | Description                                                      |
|------|------------------------------------------------------|------------------------------------------------------------------|
| 0x00 | Player Properties (see clidoc)                       | Sets a player's score and stocks                                 |
| 0x20 | [Damage Markers](extensions/damage-markers.md)       | Tells the client how much damage a hit did and who took it       |
| 0x30 | [Teamplay](extensions/teamplay.md)                   | The features a team needs to play together                       |
| 0x31 | [Pie Menu](extensions/pie-menu.md)                   | The server defines the client's radial quick menu                |
| 0x32 | [Flashlight](extensions/flashlight.md)               | A light a player carries, switched by the server, seen by all    |
| 0x33 | [Daytime and Weather](extensions/daytime-weather.md) | The time of day and the weather, set by the server               |
| 0x36 | [Edit Mode](extensions/edit-mode.md)                 | Lifts the client's building limits                               |
| 0x3D | [High Z](extensions/high-z.md)                       | Building and destroying above the top of the map                 |
| 0xc0 | [Player Limit](extensions/player-limit.md)           | Support for up to 255 players                                    |
| 0xc1 | [Message Types](extensions/message-types.md)         | Additional message types such as warnings and statuses           |
| 0xc2 | [Kick Reason](extensions/kick-reason.md)             | Repurposes the chat to send a disconnect reason text             |
