# Getting started

![OpenTech2's main menu over base1: single player, multiplayer, options, video, mods, achievements and quit](images/menu_main.png)

## Downloads

Releases are on the [releases page](https://github.com/Rizilla-OG/OPtech2/releases). Every release is a pre-release with its own tag (`m1`, `m2-preview-2` ... `m2-preview-7`, then `m2`, the finished modding milestone). There are Linux and Windows downloads, and q2arpg comes in the Linux and 64-bit Windows ones. Every renderer ships in each download, Vulkan included; from M3 on there are two, Vulkan and OpenGL 3 (see [[Console Variables]]).

The engine ships no game data. You need a copy of Quake II: the 1997 game, the 2023 re-release, or both.

## Executables

| File | What |
|---|---|
| `OpenTech2` / `OpenTech2.exe` | the game (client plus listen server) |
| `OpenTech2-server` | dedicated server |

There is no `quake2.exe` wrapper.

## Pointing at your data

Use `-datadir` with the folder that **contains** `baseq2/`:

```sh
# classic (1997) data, Steam layout
./OpenTech2 -datadir "$HOME/.local/share/Steam/steamapps/common/Quake 2"

# re-release data (the rerelease/ folder inside the Steam install)
./OpenTech2 -datadir "$HOME/.local/share/Steam/steamapps/common/Quake 2/rerelease"
```

Without game data the engine stops at startup with `R_LoadConsoleChars: Couldn't load pics/conchars`, because it can't find the classic palette and font. If you see that, `-datadir` is wrong.

See [[Classic vs Re-release Data]] for what changes between the two.

## The user folder

Configs, saves, screenshots, logs, crash reports and navigation caches go to the user folder, never to the data folder:

| System | Folder |
|---|---|
| Linux | `~/.local/share/OpenTech2/` |
| Windows | `Documents\OpenTech2\` |
| fallback | `~/.opentech2/` |

Inside it, each game folder (`baseq2/`, a mod's folder) holds `config.cfg`, `save/`, `scrnshot/`, `navigation/` and `qconsole.log` (with `logfile 1` or higher). Crash reports go to `crashes/` at the top (see [[Known Quirks]]).

Going back to `baseq2` from a mod keeps writing to the user folder (an old upstream bug wrote to the data folder).

## Default keys

The builds ship `baseq2/op2.cfg`, which runs after `default.cfg`. It matches the re-release's own keys:

| Key | Action |
|---|---|
| W A S D | move |
| E (hold) | weapon wheel |
| Q (hold) | powerup wheel |
| Mouse 1 | fire |

Gamepad: right trigger fires, left trigger or A jumps, B or the left stick crouches, X opens help, the right stick centers the view, RB / LB open the weapon / powerup wheels, D-pad left / right picks the previous / next weapon, D-pad up waves. While a wheel is open the right stick points at its items.

A config you already have overrides these defaults; delete `config.cfg` to get them.

## Mods

A mod folder next to `baseq2/` (in the data folder or the user folder) shows up in the mods menu if it has a pak or a game library this build can load (`game.so` / `game_x64.so`, `.dll` on Windows). Several folders can be stacked; see [[Mod Folders and Definitions]].

Re-release mods (a folder with `game_x64.so` / `game_x64.dll`) run too: see [[Re-release Game Libraries]].

## First things worth knowing

- On a plain start you see the OpenTech2 logo for about 3 seconds before the demo loop. Any key skips it; `cl_splash 0` turns it off.
- The server runs at **60 Hz** by default, not 10. `sv_tickrate 10` before starting a map gives stock timing. See [[Tick Rate]].
- The console is a modern see-through panel by default. `con_style 0` gives the classic picture.
- Menus use the re-release look on re-release data and the classic look on classic data (`ui_menustyle -1`). `ui_menustyle 0` forces classic, `1` forces the re-release look.
- Monster health bars are off by default: `cl_healthbars 1` turns them on. See [[Health Bars]].
