# Console variables

Every console variable (cvar) in OpenTech2: the stock Quake II ones, the ones Yamagi Quake II added, and OpenTech2's own (marked **new**). There are about 480 of them.

## How cvars work

A cvar is a named setting. Type its name in the console to see its value, or set it:

```
fov              // prints "fov" is "90"
fov 100          // sets it
set fov 100      // the same
seta fov 100     // sets it and makes sure it's saved
```

You can also set them on the command line with `+set`: `./OpenTech2 +set sv_tickrate 10 +map base1`. Values with spaces need quotes, and on a command line the quotes need protecting: `+set sv_maplist '"q2dm1 q2dm2"'`.

`reset <cvar>` puts one back to its default and `resetall` puts them all back. `cvarlist` lists them.

**Flags** in the tables below:

| Flag | Meaning |
|---|---|
| A | archived: saved in `config.cfg` when you quit |
| L | latched: a change only takes effect on the next map (or the next game, for the game's own settings) |
| S | serverinfo: shown to anyone who asks the server for its info |
| U | userinfo: sent to the server as part of your player info |
| N | can't be set in the console (command line only, or set by the engine) |

Where a default says *shipped*, it's the value from `baseq2/op2.cfg`, the config the builds ship, which runs after the engine sets its own defaults.

## Command-line arguments

These aren't cvars. They're given with a `-`, only at startup.

| Argument | What it does |
|---|---|
| `-datadir <folder>` | where the game data is: the folder that holds `baseq2/`. Without it, the folder the executable is in |
| `-cfgdir <name>` | the name (not the path) of the folder for configs and saves inside your home |
| `-portable` | keep configs, saves and everything else next to the executable instead of in your user folder |

## OpenTech2's own settings

### HUD and view

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `cl_healthbars` | `0` | A | **new** Health bars over monsters. `0` off, `1` only hurt monsters, `2` every monster. See [[Health Bars]]. |
| `cl_hud_safezone` | `0.02` | A | **new** Share of the screen kept clear at its edges for the re-release style HUD (`0.02` = 2%). Keeps things like the coop lives counter on screen. |
| `cl_perf` | `0` | A | **new** `1` shows the performance overlay in the top left: frame rate and frame times, server and game time per tick, client and render time, how many entities, lights and particles were drawn, game and system CPU load, every core's load and the busiest threads. On Linux with an AMD card it also shows GPU load, video memory, temperatures, clocks, power and fan speed. Values are averaged over half a second. |
| `cl_wheel_deadzone` | `0.25` | A | **new** How far the mouse or stick has to move from the middle of a weapon or powerup wheel before it points at an item. |
| `cl_wheel_slowtime` | `0.1` | A | **new** How fast the game runs while a wheel is open, single player only. `0.1` is a tenth of normal speed. Your mouse and the drawing keep their normal speed. |
| `cl_smoothmovers` | `1` | A | **new** At tick rates above 10, monsters and your gun still change their animation every 0.1 s. This spreads each change out so they move smoothly every frame. `0` shows the raw steps. |
| `cl_predict_movers` | `1` | | **new** Your client predicts lifts and moving platforms too, so standing on a lift doesn't jitter. |
| `cl_showanimevents` | `0` | | **new** Prints every animation frame event as it fires: entity, frame and what it did. For checking `.anim` files. See [[Animation]]. |
| `cl_shownav` | `0` | | **new** Draws the monster navigation mesh in single player. `1` the small mesh, `2` the medium one, `3` the large one. See [[Monster Navigation]]. |
| `cl_cgame` | `""` | | **new** Load the client game (HUD) from this file instead of the game folder's library. For testing. |
| `cl_cgame_entities` | `1` | | **new** `1`: the game library draws entities and your gun ([[Effects Library]]). `0`: the engine draws them, for comparing. |

### Console and menus

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `con_style` | `1` | A | **new** `1` the modern console: a dark see-through panel with an accent line. `0` the classic console picture. |
| `con_alpha` | `0.82` | A | **new** How solid the modern console is, from `0` (invisible) to `1` (solid). |
| `con_textscale` | `0.8` | A | **new** Console text size, compared with the menus. |
| `r_ttffont` | `Hack-Regular` | A | **new** The first font for all text (console, HUD, menus), from `fonts/` in any game folder (`.ttf` or `.otf`). Text is drawn at its on-screen size, so it's sharp at any scale. `""` uses the old bitmap font (ASCII only). If the font isn't found, Hack is used. See [[Text and Languages]]. |
| `r_ttffont_fallback` | `NotoSans-Bold;NotoSansJP-Regular;NotoSansKR-Regular` | A | **new** Fonts, separated by `;`, that draw the characters the first font lacks, in order. The defaults come with the re-release data (Japanese, Korean, many symbols). Takes effect on `vid_restart`. |
| `ui_menustyle` | `-1` | A | **new** Menu look. `-1` follows the data (re-release look on re-release data, classic on classic), `0` classic, `1` re-release. See [[Data Menus]]. |

### Server and network

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `sv_tickrate` | `60` | L S | **new** Server frames per second. `10` is stock Quake II timing. Set it before starting a map. Old game libraries always run at 10. See [[Tick Rate]]. |
| `sv_netstats` | `0` | | **new** `1` prints each client's traffic once a second: bytes and packets each way, frames held back by the rate limit, messages split and the largest one. |
| `net_fragmentloss` | `0` | | **new** For testing: throws away this percent of outgoing packet pieces, to see how a bad connection behaves. |
| `sv_rr_msglog` | `0` | | **new** `1` logs every message a re-release game library sends. |
| `sv_rr_pathlog` | `0` | | **new** `1` logs every path a re-release game asks for and the answer. |
| `fs_mods` | `""` | L S | **new** A stack of mod folders loaded between `baseq2` and `game`, lowest first: `hires,mymod`. See [[Mod Folders and Definitions]]. |

### Our game

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `g_physics` | `1` | A | **new** Gibs and debris are rigid bodies that tumble, bounce, settle and get pushed around. `0` gives the stock gibs. See [[Physics]]. |
| `g_physics_push` | `1` | A | **new** How hard shots and blasts throw gibs, debris and props: `0.5` half as hard, `2` twice. A blast pushes 4 units a second per point of damage at its middle (a rocket: 480), at most 600. |
| `g_monster_nav` | `1` | | **new** Monsters find their way with the navigation mesh. `0` stock chasing only. `2` also logs lift rides, drops, jumps, climbs and teleports. `3` also draws each monster's path (single player). |
| `g_classic_balance` | `0` | A | **new** `1` uses the 1997 damage and health numbers instead of the re-release's (railgun 150 instead of 125, and so on). Health changes take effect on the next map. |
| `g_skip_cameras` | `0` | A | **new** `1` lets you skip every camera scene with any button, not only the ones the map marks as skippable. |
| `g_coop_squad_respawn` | `1` | L | **new** Coop: when you die you come back 3 s later next to a teammate who isn't fighting, instead of at the start. |
| `g_coop_enable_lives` | `0` | L | **new** Coop: each death costs a life. Out of lives, you watch until the next level. Everyone dead restarts the level. |
| `g_coop_num_lives` | `2` | L | **new** Coop: lives per player. A new level gives one back; the end of a unit gives them all back. |
| `g_damagelog` | `0` | | **new** `1` prints every hit, every monster dodge and every monster shot. For testing. |
| `g_monster_freeze` | `0` | | **new** `1` makes monsters stand still. They still take damage. For testing. |

### Editor

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `editor_watch` | `1` | A | **new** The [[TrenchBroom Loop]]: saving the level's `.map` compiles it and reloads the level. `0` stops watching the file (`editor_compile` still works). |
| `editor_tools` | (empty) | A | **new** The folder holding ericw-tools (`qbsp`, `vis`, `light`) for the [[TrenchBroom Loop]]. Empty: an `ericw-tools` folder next to the game, or the source tree's `build/tools/ericw-tools`. |

## General

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `developer` | `0` | | `1` prints extra messages for developers, and allows a few testing commands (`presskey`, `crashtest`, `menu_pointer`). |
| `modder` | `0` | | `1` prints the warnings mod makers want without all of `developer`'s noise. |
| `logfile` | `1` | A | Writes the console to `qconsole.log` in the game folder. `0` off, `1` written in chunks, `2` written right away, `3` appended to the old log. |
| `colorterminal` | `1` | A | Color the text the game prints to a terminal. |
| `timescale` | `1` | | Speeds up or slows down the game: `0.5` is half speed. Needs `cheats` in multiplayer. |
| `fixedtime` | `0` | | **changed** Each frame moves the clock on by exactly this many microseconds, however long it really took. `16667` = one 60 Hz tick per frame. Used by the automated checks so everything lines up tick for tick. |
| `busywait` | `1` | A | The last moment before a frame (shorter than a sleep can be trusted to land, learned as the game runs): `1` spins the CPU for it, which is exact; `0` sleeps instead, kinder to the CPU but less exact, especially on Windows. Further from a frame the pacer always sleeps. |
| `cl_async` | `1` | A | `1` draws frames separately from the game's network frames, so you can draw at any frame rate without the movement bugs high frame rates used to cause. `0` runs everything in lockstep like the 1997 game. |
| `cl_maxfps` | `-1` | A | How often the client sends and handles network frames when `cl_async` is on. `-1` picks a good rate to go with `vid_maxfps`. Values between 45 and 90 work best. |
| `vid_maxfps` | `0` | A | The highest frame rate drawn. `0` (the default from M3) is automatic: the display's refresh rate with vsync, a few frames under it with `vid_vrr 1`, else 300. Before M3 the default was 300. Between 0 and 1 counts as 1; below 0 is automatic. |
| `vid_vrr` | `0` | A | **new in M3** `1`: your display is FreeSync or G-Sync. With `vid_maxfps 0` the game then stays a few frames under the refresh rate, so every frame lands in the variable refresh range. |
| `vid_maxfps_background` | `30` | A | **new in M3** The highest frame rate while the game window isn't in front. `0` no limit. |
| `timedemo` | `0` | | `1` plays demos as fast as possible and prints the frame rate and frame times (average, median, 95th and 99th percentile, worst). |
| `host_speeds` | `0` | | `1` prints how long each part of a frame took, in milliseconds. |
| `log_stats` | `0` | | `1` writes frame stats to `stats.log`. |
| `showtrace` | `0` | | `1` prints how many collision traces the server ran each frame. |
| `version` | (build) | S N | The engine's version. |
| `dedicated` | `0` | N | `1` when running as a dedicated server. |
| `basedir` | `.` | N | The folder the data is read from (set by `-datadir`). |
| `cddir` | `""` | N | An old second data folder (the CD). |
| `game` | `""` | L S | The mod folder in use. Empty means `baseq2`. |
| `fs_debug` | `0` | | `1` prints every file the game looks for and where it found it. |
| `language` | `english` | A | Language for re-release texts (`localization/loc_<language>.txt`): english, french, german, italian, russian, spanish with the re-release data. **Options → language** sets it and switches at once; from the console, follow it with `menu_language`. See [[Text and Languages]]. |
| `maptype` | `0` | A | Kept from upstream for reading surface flags; OpenTech2 only loads Quake II and Quake III maps, so leave it at `0`. |
| `map_noareas` | `0` | | `1` ignores a map's areas, so doors no longer block what you can see. For checking maps. |
| `paused` | `0` | | Whether the game is paused (set by `pause`). |
| `cl_loadpaused` | `1` | A | Pause while a single player save loads, so nothing can hurt you before you see the level. `2` stays paused after loading. `0` never pauses (1997 behaviour). OpenTech2 pauses the server before the level runs at all. |
| `cl_unpaused_scvis` | `1` | A | Unpause when the window becomes visible again. |

## You, the player

These are sent to the server as your player info.

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `name` | `unnamed` | U A | Your name. |
| `skin` | `male/grunt` | U A | Your model and skin, as `model/skin`. |
| `gender` | `male` | U A | Used for death messages ("he" / "she" / "it"). |
| `gender_auto` | `1` | A | Set `gender` from your model automatically. |
| `hand` | `0` | U A | Which hand holds the gun: `0` right, `1` left, `2` centered (gun hidden). |
| `fov` | `90` | U A | Field of view in degrees. |
| `rate` | `50000` | U A | **changed** The most bytes per second you want from the server (was 8000). The server allows up to 100000. |
| `spectator` | `0` | U | `1` joins as a spectator. |
| `password` | `""` | U | The password for a server that needs one. |
| `windowed_mouse` | `1` | U A | Kept for old configs. |
| `cl_vwep` | `1` | A | Show the weapon other players hold. |
| `cl_noskins` | `0` | | `1` shows everyone with the default skin. |

## Moving and the mouse

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `cl_run` | `0` (shipped `1`) | A | Run by default. `+speed` then walks. |
| `cl_forwardspeed` | `200` | | Forward and back speed when walking. |
| `cl_sidespeed` | `200` | | Sideways speed when walking. |
| `cl_upspeed` | `200` | | Swimming and flying up and down speed. |
| `cl_yawspeed` | `140` | | How fast the turn keys turn you, in degrees per second. |
| `cl_pitchspeed` | `150` | | How fast the look keys look up and down. |
| `cl_anglespeedkey` | `1.5` | | How much faster the turn keys turn while running. |
| `cl_centertime` | `180` | A | How long `centerview` takes, in milliseconds. `0` is instant. |
| `sensitivity` | `3` | A | Mouse sensitivity. |
| `m_pitch` | `0.022` | A | Mouse up/down speed. Make it negative to invert the mouse. |
| `m_yaw` | `0.022` | A | Mouse left/right speed. |
| `m_forward` | `1` | A | Mouse forward/back speed when the mouse moves you (`+strafe` or mouse look off). |
| `m_side` | `0.8` | A | Mouse sideways speed in that case. |
| `m_up` | `1` | A | Mouse up/down speed for swimming in that case. |
| `m_filter` | `0` | A | `1` averages the mouse over two frames for smoother but slower response. |
| `freelook` | `1` | A | Mouse look: the mouse looks up and down. |
| `lookstrafe` | `0` | A | With mouse look off, the mouse steps sideways instead of turning. |
| `exponential_speedup` | `0` | A | `1` makes fast mouse moves turn more than slow ones (mouse acceleration). |
| `in_grab` | `2` | A | When the window holds on to the mouse: `0` never, `1` always, `2` while playing (not in menus, the console or videos). |

## Gamepad and gyro

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `in_initjoy` | `1` | N | Which gamepad to use, from `1`. `0` turns gamepads off. Command line only. |
| `joy_layout` | `0` | A | Stick layout: `0` left moves, right aims. `1` southpaw (swapped). `2` legacy (left moves and turns, right strafes and looks). `3` legacy southpaw. `4` flick stick (right stick turns you to where it points, gyro aims up and down). `5` flick stick southpaw. |
| `joy_sensitivity` | `3` | A | Simple overall stick sensitivity. Changing it sets the advanced speeds below. |
| `joy_advanced` | `0` | A | `1` shows the advanced speed settings in the menu. |
| `joy_yawspeed` | `160` | A | Turning speed, degrees per second. |
| `joy_pitchspeed` | `120` | A | Looking up and down speed. |
| `joy_extra_yawspeed` | `220` | A | Extra turning speed with the stick pushed all the way. |
| `joy_extra_pitchspeed` | `0` | A | The same for looking up and down. |
| `joy_ramp_time` | `0.35` | A | Seconds before the extra speed fully kicks in. |
| `joy_forwardsensitivity` | `1.0` | A | Forward/back movement strength. |
| `joy_sidesensitivity` | `1.0` | A | Sideways movement strength. |
| `joy_left_deadzone`, `joy_right_deadzone` | `0.16` | A | How far a stick must move before it counts (16% of its travel). |
| `joy_left_snapaxis`, `joy_right_snapaxis` | `0.15` | A | Helps you move in straight lines: near an axis, the stick snaps to it. |
| `joy_left_expo`, `joy_right_expo` | `2.0` | A | Response curve. `1` is linear; higher makes small moves finer. |
| `joy_outer_threshold` | `0.02` | A | The outer edge of the stick that counts as "all the way" (the last 2%). |
| `joy_trigger` | `0.2` | A | How far a trigger must be pressed to count (20%). |
| `joy_flick_threshold` | `0.65` | A | Flick stick: how far from the middle the stick must go to flick. |
| `joy_flick_smoothed` | `16` | A | Flick stick: turns smaller than this (degrees per frame) are smoothed. |
| `joy_labels` | `-1` | A | Button names in menus: `-1` detect, `0` SDL (compass points), `1` Xbox, `2` PlayStation, `3` Switch. |
| `joy_confirm` | `-1` | A | Which button confirms in menus: `-1` detect, `0` bottom button confirms, `1` right button confirms (Japanese style). |
| `joy_haptic_magnitude` | `0.0` | A | Strength of haptic feedback. `0` off; try up to `2.0`. |
| `joy_haptic_filter` | (a list) | A | Which sounds make haptic feedback, by file name. `*` matches anything, `!` at the start excludes a name. |
| `joy_haptic_distance` | `100.0` | A | How far away a sound can be and still make feedback. |
| `s_feedback_kind` | `0` | A | Kind of feedback: `0` rumble, `1` haptic. |
| `gyro_mode` | `2` | A | Gyro aiming: `0` off, `1` off but on while `+gyroaction` is held, `2` on but off while it's held, `3` always on. |
| `gyro_space` | `1` | A | How the controller's motion turns into turning: `0` local, `1` player space, `2` world space. |
| `gyro_local_roll` | `1` | A | In local space, whether tilting the controller turns you: `0` no, `1` yes, `2` inverted. |
| `gyro_yawsensitivity` | `2.5` | A | Turning speed. `1` means one full turn of the controller turns you 360°. |
| `gyro_pitchsensitivity` | `2.5` | A | Looking up and down speed. |
| `gyro_tightening` | `3.5` | A | Below this speed (degrees per second) gyro input is reduced, to steady your aim. |
| `gyro_smoothing` | `2.5` | A | Below this speed gyro input is averaged, to remove jitter. |
| `gyro_smoothing_window` | `0.125` | A | How long that averaging looks back, in seconds. |
| `gyro_acceleration` | `0` | A | `1` makes fast controller turns count for more. |
| `gyro_accel_multiplier` | `2.0` | A | How much more. |
| `gyro_accel_lower_thresh` | `0` | A | Speed where acceleration starts. |
| `gyro_accel_upper_thresh` | `75` | A | Speed where it's at full strength. |
| `gyro_calibration_a`, `_x`, `_y`, `_z` | `0` | A | The controller's resting offsets. Set them with Calibrate in the gyro menu; if your view drifts while the controller lies still, they're wrong. |

## Screen, HUD and console

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `viewsize` | `100` | A | Size of the 3D view in percent (`sizeup` / `sizedown`). |
| `r_hudscale` | `-1` | A | HUD size. `-1` picks one for your resolution, `1` is unscaled, `2` twice as big. |
| `r_consolescale` | `-1` | A | Console size, the same way. |
| `r_menuscale` | `-1` | A | Menu size, the same way. |
| `crosshair` | `0` (shipped `1`) | A | Which crosshair. `0` none. |
| `crosshair_scale` | `-1` | A | Crosshair size. `-1` picks one for your resolution. |
| `crosshair_color_r`, `_g`, `_b` | `1` | A | Crosshair color, each from `0` to `1`. |
| `crosshair_3d` | `0` | A | `1` draws a 3D crosshair model (`models/crosshair/tris.md2`, which you supply) on whatever you're aiming at. |
| `crosshair_3d_glow` | `0` | A | `1` puts a small colored light on whatever you're aiming at. |
| `crosshair_3d_glow_r`, `_g`, `_b` | `5`, `1`, `4` | A | The glow's color. |
| `cl_showfps` | `0` | A | Show the frame rate. `2` and `3` show more. |
| `cl_showspeed` | `0` | A | Show your speed in units per second: `1` top right, `2` only horizontal speed under the crosshair. |
| `cl_stats` | `0` | | `1` prints how many entities, lights and particles were drawn. |
| `scr_centertime` | `2.5` | | How long center messages stay, in seconds, for the built-in HUD. The re-release HUD uses its own (5 s). |
| `scr_conspeed` | `3` | | How fast the console slides open. |
| `scr_showpause` | `1` | | Show the pause picture. |
| `scr_showturtle` | `0` | | Show a turtle when the frame rate drops very low. |
| `scr_drawall` | `0` | | Redraw the whole screen every frame (software renderer). |
| `con_notifytime` | `3` | | How long the built-in console's notify lines stay, in seconds. |
| `netgraph` | `0` | | `1` draws a graph of network traffic and dropped packets. |
| `timegraph`, `debuggraph` | `0` | | Draw frame time / debug graphs. |
| `graphheight`, `graphscale`, `graphshift` | `32`, `1`, `0` | | Size, scale and offset of those graphs. |
| `cin_force43` | `1` | A | Show videos at 4:3 whatever your screen's shape. |
| `cl_splash` | `1` | A | **new** Show the OpenTech2 logo splash on a plain start (about 3 s, any key skips it). `0` turns it off. |
| `cl_skipHud` | `0` | A | `1` hides the HUD (re-release HUD). |
| `cl_notifytime` | `5` | A | How long kill feed and chat lines stay, in seconds (re-release HUD). |
| `scr_maxlines` | `4` | A | How many kill feed and chat lines show at once (re-release HUD). |
| `scr_usekfont` | `1` | | Use the TrueType font for HUD text (re-release HUD). |
| `scr_printspeed` | `0.04` | | How fast typed-out messages (mission objectives) type, in seconds per letter. |
| `ui_acc_contrast` | `0` | | `1` puts a dark box behind HUD text for contrast. |
| `ui_acc_alttypeface` | `0` | | `1` uses an easier-to-read font for HUD text. |
| `cfg_unbindall` | `1` | A | When `config.cfg` is written, start it with `unbindall`, so keys you unbound stay unbound. |

## What you see: effects and the view

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `cl_gun` | `2` | A | Show your gun: `0` never, `1` only when `fov` is 90 or less (1997 behaviour), `2` always. |
| `r_gunfov` | `80` | A | Field of view for drawing your gun, so it doesn't stretch at high `fov`. `-1` uses `fov`. |
| `horplus` | `1` | A | Keep the vertical field of view right on wide screens (Hor+). |
| `cl_kickangles` | `1` | | Your view kicks when you fire or get hit. Needs `cheats` to turn off. |
| `cl_blend` | `1` | | Screen color flashes (damage, pickups, underwater). |
| `cl_lights` | `1` | | Dynamic lights (rockets, muzzle flashes). |
| `cl_particles` | `1` | | Particles. |
| `cl_entities` | `1` | | Draw entities at all. |
| `cl_footsteps` | `1` | | Play footstep sounds. |
| `cl_laseralpha` | `0.3` | | How see-through laser beams are, from `0` invisible to `1` solid. |
| `cl_explosion_fx` | `1` | ✓ | **new in M3** Explosions as a toon fireball (white-hot through yellow and orange to smoke, cooling and breaking apart), bright streaks shooting out, dark debris and hot sparks, and a hard flash. A game can colour them (see [[Game Library Extensions]], `Explosion`). `0` keeps Quake's own (the classic look). |
| `cl_update_check` | `1` | ✓ | **new in M3** A few seconds after start, ask GitHub whether a newer OpenTech2 is out (one request, nothing else sent). When one is, the console says so and the main menu shows **Update available**. The environment variable `OPTECH2_NO_UPDATE_CHECK` turns it off too (the test suite sets it). In Options → game and HUD. |
| `cl_update_previews` | `-1` | ✓ | **new in M3** Count preview releases as updates: `1` yes, `0` only finished milestones, `-1` (the default) as this build: previews for a preview build, not for a full release. In Options → game and HUD ("as this build", yes, no). |
| `cl_update_found`, `cl_update_version` | `0`, `""` | | **new in M3** Read only: whether the update check found a newer release, and its tag. |
| `cl_r1q2_lightstyle` | `1` | A | Rocket light colors as in R1Q2. `0` the 1997 colors. |
| `cl_limitsparksounds` | `0` | A | `1` limits the sounds from shooting power screens and shields to 16, which helps some OpenAL setups that go quiet under too many sounds. |
| `cl_model_preview_start` | `84` | A | Player setup: first animation frame of the model preview (the salute). `-1` no animation. |
| `cl_model_preview_end` | `94` | A | Player setup: last frame of it. |
| `cl_model_mesh_hide` | `0` | A | Player setup: a mesh of the model to hide. `0` shows all. |
| `cl_testblend` | `0` | | Testing: fills the screen with a color. |
| `cl_testparticles` | `0` | | Testing: fills the view with particles. |
| `cl_testentities` | `0` | | Testing: draws 32 player models in front of you. |
| `cl_testlights` | `0` | | Testing: adds this many test lights in front of you (`1` = all of them). |

## Prediction and the connection (client)

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `cl_predict` | `1` | | Predict your own movement so it feels instant. `0` waits for the server. |
| `cl_showmiss` | `0` | | `1` prints when prediction got it wrong. **changed**: `2` prints each axis of the miss. |
| `cl_shownet` | `0` | | Prints incoming messages: `1` sizes, `2` and `3` more detail. |
| `cl_timeout` | `120` | | Seconds without hearing from the server before giving up. |
| `cl_nodelta` | `0` | | `1` asks for full updates every frame instead of changes only (more bandwidth). |
| `showclamp` | `0` | | `1` prints when the client's clock had to be corrected. |
| `showpackets` | `0` | | `1` prints every packet sent and received. |
| `showdrop` | `0` | | `1` prints dropped packets. |
| `net_shownet` | `0` | | Low-level network debugging. |
| `qport` | (random) | N | A number that tells your connection apart from others on the same address. **changed**: mixed with the process id, so two clients started in the same second don't clash. |
| `port` | `27910` | N | The server's UDP port. |
| `clientport` / `ip_clientport` | `27901` / `0` | N | The client's UDP port. |
| `hostport` / `ip_hostport` | `0` | N | The server's port, if set this way. |
| `ip` | `localhost` | N | The address to listen on. |
| `multicast` | `NULL` | N | IPv6 multicast interface. |
| `noudp` | `0` | N | `1` turns off networking. |
| `noipx`, `ipx_hostport`, `ipx_clientport` | `0` | N | Left over from IPX networking, which isn't supported any more. |
| `rcon_password` | `""` | | Password for running commands on a server with `rcon`. |
| `rcon_address` | `""` | | Send `rcon` here instead of to the server you're on. |

## Downloads

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `cl_http_downloads` | `1` | A | Download missing files over HTTP when the server offers it. |
| `cl_http_filelists` | `1` | | Use the server's file lists, which name extra files to fetch. |
| `cl_http_max_connections` | `4` | | Downloads at once. |
| `cl_http_verifypeer` | `1` | A | Check HTTPS certificates. |
| `cl_http_proxy` | `""` | A | A proxy for downloads. |
| `cl_http_show_dw_progress` | `0` | | Show a progress bar. |
| `cl_http_bw_limit_rate` | `0` | | Give up on downloads slower than this many bytes a second... |
| `cl_http_bw_limit_tmout` | `0` | | ...for this many seconds. |
| `cl_libcurl` | (system name) | A | The curl library to load. |
| `cl_nodownload_list` | `""` | A | Never download files with any of these words in their name. Libraries (`.dll`, `.so`, `.dylib`) and paths with `..` or `:` are always refused. |
| `allow_download` | `1` | A | (server) Let clients download files at all. |
| `allow_download_players` | `0` | A | (server) ...player models and skins. |
| `allow_download_models` | `1` | A | (server) ...models. |
| `allow_download_sounds` | `1` | A | (server) ...sounds. |
| `allow_download_maps` | `1` | A | (server) ...maps. |
| `sv_downloadserver` | `""` | | (server) An HTTP address clients download from instead. |

OpenTech2 never downloads from a server running in the same game (it has the same files), and doesn't download pictures it already has as png, tga or jpg.

## Video

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `vid_renderer` | `vk` | A | Which renderer: `vk` Vulkan (if it can't start, OpenGL 3, then software), `gl3` OpenGL 3.2, `soft` software (only for tests since M3). The old `gl4`, `gles3` and `gl1` renderers were removed in M3: a setting naming one starts OpenGL 3. Needs `vid_restart`. |
| `vid_fullscreen` | `2` | A | `0` window, `1` real fullscreen (changes the display mode; "exclusive" in the menu), `2` borderless fullscreen window (the default from M3). |
| `r_mode` | `-2` | A | Resolution. `-1` uses `r_customwidth` and `r_customheight`, `-2` your desktop's size. See the list below. |
| `r_customwidth`, `r_customheight` | `1024`, `768` | A | The resolution for `r_mode -1`. |
| `vid_displayindex` | `0` | A | Which monitor to use. |
| `vid_displayrefreshrate` | `-1` | A | Your monitor's refresh rate. `-1` asks the system. Set it if your driver reports it wrong (59 instead of 59.95). |
| `vid_rate` | `-1` | A | The refresh rate for real fullscreen. `-1` uses the default. |
| `vid_highdpiaware` | `1` | A | `1` renders at your display's real resolution when it's scaled (Wayland). `0` lets the desktop scale the window, which can blur. |
| `vid_pauseonfocuslost` | `0` | U A | When the window loses focus: `0` pause, `1` keep running, `2` pause and unpause when it's back. |
| `vid_gamma` | `1.0` | A | Brightness. Higher is brighter. |
| `r_vsync` | `1` | A | Waiting for the monitor between frames. `0` off (no waiting, may tear; Vulkan uses immediate mode), `1` on, `2` adaptive (tears only when a frame is late), `3` mailbox (Vulkan: no tearing and no frame cap; plain vsync on OpenGL 3). On by default from M3. |
| `r_renderscale` | `1` | A | **new in M3** Draws the 3D view at this fraction of its size (0.25 to 1) and scales it up: faster on slower GPUs. The HUD and menus stay sharp. **New in M3.5**: up to 2, drawn bigger and averaged down (supersampling; not with FSR 3). |
| `r_upscaler` | `1` | A | **new in M3** How a smaller view is scaled up: `2` AMD FSR 3 (Vulkan, **new in M3.5**: rebuilds detail from the frames before, also anti-aliases at render scale 1; OpenGL 3 uses FSR 1 for it), `1` AMD FidelityFX Super Resolution 1 (clean edges), `0` nearest (big square pixels). FSR on OpenGL 3 needs OpenGL 3.3. |
| `r_framegen` | `0` | A | **new in M3.5** Vulkan: AMD FSR 3 frame generation, a made-up frame between each two drawn ones (about twice the images, a little more input lag). Needs `r_upscaler 2`, Vulkan 1.2 and two spare GPU queues. Takes effect on `vid_restart`. `2` shows only the made-up frames (a test view). |
| `r_framegen_available` | | | **new in M3.5** Read only: `1` when this GPU has what frame generation needs (set by the Vulkan renderer at start). |
| `r_sharpen` | `0` | A | **new in M3** AMD contrast adaptive sharpening (FSR 1's RCAS), `0` off to `1` strongest, at any render scale. |
| `r_taa` | `0` | A | **new in M3.5** Vulkan: temporal anti-aliasing. Blends each frame into the ones before (camera shifted by a fraction of a pixel each frame, old frames found again through the motion vectors): smoother edges and less shimmer, a little softer. Works with multisampling on too; SMAA rests while it's on. |
| `r_motionvectors` | `0` | | **new in M3.5** Vulkan: makes motion vectors (how far each pixel moved since the last frame) even when nothing uses them; TAA turns them on by itself. `2` shows them: grey still, red and green moving. Not with multisampling. |
| `r_smaa` | `1` | A | **new in M3** SMAA anti-aliasing: smooths jagged edges on the finished image (after the upscale; on Vulkan the cel outlines too), for much less than multisampling. `0` off. `2` and `3` show its edges and blending weights instead, for debugging. |
| `r_threaded` | `1` | A | **new in M3** The renderer draws on its own thread: the game builds the next frame while the one before is drawn and shown (one frame more latency, more frames per second). `0` draws on the main thread, as before. The software renderer, and Vulkan with `vk_antilag 1`, always draw on the main thread. |
| `r_syncdebug` | `0` | | **new in M3** Shows when the game has to wait for the renderer: `1` prints each frame that did, `2` every wait and what caused it. A frame of play should need none. |
| `r_framestats` | `0` | | **new in M3** `1`: every 2 seconds, prints where the time goes: per view the scene copy, the frontend and the drawing; per frame the render thread's play and present time and the main thread's wait. |
| `r_celshading` | `0` | A | **new in M3** `1`: cel shading, a comic book look: dark outlines where the view's depth bends or jumps (models and world edges), models lit in a few flat steps. The outlines work with multisampling too. |
| `r_cel_outline` | `1.5` | A | **new in M3** Cel shading's silhouette (outer edge) width in pixels; `0` none. |
| `r_cel_creases` | `1` | A | **new in M3** Cel shading's corner lines (where walls and faces meet) width in pixels; `0` none. Thinner than the outline looks inked. |
| `r_cel_wobble` | `0` | A | **new in M3** Lines waver like a pen stroke by up to this many pixels; `0` straight. The pattern turns with the view. |
| `r_cel_ink` | `000000` | A | **new in M3** The lines' colour: hex (`2a1a10`, dark brown) or `r g b` from 0 to 1. |
| `g_fx_test` | `""` | | **new in M3** Our game: an effect shader on every live monster, `<effect>,<amount>` (`1` frozen, `2` burning, `3` shock, `4,0.5` half dissolved, `5` hologram, `6` ghost, `7` glow, `8` shield, `9,0.6` shield breaking, `10` paint; `0` none; a third number `1` also shows them through walls, e.g. `7,1,1`). For trying them. See [[Net Fields]]. |
| `r_cel_bands` | `3` | A | **new in M3** How many flat light steps cel shaded models get. |
| `r_anisotropic` | `16` | A | Anisotropic texture filtering: `0` off, `2`, `4`, `8`, `16`. Keeps floors and walls seen at an angle sharp instead of smeared, for almost no cost. `16` by default from M3 (was `0`). |
| `r_msaa_samples` | `4` | A | Anti-aliasing samples: `2`, `4`, `8`, `16`. Only counts your GPU supports are offered (`vid_msaa_max`). |
| `vid_msaa_max` | `-1` | | **new** Set by the renderer: the most anti-aliasing samples your GPU gives. |

`r_mode` values:

| | | | | |
|---|---|---|---|---|
| 0: 320x240 | 7: 960x720 | 14: 1280x720 | 21: 1920x1080 | 28: 3840x1600 |
| 1: 400x300 | 8: 1024x480 | 15: 1280x960 | 22: 1920x1200 | 29: 3840x2160 |
| 2: 512x384 | 9: 1024x640 | 16: 1280x1024 | 23: 2048x1536 | 30: 4096x2160 |
| 3: 640x400 | 10: 1024x768 | 17: 1366x768 | 24: 2560x1080 | 31: 5120x2880 |
| 4: 640x480 | 11: 1152x768 | 18: 1440x900 | 25: 2560x1440 | 32: 1600x900 |
| 5: 800x500 | 12: 1152x864 | 19: 1600x1200 | 26: 2560x1600 | -1: custom |
| 6: 800x600 | 13: 1280x800 | 20: 1680x1050 | 27: 3440x1440 | -2: desktop |

## Renderer (all renderers)

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `r_dynamic` | `1` | A | Dynamic lights light the world. |
| `r_flashblend` | `0` | | Draw dynamic lights as glowing balls instead of lighting the world. |
| `r_bloom` | `0` | A | Bloom glow on bright things (OpenGL 3 only). |
| `r_shadows` | `0` | A | Simple shadows under models. |
| `r_fullbright` | `0` | | `1` draws everything fully lit. Needs `cheats`. |
| `r_lightmap` | `0` | | `1` draws only the lighting, no textures. |
| `r_modulate` | `1` | A | Brightness of the lightmaps. |
| `r_lightlevel` | `0` | | Set by the renderer: how bright the spot you stand on is. |
| `r_polyblend` | `1` | | Screen color flashes. |
| `r_drawentities` | `1` | | Draw entities. |
| `r_drawworld` | `1` | | Draw the world. |
| `r_novis` | `0` | | `1` ignores the map's visibility data (draws everything; slow). |
| `r_lockpvs` | `0` | | `1` freezes what counts as visible where you stand, so you can walk around and see what's culled. |
| `r_cull` | `1` | | Skip drawing what's outside the view. |
| `r_lerpmodels` | `1` | | Smooth model animation between frames. |
| `r_gpumodels` | `1` | A | Animate models on the graphics card (frames and skeletons); 0 does it on the CPU, the old way. Same picture either way. |
| `r_norefresh` | `0` | | `1` stops drawing the 3D view. |
| `r_speeds` | `0` | | `1` prints drawing stats each frame. |
| `r_showtris` | `0` | | `1` outlines every triangle drawn. |
| `r_clear` | `0` | A | Clear the screen before each frame (shows holes in the map as a solid color). |
| `r_farsee` | `0` | L A | `1` draws past the usual 4096 units, out to the whole map. |
| `r_fixsurfsky` | `0` | A | `1` fixes a 1997 bug where sky surfaces used as lights lit nearby models wrong. `0` keeps the look maps were made with. |
| `r_znear` | `4` | A | How close to your eye things still get drawn. Lower stops some guns from clipping, but can cause glitches. |
| `r_zfix` | `0` | | `1` nudges overlapping surfaces apart to stop flickering. |
| `r_retexturing` | `1` | A | Use high-resolution textures when a texture pack is installed. |
| `r_scale8bittextures` | `0` | A | `1` scales up the old 256-color textures (fast). |
| `r_scale32bittextures` | `0` | A | `1` scales up true-color textures with a better filter (slow). |
| `r_skeletalanimation` | `1` | A | Animate models with skeletons when they have them. |
| `r_2D_unfiltered` | `0` | A | `1` keeps the HUD and menus pixel-sharp instead of smoothed. |
| `r_videos_unfiltered` | `0` | A | `1` keeps videos pixel-sharp. |
| `r_lerp_list` | `""` | A | Pictures to smooth even with `r_2D_unfiltered 1`. |
| `r_nolerp_list` | (fonts, crosshairs) | A | Pictures never smoothed. Keep the defaults when adding to it. |
| `r_palettedtextures` | `0` | A | Only the retired GL1 renderer used it (paletted textures, if the driver had them). |
| `r_validation` | `0` | A | `1` checks loaded textures and models more strictly and reports problems. |

## OpenGL (all GL renderers)

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `gl_texturemode` | `GL_LINEAR_MIPMAP_LINEAR` | A | Texture filtering. `GL_NEAREST` pixel-sharp, `GL_LINEAR` smooth, `GL_LINEAR_MIPMAP_LINEAR` smoothest. |
| `gl_version_override` | `0` | A | Debugging: pretend the driver has this OpenGL version (`1` to `4`). |
| `gl_finish` | `0` | A | `1` waits for the GPU after every frame. Lower latency on some drivers, lower frame rate. |
| `gl_drawbuffer` | `GL_BACK` | | Which buffer to draw to. |
| `gl_nobind` | `0` | | Debugging: draw without textures. |
| `gl_showbbox` | `0` | | Draw entities' bounding boxes. |
| `gl_overbrightbits`, `gl_modulate` | `0`, `1` | A | Older names kept for configs. |

### OpenGL 1.4 / ES 1 (`gl1`, `gles1`): retired in M3

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `gl1_intensity` | `2` | A | Color intensity, at least `1`. Needs `vid_restart`. |
| `gl1_minlight` | `0` | A | Lowest light level (`0`-`255`). Raises dark corners. Needs `vid_restart`. |
| `gl1_overbrightbits` | `0` | A | Lighting brightness: `0`, `1`, `2` or `4`. |
| `gl1_multitexture` | `1` | A | Draw textures and light in one pass. Needs `vid_restart`. |
| `gl1_waterwarp` | `1.0` | A | Strength of the underwater wobble. `0` off. |
| `gl1_stencilshadow` | `0` | A | Better shadows with the stencil buffer (with `r_shadows 1`). |
| `gl1_particle_square` | `0` | A | Square particles. |
| `gl1_particle_size` | `40` | A | Particle size. |
| `gl1_particle_min_size`, `gl1_particle_max_size` | `2`, `40` | A | Smallest and largest particle. |
| `gl1_particle_att_a`, `_b`, `_c` | `0.01`, `0`, `0.01` | A | How particles shrink with distance. |
| `gl1_pointparameters` | `1` | A | Draw particles as GL points. |
| `gl1_tilerendering` | `0` | A | Speed-ups for tile-based GPUs (small boards). Can be slower on desktop cards. |
| `gl1_texturealphamode`, `gl1_texturesolidmode` | `default` | A | Texture formats for see-through and solid textures. |
| `gl1_picmip` | `0` | | Lower texture detail: each step halves it. |
| `gl1_round_down` | `1` | | Round texture sizes down instead of up. |
| `gl1_saturatelighting` | `0` | | Clamp lighting to full brightness. |
| `gl1_ztrick` | `0` | | An old depth-buffer trick. Leave off. |
| `gl1_stereo` | `0` | A | 3D modes: `1` quad buffer, `2` anaglyph (colored glasses), `3`-`5` interlaced, `6` side by side. |
| `gl1_stereo_separation` | `-0.4` | A | Distance between the eyes. |
| `gl1_stereo_convergence` | `1` | A | Where the eyes meet. |
| `gl1_stereo_anaglyph_colors` | `rc` | A | Glasses colors: `rc` red/cyan and others. |

### OpenGL 3.2 (`gl3`)

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `gl3_intensity` | `1.5` | A | Brightness of the 3D view. |
| `gl3_intensity_2D` | `1.5` | A | Brightness of the HUD, menus and videos. |
| `gl3_overbrightbits` | `1.3` | A | Lighting brightness. Higher makes shadows less dark. |
| `gl3_colorlight` | `1` | A | Colored lighting. `0` grey only, like the software renderer. |
| `gl3_particle_size` | `40` | A | Particle size. |
| `gl3_particle_fade_factor` | `1.2` | A | How soft particle edges are. Higher is harder; `10` looks like GL1. |
| `gl3_particle_square` | `0` | A | Square particles. |
| `gl3_usefbo` | `1` | A | Draw through a framebuffer, for the underwater wobble. `0` turns it off. |
| `gl3_debugcontext` | `0` | | Debugging: driver warnings and errors in the console. Slow. |
| `gl3_libgl` | `""` | A | The OpenGL library to load. |

### OpenGL 4.6 (`gl4`): retired in M3

The same settings with `gl4_` instead of `gl3_`: `gl4_intensity` (1.5), `gl4_intensity_2D` (1.5), `gl4_overbrightbits` (1.3), `gl4_colorlight` (1), `gl4_particle_size` (40), `gl4_particle_fade_factor` (1.2), `gl4_particle_square` (0), `gl4_usefbo` (1), `gl4_debugcontext` (0), `gl4_libgl` ("").

### Vulkan (`vk`)

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `vk_device` | `-1` | A | Which GPU. `-1` picks the best one. |
| `vk_intensity` | `1.5` | | Color intensity. `1.5` from M3 (was `2`), as bright as OpenGL 3. |
| `vk_overbrightbits` | `1.0` | A | Lighting brightness. |
| `vk_underwater` | `1` | A | The underwater wobble. |
| `vk_postprocess` | `1` | A | Screen effects after drawing (gamma, underwater). |
| `vk_directrender` | `1` | A | Draw straight to the screen when no effect needs a separate pass (never with `r_hdr 1`). |
| `r_viewtarget_test` | `0` |  | **new** Vulkan, a check of offscreen views: `1` draws a second camera (behind and above you) into its own image and shows it in the top right corner. |
| `r_hdr` | `1` | A | **new** Vulkan: draws the world in 16-bit float colour, so light can go past full white before it reaches the screen. Nothing looks different yet; bloom, tonemapping and the M4 lighting build on it. `0` goes back to 8-bit (a little faster on weak cards). Takes a `vid_restart`. |
| `vk_pixel_size` | `1` | A | Draw at a lower resolution and scale up: `2` = half, for a chunky look or speed. |
| `vk_texturemode` | `VK_MIPMAP_LINEAR` | A | Texture filtering. |
| `vk_lmaptexturemode` | `VK_MIPMAP_LINEAR` | A | Lightmap filtering. |
| `vk_mip_nearfilter` | `0` | A | `1` doesn't blend between mipmap levels. |
| `vk_sampleshading` | `1` | A | Better anti-aliasing inside textures, when `r_msaa_samples` is on. |
| `vk_custom_particles` | `1` | A | Round soft particles. |
| `vk_particle_size` | `40` | A | Particle size. |
| `vk_particle_min_size`, `vk_particle_max_size` | `2`, `40` | A | Smallest and largest particle. |
| `vk_particle_att_a`, `_b`, `_c` | `0.01`, `0`, `0.01` | A | How particles shrink with distance. |
| `vk_picmip` | `0` | | Lower texture detail. |
| `vk_finish` | `0` | A | Wait for the GPU after each frame. |
| `vk_antilag` | `0` | A | **new in M3** AMD Anti-Lag 2, where the driver has `VK_AMD_anti_lag` (RADV and AMD's own drivers on RDNA cards): the driver times each frame so input is read as late as possible. `1` on; the renderer then draws on the main thread instead of its own (see `r_threaded`). |
| `vk_molten_fastmath`, `vk_molten_metalbuffer` | `0` | A | macOS (MoltenVK) options. |

Vulkan only uses the first 32 dynamic lights; see [[Known Quirks]].

### Software (`soft`)

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `sw_gunzposition` | `8` | A | Pushes the gun away from your eye, so it looks right with `r_gunfov`. |
| `sw_colorlight` | `0` | A | Experimental colored lighting. |
| `sw_overbrightbits` | `1.0` | A | Lighting brightness. |
| `sw_texture_filtering` | `0` | A | Smooth textures (dithered). |
| `sw_custom_particles` | `0` | A | Particle style: `0` square, `1` and `2` other shapes. |
| `sw_stipplealpha` | `0` | A | Draw see-through surfaces with a dot pattern instead of blending (faster). |
| `sw_waterwarp` | `1` | | The underwater wobble. |
| `sw_partialrefresh` | `0` | A | Only redraw the parts of the screen that changed. |
| `sw_mipcap`, `sw_mipscale` | `0`, `1` | | Texture detail with distance. |
| `sw_surfcacheoverride` | `0` | | Force the surface cache size in bytes. |
| `sw_clearcolor` | `2` | | Color for holes in the map. |
| `sw_drawflat` | `0` | | Draw surfaces as flat colors. |
| `sw_draworder` | `0` | | Debugging the draw order. |
| `sw_polymodelstats` | `0` | | Model drawing stats. |
| `sw_dspeeds` | `0` | | Frame timing stats. |

## Sound and music

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `s_initsound` | `1` | | `0` starts without sound. |
| `s_openal` | `1` | A | Use OpenAL (better positional sound, surround, HRTF). `0` uses SDL's simpler mixer. |
| `s_volume` | `0.7` | A | Sound volume. |
| `s_khz` | `44` | A | Mixing rate: `11`, `22`, `44` or `48`. |
| `sndbits`, `sndchannels` | `16`, `2` | A | SDL backend: sample size and channels. |
| `s_sdldriver` | `auto` | A | SDL audio driver to use. |
| `s_mixahead` | `0.14` | A | SDL backend: how far ahead sound is mixed, in seconds. |
| `s_loadas8bit` | `0` | A | Load sounds as 8-bit to save memory. |
| `s_ambient` | `1` | | Play ambient sounds. |
| `s_underwater` | `1` | A | Muffle sound underwater. |
| `s_underwater_gain_hf` | `0.25` | A | How much underwater muffles the highs (OpenAL). |
| `s_doppler` | `0` | A | Doppler effect (OpenAL). |
| `s_occlusion_strength` | `0` | A | Walls muffle sounds behind them (OpenAL). `0` off. |
| `s_reverb_preset` | `-1` | A | Reverb: `-1` off, `-2` picks one for the room, `0` and up a fixed preset. |
| `s_bsp_soundpos` | `1` | A | Where doors and lifts make their sound: `0` like 1997 (a known bug), `1` the middle of their box, `2` the edge nearest you. |
| `s_ps_sorting` | `1` | A | Order of sounds that start in the same frame: `0` as they arrive, `1` sorted for the mission packs only, `2` always sorted, `3` also keeps silenced muzzle flashes quiet. |
| `s_muteonfocusloss` | `1` | A | Mute when the window loses focus. |
| `cl_audiopaused` | `1` | A | Pause sounds when the game is paused. |
| `s_show` | `0` | | Print the sounds playing. |
| `s_testsound` | `0` | | Play a test tone. |
| `al_driver` | (system) | A | The OpenAL library to load. |
| `al_device` | `""` | A | The OpenAL device. Empty picks the default. |
| `al_hrtf` | `0` | A | 3D sound for headphones (OpenAL Soft). Needs `snd_restart`. |
| `ogg_enable` | `1` | A | Play music from Ogg files. |
| `ogg_volume` | `0.7` | A | Music volume. |
| `ogg_shuffle` | `0` | A | `0` loop the track, `1` play it once, `2` play all in order, `3` shuffle. |
| `ogg_ignoretrack0` | `0` | A | `1` keeps the music on when a map asks to stop it. |
| `ogg_pausewithgame` | `0` | A | Pause the music when the game pauses. |

## Server

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `hostname` | `noname` | S A | The server's name in server lists. |
| `public` | `0` | | `1` tells the master servers about this server. |
| `timeout` | `125` | | Seconds before a silent client is dropped. |
| `zombietime` | `2` | | Seconds a dropped client's slot is held. |
| `sv_enforcetime` | `0` | | Catch clients that run their clock fast (speed cheats). |
| `sv_maplist` | `""` | | Maps to cycle through in deathmatch: `"q2dm1 q2dm2 q2dm3"`. |
| `sv_noreload` | `0` | | `1` doesn't reload the level when going back to it in single player. |
| `sv_entfile` | `1` | A | Read `maps/<map>.ent` files, which replace a map's entities. |
| `cm_quake1maps` | `0` | A | `1` loads Quake 1 maps (BSP 29), played with Quake II's gameplay. Off, they're refused with a message. See [[Quake 1 Maps]]. |
| `sv_airaccelerate` | `0` | | Air control. `0` is stock Quake II; higher lets you steer in the air. |
| `sv_gravity` | `800` | | Gravity. |
| `sv_maxvelocity` | `2000` | | Top speed of anything. |
| `sv_stopspeed` | `100` | | How fast you stop on the ground. |
| `sv_rollspeed`, `sv_rollangle` | `200`, `2` | | How much the view tilts when you strafe. |
| `sv_optimize_sp_loadtime` | `31` | | Faster level loading in single player. Add up: `1` fuller messages, `2` faster sending while loading, `4` no pause between changing and reconnecting, `8` send the HUD once, `16` send entities in spare space. |
| `sv_optimize_mp_loadtime` | `7` | | The same for multiplayer. |
| `singleplayer` | `0` | S L | Dedicated server: `1` runs a single player game. |
| `protocol` | (newest) | | The network protocol the server speaks. See [[Networking]]. |

## Game rules

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `deathmatch` | `0` | L | `1` deathmatch. |
| `coop` | `0` | L | `1` cooperative. |
| `skill` | `1` | L | `0` easy, `1` medium, `2` hard, `3` nightmare. |
| `maxclients` | `1` | S L | Most players. Single player is 1; `map` in multiplayer often wants more. |
| `maxspectators` | `4` | S | Most spectators. |
| `maxentities` | `8192` | L | **changed** Most entities in a level (was 1024). |
| `cheats` | `0` | S L | Allow cheat commands in multiplayer. |
| `dmflags` | `0` | S | Deathmatch options, as bits added together. See below. |
| `fraglimit` | `0` | S | Frags to win. `0` no limit. |
| `timelimit` | `0` | S | Minutes per match. `0` no limit. |
| `capturelimit` | `0` | S | Captures to win (CTF). |
| `gamerules` | `0` | L | Ground Zero modes: `0` normal deathmatch, `1` tag, `2` deathball. |
| `instantweap` | `0` | S | Switch weapons instantly. |
| `g_select_empty` | `0` | A | Let you switch to weapons with no ammo. |
| `needpass` | `0` | S | Set by the server: whether it needs a password. |
| `spectator_password` | `""` | U | Password to watch. |
| `filterban` | `1` | | `1` the `addip` list bans addresses, `0` it's an allow list. |
| `flood_msgs` | `4` | | Chat flood protection: this many messages... |
| `flood_persecond` | `4` | | ...in this many seconds... |
| `flood_waitdelay` | `10` | | ...mutes the player for this many seconds. |
| `gamename` | (game) | S L | The game library's name. |
| `gamedate` | (build date) | S L | When the game library was built. |

### `dmflags` bits

Add up the numbers you want: `dmflags 1040` = 1024 + 16 (force respawn, instant items).

| Number | Option |
|---|---|
| 1 | no health |
| 2 | no items |
| 4 | weapons stay |
| 8 | no falling damage |
| 16 | instant items |
| 32 | same map (don't change level) |
| 64 | teams by skin |
| 128 | teams by model |
| 256 | no friendly fire |
| 512 | spawn farthest from others |
| 1024 | force respawn |
| 2048 | no armor |
| 4096 | allow exit |
| 8192 | infinite ammo |
| 16384 | drop quad damage when killed |
| 32768 | fixed field of view |
| 65536 | drop dual-fire damage (Reckoning) |
| 131072 | no prox mines (Ground Zero); force team join (CTF) |
| 262144 | no stacking double damage (Ground Zero); armor protects teammates (CTF) |
| 524288 | no nukes (Ground Zero); no techs (CTF) |
| 1048576 | no spheres (Ground Zero) |

### Gameplay options

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `aimfix` | `0` | A | `1` shots go exactly where the crosshair is. `0` keeps the 1997 slight drift. |
| `g_footsteps` | `1` | A | Your footsteps: `0` never, `1` when running (1997), `2` whenever on the ground, `3` always. |
| `g_monsterfootsteps` | `0` | A | Monster footsteps (needs extra sound files). |
| `g_machinegun_norecoil` | `0` | A | `1` no machine gun climb in single player. |
| `g_quick_weap` | `1` | A | Tap next/previous weapon quickly to skip weapons. |
| `g_swap_speed` | `1` | A | Weapon switch speed: `2` twice as fast, up to `8`. |
| `g_itemsbobeffect` | `0` | A | Items bob up and down, like the re-release. |
| `g_thirdperson` | `0` | A | Third-person camera. |
| `g_start_items` | `""` | | Items everyone starts with. |
| `g_fix_triggered` | `0` | | Spawn monsters that wait for a trigger nothing fires (a few mission pack maps). |
| `g_commanderbody_nogod` | `0` | A | The Tank Commander's body (base1) can be destroyed. |
| `g_disruptor` | `0` | | Allow the Disruptor, Ground Zero's cut weapon. |
| `g_showlogic` | `0` | | Print map logic as it fires (triggers, targets). |
| `g_athena_auto_save_min_time` | `60` | N | Seconds between autosaves from `target_autosave` (re-release maps). |
| `ai_model_scale` | `0` | | Draw every monster this much bigger or smaller. `0` normal. |
| `huntercam` | `1` | S L | Ground Zero's hunter sphere shows its view. |
| `strong_mines` | `0` | | Ground Zero: prox mines take more damage to destroy. |
| `randomrespawn` | `0` | | Ground Zero: items respawn as a random other item. |
| `gun_x`, `gun_y`, `gun_z` | `0` | | Move your gun on screen. |
| `run_pitch`, `run_roll` | `0.002`, `0.005` | | How much running tilts your view. |
| `bob_up`, `bob_pitch`, `bob_roll` | `0.005`, `0.002`, `0.002` | | How much walking bobs your view. |

### Coop

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `coop_pickup_weapons` | `1` | A | A weapon can be picked up again by a player who doesn't have it yet, so everyone gets its ammo. |
| `coop_elevator_delay` | `1.0` | A | Seconds a lift waits before moving, so everyone can get on. |
| `coop_baseq2` | `0` | L | Ground Zero only: read map spawn flags the 1997 way, so normal Quake II maps work in Ground Zero coop. |

### Capture the Flag

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `ctf` | `0` | S | `1` Capture the Flag. |
| `ctf_forcejoin` | `""` | | Put new players on this team. |
| `competition` | `0` | S | Match mode, `1` or higher. Below `3` players can start matches by voting; `3` leaves it to an admin. |
| `matchlock` | `1` | S | Lock teams once a match starts. |
| `matchtime` | `20` | S | Match length in minutes. |
| `matchsetuptime` | `10` | | Minutes to set up a match. |
| `matchstarttime` | `20` | | Countdown seconds. |
| `electpercentage` | `66` | | Percent of votes needed. |
| `admin_password` | `""` | | Password for `admin`. |
| `allow_admin` | `1` | | Allow `admin`. |
| `warp_list` | `q2ctf1 ... q2ctf5` | | Maps `warp` can vote for. |
| `warn_unbalanced` | `1` | | Warn when teams are uneven. |

### Deathball and bots

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `goallimit` | `0` | | Deathball: goals to win. |
| `dball_team1_skin`, `dball_team2_skin` | `male/ctf_r`, `male/ctf_b` | | Deathball team skins. |
| `bot_showpath` | `0` | S | Draw the bots' paths. |
| `bot_showcombat` | `0` | S | Print bot combat decisions. |
| `bot_showsrgoal`, `bot_showlrgoal` | `0` | S | Print bot short and long range goals. |
| `bot_debugmonster` | `0` | S A | Bots treat monsters as targets, for testing. |

## Internal

These exist but aren't meant to be changed: `flushmap` (`1` reads the map file again on every load, even if a copy is held; the editor's bake and the TrenchBroom loop use it), `vid_renderer` while the renderer starts, `version`, `dedicated`, `basedir`, `cddir`.
