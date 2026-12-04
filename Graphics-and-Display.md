# Graphics and display

From M3, OpenTech2 has two renderers:

- **Vulkan** (`vid_renderer vk`): the flagship. It gets every new feature first. It needs a Vulkan 1.2 GPU.
- **OpenGL 3** (`vid_renderer gl3`): for wide compatibility. It needs OpenGL 3.2; FSR 1 needs 3.3.

The OpenGL 1.4, OpenGL 4.6 and ES renderers are retired. A config that still names one starts OpenGL 3. The
software renderer stays only for the automated tests (see [[Testing]]).

## The video menu

Options → video has five pages. Move to the **page** row and press left or right to switch; the cursor stays on
that row, so you can keep flipping.

| Page | What's on it |
|---|---|
| display | renderer, video mode (1280x720 and up, auto, custom), fullscreen (windowed, exclusive or borderless), ui scale, vertical sync, variable refresh, max fps, background fps, brightness, field of view |
| quality | texture filter, anisotropic filtering, multisampling, SMAA, TAA (Vulkan), the renderer's colour settings, bloom, dynamic light, cel shading (outline width, light steps) |
| upscaling | render scale, upscaler (AMD FSR 3, AMD FSR 1 or nearest), frame generation, sharpening |
| performance | AMD Anti-Lag 2, fps counter, performance overlay |
| advanced | Vulkan's pixel size and colour boost |

The **preset** row at the top of every page sets many options at once:

| Preset | What it does |
|---|---|
| low | render scale 0.75 with FSR 1, light sharpening, SMAA, no anisotropic, no multisampling, no bloom |
| medium | full scale, SMAA, 4x anisotropic, no multisampling, no bloom |
| high | full scale, SMAA, 16x anisotropic, 4x multisampling, no bloom (what a new game starts with) |
| ultra | full scale, SMAA, 16x anisotropic, 8x multisampling (or your GPU's most), light sharpening, bloom |
| fsr 3 | render scale 0.67 rebuilt to full by AMD FSR 3 (it smooths edges itself, so SMAA rests), 16x anisotropic, no multisampling, light sharpening, bloom: faster than high with a similar look. Vulkan; on OpenGL 3 it gets FSR 1 with SMAA |
| classic | the original look at today's speed: square texture pixels (nearest), no smoothing, no SMAA, no bloom |
| custom | shown when your settings match none of the above |

![The preset row showing fsr 3](images/m35_preset_fsr3.png)

A new install starts on **high**: Vulkan, borderless at your desktop's size, 4x multisampling, SMAA, 16x
anisotropic and trilinear filtering. The menu says "high" for it (it used to say "custom", as the defaults
matched no preset). An older config keeps its settings; pick a preset once to match one.

**Fullscreen** has three choices: **windowed**, **exclusive** (the display switches to the game's own mode) and
**borderless** (a window the size of the screen, quick to alt-tab; the default). In a window the menus' pointer
sits right under your desktop's cursor, and the desktop cursor hides over the game, so only one shows.

**Smallest size:** the resolution list starts at 1280x720, the least the menus are drawn for. A window smaller
than 720 lines (a custom size, an old config) draws the menus and the console with Quake's bitmap font, which
stays readable at any size; the TrueType font turns to mush there.

Changes that restart the video (renderer, mode, vertical sync, multisampling) wait across all pages until
**apply**. Every option has a help line at the bottom. Options that can't work right now are dimmed, and the help
line says why: the upscaler at render scale 1, the outline settings with cel shading off, Anti-Lag 2 off Vulkan
or without the driver support, Vulkan's advanced options on OpenGL 3.

![The video menu's display page on a new install: the high preset, Vulkan, Auto resolution, borderless, vertical sync on, and the info box explaining the preset](images/video_display.png)

![The quality page: trilinear filtering, 16x anisotropic, 4x multisampling, SMAA on, the colour settings, and the cel shading options dimmed while cel shading is off](images/video_quality.png)

![The upscaling page: render scale 1, the upscaler dimmed (nothing to upscale at full scale), sharpening](images/video_upscaling.png)

![The performance page: AMD Anti-Lag 2, the fps counter and the performance overlay](images/video_performance.png)

![The advanced page: Vulkan's pixel size and colour boost](images/video_advanced.png)

![The same display page in the classic menu look (ui_menustyle 0)](images/video_classic_look.png)

## Frame pacing and vertical sync

- `r_vsync`: `0` off (lowest latency, may tear), `1` on (default), `2` adaptive (tears only when a frame is
  late), `3` mailbox on Vulkan (no tearing, no cap).
- `vid_maxfps 0` (the default) is automatic: with vertical sync, the display's refresh rate; with
  `vid_vrr 1`, a few frames under it, so every frame stays inside a FreeSync or G-Sync display's range.
- `vid_maxfps_background` (30) caps the game while its window isn't in front.
- The frame pacer sleeps until just before the next frame instead of spinning, so a capped game no longer keeps
  a CPU core at 100%. It learns how much a sleep overshoots on your system and spins only for that last bit (a
  few hundred microseconds on Linux), so frames land as exactly as before for about half the CPU of the first
  pacer. On Windows 10 1803 and newer it sleeps on a high-resolution timer.
- `vid_maxfps` between 0 and 1 counts as 1; below 0 means automatic.

## AMD Anti-Lag 2

On Vulkan with a driver that has `VK_AMD_anti_lag` (RADV and AMD's drivers on RDNA cards), `vk_antilag 1`
lets the driver time each frame so your input is read as late as possible. It's off by default: with it on, the
renderer draws on the main thread instead of its own, which costs some frame rate. On other drivers and
on OpenGL 3 it's dimmed in the menu and does nothing.

## Render scale, FSR 1 and sharpening

`r_renderscale` (0.25 to 1) draws the 3D view smaller and scales it up; the HUD and menus stay sharp.
`r_upscaler 1` uses AMD FidelityFX Super Resolution 1 (clean edges), `0` nearest (big square pixels).
`r_sharpen` (0 to 1) is AMD's contrast adaptive sharpening and works at any scale, full scale too.

![Native, half with nearest, half with FSR 1, FSR 1 with sharpening](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_fsr1_vulkan_grid.png)

## Frame generation from the driver (Linux, AMD)

OpenTech2's Vulkan renderer works with driver-side frame generation, which adds a made-up frame between each two
real ones. Checked on Linux with the community layer **afmf-linux** (AMD Fluid Motion Frames style) on a Radeon RX
6750 XT: start the game with `AFMF_ENABLE=1` set (for example `AFMF_ENABLE=1 ./OpenTech2`). Each real frame gets one
generated frame, for under 1 ms of GPU time at 1600x900, and the generated frames are clean: the weapon, crosshair
and HUD stay steady. It helps most when the real frame rate is low (40 real frames show as 80). On Windows, AMD's own
Fluid Motion Frames (in the Adrenalin driver) does the same. The engine now has its own too (FSR 3 frame generation,
below).

![A generated frame while turning (afmf-linux)](images/m35_afmf_generated_frame.png)

## Render scale above 1: supersampling (new in M3.5)

`r_renderscale` goes up to 2 (Options → video → upscaling → render scale). Above 1 the 3D view is drawn bigger
than the screen and averaged down to it: each screen pixel is the average of the world pixels it covers. Edges
and shimmer get smoother, much like multisampling but for textures and alpha-tested surfaces too, for GPU time:
2 draws four times the pixels (on base1 at 1600x900 on a Radeon RX 6750 XT, 514 fps against 995 at 1).

- Vulkan and OpenGL 3. On Vulkan the world's images (colour, depth, multisampling, motion vectors, TAA's history)
  are made at the bigger size, again whenever the scale changes.
- It works together with multisampling, SMAA, TAA and cel shading (the outlines keep their width on screen).
- Not with FSR 3 (it takes no input bigger than its output; it stays at 1 there) or `vk_pixel_size`.

![Native and 2x, zoomed: the beam's edges](images/m35_renderscale_native_vs_2x_zoom.png)

## FSR 3 (new in M3.5, Vulkan)

`r_upscaler 2` (Options → video → upscaling → upscaler → AMD FSR 3) is AMD FidelityFX Super Resolution 3.1, a
temporal upscaler. The world is drawn at the render scale with the camera moved by a tiny, different fraction of a
pixel every frame, and FSR 3 rebuilds the full size picture from this frame and the frames before (found again
through the motion vectors). So at half scale it shows far more detail than FSR 1, close to full resolution, and
edges come out smooth. (Until 2026-12-04 this setting was FSR 2.2; FSR 3.1 replaced it, same setting.)

- **At render scale 1** nothing is upscaled and FSR 3 works as anti-aliasing only, stronger than TAA.
- While it's on, TAA and SMAA rest (greyed in the menu). Multisampling still works with it.
- The sharpening slider (`r_sharpen`) still sharpens its result.
- Vulkan only. OpenGL 3 uses FSR 1 for `r_upscaler 2`. Not with `vk_pixel_size` (the big-pixel look) or a smaller
  view size; FSR 1 takes over there.
- Cel shading outlines are left out while FSR 3 upscales from below full scale (for now; at scale 1 they stay).

![FSR 3 at half scale while turning: no trails](images/m35_fsr3_half_turning.png)

## FSR 3 frame generation (new in M3.5, Vulkan)

`r_framegen 1` (Options → video → upscaling → frame generation; it restarts the video on apply) puts a frame made
up by AMD's FSR 3 between each two the game draws: about twice as many images on screen, so motion looks smoother,
for a little more input lag (the newest frame waits while the made-up one is shown).

- **It needs the FSR 3 upscaler** (`r_upscaler 2`, any render scale): it reuses the upscaler's work. Greyed in the
  menu otherwise.
- **It needs Vulkan 1.2 and two spare GPU queues**: AMD's swapchain shows the frames from threads of its own on
  them. `r_framegen_available` says whether this GPU has them; the console names them at start ("frame generation
  queues"). If AMD's swapchain can't start, the game falls back to the normal one.
- **Menus, the console, the loading screen** and anything else without the 3D view get no made-up frame.
- **The HUD stays sharp**: AMD gets each view before the HUD goes on, makes the in-between frame from the world
  alone and lays the HUD over it as drawn.
- **Best with the frame rate capped** a bit under half the refresh rate (`vid_maxfps`), so each pair fits the
  display. Measured on a Radeon RX 6750 XT on the stress map (300 soldiers fighting, view spinning, 1280x720):
  capped at 60, 60 drawn frames show as 120; uncapped it drew 469 frames a second without it and 278 drawn + 278
  made-up with it (making frames costs GPU time too, so it pays off most when the drawn rate is low).
- `r_framegen 2` is a test view: only the made-up frames are shown.
- Screenshots show the drawn frame, not a made-up one.

![A made-up frame while turning (r_framegen 2): world, gun and HUD intact](images/m35_framegen_generated_frame.png)

For modders and packagers: AMD's FidelityFX SDK 1.1.4 (MIT) is built into the Vulkan renderer: the FSR 3.1
upscaler, frame interpolation, optical flow and AMD's frame generation swapchain. Its shaders are made once with
AMD's shader tool, run under Wine by `tools/gen_fsr3_shaders.sh`, and the results are part of the source, so
building the engine needs neither Windows nor Wine.

## SMAA

`r_smaa 1` (on by default, Options → video → quality) is SMAA: it finds jagged edges in the finished image and
blends across them, for much less than multisampling costs. It runs after FSR's upscale, so it works at any render
scale; on Vulkan it also runs after the cel outlines and smooths them (on OpenGL 3 they're drawn after it). It can
be used with multisampling too: SMAA also catches edges inside textures and on lines that multisampling misses.
SMAA leaves low-contrast edges alone on purpose, so dark scenes change less. `r_smaa 2` and `3` show what it found
(edges, blending weights), for debugging.

![SMAA off and on, over r_showtris lines](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_smaa_vulkan_off_on.png)

## TAA (new in M3.5, Vulkan)

`r_taa 1` (Options → video → quality → TAA) is temporal anti-aliasing. Each frame the camera moves by a different
fraction of a pixel, and the new frame is blended into the frames before it. Over a few frames every pixel gets
looked at from several spots inside it, so jagged edges and the shimmer of fine textures (grates, floor lines,
far-off detail) calm down. The picture gets a little softer; the sharpening slider (`r_sharpen`, upscaling page)
brings some of it back.

How it keeps moving things clean:

- **Motion vectors** (below) say where every pixel was a frame ago, so the old frames are read from the right
  place even while you turn, walk or watch a monster run. Around each pixel, the nearest thing's motion is used,
  so the edges of moving things move with them.
- **No ghosts:** the old frames are only allowed colours that are around that pixel in the new frame, so
  something that moved away or was uncovered doesn't leave a trail.
- **No flicker on bright spots:** brighter pixels count a little less.
- **Sharp history:** the old frames are read with a sharp filter, so the picture doesn't get blurrier over time.

It's off by default (the default look stays crisp). It works with multisampling on too: a quick pass copies each
pixel's first depth sample into a plain depth image for the motion vectors (new 2026-12-03). SMAA rests while it's
on (greyed in the menu). On the stress map (300 soldiers fighting, 500 rotators) it costs nothing measurable. The HUD and
menus are drawn after it and stay sharp.

![TAA with 4x multisampling on base1](images/m4prep_taa_with_msaa.png)

![Motion vectors while turning: with 4x multisampling (left) and without (right), the same](images/m4prep_motion_msaa_vs_off.png)

## Offscreen views (Vulkan, new)

The renderer can draw more than one view a frame: a view can go into an image of its own, at any size, instead of
the screen, and that image is then a picture named `*view1` to `*view8`. Mirrors, security cameras, planar water
reflections and the shadow views of M4's lights are built on this. The gun in your hands isn't drawn in these
views, and the screen's colour flash (damage, underwater) stays on the screen's view.

`r_viewtarget_test 1` shows it working: a second camera behind and above you, in the top right corner.

![r_viewtarget_test 1 on base1: the second view in the top right corner](images/m4prep_viewtarget_test.png)

For now only Vulkan draws them (GL3 and the software renderer skip them), they're shown as 2D pictures only
(not yet on map surfaces), and they're drawn before the screen's view.

## HDR world colour (Vulkan)

`r_hdr 1` (the default) draws the world into a 16-bit float image instead of the screen's 8-bit one, so a pixel
can be brighter than full white until it reaches the screen. The picture looks the same today; bloom, tonemapping
(AgX or ACES) and the M4 lighting need it. With it on, the world can't be drawn straight into the screen image
(`vk_directrender`), which costs one full-screen copy. `r_hdr 0` and a `vid_restart` go back to 8-bit.

![TAA off (left) and on: the gun's edge and the crate's outline smooth out](images/m35_taa_off_on.png)

![The quality page with TAA on: SMAA greyed while it is](images/m35_taa_menu.png)

### Motion vectors

TAA needs to know, for every pixel, how far the thing drawn there moved on screen since the last frame. A pass
right after the world works that out:

- **The world and everything still** moves only with the camera: each pixel's depth gives its point in the world,
  and the camera of the frame before says where that point was on screen.
- **Models** (monsters, players, items, the gun) are drawn again, placed where they are and where they were a
  frame ago, with their animation pose then and now. MD2, MD5 and IQM models all work, from the model data
  already on the GPU.
- **The gun** moves with the camera, so only its sway shows.
- **Doors, lifts and rotating brush models** are drawn again when they moved.

`r_motionvectors 2` shows them: grey is still, red and green are motion left/right and up/down. It costs about 1%
on the stress map. They're made only while something uses them (TAA and FSR 3), and not with
multisampling.

![r_motionvectors 2: a soldier animating in front of a still view](images/m35_motion_soldier.png)

![Turning: the whole view moves (the colour field), the gun moves with the camera (grey)](images/m35_motion_turning.png)

The view works at any `r_renderscale` too (before 2026-12-04 it showed only the top-left part of the image above scale 1).

![r_motionvectors 2 while turning: render scale 1 (left) and 2 (right), both fill the screen](images/m35_motion_renderscale2.png)

![The stress map's rotating pillars](images/m35_motion_rotators.png)

## Cel shading

`r_celshading 1` gives a comic book look on both renderers: dark outlines where the view's depth bends or
jumps (models and world edges) and models lit in a few flat steps. `r_cel_outline` sets the line width
(1.5 pixels), `r_cel_bands` the number of light steps (3). A game can turn it on by default in its own config.
The outlines work with multisampling on too (on Vulkan since M3 preview 2; before that they were left out
while multisampling was on, so the High and Ultra presets seemed to turn cel shading off).

**Hand-drawn line work:** every part is its own setting, off when 0. `r_cel_outline` (outer edges) and
`r_cel_creases` (corners where faces meet) set the two line widths; a thick outline with thin corner lines looks
inked. `r_cel_wobble` makes lines waver like a pen stroke. `r_cel_ink` colours them (black, or a dark brown such as
`2a1a10` for a softer look). Corners get their lines from any angle: the test is how the slope of the distance
turns, which a flat surface never does.

![Outlines; plus corner lines; plus wobble; dark brown ink](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_cel_lines_vulkan_outline_corners_wobble_ink.png)

![Cel shading off and on](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_cel_vulkan_off_on.png)

SMAA smooths the outlines on both renderers: they're drawn into the view before SMAA runs (on OpenGL 3 since 2026-12-04; before that they were drawn on top, jagged).

![OpenGL 3, SMAA on: outlines before the fix (left, jagged), after (middle), and at render scale 2 (right, same width)](images/m35_cel_gl3_smaa.png)

## Speed on big maps

Vulkan keeps the whole world on the GPU from M3 and only sends what to draw each frame. Call of the
Machine's mgu2m1 went from 36 to about 1000 frames a second in `timerefresh`, its worst dips in play from 45 to
400. OpenGL 3 does the same (its gain is smaller, as it already batched its drawing well).

A few more things keep the CPU free, on both renderers unless noted:

- **Models animate on the GPU.** Each model's frames, and the skinning weights of MD5 and IQM models, go to the
  graphics card the first time it's drawn; the card blends the frames or bends the mesh around the bones. In a
  q2arpg crowd the CPU does about a third less work per frame (a quarter on OpenGL 3). `r_gpumodels 0` goes back
  to animating on the CPU; on Vulkan, models casting simple shadows (`r_shadows 1`) always use the CPU.
- **Dynamic lights** (rockets, muzzle flashes, glowing powerups) are worked out per pixel by the shader, which also
  decides which walls they reach, so a lit wall stays on the GPU.
- **Flickering and pulsing lights** (Vulkan): a wall's light map is rebuilt only when one of its lights changes
  (ten times a second at most), not every frame.

## The threaded renderer

From M3 the renderer is split the way Doom 3 BFG does it:

- **The main thread** runs the game, the client and the **frontend**: for each view it works out what to draw
  (the world's visible surfaces, the entities in view), with entity culling spread over every core.
- **The render thread** draws the frame before with the graphics API (Vulkan or OpenGL 3) and shows it.

So the two overlap: one frame more latency, more frames per second. `r_threaded 0` (or Anti-Lag 2, which paces
frames itself) draws on the main thread. Pictures are the same either way; the automated checks compare them
pixel for pixel. A thread sanitizer run (demos, menus, video restarts, threading switched off and on, a live
fight, both renderers) found two small races, both fixed; nothing else in the engine.

`r_framestats 1` prints, every 2 seconds, where a frame's time goes: the scene copy, the frontend and the drawing
of each view, how long the render thread plays and presents a frame, and how long the main thread waited for it.

**Frame times against M0** (the timedemos at 1280x720, vertical sync off, average per frame, the same settings
for every build):

| | M0 | M3 |
|---|---|---|
| classic data, OpenGL 3 | 0.30 ms (3300 fps) | 0.19 ms (5200 fps) |
| classic data, Vulkan | 0.61 ms (1650 fps) | 0.23 ms (4300 fps) |
| re-release data, OpenGL 3 | 0.73-0.78 ms | 0.46-0.52 ms |
| re-release data, Vulkan | 1.2-1.4 ms | 0.26 ms |

The slowest frames (p99) fell as much or more. On OpenGL 3 the re-release monsters (MD5 models) used to make
the driver wait for the GPU once per model; each one now gets a fresh buffer for its bones. The stress map's
numbers are in [[Maps Models and Limits]].

Every cvar is in [[Console Variables]] (Video, and the Vulkan section).

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M1: Dynamic lights 32 vs 128](images/m1_dlights_32_vs_128.png)

![M1: Dynamic lights renderers](images/m1_dlights_renderers.png)

![M2: Perf overlay](images/m2_perf_overlay.png)

![M3: Anisotropic 0 4 16](images/m3_anisotropic_0_4_16.png)

![M3: Cel OpenGL 3 off on scaled](images/m3_cel_gl3_off_on_scaled.png)

![M3: Cel lines OpenGL 3 outline corners wobble ink](images/m3_cel_lines_gl3_outline_corners_wobble_ink.png)

![M3: Flare blend after](images/m3_flare_blend_after.png)

![M3: Flare blend before](images/m3_flare_blend_before.png)

![M3: Flare outline A/B](images/m3_flare_outline_ab.png)

![M3: FSR 1 OpenGL 3 grid](images/m3_fsr1_gl3_grid.png)

![M3: OpenGL 3 static world main vs branch](images/m3_gl3_static_world_main_vs_branch.png)

![M3: Gpumodels A/B](images/m3_gpumodels_ab.png)

![M3: Render thread A/B](images/m3_rthread_ab.png)

![M3: SMAA OpenGL 3 off on](images/m3_smaa_gl3_off_on.png)

![M3: Software renderer mgu3m3](images/m3_soft_mgu3m3.png)

![M3: Vulkan static world Vulkan vs OpenGL 3](images/m3_vulkan_static_world_vk_vs_gl3.png)
