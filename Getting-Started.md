# Getting started

![OpenTech2's main menu over base1: single player, multiplayer, options, video, mods, achievements and quit](images/menu_main.png)

## Downloads

Releases are on the [releases page](https://github.com/Rizilla-OG/OPtech2/releases). Each has its own tag:

- Finished milestones (`m2`, `m3`, `m3.5`, and fixes like `m3.5.1`) are full releases.
- Previews between milestones (`m2-preview-7` and earlier) are pre-releases.

Downloads are for Linux and Windows (64 and 32 bit). q2arpg is included in the Linux and 64-bit Windows downloads. Both renderers, Vulkan and OpenGL 3, are in every download (see [[Graphics and Display]]).

The engine comes with no game data. You need your own copy of Quake II: the 1997 game, the 2023 re-release, or both.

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

If the engine stops at startup with `R_LoadConsoleChars: Couldn't load pics/conchars`, it couldn't find the game data (it needs the classic palette and font). Check your `-datadir` path.

See [[Classic vs Re-release Data]] for what changes between the two.

## The user folder

Everything the engine writes (configs, saves, screenshots, logs, crash reports, navigation caches) goes to the user folder, never to the data folder:

| System | Folder |
|---|---|
| Linux | `~/.local/share/OpenTech2/` |
| Windows | `Documents\OpenTech2\` |
| fallback | `~/.opentech2/` |

Inside it, each game folder (`baseq2/`, or a mod's folder) has its own `config.cfg`, `save/`, `scrnshot/`, `navigation/` and `qconsole.log` (written when `logfile` is 1 or higher). Crash reports go to `crashes/` at the top level (see [[Known Quirks]]).

Switching from a mod back to `baseq2` keeps writing to the user folder. (An old upstream bug used to write to the data folder.)

## Default keys

The builds include `baseq2/op2.cfg`, which runs after `default.cfg` and sets the re-release's keys:

| Key | Action |
|---|---|
| W A S D | move |
| E (hold) | weapon wheel |
| Q (hold) | powerup wheel |
| Mouse 1 | fire |

Gamepad:

| Button | Action |
|---|---|
| right trigger | fire |
| left trigger or A | jump |
| B or left stick click | crouch |
| X | help |
| right stick click | center the view |
| RB / LB | weapon / powerup wheel (point with the right stick) |
| D-pad left / right | previous / next weapon |
| D-pad up | wave |

If you already have a `config.cfg`, it overrides these defaults. Delete it to get them.

## Mods

A mod is a folder next to `baseq2/`, in the data folder or the user folder. It shows up in the Mods menu if it has a pak file or a game library this build can load (`game.so` / `game_x64.so`, or `.dll` on Windows). Several mod folders can be stacked; see [[Mod Folders and Definitions]].

Re-release mods (a folder with `game_x64.so` / `game_x64.dll`) run too: see [[Re-release Game Libraries]].

## First things worth knowing

- On a plain start you see the OpenTech2 logo for about 3 seconds before the demo loop. Any key skips it; `cl_splash 0` turns it off.
- The server runs at **60 Hz** by default, not 10. `sv_tickrate 10` before starting a map gives stock timing. See [[Tick Rate]].
- The console is a modern see-through panel by default. `con_style 0` gives the classic picture.
- Menus use the re-release look on re-release data and the classic look on classic data (`ui_menustyle -1`). `ui_menustyle 0` forces classic, `1` forces the re-release look.
- Monster health bars are off by default: `cl_healthbars 1` turns them on. See [[Health Bars]].
