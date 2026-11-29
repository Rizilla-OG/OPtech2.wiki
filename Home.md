# OpenTech2 (OPtech2) wiki

OpenTech2 is a modernized Quake II engine, forked from [Yamagi Quake II Remaster](https://github.com/yquake2/yquake2remaster) (at 511b7b0e), built as the base for an original game. It plays the stock Quake II data, the 2023 re-release data, and mods built for either.

This wiki documents the engine's features and its quirks in detail: what each setting does, what each extension hands a game library, and the places where it behaves differently from stock Quake II or from the re-release. The short history of every change is in [`CHANGES.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/CHANGES.md); this wiki explains how the parts work.

Project page: https://rizilla-og.github.io/OPtech2/

## Pages

**Playing**
- [[Getting Started]]: installing, pointing the engine at your data, the user folder
- [[Classic vs Re-release Data]]: what changes with each data set, model swaps, items that need the re-release paks
- [[Console Variables]]: every OpenTech2 cvar, its default and what it does
- [[Console Commands]]: every OpenTech2 command
- [[Health Bars]]: monster health bars over the HUD

**How it works**
- [[Tick Rate]]: the 60 Hz server and what still runs at 10 Hz
- [[Networking]]: protocol 2027, packet splitting, rate limiting, net stats
- [[Net Fields]]: game-defined fields in every entity's network state
- [[Monster Navigation]]: navigation meshes, lifts, ledge drops, jumps, ladders, teleporters
- [[Re-release Game Libraries]]: running id's 2023 game DLL and mods built on it (q2arpg)

**Modding**
- [[Game Library Extensions]]: `OPtech2_GetExtension` and every extension table
- [[Effects Library]]: the client effects that live in the game library (fx extension, version 10)
- [[Mod Folders and Definitions]]: `fs_mods`, item, weapon and monster definitions
- [[Lua Scripting]]: gameplay scripts and the sandbox
- [[Data Menus]]: menus as text files with Lua

**Development**
- [[Building]]: Linux, Windows cross-build, CI
- [[Testing]]: `run_all.py`, the fixed clock, each check
- [[Known Quirks]]: open bugs and limits worth knowing about

## Milestones

| Milestone | State |
|---|---|
| M0: fork, rename, build | done |
| M1: limits, tick rate, networking, saves, IQM | done |
| M2: game code owns the client (HUD, effects, movement), re-release parity, navigation, data menus, Lua, net fields | nearly done |
| M3: renderer work (Vulkan fixes) | not started |
| M4/M5: tools, bots | later |
