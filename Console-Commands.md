# Console commands

Every console command in OpenTech2: the stock Quake II ones, the ones Yamagi added, and OpenTech2's own (marked **new**). Open the console with the `~` key.

A few words used below:
- **cheat**: in multiplayer the server needs `+set cheats 1`. Single player always allows them.
- **developer**: needs `developer 1`.
- Commands starting with `+` run while a key is held; the matching `-` command runs when it's let go. You bind the `+` one: `bind SHIFT +speed`.

## Moving and looking

| Command | What it does |
|---|---|
| `+forward`, `+back` | walk forward / backward |
| `+moveleft`, `+moveright` | step sideways |
| `+left`, `+right` | turn left / right |
| `+lookup`, `+lookdown` | look up / down |
| `+moveup`, `+movedown` | jump (or swim up) / crouch (or swim down) |
| `+speed` | run while held (or walk, if `cl_run 1` is on) |
| `+strafe` | turning keys step sideways instead while held |
| `+mlook` | mouse looks up and down while held (always on by default) |
| `+klook` | forward / back keys look up and down while held |
| `+attack` | fire |
| `+use` | use (re-release games) |
| `+gyroaction` | gamepad gyro aiming while held, or off while held, depending on the gyro mode |
| `+joyaltselector` | gamepad: switch to the alternate button layout while held |
| `centerview` | level your view |
| `force_centerview` | level your view, even with mouse look on |
| `impulse <n>` | send an impulse number to the game (old-style mod commands) |

## Weapons and items

| Command | What it does |
|---|---|
| `use <item>` | use an item by name: `use rocket launcher`, `use quad damage` |
| `weapnext`, `weapprev` | next / previous weapon |
| `cl_weapnext`, `cl_weapprev` | the same, picked on the client |
| `weaplast` | the weapon you had before |
| `cycleweap <w1> <w2> ...` | cycle through the listed weapons (by classname) |
| `prefweap <w1> <w2> ...` | switch to the first listed weapon you have ammo for |
| `+wheel` | **new** hold to open the weapon wheel; let go to switch (default E, RB on a gamepad) |
| `+wheel2` | **new** the same for the powerup wheel (default Q, LB) |
| `wheel_list` | **new** prints what each wheel holds |
| `wheel_aim <dx> <dy>` | **new** moves the wheel cursor (for scripts) |
| `use_index <n>`, `use_index_only <n>` | **new** use an item by its number (what the wheels send) |
| `inven` | open / close the inventory |
| `invnext`, `invprev` | move the inventory selection |
| `invnextw`, `invprevw` | move it to the next / previous weapon |
| `invnextp`, `invprevp` | move it to the next / previous powerup |
| `invuse` | use the selected item |
| `invdrop` | drop the selected item |
| `drop <item>` | drop an item by name |
| `putaway` | close the scoreboard, help or inventory |
| `kill` | kill yourself (respawn in multiplayer) |
| `wave <0-4>` | play a gesture: 0 flip off, 1 salute, 2 taunt, 3 wave, 4 point (in coop, 4 pings the spot for everyone) |

## Talking and the scoreboard

| Command | What it does |
|---|---|
| `say <text>` | chat to everyone |
| `say_team <text>`, `steam <text>` | chat to your team |
| `messagemode` | open the chat line |
| `messagemode2` | open the team chat line |
| `togglechat` | show or hide the chat area |
| `score` | show the scoreboard |
| `help` | show the help computer (single player) |
| `players` | list the players |

## Cheats

| Command | What it does |
|---|---|
| `god` | you take no damage |
| `notarget` | monsters ignore you |
| `noclip` | fly through walls |
| `give <item>` | give an item. `give all`, `give health`, `give weapons`, `give ammo`, `give armor`, `give "Power Shield"`. OpenTech2 leaves out CTF runes and flags, and items the data has no models for (it says how many) |
| `teleport x y z [pitch yaw roll]` | move to a spot; **new**: optionally set where you look |
| `spawnentity <classname> x y z [pitch yaw roll]` | spawn something: `spawnentity monster_tank 0 0 64` |
| `spawnonstart <classname> [scale]` | spawn something at each player start |
| `listentities` | list every entity in the level |
| `listitems` | list every item the game knows |
| `entcount` | how many entities are in use |
| `playerinfo` | **new** game time, health, ammo and position on one line |
| `iteminfo` | **new** the item every item entity holds |
| `navtest x y z` | **new** ask the navigation mesh for a path from you to that spot (drawn in magenta) |
| `fxtest [type]` | **new** send a temp entity in front of you (mod effect types, 200 and up) |
| `lua <code>` | **new** run one line of Lua (see [[Lua Scripting]]) |
| `disguise` | look like the other team (CTF) |

## Starting, saving and loading

| Command | What it does |
|---|---|
| `map <name>` | start a map: `map base1`. Drops everyone and starts a new game |
| `gamemap <name>` | change map but keep the game going (what level exits do) |
| `demomap <name>` | play a demo as if it were a map |
| `listmaps` | list the maps you have |
| `currentmap` | print the current map's name |
| `gamemode dm\|coop\|sp` | set the game mode for the next map; `gamemode ?` prints the current one |
| `save <name>` | save the game |
| `load <name>` | load a save. A save whose map is missing is refused with a message |
| `autosave` | **new** save to the autosave slot (`save0`), when the game allows |
| `restart_level` | **new** load the level's autosave, or start the map over. In multiplayer it restarts from the entrance the players came in by |
| `killserver` | stop the local server |
| `pause` | pause (single player, or with `allow pause` on a server) |
| `quit` | quit the game |

## Connecting and servers

| Command | What it does |
|---|---|
| `connect <address>` | join a server |
| `reconnect` | join the same server again |
| `disconnect` | leave the server |
| `pingservers` | look for servers on the LAN and at the addresses in your address book |
| `info <address>` | ask a server for its info |
| `rcon <command>` | run a command on a server (needs `rcon_password`) |
| `cmd <text>` | send a command straight to the server's game |
| `download <file>` | download a file from the server |
| `precache` | (internal) the server's signal that loading is done |
| `changing` | (internal) the server's signal that the map is changing |
| `packet <address> <text>` | send a raw connectionless packet |
| `userinfo` | print your user info |
| `skins` | reload every player's skin |
| `status` | (server) list connected players with ping, address and rate |
| `kick <player>` | (server) remove a player |
| `serverinfo` | (server) print the server's settings |
| `dumpuser <player>` | (server) print a player's user info |
| `heartbeat` | (server) tell the master servers about this server now |
| `setmaster <address> ...` | (server) set the master servers |
| `sv <command>` | (server) send a command to the game: `sv addip`, `sv listip` and the ones below |

### Server commands for the game (`sv ...`)

| Command | What it does |
|---|---|
| `sv addip <ip>` | ban an address (or mask, `192.168.`) |
| `sv removeip <ip>` | lift a ban |
| `sv listip` | list the bans |
| `sv writeip` | save the bans to `listip.cfg` |
| `sv addbot`, `sv removebot` | add / remove a bot (deathmatch) |
| `sv editnodes`, `sv makenodes` | edit / build the bots' navigation nodes |
| `sv test` | a test message from the game |

### CTF (Capture the Flag)

| Command | What it does |
|---|---|
| `team <red\|blue>` | join a team |
| `id` | show who you're looking at |
| `ready`, `notready` | ready up for a match |
| `yes`, `no` | vote |
| `ghost <code>` | rejoin a match in your old place |
| `stats` | match stats |
| `warp <map>` | vote for a map change |
| `boot <player>` | vote to kick a player |
| `admin [password]` | become match admin |
| `playerlist` | list players with their teams |
| `observer` | watch instead of playing |

## Demos

| Command | What it does |
|---|---|
| `record <name>` | record a demo of what you see (client demo). On protocol 2027 it includes [[Net Fields]] |
| `stop` | stop recording |
| `serverrecord <name>` | (server) record a demo of the whole game. Note: these don't play back yet (see [[Known Quirks]]) |
| `serverstop` | (server) stop the server demo |
| `demomap <name>` | play a demo |

Use the cvar `timedemo 1` before `demomap` to benchmark: it plays as fast as it can and prints the frame rate and frame-time stats (average, median, 95th and 99th percentile, worst).

## Keys and settings

| Command | What it does |
|---|---|
| `bind <key> <command>` | bind a key: `bind MOUSE2 +moveup` |
| `unbind <key>` | remove a binding |
| `unbindall` | remove every binding |
| `bindlist` | list the bindings |
| `set <cvar> <value>` | set a cvar |
| `seta <cvar> <value>` | set it and save it in `config.cfg` |
| `sets <cvar> <value>` | set it and show it in the server info |
| `setu <cvar> <value>` | set it and send it in your user info |
| `toggle <cvar> [a b ...]` | flip a cvar between 0 and 1, or step through the values given |
| `inc <cvar> [n]`, `dec <cvar> [n]` | add to / take from a cvar |
| `reset <cvar>` | put a cvar back to its default |
| `resetall` | put every cvar back to its default |
| `cvarlist [filter]` | list cvars |
| `cmdlist [filter]` | list commands |
| `alias <name> <commands>` | make a new command out of others |
| `exec <file>` | run a config file |
| `vstr <cvar>` | run the text in a cvar as commands |
| `echo <text>` | print text |
| `wait` | wait one frame before the next command |
| `delay <ms> <command>` | **new** run a command later without holding up the others. Keeps quoted words and `;` together; holds up to 128 at once |
| `setenv <name> <value>` | set an environment variable |

## Console

| Command | What it does |
|---|---|
| `toggleconsole` | open / close the console |
| `clear` | clear the console |
| `condump <file>` | save the console text to a file |

## Menus

| Command | What it does |
|---|---|
| `menu_main` | the main menu |
| `menu_game` | single player |
| `menu_loadgame`, `menu_savegame` | load / save |
| `menu_credits` | the credits |
| `menu_multiplayer` | multiplayer |
| `menu_joinserver`, `menu_addressbook` | join a server, your saved addresses |
| `menu_startserver`, `menu_dmoptions` | start a server, deathmatch flags |
| `menu_playerconfig` | player setup |
| `menu_downloadoptions` | what to download from servers |
| `menu_options` | options |
| `menu_video` | video options (from M3: the display page; `menu video_quality`, `video_upscaling`, `video_performance`, `video_advanced` open the others) |
| `menu_keys`, `menu_multiplayer_keys` | key bindings |
| `menu_joy`, `menu_sticks`, `menu_gyro` | gamepad, sticks, gyro |
| `menu_buttons`, `menu_altbuttons` | gamepad button bindings, normal and alternate |
| `menu_mods` | the mods list |
| `menu_levelselect` | pick a level (re-release data) |
| `menu_quit` | the quit screen |
| `menu <name>` | **new** open a data menu page (see [[Data Menus]]) |
| `menu_builtin <name>` | **new** open the stock C menu instead of its data page |
| `menu_back`, `menu_close`, `menu_reload` | **new** go back, close, rebuild the page |
| `menu_cursor <n>` | **new in M3** put the top page's cursor on its item `n` (from 0) |
| `menu_newgame <skill>`, `menu_episode <n>`, `menu_pickstart` | **new** single player starts, for data pages |
| `menu_beginserver`, `menu_searchservers`, `menu_setmod` | **new** multiplayer and mods, for data pages |
| `menu_deletesave`, `menu_joypreset`, `menu_calibrategyro`, `menu_oggenable`, `menu_console` | **new** things only C could do, for data pages to call |
| `menu_language` | **new** the game's text and the open menus switch to the `language` cvar's translation |
| `menu_pointer <x> <y>` | **new** (developer) put the menu pointer somewhere |
| `presskey <key>` | **new** (developer) press a key as if typed |
| `typetext <text>` | **new** (developer) type text as the keyboard or an input method would, UTF-8 included |
| `achievements` | **new** list the achievements, earned ones ticked (see [[Achievements]]) |
| `achievement_unlock <id>` | **new** earn one (cheats or developer; for testing) |
| `achievement_reset [id]` | **new** forget one earned achievement, or all |
| `playermodels` | list the player models found |

## Video and screen

| Command | What it does |
|---|---|
| `vid_restart` | restart the renderer (after changing renderer or mode) |
| `vid_listmodes`, `r_listmodes` | list the video modes |
| `screenshot [png\|jpg\|tga]` | take a screenshot, saved to `scrnshot/` |
| `sizeup`, `sizedown` | grow / shrink the 3D view |
| `sky <name> [rotate] [axis]` | change the sky |
| `timerefresh` | spin the view in place and time it |
| `viewpos` | print where you are and which way you look |
| `listlights` | list the light styles in use |
| `gun_model <model>` | **changed** draw this model as your gun (`models/<name>/tris.md2`, or any full path with extension) |
| `gun_next`, `gun_prev` | step through the gun's animation frames (for checking models) |
| `imagelist` | list loaded textures |
| `modellist` | list loaded models |
| `gl_strings` | print the OpenGL driver's details |
| `vk_strings`, `vk_mem` | print the Vulkan driver's details / memory use |
| `loading` | (internal) show the loading picture |
| `gl3_screenshot_capture` | (internal) the GL3 renderer's delayed screenshot |

## Sound and music

| Command | What it does |
|---|---|
| `play <sound>` | play a sound: `play misc/talk.wav` |
| `stopsound` | stop every sound |
| `soundlist` | list loaded sounds with their length |
| `soundinfo` | print the sound system's settings |
| `snd_restart` | restart the sound system |
| `ogg <command>` | music: `ogg play <track>`, `ogg stop`, `ogg skip`, `ogg toggle`, `ogg mute`, `ogg info` |

## Editor

The [[In-Game Editor]] for map entities; these work with it open or closed.

| Command | What it does |
|---|---|
| `editor` | open or close the editor (F8) |
| `editor_select <number or classname>` | pick an entity by its number, or the first of a class |
| `editor_set <key> <value>` | set a key on the picked entity; `""` removes the key |
| `editor_add <classname> [x y z]` | add an entity there (else in front of the camera) and pick it |
| `editor_select_add <number or classname>` | pick one more, or every entity of a class |
| `editor_picked` | print the picked entities (number, class, origin, target, targetname) |
| `editor_nudge <x> <y> <z>` | move the picked entities |
| `editor_drop` | drop the picked point entities to the floor |
| `editor_copy` | copy the picked point entities one grid step over, and pick the copies |
| `editor_link <number>` | the picked entities trigger that one (their `target` becomes its `targetname`, made up if it has none) |
| `editor_grid [size]` | show or set the grid, 1 to 256 units |
| `editor_focus` | fly the editor camera to the picked entities |
| `editor_camera <x> <y> <z> [pitch yaw]` | put the editor camera there (scripts, screenshots) |
| `editor_delete` | delete the picked entities |
| `editor_undo`, `editor_redo` | undo, redo |
| `editor_save` | write the changes to `maps/<map>.edits` |
| `editor_reload` | save and start the map again |
| `editor_bake` | save, then write the changes into a copy of the map |
| `editor_export [source.map]` | write `maps/<map>.ent`, or the changes into a copy of the map's source |
| `editor_source [path]` | show or set the level's `.map` for the [[TrenchBroom Loop]] (remembered per map) |
| `editor_compile [full]` | compile the level's `.map` now (fast, or at release quality) and reload it |

## Files

| Command | What it does |
|---|---|
| `path` | print the search path (which folders and paks are used, in order) |
| `dir <pattern>` | list files: `dir maps/*.bsp` |
| `link <from> <to>` | make one path read from another |
| `savemap` | save the current map's file to `maps/<checksum>.bsp` |
| `materials` | **new** list every surface material (see [[Materials]]) |
| `material` | **new** name the texture and material of the surface in front of you |

## Information and debugging

| Command | What it does |
|---|---|
| `netfields [entity\|all]` | **new** the game's [[Net Fields]] as the client sees them |
| `cl_netstats` | **new** connection totals: messages split and put back together, pieces lost |
| `cl_configcounts` | **new** how many model and sound configstrings arrived and loaded |
| `nav_info` | **new** the state of the navigation meshes |
| `physics` | **new** what's in the physics world: loose bodies (and how many are awake), players and monsters, doors and lifts, brush models built (see [[Physics]]) |
| `nav_path x1 y1 z1 x2 y2 z2 [medium\|large]` | **new** draw a path (magenta) |
| `nav_rebuild` | **new** build the navigation mesh again |
| `rr_edicts [classname]` | **new** a re-release game's entities with health and position |
| `crashtest fatal\|drop\|segv\|abort` | **new** (developer) make a crash report on purpose |
| `update_open` | **new in M3** opens the newest release's download page in your browser (after the update check found one) |
| `z_stats` | memory use |
