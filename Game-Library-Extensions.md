# Game library extensions

A Quake II game library (`game.so` / `game.dll`) talks to the engine through two fixed tables: `game_import_t` (what the engine offers) and `game_export_t` (what the game offers). Changing those tables breaks every mod ever built. So OpenTech2 keeps them as they are and adds everything new through **extensions** instead.

How it works: a game library that wants OpenTech2's extras exports one more function:

```c
void *OPtech2_GetExtension(const char *name);
```

The engine calls it with an extension's name. The game returns a pointer to its table for that extension, or `NULL` if it doesn't support it. A game library without the function, like a mission pack or a stock mod, runs exactly as before; it just doesn't get the extras.

Our game's side lives in `src/game/g_extension.c`. All the tables are in `src/common/header/optech2_ext.h`, with a comment on every field.

## Versions

Each table starts with a `version` number. If the engine and the game disagree on it, the engine prints why and uses its own code for that part instead. Whenever something is added to a table, its version goes up, so an old game library is never handed a field it doesn't know about.

## The extensions

| Name | Version | Who calls it | What it's for |
|---|---|---|---|
| `optech2_pmove` | 1 | client | the game's own player movement, so prediction stays right when a mod changes movement |
| `optech2_fx` | 13 | client | client effects drawn by the game library: temp entities, muzzle flashes, trails, events, entity models, the view weapon, lights, health bars, animation layers, effect shaders, line of sight. See [[Effects Library]] and [[Animation]]. |
| `optech2_server` | 7 | server | engine services for the game: pathfinding, `LocalSound` (a sound only one player hears), physics (see [[Physics]]), model bounds, world text and coloured explosions (below) |
| `optech2_netfields` | 1 | server | the game's own entity fields sent to clients. See [[Net Fields]]. |
| `optech2_edit` | 1 | server | live editing from the [[In-Game Editor]]: find, spawn, respawn and remove the entity a map entity became |

### `optech2_pmove`

```c
typedef struct {
	int version;      /* OPTECH2_PMOVE_EXT_VERSION */
	int pmove_size;   /* sizeof(pmove_t) the game was built with */
	void (*PmoveEx)(pmove_t *pmove, int *origin);
} optech2_pmove_ext_t;
```

Player movement is game code in OpenTech2. The shared movement code (`src/common/shared/pmove.c`) is built into the game library; the server runs the game's copy, and the client predicts with that same copy. So if a mod makes jumping twice as high, prediction follows, with no jitter. If the version or struct size doesn't match, the client uses the engine's own copy and says so in the console.

`pmove_t` carries `airaccelerate` itself (it used to be an engine global).

### `optech2_server`

The engine hands the game an import table through `SetImport` when the game loads, and `NULL` when it unloads.

| Call | Since | Does |
|---|---|---|
| `GetPathToGoal` | 1 | a walking path on the navigation mesh, the re-release's way: start, goal, flags and move distance in; a return code, the next two points, path length and corners out (`optech2_path.h`) |
| `GetPathToGoalSized` | 2 | the same for a monster of a given half width and height; the engine uses the smallest mesh it fits |
| `LocalSound` | 3 | a sound only this player hears, at full volume wherever they are (the compass beep) |
| `PhysAddBox` | 4 | a loose box body: middle, angles, half size, mass, speed, turn speed, bounce, friction in; its body number out (0: none) |
| `PhysRemove` | 4 | takes a body out |
| `PhysGetState` | 4 | where a body is, its angles and speed, and whether it sleeps; false once it's gone |
| `PhysImpulse` | 4 | a push (mass times speed) at a point, or its middle |
| `PhysRadialPush` | 4 | pushes every body near a point outwards (an explosion) |
| `PhysBodyCount` | 4 | how many bodies there are |
| `ModelBounds` | 5 | a model's bounding box |
| `WorldText` | 6 | text floating in the world (below) |
| `Explosion` | 7 | a coloured explosion (below) |

Each server frame, the engine steps the physics world (with every player and monster pushing bodies) before calling the game. Details on [[Physics]].

If the server extension doesn't connect, our game runs at 10 Hz along with the server (before, it ran six times too slow).

### `optech2_netfields`

```c
typedef struct {
	int version;
	int count;
	const optech2_netfield_t *fields;  /* name, type, offset in the game's edict_t */
} optech2_netfields_ext_t;
```

Read once, right after the game's `Init`. See [[Net Fields]].

## The client game module

Separate from these extensions, the client also looks for **`GetCGameAPI`** in the game library: the re-release's client game API (2022). Our game library has one, built from id's own re-release HUD code (`src/game/rerelease/`, C++20). It draws the HUD, layouts, inventory, center prints, the kill feed and chat, and now [[Health Bars]].

Without a client game module the engine's built-in HUD draws as before. `cl_cgame <path>` loads a module from another file, for testing.

## Writing your own game library

Start from `src/game/`. It already exports `GetGameAPI`, `GetCGameAPI` and `OPtech2_GetExtension`. The test mod in `mods/testmod/` shows a new weapon with its own client effect (temp entity 201, a double helix), built with no engine change at all; the check `test-mod` builds it and makes sure no engine source was touched.


## World text (server extension version 6)

`WorldText(player, origin, text, style)` puts floating text at a point in the world: damage numbers, pickups,
names, status. `player` is a client number (from 0) to show it to one player, or `-1` for everyone who can see
the spot. Clients on our protocol draw it outlined over the view, under the HUD. It pops in, rises and shrinks
away, and hides behind walls if its style says so.

| Style | Look |
|---|---|
| `damage` | white, pops a little, hidden behind walls |
| `damage_crit` | yellow, bigger, pops more |
| `damage_fire`, `damage_shock`, `damage_corrosive`, `damage_cryo`, `damage_explosive` | the element's colour |
| `damage_shield` | blue, a little smaller |
| `pickup` | green, bigger, rises higher, seen through walls |
| `status` | orange, rises a little |
| `default` | white |

A game or mod changes them or adds its own in `worldtext.txt` (in its folder), a line each:

```
// name  red green blue  size  rise  life  pop  walls  spread
damage_crit  1 0.85 0.2  1.4  36  1.0  0.8  1  12
```

| Column | Meaning |
|---|---|
| red green blue | colour, 0 to 1 |
| size | text scale |
| rise | how far it floats up, in units |
| life | how long it shows, in seconds |
| pop | how much bigger it starts |
| walls | 1: hidden behind walls; 0: seen through them |
| spread | how far apart numbers at the same spot land |

 q2arpg sends its damage numbers this way on OpenTech2 (exact values, one per monster hit).

The server extension also takes games built for an older version: they get the table with their own version
number, so nothing they know moves.

![q2arpg's damage numbers on OpenTech2](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_worldtext_q2arpg_damage.png)

## Coloured explosions (server extension version 7)

`Explosion(origin, type, color, scale)` sets off an explosion in a colour:

- `type`: the temp entity it would be (`TE_ROCKET_EXPLOSION`, `TE_GRENADE_EXPLOSION`, `TE_EXPLOSION1_NP`...), which picks its sound and model;
- `color`: `0xRRGGBB` (0 keeps the normal orange fire);
- `scale`: its size (1 is normal).

With `cl_explosion_fx` on, the fireball's bands, streaks and light all take the colour. Players on our protocol
see a coloured explosion; everyone else gets the plain temp entity. So a game can always call this instead of
writing the temp entity itself. q2arpg uses it
for its element blasts:

![q2arpg's fire, shock, corrosive and cryo blasts](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_explosion_elements_q2arpg.png)

Games built for server extension 5 or 6 still connect; they get the table without the newer calls.
