# Physics

Gibs, heads and debris are real objects in OpenTech2. They tumble when they fly, bounce off walls and floors, roll to a stop where they land, get blown around by explosions, jump when you shoot them, and you push them out of the way when you walk through a pile.

That's done by [Jolt Physics](https://github.com/jrouwe/JoltPhysics) (v5.7.0, MIT license), bundled with the engine.

![Gibs from two soldiers scattered on base1's floor around a pair of exploding barrels, one gib resting on top of a barrel](images/physics_gibs_props.png)

*Two soldiers' worth of gibs where they came to rest, one of them on top of a barrel.*

## What uses it and what doesn't

| Moves the Quake II way | Rigid bodies (Jolt) |
|---|---|
| players (so movement and prediction feel exactly like Quake II) | gibs and severed heads |
| monsters | debris from exploding walls, barrels, crates |
| projectiles | exploding barrels (`misc_explobox`) |
| | `misc_physics_prop`: anything a mapper places |

Players, monsters, doors, lifts and trains still take part:

- each player and monster is a moving box in the physics world, so whatever loose body is in their way gets shoved at their speed. They walk through gibs like before (gibs are too small to block anything).
- every brush entity (doors, lifts, trains, rotating things, `func_wall`) is a moving solid built from its own brushes. Lifts carry what's on them, doors push things out of the way, a rotating door sweeps them.

Ragdolls are on the list for later.

## Props

Props are the solid ones: you bump into them, stand on them, and push them.

- **Exploding barrels** (`misc_explobox`, mass 400) tip over, roll, slide when you walk into them and get blown around, and still explode the same way when shot. With `g_physics 0` they're the stock barrels you shove along the floor.
- **`misc_physics_prop`** is for mappers (and scripts): a loose object with any model.

| Key | Meaning |
|---|---|
| `model` | its model (needed) |
| `size` | its box, full size, `"x y z"`; the origin is the middle of the box's bottom, like a barrel's. Default `32 32 32`. |
| `mass` | default 100; a player is 200, a barrel 400 |
| `health` | it breaks into debris after this much damage. Without it, it can't break: shots just push it. |
| `skinnum` | its skin |

From Lua: `game.spawn("misc_physics_prop", x, y, z, {model = "models/objects/barrels/tris.md2", mass = 50})`.

How they behave:

- **Walking into one** shoves it the way you face, at walking pace (160 units per second) if it's no heavier than you, slower if it is: a barrel goes at half that. Monsters shove at their own speed.
- **Shots and blasts** move heavy things less than light ones (scaled by the square root of the weight difference), so even a 400 barrel hops when a rocket lands next to it.
- **Collision**: Quake's movement only knows upright boxes that never turn. So you collide with a box that grows to fit the prop as it tips over, and a barrel lying on its side is a bit wider to walk around than it looks.
- **Doors and trains** don't get blocked by props any more (they used to crush a barrel in the way): the door's solid in the physics world pushes the prop instead.

## Turning it off

`g_physics 0` gives the stock gibs back: they fly in a simple arc and stop dead on the first floor they touch. The setting is checked when each gib is thrown, so changing it mid-fight only affects new gibs. It's saved in your config.

## What it does, in detail

- **When a map loads**, the engine turns every solid brush of the world (walls, floors, windows) into one big triangle mesh for Jolt. The console says how many: `Physics: 19807 world triangles` for base1. Each door, lift and train gets its own mesh the first frame it's seen, moved with it every frame after.
- **Every server frame** (60 a second by default), before the game runs, the engine moves every player's and monster's box to where they are and steps the world one frame. The game then copies each body's place and turn onto its entity.
- **Gibs** are boxes 6 units wide, the head and gear 12, debris 8. Flesh barely bounces (0.1), metal and debris more (0.4, 0.3). Friction keeps them from sliding forever.
- **Explosions** push every body in their blast radius outward and a little up, with a tumble, harder near the middle (4 units per second per point of damage, up to 600; a rocket's gibs fly off at about 500 units a second). Splash damage doesn't add a second push on top. Pushes never go downward: in testing, pushing things into the floor sent them through the map. `g_physics_push` scales every push from shots and blasts (`0.5` calmer, `2` wilder).
- **Shots** that hit a gib knock it along the shot, at the spot they hit (20 units per second per point of damage, up to 400). Gibs have 250 health, so you can juggle one for a while.
- **Landing**: a flesh gib that hits the floor hard makes the stock splat sound and the small meat gib plays its squish, like before.
- **Sleep**: a body that stops moving goes to sleep and costs nothing until something wakes it (a blast, a shot, someone walking into it).
- **Lost bodies**: anything that slips out of the map (outside ±4096 units) is removed.
- **Saves**: the physics world isn't saved. A save keeps the gibs as entities; on loading, each one gets a new body where it lies, at rest.

## Limits

- Up to 4096 bodies at once. More gibs than that keep the stock movement.
- Gibs and debris don't block players, monsters or shots: a gib on the floor is still something you walk through. (Props are the exception, see above.)
- Re-release game libraries (id's own and re-release mods) have their own gib code, so they only use physics if they ask for it (see [[Re-release Game Libraries]]). id's game doesn't. q2arpg does (since 0.9.12): its gibs, debris and all its loot become physics objects on OpenTech2, and it plays as before on the official re-release engine.

![Three guns from q2arpg lying on their sides on the floor, rarity beams rising from them](images/physics_q2arpg_loot.png)

*q2arpg's loot on OpenTech2: dropped guns tumble out and lie on their sides, instead of hovering and spinning.*

## Coming later

- **The mission packs in our own game:** The Reckoning's acid gibs and a player's own head still fly the stock way.
- **The re-release base game and its expansions** (The Reckoning, Ground Zero, Call of the Machine, Quake II 64 on re-release data): id's game library for them comes with the Steam version and can't be changed, so physics there needs our own build of id's open game source with the same small hook q2arpg uses.
- **Other mods:** any game library can ask for physics (see [[Re-release Game Libraries]]); a ready-made header and a how-to for modders are planned.

## For programmers

The engine side is `src/common/physics/physics.cpp`, behind the C functions in `src/common/header/physics.h`. Quake units are divided by 32 on the way in (Jolt is tuned for metres), so a player is 1.75 m tall; gravity is `sv_gravity` scaled the same way. There are three layers: the world (static), loose bodies, and movers (kinematic bodies moved with `MoveKinematic`, or placed directly when they jump more than 64 units in one frame, which means a teleport).

Game libraries get it through the server extension, from version 4 (see [[Game Library Extensions]]): `PhysAddBox`, `PhysRemove`, `PhysGetState`, `PhysImpulse`, `PhysRadialPush`, `PhysBodyCount`. Our game's side is `MOVETYPE_PHYSICS` and `G_PhysicsBody` in `src/game/g_phys.c`. Body numbers are never reused while the engine runs, so a number from an earlier level or a save just isn't found.

From Lua, `game.entity(n).physics` tells whether an entity is a rigid body, and `.speed` how fast it's going.
