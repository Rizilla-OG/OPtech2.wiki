# Known quirks

Things that don't work yet, work oddly, or have a limit you might run into. The developers' own list is [`TODO.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/TODO.md) in the repo.

## Renderers

**Vulkan**
- Slow on big maps in the M2 download (Call of the Machine's mgu2m1 at about 16 to 40 fps). Fixed on `main` for the next preview: the world stays on the GPU, about 1000 fps on the same view.
- With multisampling on, cel shading has no outlines (only the toon lighting) for now.
- A flat brown rectangle sometimes flickers in the lower right of the screen.
- Only the first 32 dynamic lights are used (the GL and software renderers use 128).

**OpenGL 3**
- AMD FSR 1 needs OpenGL 3.3; on older drivers a reduced render scale is stretched plainly.
- SMAA doesn't smooth the cel shading outlines (they're drawn after it; Vulkan smooths them).
- At a reduced render scale, particles keep their full pixel size.
- Every texture is treated as having alpha, even solid ones. Nothing looks wrong, but it costs a little speed.

**Software renderer**
- True-color (PNG/TGA) textures are squeezed into the 256-color palette, so colors it doesn't have (bright magenta, for example) come out wrong.
- TGA skins on models have a drawing bug.

**All renderers**
- Models are limited to 2048 vertices and 4096 triangles, whatever the format (MD2, IQM and the rest).
- IQM models load on little-endian systems only (every PC and Mac today).
- Re-release HUD pictures with partial transparency draw solid.

## Screenshots

- `screenshot png` taken less than a second apart at 2560x1440 can drop shots (writing the PNG takes that long).
- With GL3, a 2560x1440 window can render at 3200x1800 on some desktops (display scaling). Resize the window if screenshots come out the wrong size.

## Game

- **Health bars sit a little high** over big monsters. The engine only knows a monster's size in 8-unit steps, rounded up. At HUD scale 1 they're 2 pixels tall.
- **Monster hearing** stays at a 0.6 s window for now. A narrower one breaks hearing at 60 Hz.
- **Monster navigation** doesn't use trains or doors as lifts yet, and leaves out some narrow spots from re-release `.nav` files.
- **Monsters often get stuck on corners**: they turn too tight around a corner and scrape along the wall. Being looked into.
- **Exploding barrels sometimes have no explosion**: the pieces go flying, but the blast effect doesn't show. Being looked into.
- **The mission pack weapons** aren't on the classic paks unless you have the mission packs; `give all` skips them (see [[Classic vs Re-release Data]]).
- The flare gun looks like a big tube held low. That's id's own unfinished 1997 model, the same on both data sets, not a bug.
- A platform crash once seen on mgu2m1 has never come back. If it does, the crash report will catch it (see below).
- **Physics props collide with a box that doesn't turn.** Quake's movement only knows upright boxes, so a barrel lying on its side blocks a bit more than it looks: its box grows to fit it as it tips. See [[Physics]].
- **Gibs and loose debris don't block anything.** You walk and shoot through them like before; they get shoved instead.
- **Rigid bodies aren't in save games.** The entities are; loading gives each one a fresh body where it lies, at rest.
- **Gibs fall to the floor below a door or lift that's removed** (a `func_explosive` wall). Doors, lifts and trains themselves are solid in the physics world.

## Network and demos

- **Server demos** (`serverrecord`) don't play back in the client: their frames carry no player state. This is the same upstream. Client demos (`record`) work.
- Downloading from a remote server has no automated check yet.
- The `light` and `health` [[Net Fields]] only reach OpenTech2 clients on protocol 2027.

## Prediction

- Jumping on a moving lift can miss a tick around takeoff and landing.
- With re-release game libraries, being hit in combat can give 3-7 unit prediction misses for a few frames.

## Console

- `delay` holds at most 128 commands at once.

## Re-release game libraries

- No bots yet (they need engine-side AI; planned for M5).

## Platform

- The `cl_perf` overlay's system stats are Linux only, and its GPU stats need an AMD card (amdgpu).

## When something crashes

A fatal error or a crash writes a report to `crashes/crash-<date>-<time>.txt` in your user folder (`~/.local/share/OpenTech2/`, or `Documents\OpenTech2\` on Windows). It holds:

- the reason and message,
- a backtrace as module + offset (`addr2line -f -C -e <module> <offset>` turns one into a function and line),
- the map, game, renderer and tick rate,
- the command line,
- the last 16 KB of console output, kept in memory, so it's there even with the log file off.

On Windows the error box names the report. Please attach it to a bug report.
