# Maps, models and limits

## Map formats

OpenTech2 loads Quake II maps and Quake III maps:

| Format | Notes |
|---|---|
| IBSP 38 | the stock Quake II format |
| QBSP / XBSP | extended Quake II maps (bigger limits), as ericw-tools writes with `-qbism` |
| BSPX | extra data in a map, like decoupled lightmaps (lightmap detail set per map instead of tied to the texture scale; OpenGL 3 draws them) |
| IBSP 46 | Quake III maps |

Quake 1 maps (BSP 29) load when `cm_quake1maps` is 1, converted to Quake II maps as they load: see [[Quake 1 Maps]]. Hexen 2, Half-Life, Daikatana, SiN, Heretic II, Kingpin and Doom maps were removed.

A `maps/<map>.ent` file replaces all of a map's entities (when `sv_entfile` is 1, the default). It can be any size.

A `maps/<map>.edits` file changes a map's entities instead of replacing them: moves, deletes, adds and key changes, applied when the map loads (after any `.ent` file). The [[In-Game Editor]] writes it; that page describes the format.

Maps with more than 256 areas are refused with a clear message (the network can't describe more).

## Pack files

Quake II `.pak` and zip files (`.pk3`, `.pk2`, `.pkz`, and the re-release's `.kpf`). Other games' pack formats were removed.

## Models

| Format | Notes |
|---|---|
| MD2 | stock Quake II |
| IQM (v2) | **The project's standard animated format.** It keeps its skeleton, so it's animated from its bones while drawing (`r_skeletalanimation 1`) and can use animation layers. Every frame is also pre-built as a plain mesh, for `r_skeletalanimation 0`. Each IQM animation becomes a frame group named after it. See [[Animation]]. An `.iqm` next to a stock model of the same name replaces it. Little-endian systems only (every PC and Mac today). |
| MD5, MDR and others | from upstream |

Every format shares one limit: **2048 vertices and 4096 triangles per model**.

`gun_model` takes a full path with extension (`gun_model models/mygun.iqm`) as well as the old short form.

`misc_model` with spawnflag 1 (ANIMATE) loops `count` frames starting at `frame`, `wait` seconds per frame (0.1 by default).

A model can have a `.anim` file next to it (`models/foo/tris.anim` for `models/foo/tris.iqm`) with frame events (sounds and footsteps on frames, any model) and, for skeletal models, the joint where a second animation layer starts. See [[Animation]].

`misc_physics_prop` places a loose object with any model, a `size`, `mass` and optional `health`. It tumbles, and can be pushed, shot and blown around; exploding barrels (`misc_explobox`) behave the same way. See [[Physics]].

`python3 tools/install_test_content.py` installs an IQM showcase map, `optech2_iqm`, with still and looping models. `--extra model.iqm` adds your own.

## Textures

True-color textures (PNG, TGA, JPG) load at their own size; no `.wal` file needed. Tested up to 4096x4096. The software renderer squeezes them into the 256-color palette, so colors it doesn't have (like bright magenta) come out wrong.

## Limits

| Limit | Stock | OpenTech2 |
|---|---|---|
| entities in a level (`MAX_EDICTS`, `maxentities`) | 1024 / 2048 | 8192 |
| entities in one client frame | 256 (not enforced) | 1024, enforced (the nearest are sent) |
| client entity buffer | 1024 | 16384 |
| images (HUD pictures, icons) per map | 256 | 2048 |
| brush models per map | `MAX_MAP_*` bounds | as many as the model configstrings allow |
| render entities | 512 | 4096 |
| particles | 4096 | 16384 |
| dynamic lights | 32 | 128 (Vulkan: 32) |
| explosions, beams, lasers | 64 each | 256 each |
| sustained effects | 32 | 128 |
| sound channels | 32 | 128 |
| queued sounds | 128 | 512 |
| player stats sent | 32 | 64 |
| mods in the mods list | 32 | no limit |
| `.ent` override size | lump size + 256 KB | any size |
| players walking beyond ±4096 units | no | yes (tested on a 12288-unit hall) |

## Speed with many entities

- Doors, lifts and other moving brushes only check entities near their path, not every entity in the level.
- The server's area tree (how it finds what's near what) splits down to 256-unit cells, up to 8 levels deep (was always 4).
- The stress map (3823 entities: 300 soldiers, 500 spinning pillars, about 3000 items) is a check
  (`tests/maps/stress_check.py`): at least 60 fps, and a 60 Hz server frame inside its 16.7 ms.

**Stress map over the milestones** (1280x720, V-Sync off, frame cap 1000). The ms after the fps is the whole client
frame; "Render" is the main thread's share of drawing (from M3 the rest runs on the render thread):

| Build | Idle | Fight (300 soldiers) | Render (idle / fight) | Server frame (idle / fight) |
|---|---|---|---|---|
| M0 | can't load the map (too many entities for the old limits) | | | |
| M1, first run | 14 fps | | | 58-68 ms |
| M2, OpenGL 3 | 633 fps, 1.58 ms | 435 fps, 2.32 ms | 1.32 / 1.47 ms | 1.36 / 5.28 ms |
| M2, Vulkan | 442 fps, 2.17 ms | 357 fps, 2.69 ms | 1.87 / 1.97 ms | 1.29 / 3.56 ms |
| **M3, OpenGL 3** | **908 fps, 0.46 ms** | **764 fps, 0.70 ms** | **0.27 / 0.27 ms** | 1.24 / 3.74 ms |
| **M3, Vulkan** | **905 fps, 0.50 ms** | **716 fps, 1.10 ms** | **0.31 / 0.66 ms** | 1.24 / 3.75 ms |

Idle, M3 sits near the frame cap. The server frame (the game logic of 300 soldiers) stays the same; drawing got
three to four times cheaper. What took M1 beyond 14 fps: moving brushes only checking nearby entities, a deeper
area tree, and sending the nearest entities first (see the bullets above).

## Test maps

Scripts in `tests/maps/` write and compile test maps with ericw-tools:

| Script | Map |
|---|---|
| `make_limits_map.py` | a 12288-unit hall with 320 brush models and 300 sound speakers, plus a shadow room (`--luxel N` for decoupled lightmaps) |
| `make_stress_map.py` | a 6144-unit room: 3000 items, 500 spinning pillars, 300 soldiers (`--soldiers N`) |
| `make_nav_map.py`, `make_lift_map.py`, `make_plat_map.py`, `make_ledge_map.py`, `make_jump_map.py`, `make_leap_map.py`, `make_ladder_map.py`, `make_cover_map.py` | navigation and AI tests |

`python3 tools/install_test_content.py` builds them and copies them into your game folder; then `map optech2_limits`, `map optech2_stress` or `map optech2_iqm`.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M1: BSPX shadow 4units](images/m1_bspx_shadow_4units.png)

![M1: BSPX shadow stock](images/m1_bspx_shadow_stock.png)

![M1: IQM sample mrfixit](images/m1_iqm_sample_mrfixit.png)

![M1: IQM showcase a](images/m1_iqm_showcase_a.png)

![M1: IQM showcase b](images/m1_iqm_showcase_b.png)

![M1: IQM test model software](images/m1_iqm_test_model_software.png)

![M1: Limits map east end](images/m1_limits_map_east_end.png)

![M1: Limits map east end software](images/m1_limits_map_east_end_software.png)

![M1: Limits map middle](images/m1_limits_map_middle.png)

![M1: Limits map middle software](images/m1_limits_map_middle_software.png)

![M1: Limits map shadow room](images/m1_limits_map_shadow_room.png)

![M1: Limits map west end](images/m1_limits_map_west_end.png)

![M1: Limits map west end software](images/m1_limits_map_west_end_software.png)

![M1: Packet entities](images/m1_packet_entities.png)

![M1: Stress map fight](images/m1_stress_map_fight.png)

![M1: Stress map idle](images/m1_stress_map_idle.png)

![M1: Truecolor OpenGL 3 noretex big 4096](images/m1_truecolor_gl3-noretex_big_4096.png)

![M1: Truecolor OpenGL 3 noretex non-power-of-two 300x200](images/m1_truecolor_gl3-noretex_npot_300x200.png)

![M1: Truecolor OpenGL 3 noretex TGA 1024](images/m1_truecolor_gl3-noretex_tga_1024.png)

![M1: Truecolor OpenGL 3 big 4096](images/m1_truecolor_gl3_big_4096.png)

![M1: Truecolor OpenGL 3 non-power-of-two 300x200](images/m1_truecolor_gl3_npot_300x200.png)

![M1: Truecolor OpenGL 3 TGA 1024](images/m1_truecolor_gl3_tga_1024.png)

![M1: Truecolor palette limit OpenGL 3 vs software renderer](images/m1_truecolor_palette_limit_gl3_vs_soft.png)

![M1: Truecolor software renderer big 4096](images/m1_truecolor_soft_big_4096.png)

![M1: Truecolor software renderer non-power-of-two 300x200](images/m1_truecolor_soft_npot_300x200.png)

![M1: Truecolor software renderer TGA 1024](images/m1_truecolor_soft_tga_1024.png)
