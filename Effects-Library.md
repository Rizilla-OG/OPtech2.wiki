# Effects library

In stock Quake II every visual effect lives in the engine: explosions, blood, rocket trails, muzzle flashes, footsteps. A mod that wanted a new effect had to ship a new engine.

In OpenTech2 those effects live in the **game library**, in `src/game/cgame_fx/`. The engine passes each effect to the game library first. The game can draw it, change it, or add effects of its own. Anything it doesn't handle falls back to the engine's built-in copy, so old game libraries keep working.

The game and engine connect through the `optech2_fx` extension. It has grown over time; each version added more (see the "Since version" column below). See [[Game Library Extensions]] for how extensions work.

## What the game library draws

| Part | File | Since version |
|---|---|---|
| all 65 stock temp entities (explosions, sparks, blood, beams, lasers, railgun, steam, Widow and nuke effects...) | `fx_tempentities.c` | 2 |
| muzzle flashes, players' and monsters' (light, sound, smoke) | `fx_muzzleflash.c` | 3 |
| trails and flying lights (rocket, grenade, gib, blaster, BFG, flies, flags, tracker, ionripper, plasma) | `fx_trails.c` | 4 |
| entity events: footsteps with material sounds, item respawn, teleport, falling | `fx_events.c` | 5 |
| entity models: animation frames, powerup shells, translucency, spinning and bobbing items, linked models, the power screen, flares, beams, the flashlight and hologram | `fx_entities.c` | 7 |
| the view weapon and its powerup shell, shadow lights | `fx_entities.c` | 8 |
| reading [[Net Fields]] | | 9 |
| [[Health Bars]] (screen positions of entities) | `fx_healthbars.c` | 10 |
| animation layers, effect shaders, line of sight (`WorldVisible`) | | 11-13 |

`cl_cgame_entities 0` hands entity drawing and the view weapon back to the engine. The check `cgame-entities` draws the same scenes both ways and expects them to match pixel for pixel.

## What the engine offers (the import table)

The full list, with comments, is `optech2_fx_import_t` in `src/common/header/optech2_ext.h`. In short:

- **Reading the message**: `ReadByte`, `ReadShort`, `ReadLong`, `ReadFloat`, `ReadPos`, `ReadDir`, for the temp entity being handled.
- **Making effects**: `AllocParticle` (NULL when the list is full), `AllocDlight` (never NULL; it reuses the oldest), `AddEntity`, `AddLight`.
- **Sounds and models**: `RegisterSound`, `StartSound`, `RegisterModel`, `RegisterPic`, `ModelForIndex`, `ModelName`, `ModelBounds`, `PlayerModel`, `PlayerWeaponModel`, `FootstepSfx`.
- **The world**: `Trace` (world only, no entities), `GetState` (time, view origin and axes, gun position), `EntityState`, `CvarValue`, `CvarString`, `PaletteColor`.
- **Random numbers**: `Rand` is the engine's, on purpose. Effects used to draw from the game's random numbers, so every particle on screen in single player changed how the game played (a weapon's idle fidget changed when a laser was in view).
- **Net fields** (9): `NetFieldIndex`, `EntityNetField`.
- **HUD helpers** (10): `EntityCount`; `EntityBox` (where an entity in the current frame is drawn, and its box; returns false for brush models); `ProjectToScreen` (turns a world point into screen pixels; returns false if it's behind you).

## What the game offers (the export table)

`optech2_fx_ext_t`: `Init`, `ParseTempEntity`, `ParseMuzzleFlash`, `EntityTrails`, `EntityEvent`, `RegisterMedia`, `AddFrameEffects`, `ClearEffects`, `ClearModels`, `AddEntityModels`, `AddViewWeapon`, `AddShadowLight`.

Each `Parse...` / `Add...` returns true when the game handled it, or false to leave it to the engine.

## Adding your own effect

Temp entity numbers from **200 up** (`TE_MOD_FIRST`) are free for mods:

1. On the server, send it like any temp entity: `gi.WriteByte(svc_temp_entity); gi.WriteByte(200); ...`.
2. In `ParseTempEntity`, read what you wrote and draw it.

A client without the mod's library skips those types instead of disconnecting.

`fxtest [type]` (cheat) sends a temp entity in front of you, for trying one out.

## Rules worth knowing

- Only read entities the client already has (`EntityState` returns false for others). Asking for unknown ones could rearrange the entity list mid-frame.
- Register your models again in `RegisterMedia`, and forget your model pointers in `ClearModels`: `vid_restart` throws away everything the renderer loaded, and `snd_restart` all sounds.
- Call `GetState` before drawing. Values kept from the last frame, or the last level, are out of date.


## WorldVisible (version 13)

`WorldVisible(from, to)`: true when no map geometry is between the two points. q2arpg uses it so a monster's
bar only shows when you can see the monster (unless it's chasing a player).

A re-release game library (like q2arpg) can use the effects extension too. It can hand every effect back to the
engine and still read other entities' net fields (`NetFieldIndex`, `EntityNetField`) and boxes (`EntityBox`).

![q2arpg's monster bars on OpenTech2](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_q2arpg_monster_bars.png)

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Flare light](images/m2_flare_light.png)

![M2: Flare light gl](images/m2_flare_light_gl.png)

![M2: Effects extension test effect](images/m2_fx_extension_test_effect.png)

![M2: Effects module vs engine](images/m2_fx_module_vs_engine.png)

![M2: Effects muzzleflash module vs engine](images/m2_fx_muzzleflash_module_vs_engine.png)

![M2: Effects trails module vs engine](images/m2_fx_trails_module_vs_engine.png)

![M3: Explosion effects vulkan OpenGL 3](images/m3_explosion_fx_vulkan_gl3.png)

![Viewweapon quad shell A/B](images/viewweapon-quad-shell-ab.png)

![Viewweapon quad shell final](images/viewweapon-quad-shell-final.png)

![Viewweapon quad shell](images/viewweapon-quad-shell.png)
