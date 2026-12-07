# Quake 1 maps

OpenTech2 can load Quake 1 maps (the BSP 29 format) and play them with Quake II's gameplay: Quake II's player, weapons and physics, with Quake 1's monsters, items and level layout. It's off by default, and you need your own copy of Quake (the re-release from Steam or GOG works); none of Quake's data ships with OpenTech2. It isn't in a release yet: build from `main`. The project page has an overview: [Quake 1 maps](https://rizilla-og.github.io/OPtech2/quake1.html).

Turn it on with `cm_quake1maps 1`. With it off, a Quake 1 map is refused with the message "Quake 1 map: set cm_quake1maps 1 to load it", and every other map is untouched.

## Setting up a Quake 1 folder

The quick way: run the setup script from the engine's source folder. It finds Quake (Steam or GOG, the re-release or the original), links its paks and soundtrack into a `quake1` folder in your OpenTech2 user folder, copies the monster and projectile models where the game looks for them (with the re-release's HD models when you have them), and writes the item and monster definitions and `entity.dat`:

```
python3 tools/setup_quake1.py
```

If it can't find Quake, point at it with `--quake "<Quake's folder>"`. `--dest <folder>` picks another place for the `quake1` folder, `--copy` copies the paks and music instead of linking them (it copies anyway where links can't be made), and `--force` replaces definition files you already have (the old ones are kept as `.bak`). Running it again is safe: it keeps your definition files unless you add `--force`.

Then start the game with:

```
OpenTech2 +set game quake1 +set cm_quake1maps 1 +map start
```

The rest of this section is what the script does, for doing it by hand or changing it.

Make a mod folder for it, for example `quake1` in your OpenTech2 user folder (`~/.local/share/OpenTech2/quake1` on Linux), and put these in it:

| What | Where | Why |
|---|---|---|
| Quake's `pak0.pak` | `quake1/pak0.pak` (a copy or a link to the re-release's `id1/pak0.pak`) | the maps, textures, sounds and models |
| Item definitions | `quake1/defs/quake1.items` | Quake 1 item names as Quake II items (below) |
| Monster definitions | `quake1/defs/quake1.monsters` | the three monsters with other names (below) |
| Monster models | `quake1/models/monsters/<name>/tris.mdl` | the Quake 1 monsters look for models at Quake II style paths: copy `progs/<model>.mdl` there (below) |
| Projectile models | `quake1/models/proj/<name>/tris.mdl` | the same for their shots |
| `models/entity.dat` | `quake1/models/entity.dat` | models for the torches and flames (below) |

Then start the game with:

```
OpenTech2 +set game quake1 +set cm_quake1maps 1 +map start
```

`start` is Quake 1's start map with its skill halls and episode doors; `e1m1` is the first map of the first episode.

### Items

Quake 1's items are mapped to Quake II's with [[Mod Folders and Definitions|item definitions]], each a block with a new classname and a `"base"`:

| Quake 1 | Quake II |
|---|---|
| `item_shells` | Shells |
| `item_spikes` | Bullets |
| `item_rockets` | Rockets |
| `item_cells` | Cells |
| `item_armor1`, `item_armor2`, `item_armorInv` | Jacket, Combat and Body Armor |
| `item_artifact_super_damage` | Quad Damage |
| `item_artifact_invulnerability` | Invulnerability |
| `item_artifact_envirosuit` | Environment Suit |
| `item_artifact_invisibility` | Invisibility |
| `weapon_supernailgun` | Chaingun |
| `weapon_lightning` | HyperBlaster |
| `item_key1`, `item_key2` | Blue Key, Red Key |

To show Quake 1's own models and play its pickup sounds, add `world_model`, `pickup_sound` and `rotate` to each block. The re-release has its items as `progs/<name>.md5mesh` (no `.mdl` for the ammo boxes), and naming `progs/<name>.mdl` finds them:

```
{
"classname" "item_shells"
"base" "ammo_shells"
"world_model" "progs/shellssmall.mdl"
"pickup_sound" "weapons/lock4.wav"
"rotate" "0"
}
```

| Item | Model | Sound |
|---|---|---|
| shells, spikes, rockets, cells | `shellssmall`, `nailssmall`, `rocketssmall`, `cellssmall` | `weapons/lock4.wav` |
| the three armors | `armor` (one skin, so all three are green) | `items/armor1.wav` |
| Quad, Pentagram, Ring, Biosuit | `quaddama`, `invulner`, `invisibl`, `suit` | `items/damage.wav`, `items/protect.wav`, `items/inv1.wav`, `items/suit.wav` |
| Super Nailgun, Thunderbolt | `g_nail2`, `g_light` | `weapons/pkup.wav` |

`rotate` is 1 where Quake 1 spun the item (its `.mdl` has the rotate flag), else 0. Big ammo boxes (spawnflag 1) still use the small model.

![Quake 1 item models on e1m1](images/q1_item_models.png)

The Nailgun (`weapon_nailgun`) becomes the ETF Rifle on its own, and `weapon_supershotgun`, `weapon_grenadelauncher`, `weapon_rocketlauncher` and `item_health` already have the same names in Quake II. For example:

```
{
"classname" "item_spikes"
"base" "ammo_bullets"
}
```

Quake 1 measured an item's box from its origin up (health and ammo from a corner of a 32 unit box), Quake II centres it. On Quake 1 maps items are moved so Quake II's box covers the same space, then dropped to the floor. An item that still starts inside a wall tries the map's own spot, and if that fails too it stays where the map put it, so no item is lost.

### Monsters

OpenTech2's game has Quake 1's monsters built in. Most already have their Quake 1 names; three need a monster definition:

| Quake 1 | Built-in monster |
|---|---|
| `monster_demon1` (Fiend) | `monster_demon` |
| `monster_hell_knight` (Death Knight) | `monster_hknight` |
| `monster_fish` (Rotfish) | `monster_flipper` |

### Models

The built-in Quake 1 monsters load `models/monsters/<name>/tris.md2`. The game also takes a `.mdl` at the same path, so Quake 1's own models work when copied there:

| Path in the folder | Quake 1 model |
|---|---|
| `models/monsters/army/tris.mdl` | `progs/soldier.mdl` |
| `models/monsters/dog/tris.mdl` | `progs/dog.mdl` |
| `models/monsters/demon/tris.mdl` | `progs/demon.mdl` |
| `models/monsters/enforcer/tris.mdl` | `progs/enforcer.mdl` |
| `models/monsters/hknight/tris.mdl` | `progs/hknight.mdl` |
| `models/monsters/knight/tris.mdl` | `progs/knight.mdl` |
| `models/monsters/ogre/tris.mdl` | `progs/ogre.mdl` |
| `models/monsters/rotfish/tris.mdl` | `progs/fish.mdl` |
| `models/monsters/shalrath/tris.mdl` | `progs/shalrath.mdl` |
| `models/monsters/shambler/tris.mdl` | `progs/shambler.mdl` |
| `models/monsters/tarbaby/tris.mdl` | `progs/tarbaby.mdl` |
| `models/monsters/wizard/tris.mdl` | `progs/wizard.mdl` |
| `models/monsters/zombie/tris.mdl` | `progs/zombie.mdl` |
| `models/monsters/objects/laser/tris.mdl` | `progs/laser.mdl` |
| `models/proj/fireball/tris.mdl` | `progs/lavaball.mdl` |
| `models/proj/lightning/tris.mdl` | `progs/bolt.mdl` |
| `models/proj/pod/tris.mdl` | `progs/v_spike.mdl` |
| `models/proj/spit/tris.mdl` | `progs/w_spike.mdl` |

A monster whose model is missing shows as a white diamond.

For the re-release's smoother models, also copy `progs/<model>.md5mesh`, `progs/<model>.md5anim` and the skin `progs/<model>_00_00.lmp` into the same folder as `tris.md5mesh`, `tris.md5anim` and `tris_00_00.lmp`. The game prefers them to the `.mdl`. Their frames are the same, so the monsters animate the same way.

![A re-release soldier and dog on e1m1](images/q1_hd_soldier.png)

The wall torches and flames take their model from `models/entity.dat`, one line per classname, every value separated by `|` (lines starting `//` are comments). The columns are: classname, model, scale (x, y, z), entity type, mins (x, y, z), maxs (x, y, z), no shadow, solid, walk speed, run speed, speed, lighting, blending, target sequence, misc value, no mip, spawn sequence, description, colour (r, g, b), health, mass, damage, damage range, aim (x, y, z), gib type and gib health. For a flame only the first few matter:

```
light_torch_small_walltorch|progs/flame.mdl|1|1|1||-10|-10|-20|10|10|20||0|0|0|0|0|0||0|0||Quake 1 wall torch|0|0|0|0|0|0|0|0|0|0||0
light_flame_large_yellow|progs/flame2.mdl|1|1|1||-10|-10|-40|10|10|40||0|0|0|0|0|0||0|0||Quake 1 large flame|0|0|0|0|0|0|0|0|0|0||0
light_flame_small_yellow|progs/flame2.mdl|1|1|1||-10|-10|-12|12|12|18||0|0|0|0|0|0||0|0||Quake 1 small flame|0|0|0|0|0|0|0|0|0|0||0
light_flame_small_white|progs/flame2.mdl|1|1|1||-10|-10|-12|12|12|18||0|0|0|0|0|0||0|0||Quake 1 small white flame|0|0|0|0|0|0|0|0|0|0||0
```

The flames animate: `flame.mdl` has one animation, `flame2.mdl` two (the small flame, then the large one, which `light_flame_large_yellow` plays). The zombie needs no line; the game has it built in.

## How a Quake 1 map is converted

When the map loads, the engine turns it into a Quake II map in memory:

- **Collision.** Quake 1 maps have no brushes (Quake II's solid shapes); they only have the BSP tree. Each solid or liquid leaf of the tree becomes a brush (the space the tree's planes cut out for it, boxed to the map's bounds), so players, monsters, physics and the [[Monster Navigation|navigation mesh]] collide with the world. Sky counts as solid, as in Quake 1.
- **Visibility.** Quake 1's visibility becomes Quake II's: each leaf is a cluster, with what it sees (its PVS) and what it hears (its PHS, everything the places it sees can see). Monsters only see and hear what's near them, and the renderer skips what can't be seen. A map compiled without visibility sees and hears everything.
- **Lighting.** Quake 1's grey lightmaps become colour ones, and faces keep their own light styles, so flickering and switchable lights work.
- **Textures.** The textures inside the map are used. Faces with the `trigger` texture are hidden (Quake 1's game hid trigger brushes itself).
- **Area sounds.** Quake 1 kept a water and a sky sound level for each leaf, and played them by where the player stood. They become looping `target_speaker`s added to the map's entities (after the map's own, so [[In-Game Editor|edits]] still find theirs): the loud leafs are grouped on a 384-unit grid, one speaker per cell at Quake 1's volume, at most 128 of each sound.
- **Re-release models.** Where the re-release has a model as `progs/<name>.md5mesh` (the bosses, runes and others loaded from `progs/`), that one is used, with its skin `progs/<name>_00_00.lmp` and Quake 1's palette.
- **Player speed.** The converter adds `"optech2_maptype" "quake1"` to the worldspawn. The game then moves players at Quake 1's speeds: running at 320 units a second (Quake II: 300) with friction 4 (Quake II: 6). The flag rides in the player state, so online clients predict the same movement. Everything else (jumping, crouching, swimming) stays Quake II's.

  ![Speedometer (cl_showspeed 1): 320 on e1m1, 300 on base1](images/q1_run_speed.png)
- **Fog.** Worldspawn's `fog` key (`"density r g b"`, as the re-release's maps have) is used at Quake 1's scale.

## Quake 1 entities

Items and monsters come from the definitions above. These have their own code in the game (`g_quake1.c`):

| Entity | What it does here |
|---|---|
| `trigger_changelevel` | goes to the map in its `map` key, with the end-of-level screen |
| `info_intermission` | the camera spot for that screen |
| `trigger_secret` | counts as a found secret, with Quake 1's message and sound |
| `trigger_setskill` | sets `skill` (the start map's skill halls) |
| `trigger_onlyregistered` | a plain trigger (the whole game is there) |
| `func_illusionary` | a wall you can walk through |
| `trap_spikeshooter` | fires a blaster bolt when triggered (spawnflag 2 a laser) |
| `item_weapon` | an old ammo box: rockets, bullets or shells by spawnflags |
| `ambient_drip`, `ambient_drone`, `ambient_comp_hum`, `ambient_swamp1`, `ambient_swamp2`, `ambient_suck_wind` | looping sounds |
| `light_fluoro`, `light_fluorospark` | their hum and buzz (the light itself is in the lightmap) |
| `light_globe` | a glowing sprite |
| `misc_explobox2` | an exploding barrel |
| `func_door` | Quake II's door, with Quake 1's flags: 16 needs the silver key (`item_key1`), 8 the gold key (`item_key2`). Without it you're told "You need the silver key"; with it the key is used up and the door, with the halves touching it, opens and stays open. Flag 4 (Quake 1's "don't link") is dropped rather than read as Quake II's crusher. |
| `trigger_once`, `trigger_multiple` | Quake II's triggers. Quake 1's flag 1 ("no touch") makes them fire only when something fires them by name. A `"health"` key makes one shootable: it fires when shot (Quake 1's hidden wall plates that open secrets) and can be shot again after its `wait`. |
| `func_train` | Quake II's train, with no spawnflags (Quake 1 trains had none; Quake II's start-on and use-origin bits are cleared). |
| `trigger_teleport` | Rogue's teleporter. On Quake 1 maps monsters use it too (unless flag 1, players only), and firing a teleporter with a targetname sends the monsters already standing in it: Quake 1's teleport-in closets. They arrive facing the destination's angle. |
| `func_door_secret` | Quake II's secret door, with Quake 1's flags: 1 open once (stays open), 2 first move left, 4 first move down, 16 shootable even with a targetname. `t_width` and `t_length` set how far the two moves go. |
| `item_sigil` | an episode's rune (spawnflags 1, 2, 4 or 8): kept from map to map, then fires its targets |
| `func_episodegate` | a wall across a finished episode's way in, so it can't be played again |
| `func_bossgate` | the gate to the end: a wall until you hold all four runes |
| `info_player_start2` | where you start on the start map once you hold a rune |
| `monster_boss` | Chthon: the rune wakes him; he rises and throws lava balls, and only the map's lightning hurts him (three hits, one on easy). He fires his targets as he sinks. |
| `event_lightning` | with both electrodes (the doors that target `lightning`) in the same place, a bolt runs between them for a second; up, it hits Chthon |
| `misc_fireball` | a lava ball leaps out every 3 to 8 seconds (`speed` sets how high, 1000 by default) and burns what it hits |
| `air_bubbles` | bubbles drift up and wobble until they leave the water |
| `monster_oldone` | Shub-Niggurath: only a telefrag kills her. Then Quake 1's end message, and 10 seconds later a new game on the start map (runes cleared). |


![Chthon rises, throws a lava ball, then sinks after the lightning](images/q1_chthon_fight.png)

![Shub-Niggurath's end message after the telefrag](images/q1_shub_end.png)

![Shub-Niggurath and Chthon with the re-release's skins](images/q1_bosses_skins.png)

![A silver key door: locked without the key, open with it](images/q1_key_door.png)

### Runes

As in Quake 1, the four runes are kept in four bits that last from map to map: the game's `serverflags`, the same bits Quake II uses for cross-level triggers. They're kept in saves and cleared when a new game starts (`map`, or New Game in the menu). Going to another map with `gamemap` keeps them.

Quake 1 monsters with health missing from the map get Quake 1's: dog 25, knight 75, death knight 250, zombie 60.

Quake 1's worldspawn keys `wad`, `worldtype` and `mdl` are ignored without a warning.

## Not done yet

- Quake 1 drew its lighting brighter than Quake II does, so maps can look a little darker than in Quake 1.
