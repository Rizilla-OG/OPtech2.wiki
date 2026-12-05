# Monster navigation

Stock Quake II monsters don't really find their way anywhere. They walk straight at you and, when something's in the way, try one of 8 directions until one works. Put a wall between you and a Berserker and it'll grind against it.

OpenTech2 gives them a map of where they can walk, a **navigation mesh**, and lets them follow a real path to you: around walls, through doorways, onto lifts, off ledges, over gaps, up ladders and through teleporters.

## The mesh

When a map loads, the server builds the mesh from the world's solid brushes (clip brushes count, doors and lifts don't), using [Recast/Detour](https://github.com/recastnavigation/recastnavigation) 1.6.0, bundled unchanged.

- It's saved to `navigation/<map>.otnav` in the game folder in your user folder. Building it takes about 0.1-0.4 s for a stock map, only once, using every CPU core (Call of the Machine's big mgu2m1 takes 0.6 s). After that it loads in about 1 ms.
- The cache is rebuilt by itself when the map, its `.ent` override file or its re-release `.nav` file changes, or when the engine's cache version goes up.
- Maps are cut into 512-unit tiles.

### Three sizes

A Tank doesn't fit everywhere a soldier does, so there are three meshes:

| Mesh | For |
|---|---|
| small | the player, soldiers, the Berserker and others that size |
| medium | Tank, Gladiator |
| large | Supertank |

Each mesh keeps 8 units more distance from walls than the size needs, so monsters don't scrape corners. A monster uses the smallest mesh it fits. On the test map, a wall has a narrow slot and a wide gap: soldiers take the slot, while Tanks go around to the gap.

## How monsters use it

A walking monster that can't walk straight at its goal asks for a path every 0.25 s, or whenever it reaches a corner, and steps along it. If there's no path it falls back to the stock chase.

On the test map, a Berserker reaches the player around a wall in about 8 s. The stock chase took about 14.

`g_monster_nav 0` turns it all off.

## Lifts

`func_plat` lifts (except ones that something else triggers) go into the mesh where they rest, at the bottom, with a two-way link from the lift to the nearest floor at its top. Monsters:

1. walk onto the lift when it's at their end, or wait for it, or call it from the top,
2. get all the way on before starting it (a Tank half off the edge used to hit the shaft),
3. stand still while it moves, and step off at the other end.

Details:
- A lift at the top waits while a live monster is on it, like it does for a player, but at most 10 s more, so an idle monster can't hold it forever.
- A monster waiting at a lift gives up after 8 s and asks for another way.
- The floor of a lift is its own mesh area. Only paths that ride the lift use it, and it counts as more costly, so paths don't cut across lifts for no reason.
- Lifts placed with an `origin` key go in the right place; lifts left out on some skill levels aren't in the mesh.
- The load line in the console says how many lifts were linked and names the ones it couldn't link (about 7 of 50 in the stock maps).

Trains and doors used as lifts aren't handled yet.

## Ledge drops

When the mesh is built, every ledge is checked for floor up to 256 units below (not water, lava or slime, with nothing in the way). If there is, a one-way "drop" link is added. A monster at a drop simply walks off the edge, which stock movement never allows.

How far a monster is willing to drop depends on the monster:

| Monster | Drops up to |
|---|---|
| most | 256 |
| Gladiator, Medic, Brain, Iron Maiden | 192 |
| Tank, Shambler, Arachnid | 128 |
| Supertank | 64 |
| bosses | never |

Monster definitions can change it with `"drop_height"` (0-256). See [[Mod Folders and Definitions]].

## Jumps, leaps, ladders and teleporters

These come from the re-release's bot navigation files (`bots/navigation/<map>.nav`, format NAV3), so they're only there on maps that have one: the re-release's own maps.

**Barrier jumps** are one-way links up onto ledges and over barriers. Monsters that have a jump animation take the ones they can make:

| Monster | Jumps up to |
|---|---|
| Berserker, Gunner, Infantry | 40 |
| Mutant, Parasite | 68 |

At the takeoff they turn to face across and jump with their own animation. Jumps onto spots too small for the monster (crates, narrow ledges), or through gaps narrower than it, are left out. If a monster ends up back at the same takeoff 1-4 s after jumping, it gives up and chases the stock way for 5 s.

**Long jumps** (leaps across gaps). The re-release keeps these for flying monsters; here the jumpers take them, up to how far each can leap:

| Monster | Leaps up to |
|---|---|
| Berserker, Gunner, Infantry | 192 |
| Parasite | 256 |
| Mutant | 320 |

They jump at the speed that lands them on the far side.

**Ladders**: player-sized monsters climb them at a steady speed with their run animation (stock monsters have no climbing animation), then step over the top. Ladders going down are walked off like ledges.

**Teleporters**: a monster whose path goes through a teleporter is sent on like a player. Monsters that just wander onto a pad are still ignored. A teleport costs next to nothing however far it goes.

## Locked doors

Doors are part of the mesh: where each door closes is its own little area, walked like any floor. A door
can be **locked for navigation**, and then its doorway is left out of every monster's path, so monsters go
another way instead of running into a door that won't open for them.

- A `func_door` with a `targetname` (one that a button, trigger or another entity opens, not one that opens
  when you walk into it) starts locked, as in the re-release.
- An `info_nav_lock` with that door as its `target` toggles the lock when it's fired: fire it when the door
  should count as passable (for example from the same button that opens it).
- A locked door that is open doesn't block: only where it stands counts, so once it has slid out of the
  doorway, monsters path through.
- It works the same in re-release game libraries: they mark their locked doors themselves (the
  re-release's own lock flag) and the engine reads it each frame.

`nav_path x1 y1 z1 x2 y2 z2` shows it: across a locked doorway the path stops at the door ("partial").

## Re-release game libraries

Re-release games ask for paths with `GetPathToGoal`; their monsters, the compass and `g_debug_monster_kills` all use it. The engine answers from this same mesh, picking the right size for the monster that's asking. To the re-release game, our ladder and teleporter links look like walking, and a long jump can be up to 320 units. `sv_rr_pathlog 1` logs each request and answer.

## Seeing it

| Command / cvar | Does |
|---|---|
| `cl_shownav 1` / `2` / `3` | draws the small / medium / large mesh and its drops (single player) |
| `nav_info` | prints the state of the navigation meshes |
| `nav_path x1 y1 z1 x2 y2 z2 [medium\|large]` | draws a path in magenta |
| `nav_rebuild` | builds the mesh again |
| `navtest x y z` (cheat) | asks for a path from you to that spot |
| `g_monster_nav 2` | logs lift rides, drops, jumps, climbs, teleports and give-ups |
| `g_monster_nav 3` | also draws every monster's path as it follows it |

## Still to do

- trains and doors as lifts,
- narrow spots in `.nav` files that the mesh leaves out.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Navigation base1](images/m2_nav_base1.png)

![M2: Navigation ledge](images/m2_nav_ledge.png)

![M2: Navigation live path](images/m2_nav_live_path.png)

![M2: Navigation path](images/m2_nav_path.png)

![M2: Site navigation drop height](images/m2_site_nav_drop_height.png)
