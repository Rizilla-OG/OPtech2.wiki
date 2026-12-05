# Re-release game libraries

The 2023 re-release changed the game library API a lot (game API 2023, client game API 2022). OpenTech2 loads those libraries as they are, unchanged: id's own stock game built from [quake2-rerelease-dll](https://github.com/id-Software/quake2-rerelease-dll), and mods built on it, like q2arpg.

## How to run one

Put the library in a game folder as **`game_x64.so`** (Linux) or **`game_x64.dll`** (Windows), instead of the usual `game.so`. The engine sees the name and loads it through the re-release bridge (below). The client side (HUD, movement prediction) comes from the same file.

```sh
./OpenTech2 -datadir ".../Quake 2/rerelease" +set game rrstock
```

`tools/rerelease/stock_game` builds id's stock game for Linux from the source tree. It can also build a mod, given its sources and version file.

Folders with a loadable game library show up in the mods menu even without a pak.

## How it works

The re-release's game code was written for a different engine. A bridge (`src/server/sv_game_rr.c`) translates between the two. It:

- it keeps engine copies of the game's entities, for linking, collision and snapshots,
- maps configstrings between the re-release's layout and ours, both ways,
- converts player state, commands, entity flags and effects,
- sends localized prints as `svc_locprint`,
- lets players and projectiles block only the traces that ask for them.

To make sure the bridge matches id's code, the `rr-layout` check compares 299 struct sizes and offsets against id's headers.

## What works

- Playing, saving and loading. Saves use the game's own JSON format (`WriteGameJson` and friends) in the usual save folders, and the game's `CanSave` is asked first. Saves load while the player is dead.
- Level changes: a level you leave is kept and comes back as you left it.
- `autosave` and `restart_level`, and "Restart level" at the top of the load menu.
- Movement prediction with the library's own movement code, so client and server agree exactly (no prediction misses).
- The HUD, kill feed, chat (`say` / `say_team` work; the server answers them itself, because id's library leaves chat to Steam's lobby system), center prints, the scoreboard and player tags.
- Weapon and powerup wheels, with slow motion and gamepad.
- Compass trail arrows and points of interest, damage direction indicators, hit markers.
- Debug drawing (`Draw_Line`, `_Bounds`, world text and the rest), single player and listen servers. With id's game, `g_debug_monster_kills 1` boxes the monsters left to kill.
- Pathfinding from our navigation mesh (see [[Monster Navigation]]), avoiding the doors the game marks locked for navigation.
- Beams with a model of their own (the parasite's proboscis, Call of the Machine's shambler lightning) drawn as that model laid end to end, as the re-release does; laser beams as lasers.
- Looping sound volume and falloff from `target_speaker`.
- Per-player entities in coop (an item one player took stays for the others).
- Choosing a returning coop player's old slot (`ClientChooseSlot`).
- **OpenTech2's extensions**, for a re-release library that asks for them. The engine looks for an exported `OPtech2_GetExtension` function in every game library it loads, re-release ones included, and hands over the server extension (pathfinding, and since version 4 the [[Physics]] world). The physics calls take plain numbers, not the game's own structures, so re-release games can use them directly. The official re-release engine never calls that function, so the same library still runs unchanged there. See [[Game Library Extensions]].

## Not yet

- Bots (planned for M5; they need engine-side AI).
- Health bars and other [[Net Fields]]: the re-release's game doesn't define any.

## Debugging

| Command / cvar | Does |
|---|---|
| `sv_rr_msglog 1` | logs every message the game sends |
| `sv_rr_pathlog 1` | logs every path request and answer |
| `rr_edicts [classname]` | lists the game's entities with health and position |
| `cl_showmiss 2` | prints each axis of a prediction miss |

If the client can't read a message, it prints the commands that came before it and the packet's bytes. The server then logs that message even without `sv_rr_msglog`, naming the game function that wrote it.

## q2arpg

q2arpg runs unchanged, built for Linux from a snapshot of its source with the same build wrapper. Its HUD, XP, saves and loads all work.

Since 0.9.12 it uses the physics extension. On OpenTech2 its gibs, debris and all its loot (guns, shields, grenade mods, relics, class mods, chest ammo) are physics objects that tumble out and lie where they land, guns on their side, instead of hovering and spinning. On the official re-release engine it plays exactly as before.

Files it writes by relative path (like `q2rpg/loot_stats.csv`) end up in your user folder, because game libraries run with the user folder as their working directory. The `q2arpg` check plays it (and skips if the snapshot isn't there).

## The in-game editor and re-release games

The [[In-Game Editor]] works on re-release game libraries too. The boxes, the inspector, edits files, bake
and export work with any of them. Changes also show live in the running level if the game library supports
OpenTech2's `optech2_edit` extension. q2arpg does (from 0.9.12); id's stock game doesn't, so there changes show
after Save and reload.

Box volumes need nothing extra. The re-release's own trigger code already accepts `mins` and `maxs` keys
instead of brushes (Paril added that for the re-release), so a `trigger_multiple` placed as a box in the
editor works in any re-release game. q2arpg also has `misc_spawn_zone` (the same keys as ours) and
`loot_zone` (kills inside it drop better loot).

The [[TrenchBroom Loop]] doesn't care which game library is running: it compiles the map and loads it
again, and the game library spawns its entities as usual.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![Bug parasite drain q2arpg](images/bug_parasite_drain_q2arpg.png)

![M2: Q2arpg healthbar](images/m2_q2arpg_healthbar.png)

![M2: Q2arpg kill](images/m2_q2arpg_kill.png)

![M2: Q2arpg loot beams](images/m2_q2arpg_loot_beams.png)

![M2: Q2arpg loot physics top](images/m2_q2arpg_loot_physics_top.png)

![M2: Q2arpg loot pile](images/m2_q2arpg_loot_pile.png)

![M2: Q2arpg minimap](images/m2_q2arpg_minimap.png)

![M2: Q2arpg start](images/m2_q2arpg_start.png)

![M2: Q2arpg tracer](images/m2_q2arpg_tracer.png)

![M2: Q2arpg vendor](images/m2_q2arpg_vendor.png)

![M2: Site minimap at 1440p](images/m2_site_minimap_1440p.png)

![M2: Site vendor at 1440p](images/m2_site_vendor_1440p.png)

![M3: Q2arpg loot glow](images/m3_q2arpg_loot_glow.png)
