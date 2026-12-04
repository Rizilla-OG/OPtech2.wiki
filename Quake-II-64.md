# Quake II 64

The re-release includes Quake II 64, the Nintendo 64 version's campaign rebuilt as PC maps. It uses a few things the PC game never had: camera scenes, special monster flags, an intro video, extra light styles. OpenTech2's own game supports them. Start it from the new game menu with the re-release data (it's one of the episodes).

## The intro

- The intro video (`n64l0t.ogv`) plays to its last frame (see [[Sound and Video]]).
- The intro is a camera scene ending in a level change. Press any button after 2 s to skip it (it's marked skippable, re-release `hackflags` 64). It goes on to q64/outpost.
- `target_changelevel` flag 32 fades to black over 1.3 s before the level changes; flag 64 leaves at once; flag 16 skips the end of unit screen.

## Camera scenes

- A camera with `hackflags` 64 can be skipped with any button after 2 s.
- `g_skip_cameras 1` makes every camera scene skippable, including the end-of-level flybys (`cargo`, `comm`, `conduits`, `station`, `storage`).
- In an end scene the camera shows a stand-in of you where you stood, drawn with your own player model.

![The end camera on q64/outpost, with the player's stand-in](images/m3_rr_end_camera_player_copy.png)
- On a camera path stop, `hackflags` 2 makes the stand-in player teleport out and fade over the stop's wait.
- A camera with `hackflags` 128 shows the end of unit screen (the ending flybys).
- During camera scenes and intermissions: no HUD on Quake II 64 levels, no crosshair, no wheels, no help computer. Your buttons still reach the game, so a skippable camera sees them.

## Monster flags

| `hackflags` | On a monster |
|---|---|
| 1 | attacks the player: always sees and goes after the first player, keeps at it, not counted toward kills. A dead one stays dead. |
| 4 | end cutscene: looks for nobody, a trigger spawn doesn't aim it at you, gone at its path's end, soldiers use the fast walk, not counted |

The **Hornet** (`monster_boss2` with spawnflag 8) fires its hyperblaster from alternating guns and rocket volleys from stepping launch tubes, and ignores incoming shots. See [[Monster AI]].

## Everything else

- **Light styles 12-14**: the re-release's extra light styles. q64/complex used them and crashed on load without them.
- **`misc_flare`**: glowing map flares, drawn by the game library.
- **Center messages**: quick ones (the "5... 4... 3..." countdown) replace each other at once instead of queuing behind each other; messages sent together still queue so none is lost.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Quake II 64 countdown sync](images/m2_q64_countdown_sync.png)
