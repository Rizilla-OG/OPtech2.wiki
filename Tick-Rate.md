# Tick rate

Stock Quake II runs its server 10 times a second. Everything in the game happens in steps of a tenth of a second, and the client smooths the gaps over. OpenTech2 runs the server **60 times a second** by default, which makes shooting, movement and monsters feel a lot more responsive.

## Setting it

`sv_tickrate` sets how many server frames run each second. It's latched: set it before you start a map, and it applies from the next map on.

```
sv_tickrate 10      // stock Quake II timing
sv_tickrate 60      // the default
map base1
```

Clients are told the rate when they connect and time their smoothing by it.

**Only our game library and re-release game libraries run at `sv_tickrate`.** Old game libraries (the 1997 mission packs, third-party mods built on the old headers) were written for 10 Hz and always run at 10, whatever the setting says.

## What runs every frame, and what keeps the old pace

The game was written around 0.1 s steps, so converting it means deciding, piece by piece, what speeds up and what keeps its rhythm. OpenTech2 follows the re-release's choices here.

**Runs every server frame (smooth):**
- physics and movement,
- monster movement and turning (each frame moves a share of the 0.1 s step),
- weapons: an idle, ready weapon fires the moment you press fire. At 60 Hz the delay between press and shot is 16-34 ms (it was up to 100 ms),
- view bob, view and gun offsets, gun sway, damage and pickup flashes,
- doors, lifts and trains (they keep the bit of distance lost to rounding and carry it to the next push, so a door doesn't stop 3 units short).

**Keeps its 0.1 s pace (so the game plays the same):**
- animation frames of monsters, weapons and players,
- monster thinking, attack checks and their random choices,
- weapon fire rates (a weapon that just fired stays busy until its next frame),
- lava and slime damage, drowning and falling damage,
- the sidestep cap of strafing monsters (8 units per 0.1 s, split across frames, so chaingunners don't slide three times too far).

For the game code: `level.framenum` is a 10 Hz counter and `level.ticktime` is one server frame.

The check `damage` fires every weapon at a Supertank for 3 seconds at 10 and 60 Hz and compares the damage per ammo. They match, except rocket and grenade splash, which is within 6%.

## Smoothing on the client

Things that still change in 0.1 s steps (a monster's animation frame, for example) would jump every 6th frame at 60 Hz. With `cl_smoothmovers 1` (the default) the client spreads each change over the time since the previous one, at most 100 ms, so they move every frame. Movement and animation are timed separately. At 10 Hz it looks the same as stock.

## Hearing and sight at 60 Hz

Monsters used to notice a sound or a sighting only if it landed in the same server frame as their think, and they think every 6th frame at 60 Hz. So they missed most of them. A sound now counts for one monster think (0.1 s). In testing, a Berserker that couldn't see the player heard a shot 6 times out of 6, where it used to be 0 out of 6.

## The single player clock

In single player the local server steps on its own clock, not on network frames. With vsync on a 144 Hz monitor the old way gave about 48 server frames a second, so game time ran about 6% slow and monsters stuttered.

## Slow motion

In single player, holding a weapon or powerup wheel open slows game time to `cl_wheel_slowtime` (0.1 by default). Drawing and your mouse keep their normal speed. You slow down too, not just the world.
