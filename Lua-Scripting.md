# Lua scripting

Mods can change gameplay with small Lua scripts, without touching C or building anything. OpenTech2 bundles Lua 5.4.8, unmodified.

The full reference, with every event and function, is in the repo: [`mods/SCRIPTING.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/mods/SCRIPTING.md).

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

## Functions, briefly

Printing (`game.bprint`, `cprint`, `centerprint`), reading cvars and the map, a player's name, health, items, weapon, position and facing, giving and using items, and spawning things (`game.spawn(classname, x, y, z)`).

`game.state(name)` gives you a table that lasts across level changes and is kept in save games. It holds numbers, strings, booleans and tables, up to 1 MB, and is read back as plain data (no code runs when it loads).

## The sandbox

Players install mods from strangers, so scripts can't touch files or the system:

- no `io`, `os`, `package` or `debug`, no `require`, `dofile` or `loadfile`,
- `load` takes Lua source only, never compiled bytecode,
- one call is stopped after about 10 million instructions, so an endless loop can't freeze the game,
- all scripts together get up to 64 MB of memory.

An error prints `script error in ...` in the console and the game carries on.

## Trying things out

With `+set cheats 1`, the console command `lua <code>` runs one line:

```
lua print(game.map(), game.health(1))
```

The check `scripts` plays the survival example mod.
