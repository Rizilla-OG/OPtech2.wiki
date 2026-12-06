# Lua scripting

Mods can change gameplay with small Lua scripts, without touching C or building anything. OpenTech2 bundles Lua 5.4.8, unmodified.

The full reference, with every event and function, is in the repo: [`mods/SCRIPTING.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/mods/SCRIPTING.md).

![The survival example mod on base1: the player spawns with 75 health and a Shotgun holding 10 shells, set by its script](images/lua_survival_spawn.png)

## Where scripts go

Each folder in the mod stack (see [[Mod Folders and Definitions]]) can have `scripts/<folder>.lua`. They run lowest folder first, so several mods' scripts run side by side.

## A small example

```lua
-- start every player with 50 extra shells
game.on("player_spawn", function(player)
	game.give(player, "Shells", 50)
end)

-- no more than one Quad damage per level
local quads = 0
game.on("level_start", function() quads = 0 end)
game.on("item_pickup", function(player, item)
	if item == "Quad Damage" then
		if quads >= 1 then return false end
	end
end)
game.on("item_taken", function(player, item)
	if item == "Quad Damage" then quads = quads + 1 end
end)
```

## Events

| Event | When |
|---|---|
| `level_start` | after the level's entities spawned (not after loading a save) |
| `player_spawn` | a player entered or respawned |
| `item_pickup` | before a pickup. Return `false` to refuse it. It's asked on **every touch**, even for items the player can't take, so don't count pickups here. |
| `item_taken` | after a player really took an item. Count pickups here. |
| `player_damage` / `monster_damage` | before damage lands. Return a number to change it. |
| `player_death` / `monster_death` | after a death (`monster_death` also gets where it died) |
| `monster_spawn` | a monster spawned while the level runs (from a script, `spawnentity` or a `target_spawner`). The map's own monsters are there before scripts start; list them with `game.monsters()`. |
| `zone_enter` | a player walked into a `trigger_lua` zone. Gets the zone's name (its `zone` key, else its targetname) and the player's number. |
| `zone_leave` | a player came out of a `trigger_lua` zone, died in it, left the game, or the zone was turned off. Same arguments. |

The monster events (`monster_damage`, `monster_death`, `monster_spawn`) all end with the monster's entity number, so you can look it up with `game.entity`.

## Functions, briefly

Printing (`game.bprint`, `cprint`, `centerprint`), reading cvars and the map, a player's name, health, items, weapon, position and facing, giving and using items, and spawning things (`game.spawn(classname, x, y, z)`).

Newer functions, for working with monsters and time:

| Function | Does |
|---|---|
| `game.after(seconds, fn)` | runs `fn` once, later. `0` means the next server frame (1/60 s by default). Forgotten on a level change, not saved. Up to 1024 waiting. |
| `game.monsters()` | entity numbers of every living monster |
| `game.entity(n)` | a table: `classname`, `health`, `max_health`, `x`, `y`, `z`, `yaw`, `frame`, `player`, `monster`, `alive`, `enemy`, `physics`, `speed`, and for monsters `power_armor` (`"none"`, `"screen"`, `"shield"`) and `power_armor_power`. `nil` if the number isn't in use. |
| `game.damage(n, amount)` | hurts a player or monster like lava does (armor, god mode and the damage events still count) |
| `game.remove(n)` | removes a monster or item, no death |
| `game.find(classname)` | entity numbers of every entity of that class |
| `game.set_frame(n, frame)` | sets an entity's animation frame |
| `game.set_layer(n, frame, weight)` | a second animation on a skeletal model, weight 0 to 1 (see [[Animation]]) |
| `game.command(name, fn)` | a console command for players; `fn(player, rest_of_line)`. The game's own commands win, up to 64. |
| `game.achievement(player, id)` | the player earns an achievement: a popup, and it's kept in their list (see [[Achievements]]) |

Entity numbers get reused. Once a monster is removed or its body fades, its number can belong to something else, so look it up again rather than keeping it around.

A small example: every 10 seconds, everyone is told which monster has the most health left.

```lua
local function buff()
    local best, most = 0, 0
    for _, n in ipairs(game.monsters()) do
        local m = game.entity(n)
        if m.health > most then best, most = n, m.health end
    end
    if best > 0 then game.bprint(game.entity(best).classname .. " is the toughest one left\n") end
    game.after(10, buff)
end
game.on("level_start", function() game.after(10, buff) end)
```

`game.state(name)` gives you a table that survives level changes and is kept in save games. It holds numbers, strings, booleans and tables, up to 1 MB. It's loaded back as plain data, so no code runs when a save loads.

## The sandbox

Players install mods from strangers, so scripts can't touch files or the system:

- no `io`, `os`, `package` or `debug`, no `require`, `dofile` or `loadfile`,
- `load` takes Lua source only, never compiled bytecode,
- a single call is stopped after about 10 million instructions, so an endless loop can't freeze the game,
- all scripts together get up to 64 MB of memory.

An error prints `script error in ...` in the console and the game carries on.

## Trying things out

With `+set cheats 1`, the console command `lua <code>` runs one line:

```
lua print(game.map(), game.health(1))
```

The check `scripts` plays the survival example mod.

## Zones: reacting to where players are

A `trigger_lua` in the map (brushes, or a box volume placed in the [[In-Game Editor]] with no compile)
turns a part of the level into a named zone your script hears about:

```lua
local visits = {}

game.on("zone_enter", function(zone, player)
  visits[zone] = (visits[zone] or 0) + 1
  if zone == "secret_lab" and visits[zone] == 1 then
    game.centerprint(player, "You found the lab!")
    game.give(player, "Quad Damage", 1)
  end
end)

game.on("zone_leave", function(zone, player)
  if zone == "boss_arena" then game.cprint(player, "Running away?") end
end)
```

Give the trigger a `zone` key (`secret_lab`), or just a `targetname`. Triggering it turns it on and
off; spawnflag 1 (Start off) keeps it off until something triggers it.
