# Quake II 64

The re-release includes Quake II 64, the Nintendo 64 version's campaign rebuilt as PC maps. It uses a few things the PC game never had: camera scenes, special monster flags, an intro video and extra light styles. OpenTech2's own game supports all of them. To play it, start OpenTech2 with the re-release data and pick Quake II 64 in the Game menu.

Many of these features are switched on per entity by a `hackflags` key, a set of bit flags the re-release added to maps.

## The intro

- The intro video (`n64l0t.ogv`) plays to its last frame (see [[Sound and Video]]).
- The intro is a camera scene that ends in a level change, on to q64/outpost. After 2 seconds, any button skips it (the map marks it skippable with `hackflags` 64).
- `target_changelevel` spawnflags: 32 fades to black over 1.3 s before the level changes; 64 leaves at once; 16 skips the end-of-unit screen.

## Camera scenes

- A camera with `hackflags` 64 can be skipped with any button after 2 seconds.
- `g_skip_cameras 1` makes every camera scene skippable, including the end-of-level flybys (`cargo`, `comm`, `conduits`, `station`, `storage`).
- In an end scene, the camera shows a copy of you standing where you were, with your own player model.

![The end camera on q64/outpost, with the player's stand-in](images/m3_rr_end_camera_player_copy.png)
- On a camera path stop, `hackflags` 2 makes that copy of you teleport out, fading over the stop's wait time.
- A camera with `hackflags` 128 shows the end-of-unit screen (used by the ending flybys).
- During camera scenes and intermissions there's no crosshair, no wheels and no help computer (and on Quake II 64 levels, no HUD). Your buttons still reach the game, which is how a skippable camera notices them.

## Monster flags

| `hackflags` | On a monster |
|---|---|
| 1 | **Attacks the player:** always sees the first player and goes after them without giving up. Not counted toward kills. A dead one stays dead. |
| 4 | **End cutscene actor:** ignores everyone, isn't aimed at you when a trigger spawns it, disappears at the end of its path, and soldiers use their fast walk. Not counted toward kills. |

The **Hornet** (`monster_boss2` with spawnflag 8) fires its hyperblaster from alternating guns and rocket volleys from stepping launch tubes, and ignores incoming shots. See [[Monster AI]].

## Everything else

- **Instant items**: powerups are used the moment you pick them up, as on the N64.
- **Light styles 12-14**: the re-release's extra light styles. q64/complex uses them and used to crash on load without them.
- **`misc_flare`**: glowing flares in the map, drawn by the game library.
- **Center messages**: quick ones (the "5... 4... 3..." countdown) now replace each other right away instead of waiting in line. Messages sent at the same moment still queue, so none is lost.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Quake II 64 countdown sync](images/m2_q64_countdown_sync.png)
