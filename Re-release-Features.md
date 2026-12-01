# Re-release features in our game

OpenTech2's own game library brings over much of what the 2023 re-release added on top of the 1997 game. These work on both the classic and the re-release data unless the table says otherwise. (To run id's actual re-release game library instead, see [[Re-release Game Libraries]].)

## The compass and objectives

- Every player starts with the **compass** outside deathmatch. Using it draws a trail of arrows along the walking path to the current objective, plus a marker on the objective itself.
- Arrows come every so often along the whole path (not only at corners), are half the re-release's size, last 10 s and fade over the last 5.
- The **objective** comes from `target_poi` entities (stages, teams, NEAREST / DUMMY / DYNAMIC / DISABLED flags, an `image`), and from `target_help` with flag 2. Re-release maps already have them: on base1 the compass leads to the communications link.
- Markers are drawn where the point is on screen, held at the edge when it's out of view, and hidden near the crosshair when the game asks.
- In coop, **pointing** (`wave 4`, D-pad up on a gamepad) pings the spot for everyone for 5 s.
- The compass beep is a sound only you hear.

## End of unit screen

When a level change ends a unit, you get the re-release's summary: each level of the unit with its kills, secrets and time, in the order you visited them; maps the unit leads to that you didn't visit show as ???; then the totals. Time only counts while a player is in the level. The list is kept in saves and starts over with the next unit. Quake II 64's ending flybys show it too (a camera with `hackflags` 128).

## Hit markers and damage indicators

- **Hit markers**: four ticks around the crosshair when your attack lands, bigger for bigger hits, gone in a quarter of a second. No sound (the re-release's isn't in its data).
- **Damage indicators**: an arc around the crosshair pointing to where each hit came from. Red for health, white for armor only, green for the power shield, thicker for bigger hits, fading in a second.

## Coop

| | |
|---|---|
| Squad respawn (`g_coop_squad_respawn 1`, on) | a dead player comes back 3 s later next to a teammate who isn't fighting and is on solid ground, or waits until one is. The HUD says why you're waiting. |
| Lives (`g_coop_enable_lives 1`, off) | each death takes one of `g_coop_num_lives` (2). A new level gives one back. Out of lives, you watch until the next level. If everyone's dead, the level restarts after 5 s. |
| Coming back | a player who rejoins gets the slot with their name, and with it their inventory and place. The host gets slot 1. |
| Items | in coop, a weapon can be picked up again by players who don't have it yet. |

## Balance

The re-release's numbers are used where they differ from 1997: railgun 125 damage / 225 kick in single player (was 150 / 250), Disruptor 135 in single player and 45 in deathmatch (was 45 / 30), Jorg 8000 health (was 3000), Ground Zero turret 50 health (was 240), Infantry gib health -65 (was -40). `g_classic_balance 1` goes back to 1997.

## Smaller things

- **Footsteps on every surface**: step sounds come from the re-release's `player/steps/<material>N.wav`, only the versions that exist. Before, most floors and all ladders were silent. (Needs the re-release data.)
- **Restart level**: the load menu puts "Restart level" first while a single player game runs (it opens when you die), loading the level's autosave.
- **Autosaves**: maps' `target_autosave` saves to the autosave slot.
- **Fade out**: `target_changelevel` flag 32 fades the screen to black over 1.3 s before the level changes.
- **Level changes**: flag 16 (no end of unit screen) and 64 (leave at once) are followed.
- **Items bob** with `g_itemsbobeffect 1`.
- **The HUD hides** in intermissions on Quake II 64 levels and in deathmatch, and there's no crosshair or wheel while you're frozen (camera scenes, intermissions).
- **Localized text**: with the re-release data, map messages, the HUD and the menus' translated items use its localization files (`Q2Game.kpf`). **Options → language** picks one of its six languages and switches at once; Japanese and Korean text draws with the re-release's own fonts. See [[Text and Languages]].
- **Episodes**: with the re-release data, the new game menu lists its episodes (Quake II, Call of the Machine, The Reckoning, Ground Zero, Quake II 64) and starts each with its own intro.
- **Default keys** follow the re-release's own `default.cfg` (see [[Getting Started]]).
- **Weapon and powerup wheels**: see [[Weapon and Powerup Wheels]].

## Entities

Re-release map entities our game understands, plus one of our own:

| Entity | What it does |
|---|---|
| `target_poi` | sets where the compass points |
| `target_autosave` | saves to the autosave slot |
| `func_eye` | Call of the Machine's hub cameras: turns to watch the nearest player in its view cone and radius, then back; fires its targets the first time it sees someone (`eye_position`, `pathtarget`, `radius`, `vision_cone`, `speed`) |
| `misc_flare` | Quake II 64's glowing map flares |
| `misc_model` spawnflag 1 (OpenTech2) | loops `count` frames from `frame`, `wait` seconds each (0.1 by default) |
| light styles 12-14 | the re-release's extra light styles (Quake II 64 uses them) |
| `target_healthbar` | a boss health bar at the top of the screen for the monster it targets, with `message` as its name. Two can show at once; `delay` keeps it up that many seconds after the boss dies; PVS_ONLY shows it only to players who can see the boss's area. When Jorg dies, his bar moves over to the Makron. Call of the Machine uses these on 12 maps |
| `trigger_health_relay` | fires once when a monster pointing at it with `healthtarget` is down to `speed` of its health (0.5 = half), then removes itself. Good for "the boss is getting angry" moments |
| `trigger_coop_relay` | like a `trigger_relay`, but in co-op it only fires when every player is inside its box; the others are told to come (`message`, `message2`). AUTO_FIRE checks every `wait` seconds by itself |
| `trigger_safe_fall` | a player who touches it while in the air takes no damage on the next landing, and monsters don't hear it (Quake II PSX) |
| `info_nav_lock` | when fired, locks or unlocks the doors it targets for navigation: monster paths avoid a locked door (see [[Monster Navigation]]) |
| monster keys | `healthtarget` (see above) and `itemtarget` (fired when the item the monster drops is picked up) |
| mover keys | `noise_start`, `noise_middle`, `noise_end` replace a door's, lift's or train's sounds; "" or "0" silences one |
| any entity | `alpha` (0 to 1, see-through) |

These are what Quake II PSX and Call of the Machine maps need. On Linux, the PSX folder only has a Windows
game library, so its maps run on our game: all 20 of its single player maps load with no unknown entities.

![A red boss health bar at the top of the screen, about half full, with "Test Tank" over it](images/rr_boss_healthbar.png)

*A boss bar after the tank lost about half its health.*

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Client game centerprint localized](images/m2_cgame_centerprint_localized.png)

![M2: Client game HUD at 1440p fix](images/m2_cgame_hud_1440p_fix.png)

![M2: End of unit](images/m2_end_of_unit.png)

![M2: Episode starts](images/m2_episode_starts.png)

![M2: Fix parasite proboscis](images/m2_fix_parasite_proboscis.png)

![M2: Hit markers](images/m2_hit_markers.png)

![M2: Re-release func eye turns](images/m2_rr_func_eye_turns.png)

![M2: Re-release game after](images/m2_rr_game_after.png)

![M2: Re-release game railgun](images/m2_rr_game_railgun.png)

![M2: Re-release game soldier](images/m2_rr_game_soldier.png)

![M2: Re-release HUD deathmatch](images/m2_rr_hud_deathmatch.png)

![M2: Re-release HUD feed](images/m2_rr_hud_feed.png)

![M2: Re-release HUD hidden](images/m2_rr_hud_hidden.png)

![M2: Site compass at 1440p](images/m2_site_compass_1440p.png)

![M2: Site feed at 1440p](images/m2_site_feed_1440p.png)

![M2: Site re-release func eye](images/m2_site_rr_func_eye.png)
