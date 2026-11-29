# Physics

Gibs, heads and debris are real objects in OpenTech2. They tumble when they fly, bounce off walls and floors, roll to a stop where they land, get blown around by explosions, jump when you shoot them, and you push them out of the way when you walk through a pile.

That's done by [Jolt Physics](https://github.com/jrouwe/JoltPhysics) (v5.7.0, MIT license), bundled with the engine.

## What uses it and what doesn't

The plan picked a **hybrid** on 2026-11-20:

| Moves the Quake II way | Rigid bodies (Jolt) |
|---|---|
| players (so movement and prediction feel exactly like Quake II) | gibs and severed heads |
| monsters | debris from exploding walls, barrels, crates |
| doors, lifts, trains, projectiles | |

Players and monsters still take part: each one is a moving box in the physics world, so whatever loose body is in their way gets shoved at their speed. They don't feel the gibs back, they walk through them like before.

Ragdolls and pushable crates are on the list for later in M2.

## Turning it off

`g_physics 0` gives the stock gibs back: they fly in a straight arc and stop dead on the first floor they touch. It's checked when a gib is thrown, so changing it in the middle of a fight affects new gibs only. Saved in your config.

## What it does, in detail

- **When a map loads**, the engine turns every solid brush of the world (walls, floors, windows) into one big triangle mesh for Jolt. The console says how many: `Physics: 19807 world triangles` for base1. Doors and lifts aren't in it yet, so gibs fall through a closed door's space if one is closed after they land (rare).
- **Every server frame** (60 a second by default), before the game runs, the engine moves every player's and monster's box to where they are and steps the world one frame. The game then copies each body's place and turn onto its entity.
- **Gibs** are boxes 6 units wide, the head and gear 12, debris 8. Flesh barely bounces (0.1), metal and debris more (0.4, 0.3). Friction keeps them from sliding forever.
- **Explosions** push every body in their blast radius outward and a little up, harder near the middle (5 units per second per point of damage, up to 900). Never down: pushing something into the floor sent it through the map in testing.
- **Shots** that hit a gib knock it along the shot, at the spot they hit (20 units per second per point of damage, up to 400). Gibs have 250 health, so you can juggle one for a while.
- **Landing**: a flesh gib that hits the floor hard makes the stock splat sound and the small meat gib plays its squish, like before.
- **Sleep**: a body that stops moving goes to sleep and costs nothing until something wakes it (a blast, a shot, someone walking into it).
- **Lost bodies**: anything that slips out of the map (outside ±4096 units) is removed.
- **Saves**: the physics world isn't saved. A save keeps the gibs as entities; on loading, each one gets a new body where it lies, at rest.

## Limits

- Up to 4096 bodies at once. More gibs than that keep the stock movement.
- Bodies don't block players, monsters or shots: a gib on the floor is still something you walk through.
- Re-release game libraries (q2arpg and other re-release mods) have their own gib code and don't use it.

## For programmers

The engine side is `src/common/physics/physics.cpp` behind the C functions in `src/common/header/physics.h`. Quake units are divided by 32 going in (Jolt's margins are tuned for metres), so a player is 1.75 m tall; gravity is `sv_gravity` scaled the same way. Three layers: the world (static), loose bodies, and movers (kinematic boxes moved with `MoveKinematic`, or placed when they jumped more than 64 units in a frame, which is a teleport).

Game libraries get it through the server extension, version 4 (see [[Game Library Extensions]]): `PhysAddBox`, `PhysRemove`, `PhysGetState`, `PhysImpulse`, `PhysRadialPush`, `PhysBodyCount`. Our game's side is `MOVETYPE_PHYSICS` and `G_PhysicsBody` in `src/game/g_phys.c`. Body numbers are never reused while the engine runs, so a number from an earlier level or a save just isn't found.

From Lua, `game.entity(n).physics` tells whether an entity is a rigid body, and `.speed` how fast it's going.
