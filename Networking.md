# Networking

OpenTech2 speaks every stock Quake II protocol and the re-release's, plus its own: **protocol 2027**. Two OpenTech2 builds talk 2027 to each other. Older clients and demos use whatever they know.

| Protocol | Who uses it |
|---|---|
| 26, 31, 32, 34 | stock Quake II and its demos |
| 2022, 2023 | the re-release and its demos |
| 2027 | OpenTech2 |

Protocols 25 (the Quake II test demos) and 51 (the Heretic II demo) were removed.

## What protocol 2027 adds

Our protocol grew one step at a time. Each step changed what's on the wire, so an older OpenTech2 build can't join a newer one:

| Version | What changed |
|---|---|
| 2024 | first OpenTech2 protocol |
| 2025 | 2048 images per map (was 256), which moved the configstrings; the server tells clients its tick rate |
| 2026 | configstrings for the weapon and powerup wheels, the CD loop count and the game style |
| 2027 | looping sound volume and falloff per entity (`U_LOOPSOUND`), game-defined [[Net Fields]] (`U_NETFIELDS`, bit 37) |

Other things only sent on 2027:
- the re-release movement state (`PS_RR_PMOVE`) when a re-release game library runs, so client prediction matches the server exactly,
- the player state's upper 16 flag bits (`PS_MOREBITS`) when any is set,
- all 64 player stats (the server used to send only the first 32).

Saves written with an older protocol's configstring layout still load; the engine tells them apart by their length.

## Bigger frames

| Limit | Stock | OpenTech2 |
|---|---|---|
| entities in one client frame | 256 (and not enforced) | 1024, enforced |
| client entity buffer | 1024 | 16384 (16 full frames) |
| entities in a map | 1024 / 2048 | 8192 |

When more than the frame limit is in view, the server sends the **nearest** ones (it used to send the lowest numbers, so monsters spawned after many items went invisible). Doors and lifts count by the middle of their box. Big servers use a smaller cap so the buffers stay sane: 1024 for up to 16 players, 512 up to 64, 256 above.

## Packet splitting

A network message bigger than 1200 bytes, like the gamestate when you connect or a big full update, is cut into several UDP packets and put back together on the other side. Stock Quake II relied on the network to split big packets for it (IP fragmentation), and routers often drop those.

- A lost piece loses that one message, like a lost packet. Reliable data is sent again as usual.
- Only used with clients on protocol 2027, and never in single player (loopback).
- `net_fragmentloss 25` throws away a quarter of outgoing pieces, to see how a bad connection behaves.

## Rate limiting

Stock Quake II's bandwidth limiter assumed 10 Hz: it added up the last 10 messages and called that one second. At 60 Hz clients got six times their `rate`. It now adds up a real second of messages at any tick rate.

The client's default `rate` is 50000 (was 8000), and the server allows up to 100000 (was 15000). A 60 Hz fight uses about 11-26 KB/s per player.

## Seeing what's happening

| Command / cvar | Shows |
|---|---|
| `sv_netstats 1` | each client's traffic once a second: bytes and packets each way, frames held back by the rate limit, messages split, the largest one |
| `cl_netstats` | the connection's totals on the client, including messages put back together and pieces thrown away |
| `cl_configcounts` | how many model and sound configstrings the client got and loaded, with the highest index |
| `netfields [ent \| all]` | the game's net fields as the client sees them |

## Other fixes worth knowing

- Two clients started in the same second on one machine got the same `qport`, so the server thought they were one player. The qport now mixes in the process id.
- A client never downloads from a server running in the same process (it reads the same files anyway). It also doesn't ask for pictures and sky sides it already has as png, tga or jpg. Before, the re-release data printed "Server does not have this file" for `pics/friend.pcx` on every level.
- Players joining get the server's `fs_mods` (see [[Mod Folders and Definitions]]).

## Demos

Client demos (`record`) on protocol 2027 carry everything, net fields included. Server demos (`serverrecord`) are written, tick rate byte included, but **don't play back in the client**, because their frames carry no player state (same as upstream). See [[Known Quirks]].

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M1: Multiplayer check](images/m1_multiplayer_check.png)
