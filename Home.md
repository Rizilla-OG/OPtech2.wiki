# OpenTech2 (OPtech2) wiki

OpenTech2 is a modernized Quake II engine, forked from [Yamagi Quake II Remaster](https://github.com/yquake2/yquake2remaster) (at 511b7b0e), built as the base for an original game. It plays the stock Quake II data, the 2023 re-release data, and mods built for either.

This wiki documents the engine's features and its quirks in detail: what each setting does, what each extension hands a game library, and the places where it behaves differently from stock Quake II or from the re-release. The short history of every change is in [`CHANGES.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/CHANGES.md); this wiki explains how the parts work.

Project page: https://rizilla-og.github.io/OPtech2/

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
- [[Sound and Video]]
- [[Re-release Game Libraries]]

**Modding**
- [[Game Library Extensions]]
- [[Effects Library]]
- [[Mod Folders and Definitions]]
- [[Lua Scripting]]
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
| M2: game code owns the client (HUD, effects, movement), re-release parity, navigation, data menus, Lua, net fields, materials, behaviour definitions, animation layers, physics | nearly done |
| M3: renderer work (Vulkan fixes) | not started |
| M4/M5: tools, bots | later |

## By the numbers

How much OpenTech2 has added to Yamagi Quake II Remaster since the fork on 2026-11-20. Counted with `python3 tools/code_stats.py` in the engine repo (lines git sees as added and removed since upstream commit `511b7b0e2`), and brought up to date as features land.

As of 2026-11-29 (branch `m2-physics`):

| What | Lines added | Lines removed | Files |
|---|---|---|---|
| Our C/C++ engine and game code | 44,825 | 6,927 | 246 |
| Re-release client game code, brought in and adapted | 8,005 | 0 | 11 |
| Tests and tools | 11,743 | 0 | 78 |
| Docs in the repo (CHANGES, mods/*.md, README) | 3,440 | 376 | 20 |
| Bundled libraries (Jolt, Recast/Detour, Lua) | 162,542 | 0 | 649 |
| Everything | 236,301 | 7,500 | 1,084 |

The bundled libraries are other people's code, included unchanged (see [[Building]]). Leaving them out, OpenTech2 is about 64,000 lines of new code, tests and docs in nine days. This wiki isn't counted.

