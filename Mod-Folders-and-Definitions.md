# Mod folders and definitions

OpenTech2 lets you change a lot of the game without compiling anything. Text files change items, weapons and monsters, Lua scripts change gameplay ([[Lua Scripting]]), and text files describe menus ([[Data Menus]]). Several mods can be loaded at once, stacked on top of each other.

The full reference for the file formats is in the repo: [`mods/DEFINITIONS.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/mods/DEFINITIONS.md). This page explains how the pieces fit together.

## Stacking mods with `fs_mods`

Stock Quake II loads `baseq2` plus one `game` folder. OpenTech2 can load a stack:

```
+set fs_mods hires,testmod +set game mymod
```

The search order, from bottom to top:

1. `baseq2`
2. each folder in `fs_mods`, in the order given
3. the `game` folder

- A higher folder's files win over a lower one's. Put a texture pack low and your gameplay mod above it.
- The **game library** comes from the highest folder that has one.
- **Writes** (configs, saves, screenshots) still go to the game folder, or `baseq2` with none.
- Separate folders with spaces, commas or semicolons, up to 16. Paths, `baseq2`, the game folder itself and repeats are ignored.
- Changing it in the console rebuilds the search path right away, except while a server is running: then it waits until the server restarts, like `game`.
- Players joining a server get its `fs_mods`.

## Item definitions

Each folder in the stack can have `defs/<folder>.items`, written in blocks like map entities. They're read bottom to top, so a mod above can change what a mod below did.

```
{
"classname" "ammo_shells"
"quantity" "20"
}

{
"classname" "ammo_shells_big"
"base" "ammo_shells"
"pickup_name" "Big Shells"
"gives" "Shells"
"quantity" "50"
}
```

- A block for an **existing** classname changes that item's fields: name, sounds, models, icon, amounts, ammo, flags, rotation.
- A block with a **new** classname and a `"base"` copies the base item, behaviour included. Place it in maps by its new classname.
- `"gives"` makes an ammo pickup add to another item (a bigger box that gives Shells).
- Mistakes are printed in the console and that block is skipped; the game carries on.

### Weapon numbers

Weapons take their numbers from the same files: `damage`, `kick`, `pellets`, `spread_h`, `spread_v`, `speed`, `radius_damage`, `damage_radius`. The ten stock weapons and hand grenades read them; anything you leave out keeps the stock value. Quad damage still multiplies. A new weapon made with `"base"` fires like its base, with its own numbers.

`fire_rate` sets how fast any weapon fires, in percent of stock (10 to 400). It speeds up the whole firing animation, so a Machinegun at `200` fires 20 bullets a second and eats ammo twice as fast; raising and lowering the weapon stay at stock speed. At `sv_tickrate 10` a weapon can't beat one shot per server frame, so the Machinegun, Chaingun and HyperBlaster can't go faster there.

## Monster definitions

`defs/<folder>.monsters` changes stock monsters or adds new ones based on them:

| Field | What it does |
|---|---|
| `health` | health, replacing the stock value and its skill scaling |
| `gib_health` | how far below 0 the body gibs |
| `mass` | weight: how far hits knock it back |
| `skin` | skin number of its model |
| `scale` | drawn size, 0.1 to 10 (looks only; its box in the world stays) |
| `damage_percent` | how hard its attacks hit, in percent |
| `drop_height` | how far it'll drop off a ledge when following a path, 0-256 (see [[Monster Navigation]]) |
| `speed_percent` | how fast it does everything, 10 to 400: walking, running, attacks, flinches |
| `aggression` | how eager it is to attack, in percent of stock, 0 to 1000; `0` never attacks |
| `pain_delay` | seconds before it can flinch again after a flinch, 0 to 60 (stock is about 3) |

A new monster spawns as its base and keeps its own classname.

Notes on the behaviour fields:

- `speed_percent` runs the animation faster or slower. The monster still moves the same distance per animation frame, so a faster animation means faster walking too. At `sv_tickrate 10` nothing goes faster than stock, because the animation can't step more than once per server frame.
- `aggression` changes the dice roll a monster makes every tenth of a second to decide whether to attack now. Up close, stock monsters always attack; with `aggression` under 100 they roll up close too, so `0` really means never. The Mutant, Gekk, Arachnid and Cyborg use their own attack code and ignore it. The Medic and Parasite follow it, except for healing and draining.
- `pain_delay` only changes how soon the next flinch can come. Whether a hit causes a flinch at all is still up to the monster (the Tank ignores small hits). On nightmare skill monsters wait 5 seconds unless `pain_delay` says otherwise.

These fields are kept in save games.

## Material definitions

`defs/<folder>.materials` says what each texture is made of and which footstep sounds it makes. See [[Materials]].

## Saves and changed items

Saves don't break when a mod adds or removes items. Game and level saves end with a table of item classnames, and loading maps the saved item numbers to the current ones: inventories, the weapon in hand, items lying in the level. An item the game no longer has is dropped with a message. A weapon in hand that's gone becomes the Blaster.

Saves themselves store every field (about 517 of them) with its name, type and size, and match them by name when loading (format `OPT2-1`). New fields get their defaults and removed ones are skipped, so saves keep loading across engine updates. Old Yamagi saves still load if they come from a build with the same game structures; otherwise you get a message saying so. See [[Saves]].

## Examples in the repo

- `mods/survival/`: a tougher start, a Quad limit per level and a pickup bonus, all in one Lua file.
- `mods/testmod/`: a new weapon (the Test Gun) with its own effect drawn by the mod's client code, built with no engine change. It also adds a "TEST MOD" HUD label and doubles the jump height, with prediction following it.
