# Testing

OpenTech2 has about 50 automated checks. Each one starts the real game (usually hidden, with no window or sound), plays a short script, and checks what came out: console lines, screenshots, saves, network traffic. One command runs them all.

## Hidden windows (new in M3)

A few checks need a real OpenGL or Vulkan window: the screenshot comparison, the stress and texture maps, and
the test mod. If [gamescope](https://github.com/ValveSoftware/gamescope) is installed, they run inside a hidden
gamescope session (`tests/hidden_display.py`): the same GPU rendering, but nothing appears on your desktop or
steals your focus. `OPTECH2_SHOW_WINDOWS=1` shows them again; without gamescope they open normal windows. The
reference screenshots are taken this way too (800x600, regardless of your desktop's scaling).

## Running them

```sh
python3 tests/run_all.py --headless              # everything that needs no window or sound (use this)
python3 tests/run_all.py --headless --data both  # on the classic and the re-release data
python3 tests/run_all.py --only net-fields health-bars
python3 tests/run_all.py --list                  # every check and how it runs
```

| Option | Does |
|---|---|
| `--headless` | only checks that need no window or sound device |
| `--quick` | skips the slow ones |
| `--only NAME ...` | runs just these |
| `--data classic\|rerelease\|both` | which game data to use (checks see it as `OPTECH2_DATA_DIR`); with `both`, the re-release run shows as `name@rr` |
| `--doc-shots` | also refreshes the pictures in `docs/screenshots/` |
| `--list` | lists the checks |

Without `--headless`, the window checks open a real game window and play sound. Build first: `cmake --workflow --preset default`. A full `--data both` run takes about 35 minutes.

Checks keep their logs and screenshots in `build/<check>-check/`. They never touch your own config or saves; each one runs with a temporary home folder.

## The fixed clock

Most checks run with `fixedtime 16667`: every frame advances the engine's clock by exactly one 60 Hz tick (16667 microseconds), however long the frame really took. So scripted `delay` commands and key presses land on the same game tick every run, and the game runs as fast as the machine allows. Checks that measure real speed, or run a separate server next to the client, use the real clock instead.

## What's covered

| Area | Checks |
|---|---|
| Drawing | `screenshots`, `screenshots-vk` (window; compared with references), `textures`, `iqm-models`, `big-maps`, `limits-map`, `stress-map` |
| Client game and effects | `cgame`, `cgame-entities` (game library drawing vs engine drawing, pixel for pixel), `health-bars`, `data-menus`, `crash-report` |
| Achievements | `achievements` (a mod's definitions over the stock ones; earned from the console, Lua, a map's target_achievement and Ragdoll Physics; saved per game folder, reset) |
| Text | `unicode-text` (typing and editing UTF-8 in the console and chat, the printed text whole, Japanese drawn through the fallback font and the language switch on the re-release data) |
| Movement and timing | `pmove`, `lift`, `tickrate`, `damage` |
| Saves | `savegame` (save, load in the same game and in a fresh one, compare every entity) |
| Network | `multiplayer`, `coop`, `network`, `packet-split`, `net-fields` |
| Mods | `test-mod`, `mod-stack`, `scripts`, `item-defs`, `weapon-defs`, `monster-defs`, `behavior-defs`, `materials` |
| Animation | `anim-layers` (a skeletal model's second animation, whole body and from a joint; frame events) |
| Physics | `physics` (gibs land and settle, get shoved and blown around, survive a save; props and barrels; a crate riding a moving train; `g_physics 0`) |
| Editor | `map-edits` (an edits file moves, deletes and adds entities; the same after `editor_bake`, in a fresh run from the baked map, and from `editor_export`'s `.ent`), `live-edit` (changes reach the running level), `editor-tools` (picking several, nudge, drop, copy, link, grid, undo), `box-volumes` (a `trigger_hurt` box hurts at once and after a reload), `spawn-zone` (zones keep their count alive and stop at their total), `lua-zone` (`zone_enter` and `zone_leave` reach a script), `map-loop` (saving a `.map` compiles and reloads it, fast and full, with the player put back; real clock) |
| Stock maps | `spawns` (every map of the classic data, The Reckoning and Ground Zero, and the re-release data loads on the dedicated server and spawns; its "no spawn function" and "is not a field" warnings must match the saved list in `tests/maps/spawn_baseline.json`, about 15 seconds) |
| Re-release entities | `rr-entities` (a boss health bar shows, shrinks after a hit and goes away after its delay; a health relay waits for half health, then fires) |
| Monsters | `clear-shot`, `dodging`, `monster-attacks` |
| Navigation | `navigation`, `monster-nav`, `ledge-drops`, `jumps`, `leaps`, `ladders`, `lifts`, `door-locks` (a locked door's doorway is left out of paths until info_nav_lock unlocks it) |
| Re-release | `rr-game`, `rr-saves`, `rr-prediction`, `rr-hud`, `rr-debugdraw`, `rr-paths`, `rr-demos`, `rr-layout`, `q2arpg` |
| Sound | `sound` (needs a sound device) |

The test maps are generated by scripts in `tests/maps/` (`make_nav_map.py`, `make_lift_map.py`, `make_stress_map.py` and others) and compiled with ericw-tools. `python3 tools/get_ericw_tools.py` downloads the pinned version.

## Writing a check

Look at `tests/healthbars/healthbars_check.py` for a short one. The usual shape:

1. a temporary home folder with a `c.cfg` holding the script (`map base1`, then `delay` lines),
2. run the client with `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy`, the software renderer and `+exec c.cfg`,
3. read the log and screenshots, print `ok` / `FAIL` lines,
4. add it to the list in `tests/run_all.py`.

`g_monster_freeze 1` keeps monsters still, `god` and `notarget` keep the player safe, and `teleport` puts the player somewhere exact.

## The spawn baseline

`tests/maps/spawn_check.py` loads every stock map (about 330) and collects the entity warnings each one prints. Some are the maps' own (light `mangle` keys, dev maps in `old/` and `test/`), some are things our game doesn't do yet (Call of the Machine's monster power armor, `loop_count`, reinforcements). They're saved in `tests/maps/spawn_baseline.json`.

- A warning that isn't in the list fails the check: something that used to spawn doesn't any more.
- A listed warning that's gone is printed as a note: something got fixed. Run `python3 tests/maps/spawn_check.py --update` and commit the new list.
- `--data classic` or `--data rerelease` runs one data set; logs land in `build/spawn-check/`.

## Other tools

- `tools/ci/run_cppcheck.sh` and `tools/ci/run_codeql.sh` run the CI's code scans locally.
- The pre-commit hook runs cppcheck on the files you're committing and stops the commit if it finds anything (`OPTECH2_SKIP_CPPCHECK=1` skips it once). It uses cppcheck's normal level, which takes a few seconds (`tools/ci/run_cppcheck.sh --quick`). CI and a plain `tools/ci/run_cppcheck.sh` use the exhaustive level, which takes minutes. Turn the hooks on once per clone: `git config core.hooksPath .githooks`.
- `tools/nightly_check.sh` builds, runs every check and cppcheck, reads the GitHub CI and alert state, and writes a report to `build/nightly/`.
- `tests/benchmark/benchmark.py` plays the stock demos and compares frame times with a saved baseline.
- **Thread sanitizer (M3):** configure a second build with `-fsanitize=thread` in the C, C++ and linker flags
  (`cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=RelWithDebInfo -DVK_RENDERER=ON -DCMAKE_C_FLAGS=... `), run it
  threaded with `TSAN_OPTIONS=log_path=...`, and read the reports. Reports that happen entirely inside libxcb, SDL
  or the GPU drivers come from those libraries (they aren't instrumented) and can be ignored. The engine itself had
  two real race bugs, both fixed.
