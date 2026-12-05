# Building

## Linux

You need CMake, a C and C++ compiler (the HUD code is C++20 and the navigation library is C++), SDL3, and optionally OpenAL, FFmpeg (for videos), curl and Vulkan headers.

```sh
git clone https://github.com/Rizilla-OG/OPtech2.git
cd OPtech2
cmake --workflow --preset default
```

That one command configures, builds and copies everything into place.

| Where | What |
|---|---|
| `build/` | the CMake build folder (use this for `cmake --build build`) |
| `build/release/` | what you run: `OpenTech2`, `OpenTech2-server`, the renderers, `baseq2/` (game library, menus, fonts, `op2.cfg`) |

Run it with `build/release/OpenTech2 -datadir <your Quake II folder>` (see [[Getting Started]]).

The Vulkan renderer is built by default (`VK_RENDERER` in the preset). FFmpeg videos (`.ogv`, `.mpg`, `.avi`) are on when FFmpeg is found.

## Windows

CI builds Windows with both MinGW and MSVC, and the release zips come from those CI builds.

To build for Windows on Linux, cross-compile with MinGW: export a clean copy of the tree (`git archive`) and use the Makefile. `game.dll` is linked fully static, so its C++ runtime and winpthread are built in. To test under Wine, copy the `libwinpthread`, `libgcc` and `libstdc++` DLLs from `/usr/x86_64-w64-mingw32` next to the executable.

On Windows the user folder is `Documents\OpenTech2`.

## Two build systems

Both CMake and the Makefile are kept working. A new source file goes in **both**: the file lists in `CMakeLists.txt` and the object lists in `Makefile`.

Jolt Physics is the exception. Its ~150 source files are picked up by folder, not listed one by one (in CMake, `file(GLOB_RECURSE ...)` builds the static library `optech2_jolt`; in the Makefile, `find` fills `JOLT_OBJS_`). So updating Jolt just means replacing its folder.

## Bundled libraries

Included unchanged (or with small listed patches) in the source tree, never reformatted, and left out of the code scans:

| Library | Where | License | For |
|---|---|---|---|
| Jolt Physics 5.7.0 | `src/common/physics/jolt` | MIT | rigid bodies (see [[Physics]]) |
| Recast/Detour 1.6.0 | `src/common/nav/recast` | zlib | navigation meshes (see [[Monster Navigation]]) |
| Lua 5.4 | `src/game/lua` | MIT | scripts (see [[Lua Scripting]]) |
| Dear ImGui 1.93.1 | `src/client/editor/imgui` | MIT | the editor's windows (see [[In-Game Editor]]) |
| AMD FidelityFX SDK 1.1.4 (FSR 3) | `src/client/refresh/vk/fsr3` | MIT | FSR 3 upscaling and frame generation on Vulkan; a few small patches, listed in its README (see [[Graphics and Display]]) |
| AMD FSR 1, SMAA | `stuff/shaders` | MIT | FSR 1 upscaling and sharpening, SMAA |
| miniz, stb, glad, volk, pl_mpeg, minimp3, HandmadeMath | various | public domain / MIT | files, images, GL/Vulkan loading, video, MP3, math |

Release packages carry each bundled library's license in `misc/docs/`: `LICENSE-Jolt.txt`, `LICENSE-FidelityFX-SDK.txt`, `LICENSE-FidelityFX-FSR.txt`, `LICENSE-SMAA.txt`, `LICENSE-DearImGui.txt`, `LICENSE-RecastDetour.txt` and `LICENSE-Lua.txt` (from 2026-12-04; before that only Jolt's).

## Code style

- C in id's style: tabs, Allman braces, the return type on its own line (`.clang-format`). The whole tree was formatted once (except bundled libraries, the re-release game code and shader sources); since then the pre-commit hook formats only the lines you change. To make `git blame` skip the formatting commits, run `git config blame.ignoreRevsFile .git-blame-ignore-revs` once (GitHub does this by itself).
- Comments on OpenTech2 changes start with `optech2:`, so they stand out from upstream code.
- Every change gets a line in `CHANGES.md`. See `CONTRIBUTING.md`.

## CI

Every push to `main` builds Linux (x86_64 and aarch64), Windows (MinGW and MSVC) and macOS, and runs the CodeQL and cppcheck code scanners. Findings in bundled libraries (Jolt, Recast/Detour, Lua, Dear ImGui, stb and others) are filtered out, so every alert is about our own code. Coverity only runs when started by hand.

## Map tools

The test maps need ericw-tools 2.x. `python3 tools/get_ericw_tools.py` downloads the tested release (2.0.0-alpha11, sha256 checked) into `build/tools/ericw-tools/`, where the map scripts look by default.

`python3 tools/install_test_content.py` builds the test maps and the IQM test model and copies them into your game folder (only `maps/optech2_*` and `models/optech2/`; your configs and saves aren't touched), then prints the commands to play them.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M1: Windows build wine OpenGL 3](images/m1_windows_build_wine_gl3.png)
