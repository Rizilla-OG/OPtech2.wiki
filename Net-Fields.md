# Net fields

In stock Quake II, the server sends every entity to the client as a fixed set of fields: position, angles, model, frame, a few effect flags. If a mod wanted the client to know something else, say a monster's health, there was nowhere to put it.

Net fields fix that. **The game library names some fields of its own entities, and the engine sends them to clients** along with the normal entity state, only when they change. The client side of the game library then reads them by name.

They're how the [[Health Bars]] know a monster's health, and how a flare lights up a room.

## What our game sends

| Field | Type | Set on | Meaning |
|---|---|---|---|
| `health` | int16 | live monsters | current health, 0 when dead |
| `max_health` | int16 | live monsters | full health |
| `light` | int32 | anything | a light the client adds on the entity (see below) |
| `layer_frame` | int16 | anything with a skeletal model | the frame of its second animation (see [[Animation]]) |
| `layer_weight` | uint8 | same | how much of that animation shows, 0 to 100 percent; 0 = none |
| `fx` | int32 | anything with a model | **new in M3** an effect shader on its model (see below) |
| `fx_color` | int32 | same | the effect's colour, `0xRRGGBB`; 0 = the effect's own |

`health` and `max_health` are set every frame for live monsters (`G_UpdateNetFields` in `src/game/g_extension.c`) and cleared for everything else.

### The `light` field

One number holds a whole light:

| Bits | Holds |
|---|---|
| 24-31 | radius / 8 (so 8 to 2040 units) |
| 16-23 | red, 0-255 |
| 8-15 | green |
| 0-7 | blue |

Game code makes one with `NetLight(radius, red, green, blue)` (colors 0 to 1) and puts it in `ent->net.light`. The effects library adds a light there every frame, with a little flicker, as long as the field isn't 0. The flare gun uses `NetLight(320, 0.6, 1.0, 0.5)`.

Net fields aren't kept in save games, so set them somewhere that runs again after a load (a think function, for example). The flare sets its light on every think.

### The `fx` field (effect shaders)

Any game library that sends net fields named `fx` and `fx_color` gets effect shaders on its models, drawn by the
engine on Vulkan and OpenGL 3:

| Bits of `fx` | Holds |
|---|---|
| 0-7 | the effect: 1 frozen, 2 burning, 3 shock, 4 dissolve, 5 hologram, 6 ghost, 7 glow, 8 shield, 9 shield break, 10 paint (0 none) |
| 8-15 | how strong, 0-255 (for dissolve: how much is gone; for shield break: how much is left) |
| 16 | seen through walls: a faint glowing copy is drawn over the world too |

| Effect | Looks |
|---|---|
| frozen | ice blue, frosted edges, a few glints |
| burning | charred, flame bands crawling up, a bright rim |
| shock | thin arcs crawling over it, flickering |
| dissolve | eaten away by noise as the amount rises, with a glowing edge (raise it over a second or two for a death) |
| hologram | see-through, one colour, scanlines running up |
| ghost | see-through, pale, glowing at the edges |
| glow | a soft pulsing light at the edges and a touch of the colour (q2arpg: floor loot by rarity) |
| shield | a bubble floating just off the body: a cage of glowing hex edges with a light sweeping up; the amount sets how bright (a hit's flash, a faint recharge shimmer) |
| shield break | the bubble coming apart cell by cell, crackling, as the amount drops to 0 |
| paint | the model recoloured to `fx_color` by brightness, keeping its texture's detail, with a pulsing rim (q2arpg: red and white loot chests; team colours) |

Effect 11 (fireball) is the engine's own, for explosions (see [[Console Variables]], `cl_explosion_fx`).

**A mod's own effects (new in M3):** numbers 32 to 255 are defined by the mod in `effects.txt` in its folder, a
line each: a name, a built-in look, its colour, and how it's tuned (speed, pattern size, rim glow, how see-through):

```
// number  name         look      red green blue  speed  size  rim  see_through
32         plasma_burn  burning   0.3 0.6 1.0     2.5    0.5   1.5  0
33         toxic_ghost  ghost     0.4 1.0 0.2     1      1     2    0.8
```

The game sends the number like a built-in one (`g_fx_test 32` in our game). The full column list is in the
engine repo's `mods/EFFECTS.md`. A line that doesn't read is printed in the console and left out.

![Built-in looks (top) and recipes built on them (bottom)](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_model_fx_recipes.png)

`fx_color` tints it (`0xRRGGBB`); 0 keeps each effect's own colour. In our game, `g_fx_test 1` puts frozen on
every live monster, `g_fx_test 4,0.5` half-dissolves them, `g_fx_test 7,1,1` makes them glow through walls,
`g_fx_test 9,0.6` breaks their shields, `g_fx_test 0` stops.

![The shield and shield break, Vulkan and OpenGL 3](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_model_fx_shield_vulkan_gl3.png)

![q2arpg's loot chests painted red and white](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_q2arpg_chest_paint_vulkan_gl3.png)

![The six effects on a soldier, Vulkan above, OpenGL 3 below](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_model_fx_vulkan_gl3.png)

## Adding your own (game side)

1. Add the member to `edict_net_t` in `src/game/header/local.h`.
2. Add a line to the `netfields` table in `src/game/g_extension.c`: its name, type and offset in the edict.

```c
static const optech2_netfield_t netfields[] = {
	{"health", OPTECH2_NETFIELD_INT16, offsetof(edict_t, net.health)},
	{"max_health", OPTECH2_NETFIELD_INT16, offsetof(edict_t, net.max_health)},
	{"light", OPTECH2_NETFIELD_INT32, offsetof(edict_t, net.light)},
};
```

Types: `INT8`, `INT16`, `INT32` and `FLOAT`. A game can have **at most 16** (`OPTECH2_MAX_NETFIELDS` in `shared.h`).

The table goes to the engine through the `optech2_netfields` extension (see [[Game Library Extensions]]). The engine checks it right after the game's `Init`.

## Reading them (client side)

In the game library's client code ([[Effects Library]]):

```c
int field = fxi->NetFieldIndex("health");   // -1 if this server doesn't have it
optech2_netvalue_t now, before;
if (field >= 0 && fxi->EntityNetField(entnum, field, &now, &before))
	/* now.i is the value in this frame, before.i in the previous one */;
```

Look the index up again now and then (our code does it once a second), because a new server or map can bring a different list.

## How they travel

- When a client connects (and at the start of a demo) the server sends the list of names and types once, after the server data (`svc_netfields`).
- Each frame, as the server builds an entity's state, it copies the field values in. Only changed ones are sent, under bit `U_NETFIELDS` of the entity update, packed so small numbers take just a byte or two (zigzag varints).
- Only on protocol 2027. A stock or re-release client never sees them.
- They're in client demos and server demos too.

## Seeing them

`netfields` in the console lists the fields the server sent. `netfields all` prints every entity in view that has any field set:

```
netfield entity 50 health 0 max_health 0 light 681181055
```

(681181055 is 0x2899FF7F: radius 40 × 8 = 320, color 99 FF 7F.)

The check `net-fields` lists the fields, shoots a Supertank and checks its health went down, fires a flare and checks its light, and plays the demo back to see the values again.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![Netfields console](images/netfields-console.png)
