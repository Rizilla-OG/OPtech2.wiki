# Achievements

Every game and mod on OpenTech2 can have achievements: things a player earns by playing, kept per player and
shown with a popup when they happen. The re-release's own achievements (finishing each unit and each campaign)
count on OpenTech2 too, and OpenTech2 adds one of its own that only happens here: **Ragdoll Physics**.

![The top of the screen in game: a dark panel with "Achievement unlocked", the name "Outer Base" and "Finish the first unit, the Outer Base."](images/achievements_popup.png)

*The popup: it slides in at the top of the screen for six seconds, with a chime. Several in a row wait their turn.*

## Seeing them

- **Main menu → Achievements** in the re-release menu look (the default with the re-release data).
- **Options → achievements** in the classic menu look (id's picture menus, the default with the classic data).
- `menu achievements` from the console, or `achievements` for a plain list in the console.

![The Achievements page: "3 of 14 earned", the earned ones ticked at the top (Outer Base, The Makron Falls, Ragdoll Physics), the rest below, and under the list the selected one's description and the date it was earned](images/achievements_menu.png)

*The page: earned ones first, ticked; the selected one's description and the day it was earned at the bottom.*

Hidden achievements show as **???** until you earn them.

## The stock achievements

| Id | Name | How |
|---|---|---|
| `ACH_eou1` | Outer Base | finish the first unit |
| `ACH_eou2` | Warehouse District | finish the second unit |
| `ACH_eou3` | Jailbreak | finish the third unit |
| `ACH_eou4` | Deep Down | finish the fourth unit, in the mines |
| `ACH_eou5` | Production Line | finish the fifth unit, the factory |
| `ACH_eou6` | Lights Out | finish the sixth unit, the power plant |
| `ACH_eou7` | The Big Gun | finish the seventh unit |
| `ACH_eou8` | Hangar Run | finish the eighth unit, the hangar |
| `ACH_end` | The Makron Falls | finish Quake II |
| `ACH_xatrix` | The Reckoning | finish The Reckoning |
| `ACH_rogue` | Ground Zero | finish Ground Zero |
| `ACH_mg2` | Call of the Machine | finish Call of the Machine |
| `ACH_n64` | Sixty-Four | finish Quake II 64 |
| `OT2_RAGDOLL_PHYSICS` | Ragdoll Physics | knock a physics prop or barrel 256 units with one explosion (OpenTech2 only) |

The first thirteen come from the re-release's maps. The map that ends each unit or campaign names its
achievement in the worldspawn `"achievement"` key (base2 for unit 1, then ware2, security, mine3, fact1, power2,
biggun, strike, boss2 for the ending, and the expansions' finales). You earn it on the end-of-unit screen. So
these need the re-release data. Their names and descriptions are OpenTech2's own. **Ragdoll Physics**
uses OpenTech2's physics: throw a grenade or fire a rocket next to a loose prop (`misc_physics_prop`) or a
barrel, and if it travels 256 units (bounces included, within five seconds) the player whose explosion did it
earns it. Light props fly furthest.

## Where they're kept

Your earned achievements are in `achievements.txt` in your user game folder (for example
`~/.local/share/OpenTech2/baseq2/` on Linux, `Documents\OpenTech2\baseq2\` on Windows), one line each: the id
and when you earned it. Every game and mod folder has its own list, so a mod's achievements don't mix with
Quake II's.

| Command | What it does |
|---|---|
| `achievements` | lists them in the console, earned ones ticked |
| `achievement_unlock <id>` | earns one (needs `cheats 1` or `developer 1`; for testing a mod) |
| `achievement_reset [id]` | forgets one earned achievement, or all of them |

## Making your own

Mod makers: put `defs/<yourmod>.achievements` in your mod folder:

```
{
"id" "MYMOD_FIRST_BLOOD"
"name" "First Blood"
"description" "Win your first fight in the arena."
}
{
"id" "MYMOD_SECRET_ROOM"
"name" "Behind the Waterfall"
"description" "Find the room behind the waterfall."
"hidden" "1"
}
```

- `id` is what maps and scripts call it; `name` and `description` are shown (UTF-8, any language, see
  [[Text and Languages]]); `hidden` `1` keeps it a secret until earned.
- Folders are read in stack order (`baseq2`, then `fs_mods`, then `game`); a block with an id that's already
  defined changes only the keys it lists, so a mod can rename, describe or hide the stock ones.

Give them:

- **In a map:** a `target_achievement` with an `"achievement"` key, fired like any target. Everyone in the
  game earns it. Works in OpenTech2's game and in re-release game libraries alike.
- **At the end of a unit:** an `"achievement"` key on the map's worldspawn, the re-release's way: everyone earns
  it when a changelevel with `*` (leaving the unit) fires on that map.
- **From Lua:** `game.achievement(player, "MYMOD_FIRST_BLOOD")` gives it to one player (see [[Lua Scripting]]).
- **From a game library:** send `svc_achievement` (33) and the id as a string, to one client or all.

An id no file defines is still earned and shown by its id, so a typo shows up instead of vanishing.

## How it works

The client keeps the list (`client/cl_achievements.c`). It reads each folder's definitions when the game folder
changes. When the server sends `svc_achievement`, the client marks the achievement earned, saves
`achievements.txt` right away, plays `misc/secret.wav` and queues the popup. In multiplayer each player keeps their own: a
`target_achievement` or a unit's worldspawn achievement reaches everyone, `game.achievement` only that player. The page is a data menu page
(`menus/achievements.menu` with `achievements.lua`, using `menu.achievements()`), so a mod can restyle it like
any other page (see [[Data Menus]]).

Ragdoll Physics lives in OpenTech2's game: an explosion caused by a player marks the physics props and barrels in
its radius with that player; each frame a marked one adds up how far it moved, and at 256 units the game gives
the achievement to that player.
