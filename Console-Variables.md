# Console variables

These are the cvars OpenTech2 adds on top of Yamagi Quake II Remaster. Upstream cvars (`r_*`, `gl_*`, `s_*` and so on) work as documented upstream, except where [[Known Quirks]] says otherwise.

Flags: **A** = archived (saved in `config.cfg`), **L** = latched (takes effect on the next map or game start), **S** = serverinfo (sent to clients).

## HUD and client

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `cl_healthbars` | `0` | A | Monster health bars. `0` off, `1` only hurt monsters, `2` every monster. See [[Health Bars]]. |
| `cl_hud_safezone` | `0.02` | A | Share of the screen kept clear at its edges for re-release client game HUDs. The re-release's own value isn't known; without one its coop lives number ran off the screen. |
| `cl_perf` | `0` | A | `1` shows the performance overlay (top left, averaged over half a second): frame rate and frame time (average and worst), server and game time per tick, client and render submission time, entities / lights / particles drawn, game and system CPU load, every core's load, the game's busiest threads by name, and on Linux with amdgpu: GPU load, video memory, edge / hotspot / memory temperature, core and memory clock, power and fan speed. With `busywait 1` the frame limiter spins, so the game shows about one full core. |
| `cl_wheel_deadzone` | `0.25` | A | How far the mouse or stick must move from the middle of a weapon / powerup wheel before an item is picked. |
| `cl_wheel_slowtime` | `0.1` | A | Game speed while a wheel is open, single player only (server and client time slow, drawing and input don't). Also used while a re-release game asks for slow time (its help computer). |
| `cl_smoothmovers` | `1` | A | At tick rates above 10 Hz, spreads monsters' and the view weapon's 0.1 s steps (move, turn, animation frame) over the time since their last change, so they move every frame. `0` shows the raw 10 Hz steps. |
| `cl_predict_movers` | `1` | | Prediction carries the player on lifts and moves brush models on by their speed while replaying commands. Fixes the jitter on lifts (also in stock Quake II): the error while standing on a lift drops from about 3.4 to under 1 unit. |
| `cl_loadpaused` | `1` | A | Loading a single player save pauses the server before the level runs (so nothing moves before you see it). |
| `cl_shownav` | `0` | | Draws the monster navigation mesh, single player. `1` small mesh, `2` medium, `3` large. Ledge drops are drawn too. See [[Monster Navigation]]. |
| `cl_cgame` | `""` | | Path of a client game library to load instead of the game folder's (for testing a cgame module on its own). |
| `cl_cgame_entities` | `1` | | `1`: the game library draws the server's entities and the view weapon ([[Effects Library]]). `0` hands them back to the engine, for comparing. |

## Console and menus

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `con_style` | `1` | A | `1` modern console: a dark see-through panel with an accent line. `0` the classic console picture. With no game running behind it, it's drawn solid. |
| `con_alpha` | `0.82` | A | How opaque the modern console is. |
| `con_textscale` | `0.8` | A | Console text size compared with the menus. |
| `r_ttffont` | `Hack-Regular` | A | TrueType font for the console and HUD text (`baseq2/fonts/`). `""` uses the bitmap font. A font that isn't found falls back to Hack. |
| `ui_menustyle` | `-1` | A | `-1` follows the data (re-release look on re-release data, classic on classic), `0` classic, `1` re-release look. See [[Data Menus]]. |
| `scr_usekfont`, `scr_centertime`, `scr_printspeed`, `cl_notifytime`, `scr_maxlines`, `ui_acc_contrast`, `ui_acc_alttypeface`, `cl_skipHud` | | | Read by the re-release HUD code (our client game module). `cl_notifytime` (5 s) is how long kill feed and chat lines stay; `scr_centertime` (5 s) how long center messages stay; `cl_skipHud 1` hides the HUD. |
| `vid_msaa_max` | `-1` | | Set by the GL3/GL4 renderer: the highest multisample count the GPU gives (from `GL_MAX_SAMPLES`, lowered when the driver refuses a window with more). The video menu only lists counts up to it. |

## Server

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `sv_tickrate` | `60` | L S | Server frames per second. Set it before starting a map. `10` gives stock timing. Classic game libraries (mission packs, old mods) always run at 10. See [[Tick Rate]]. |
| `sv_netstats` | `0` | | `1` prints each client's traffic once a second: bytes and packets each way, frames held back by the rate limiter, messages split and the largest one. |
| `net_fragmentloss` | `0` | | Testing: throws away this percent of outgoing packet fragments, to fake a bad network. |
| `sv_rr_msglog` | `0` | | `1` logs every message a re-release game library sends. One the client couldn't read is logged even without it, naming the game function that wrote it. |
| `sv_rr_pathlog` | `0` | | `1` logs each pathfinding request a re-release game makes and our answer, with the mover's size. |
| `fs_mods` | `""` | L S | Stack of mod folders loaded above `baseq2` and below `game`, lowest first. See [[Mod Folders and Definitions]]. |

## Game (our game library)

| Cvar | Default | Flags | What it does |
|---|---|---|---|
| `g_monster_nav` | `1` | | Monsters follow the navigation mesh when they can't walk straight at their goal. `0` stock chase only. `2` also logs lift rides, ledge drops, jumps, climbs, teleports and gave-ups. `3` also draws every monster's path as it follows it (single player). |
| `g_classic_balance` | `0` | A | `1` uses the 1997 balance numbers instead of the re-release's (see [[Classic vs Re-release Data]]). Health changes take effect on the next map. |
| `g_skip_cameras` | `0` | A | `1`: every camera scene can be skipped with any button, not only the ones the map marks skippable (re-release `hackflags` 64). A skip counts from 2 s after the scene starts. |
| `g_coop_squad_respawn` | `1` | L | Coop: a dead player comes back 3 s later next to a teammate who is out of combat and on solid ground, or watches until one is. |
| `g_coop_enable_lives` | `0` | L | Coop: each death takes a life; out of lives you watch until the next level; everyone dead restarts the level after 5 s. |
| `g_coop_num_lives` | `2` | L | Coop lives per player. A new level gives one back; the end of a unit gives them all back. |
| `g_damagelog` | `0` | | `1` prints every hit (time, attacker, target, damage, means of death), every dodge (`dodgelog`) and every monster shot (`shotlog`). For tests. |
| `g_monster_freeze` | `0` | | `1`: monsters stand still (no moving, turning or attacking) but still take damage. For tests. |

## Changed defaults

| Cvar | Stock | OpenTech2 | Why |
|---|---|---|---|
| `rate` (client) | 8000 | 50000 | A 60 Hz fight is about 11-26 KB/s. The server's cap was raised from 15000 to 100000. |
| `maxentities` | 1024 | 8192 | `MAX_EDICTS` is 8192 (both clamped there). |
| `sv_tickrate` | (none) | 60 | See [[Tick Rate]]. |
