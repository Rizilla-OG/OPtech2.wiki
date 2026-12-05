# Monster AI

OpenTech2's monsters fight more like the re-release's than the 1997 game's. Most of this was ported from id's re-release game code; some is our own. Monsters also find their way around the map; that has its own page, [[Monster Navigation]].

## Everyone

**Seeing and turning**
- Monsters see in a wider cone: about 107° to each side (was 73°). Ambush monsters that haven't seen anyone yet keep a narrower one.
- After first spotting you they wait 0.6 s before firing (1 s on easy, 0.8 s on medium).
- They turn twice as fast when you're right next to them, so circle-strafing them forever doesn't work.
- When they lose sight of you they turn toward where they're going instead of snapping round in one frame.
- With a clear line to their goal they walk straight at it instead of zig-zagging along 8 fixed directions.

**Hearing**
- A monster checks for a player in plain sight before following noises. (In stock Quake II, if you fired every frame, monsters kept switching between standing still and running toward the sound: the "dance in place" bug.)
- At 60 Hz, a sound or sighting counts for a whole monster think (0.1 s), so they don't miss them. See [[Tick Rate]].

**Clear shots** (`M_CheckClearShot`)

Before attacking, soldiers, gunners, infantry, gladiators, iron maidens, parasites, tanks and supertanks check the line from each weapon's muzzle to your eyes or body, and only pick an attack that would reach you. If none would, they keep moving. So a soldier behind waist-high cover no longer fires into it. Ours also checks the line from the monster's middle to its muzzle, since the shot travels that way too. `g_damagelog 1` logs every monster shot.

**Dodging** (`M_CheckDodge`)

Monsters that can dodge watch projectiles in flight within 512 units in front of them (bolts, rockets, grenades, BFG balls, mission pack projectiles) and dodge one that would hit them within a second. Stock Quake II only checked once, when a player fired.
- Soldier, gunner, infantry, medic, iron maiden and brain use a shared dodge with their duck and sidestep.
- Lobbed grenades are only stepped away from, never ducked.
- Ducks only for what hits within half a second; sidesteps less often on easy and normal.
- A short rest after each dodge, and one skill-based roll per projectile (the re-release rolled again every think, so monsters dodged almost every shot).
- A stray shot from another monster no longer makes it the dodger's enemy (that started infighting).

`g_damagelog 1` logs every dodge.

**Other**
- Monsters pushed off their `point_combat` walk back to it.
- Things stuck inside a solid stop building up speed.

## Per monster

| Monster | Changes |
|---|---|
| **Soldiers** | The shotgun soldier cocks after every shot, even when an attack was cut short. Soldiers refire half the time while they see you, on every skill (stock: only nightmare). Run-and-shoot a quarter of the time from 250 units, on every skill. Shotgun soldiers use only their second attack up close (325 units). A machine gun soldier opens with a burst on first sight from 500 units when its shot is clear. |
| **Infantry** (re-release data) | Cocks the gun before each burst (a cocked one fires straight away). Bursts last 0.7-2 s. From 375 units with room ahead, runs and shoots, turning a sidestep into it when it fires. |
| **Gunner** | Lobs grenades at a pitch worked out to land on you (it used to aim at its own feet, so never upward), only when such a lob exists and you're 100 units or more away; faces the target first. With the re-release data, uses its second grenade animation half the time. |
| **Gunner Commander** (re-release data) | `monster_guncmdr`, ported from the re-release: a quarter bigger than a gunner, 325 health, power shield (200). Flechette chaingun fired on the run with sideways dodges, a mortar volley from a crouch, a forward grenade volley (both aimed with the landing pitch search, both dodge mid-volley), a kick up close, and a crouching counter that slams the floor when it ducks a shot. Jumps onto ledges and across gaps (spawnflag 8: no jumping). On classic data it stays a gunner. |
| **Tank** | Blind-fires with the blaster too (whichever weapon has a clear shot), refires the blaster on every skill, stands still after pounding a body instead of running off. With the re-release data, drops its left arm when it dies. |
| **Supertank** | Uses its grenade launcher, mostly when you're far or above it, lobbing each grenade at a speed and pitch worked out (with gravity and bounces) to land on you. |
| **Mutant** | Leaps slower (425 forward, 160 up; was 600 and 250) but the leap hits whenever it connects (stock: only above 400 units a second, so most landings did nothing). Deaths slide sideways with the fall. |
| **Medic** | The hyperblaster attack runs on to frame 34 instead of stopping mid-motion; the cable attack is frames 37-55 (it began with the end of another animation). |
| **Iron Maiden** | Rockets fly at 650 on every skill (was 500 + 100 per skill); the heat-seeking one's at 500. |
| **Stalker** | Knocked off the ceiling, it falls instead of floating up forever. |
| **Carrier** | Fires grenades at a player below it in single player too (was coop only). |
| **Gekk** | No longer dodges (the re-release turned it off). |
| **Hornet** (Quake II 64, `monster_boss2` spawnflag 8) | Hyperblaster from alternating guns and its own rocket volleys, one every 4 frames from stepping launch tubes. Ignores shots (no dodging or flinching). |
| **Jorg** | 8000 health (was 3000), the re-release's number. |
| **Widow** | The `health_multiplier` key scales all her health, not just the skill part. |
| **Turrets** (Ground Zero) | 50 health (was 240). Turn at their 0.1 s speed at any tick rate. |
| **Strafers** (chaingunners and others) | Sidestep capped at 8 units per 0.1 s at any tick rate (they slid three times too far at 60 Hz). |

Muzzle flashes 243 and up are numbered as in the re-release (243 was skipped, so each used the next one's position).

## Quake II 64 flags

Monsters and cameras read Quake II 64's `hackflags` key, as the re-release does:

| Flag | On a monster |
|---|---|
| 1 | attacks the player: always sees and goes after the first player, keeps at it, not counted toward kills |
| 4 | end cutscene: looks for nobody, gone at its path's end, soldiers use the fast walk, not counted |

See [[Quake II 64]] for the camera flags.

## Changing monsters without code

Monster definition files can change health, gib health, mass, skin, size, damage, speed, aggression, flinch delay and drop height, or make new monsters based on old ones. See [[Mod Folders and Definitions]].

## Testing

The checks `clear-shot`, `dodging` and `monster-attacks` cover this (see [[Testing]]). `g_monster_freeze 1` makes monsters stand still while still taking damage.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Guncmdr closeup](images/m2_guncmdr_closeup.png)
