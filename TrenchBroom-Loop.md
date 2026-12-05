# TrenchBroom Loop

Make a map in TrenchBroom, play it in OpenTech2, and every time you **save** in TrenchBroom the game
compiles the map in the background and loads it again, with you standing where you were. No compile
button, no restarting the game, no typing `map` in the console. Move a wall, save, look.

![The OpenTech2 editor's main window with the TrenchBroom loop panel: Compile now and Full compile buttons, and the line "fast compile done in 0.03 s, reloaded"](images/editor_trenchbroom_loop.png)

*The loop's panel in the editor window (F8): what it's watching, the last compile, and the buttons.*

## What you need

- **OpenTech2** (this engine) and the Quake II game data, classic or re-release.
- **[TrenchBroom](https://trenchbroom.github.io/)** (or any map editor that saves `.map` files: J.A.C.K.,
  NetRadiant, even a text editor). TrenchBroom's own "Quake 2" game setup is fine; point its game path at
  the folder that holds `baseq2` (for the re-release, the `rerelease` folder).
- **[ericw-tools](https://github.com/ericwa/ericw-tools)** (`qbsp`, `vis`, `light`), the compilers. OpenTech2
  looks for them, in this order:
  1. the folder in the `editor_tools` setting (`set editor_tools /path/to/ericw-tools`, saved in your config),
  2. an `ericw-tools` folder next to the OpenTech2 program,
  3. `build/tools/ericw-tools` when you run OpenTech2 from its source tree (get them there with
     `python3 tools/get_ericw_tools.py`, which downloads the tested version, 2.0.0-alpha11).

You don't set up a compile profile in TrenchBroom: OpenTech2 does the compiling. If TrenchBroom's
Compile window opens, just close it.

## Step by step

1. **Put the `.map` where the game finds it.** Either save it as `maps/<name>.map` or `mapsrc/<name>.map`
   in a game folder (your user folder is the best place: `~/.local/share/OpenTech2/baseq2/maps/` on Linux,
   `Documents\OpenTech2\baseq2\maps\` on Windows), or keep it anywhere you like and tell the game once
   (step 3).
2. **Compile it once** so there's a level to load (TrenchBroom's compile, ericw-tools by hand, or the
   loop itself: load any map, then `editor_source` and `editor_compile`). Then start it in OpenTech2:
   `map <name>` in the console.
3. **If the `.map` lives somewhere else**, type `editor_source /path/to/<name>.map` once while the level
   is loaded. The game remembers it for that map (in `editor_sources.txt` in your user folder), so next
   time it's found by itself. `editor_source` with nothing after it shows which file is being watched.
4. **Edit in TrenchBroom and save (Ctrl+S).** Within about half a second the game notices, compiles, and
   reloads. A small room takes well under a second; a big map a few seconds (the game keeps running
   while it compiles).
5. **Keep going.** Save as often as you like. Saving again while a compile is running starts another
   one right after it, so the last save always wins.

## Fast and full compiles

| | Runs | For |
|---|---|---|
| **Fast** (every save, **Compile now**, `editor_compile`) | `qbsp -qbism -subdivide 240`, `vis -fast`, `light` | trying things: the layout, the gameplay, the light placement |
| **Full** (**Full compile**, `editor_compile full`) | `qbsp -qbism -subdivide 240`, `vis`, `light -extra` | the real thing: full visibility for speed on big maps, smoother lighting |

Both compile for Quake II's extended (Qbism) format, which OpenTech2 reads, so the map can be bigger
than the stock limits. Textures are read from the game data (`baseq2`, plus your mod's folder when it's
in the data folder).

## Where things go

| File | What it is |
|---|---|
| your user folder `maps/<name>.bsp` | the compiled map. It loads in place of a `.bsp` of the same name in the game data, so a stock map you recompile doesn't touch your install. |
| your user folder `maps/compile/<name>.log` | everything the compilers printed for the last compile: look here when a compile fails |
| your user folder `maps/compile/<name>.bsp` | the work copy while compiling |
| your user folder `editor_sources.txt` | the `.map` you set with `editor_source`, one line per map |

The editor's own entity changes (`maps/<name>.edits`, see [[In-Game Editor]]) keep loading on top of every
compiled map, so you can move monsters in the game and walls in TrenchBroom at the same time.

## After the reload

- You're put back where you stood, looking the same way. (If the spot is now inside a wall, you'll be
  stuck there: noclip out or reload.)
- If the editor was open, it stays open with its camera where it was.
- The level restarts: monsters, items and doors are back to how the map starts them. That's on purpose:
  you see the map as a player would.

## Settings and commands

| | Does |
|---|---|
| `editor_watch` (default `1`) | `0` stops watching the file. The commands still work. |
| `editor_tools` (default empty) | the ericw-tools folder, if it isn't in one of the usual places |
| `editor_source [path]` | shows or sets the level's `.map` |
| `editor_compile [full]` | compiles now (fast, or `full`) and reloads |

The same buttons are in the editor window (F8) under **TrenchBroom loop**, with a line saying what's
happening: watching which file, compiling (and which tool), done in how long, or what failed.

## When something goes wrong

| You see | Try |
|---|---|
| "No .map found for this level" | the `.map` isn't in a `maps/` or `mapsrc/` folder of a game folder: use `editor_source <path>` |
| "ericw-tools not found" | set `editor_tools` to the folder holding `qbsp`, `vis` and `light` |
| "qbsp failed (exit 1), see …log" | open the log: usually a leak (the map isn't sealed: a hole to the void) or a broken brush. TrenchBroom's **Map → Show Issues** helps. |
| nothing happens on save | check `editor_watch` is `1`, and that the game is running the level of that `.map` (the loop watches only the current level's source) |
| the map loads but looks like the old one | a `.bsp` of the same name further up the search path wins: check your mod folder for a leftover copy |

## How it works

The loop lives in the client (`client/editor/map_loop.cpp`) and runs every frame, with the editor open or
closed:

1. Twice a second it checks the `.map` file's modification time.
2. When that changes, it runs the compilers one after another as separate processes (using SDL's process
   functions), with their output going to the log file. Each frame it checks whether the current one has
   finished, so the game never waits.
3. When `light` finishes, the new `.bsp` is copied to your user folder's `maps/`.
4. The level is loaded again with `flushmap 1`, so the engine reads the new file instead of the copy it
   already holds.
5. A second after the new level is up, the game teleports you back to the spot it noted before the reload.
