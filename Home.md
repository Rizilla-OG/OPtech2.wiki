# OpenTech2 (OPtech2) wiki

OpenTech2 is a modernized Quake II engine, forked from [Yamagi Quake II Remaster](https://github.com/yquake2/yquake2remaster) (at 511b7b0e), built as the base for an original game. It plays the stock Quake II data, the 2023 re-release data, and mods built for either.

This wiki documents the engine's features and its quirks in detail: what each setting does, what each extension hands a game library, and the places where it behaves differently from stock Quake II or from the re-release. The short history of every change is in [`CHANGES.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/CHANGES.md); this wiki explains how the parts work.

Project page: https://rizilla-og.github.io/OPtech2/

![q2arpg on OpenTech2 M3: a soldier with its level plate and health bar under an orange sky, the loot HUD and minimap](images/home_q2arpg_m3.jpg)

## Why OpenTech2

It doesn't try to out-feature Unreal or Unity; it stands out where they are weak:

- **Instant iteration. Change anything. Blink. It's there.** Edit a running level live ([[In-Game Editor]]), save a map in TrenchBroom and play it seconds later ([[TrenchBroom Loop]]); next comes hot reload of everything a mod or game changes.
- **Moddable by default.** Every game ships with the in-game editor, Lua ([[Lua Scripting]]), plain-text data files and stacked mod folders: players get the tools the developer used.
- **Tiny and fast.** A small download that starts in a second and runs at hundreds of frames a second on a Steam Deck or an old laptop, with low latency for fast shooters.
- **The home of the boomer shooter.** Real Quake movement and feel, brush levels and TrenchBroom out of the box, modern rendering on top, a Classic look for purists.
- **Free and open.** GPL, no royalties, no runtime fees.

## Pages

**Playing**
- [[Getting Started]]
- [[Classic vs Re-release Data]]
- [[Console Variables]]
- [[Console Commands]]
- [[Weapon and Powerup Wheels]]
- [[Health Bars]]
- [[Re-release Features]]
- [[Quake II 64]]
- [[Saves]]
- [[Achievements]]

**How it works**
- [[Tick Rate]]
- [[Prediction]]
- [[Networking]]
- [[Net Fields]]
- [[Monster AI]]
- [[Monster Navigation]]
- [[Maps Models and Limits]]
- [[Animation]]
- [[Physics]]
- [[Materials]]
- [[Graphics and Display]]
- [[Sound and Video]]
- [[Text and Languages]]
- [[Re-release Game Libraries]]

**Modding**
- [[Game Library Extensions]]
- [[Effects Library]]
- [[Mod Folders and Definitions]]
- [[Lua Scripting]]
- [[In-Game Editor]]
- [[TrenchBroom Loop]]
- [[Data Menus]]

**Development**
- [[Building]]
- [[Testing]]
- [[Known Quirks]]

## Milestones

| Milestone | State |
|---|---|
| M0: fork, rename, build | done |
| M1: limits, tick rate, networking, saves, IQM | done |
| M2: game code owns the client (HUD, effects, movement), re-release parity, navigation, data menus, Lua, net fields, materials, behaviour definitions, animation layers, physics, the in-game editor (live editing, modder tools, box volumes), the TrenchBroom loop, scalable Unicode text and languages, achievements | done, released as `m2` (25 of 25 tasks) |
| M3: multi-threaded renderer and presentation: Vulkan (the flagship) and OpenGL 3 drawn from a threaded frontend, Vulkan's speed on big maps, frame pacing, FreeSync-aware frame caps, FSR 1 upscaling, a new video menu with presets (GL1, GL4 and GLES3 retire) | done (released as `m3`) |
| M3.5: temporal image quality: motion vectors, TAA, AMD FSR 3 upscaling, FSR 3 frame generation on Vulkan, render scale up to 2x, an FSR 3 video preset | done (released as `m3.5`; hotfix `m3.5.1` "Duct Tape") |
| M4: materials (normal, specular, parallax and glow maps), per-pixel lights, soft shadow maps, global illumination, HDR output and post-processing, decals, a light editor; raster only, no ray tracing | later |
| M4.5: modder visuals: entity highlights, colour grading and fog per area, data-driven particles, decals, mirrors and security cameras, mod post-processing shaders, a PS1 render mode | later |
| M5: hot reload of everything ("Change anything. Blink. It's there."), replays, test checks for modders, one-click game packaging, sound occlusion and reverb, large outdoor spaces, a Blender pipeline, re-release bots, IQM ragdolls | later |

## By the numbers

How much OpenTech2 has added to Yamagi Quake II Remaster since the fork. Counted with `python3 tools/code_stats.py` in the engine repo (lines git sees as added and removed since upstream commit `511b7b0e2`, changes to spacing alone left out), and brought up to date as features land.

| What | Lines added | Lines removed | Files |
|---|---|---|---|
| Our C/C++ engine and game code | 101,507 | 39,087 | 402 |
| Re-release client game code, brought in and adapted | 8,005 | 0 | 11 |
| Tests and tools | 14,310 | 0 | 94 |
| Docs in the repo (CHANGES, mods/*.md, README) | 4,874 | 3,999 | 38 |
| Bundled libraries (Jolt, Recast/Detour, Lua, Dear ImGui, AMD FidelityFX SDK) | 586,568 | 0 | 1,176 |
| Everything | 732,950 | 117,026 | 1,871 |

The bundled libraries are other people's code, included unchanged or with small listed patches (see [[Building]]). Leaving them out, OpenTech2 is about 129,000 lines of new code, tests and docs. This wiki isn't counted.

