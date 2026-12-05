# Weapon and powerup wheels

Like the re-release, OpenTech2 has two radial menus for picking a weapon or a powerup: hold a key, point at what you want, let go. They work with our game, the re-release's game library and mods built on it.

## Using them

| | Weapon wheel | Powerup wheel |
|---|---|---|
| Keyboard (default) | hold **E** | hold **Q** |
| Gamepad (default) | hold **RB** | hold **LB** |
| Command | `+wheel` | `+wheel2` |

1. Hold the key. The items you have sit in a ring, in the game's order.
2. Move the mouse, or the right stick, toward one. Its name and ammo show in the middle.
3. Let go to switch to it.

- Items without enough ammo are dimmed (to 55% brightness, or 80% for the one you point at), but stay readable.
- With a gamepad, the cursor goes where the stick leans and stays on the last item when the stick comes back to the middle.
- The Power Screen and Power Shield sit on the powerup wheel as on/off items.

To bind them yourself: `bind SHOULDR_RIGHT +wheel`, `bind SHOULDR_LEFT +wheel2`, or in the menu (new in M3):
Options → key bindings, **weapon wheel** on the weapon tab and **inventory wheel** on the inventory tab.

## Slow motion

In single player the game slows to a tenth of its speed while a wheel is open (`cl_wheel_slowtime 0.1`). You slow down too, not just the world. Your mouse and the drawing keep their normal speed. In multiplayer nothing slows.

Re-release games can also ask for slow motion themselves (their help computer does), and OpenTech2 follows.

## Settings

| Cvar | Default | What it does |
|---|---|---|
| `cl_wheel_deadzone` | `0.25` | how far you must move from the middle before an item is picked |
| `cl_wheel_slowtime` | `0.1` | game speed while open (single player) |

`wheel_list` prints what each wheel holds; `wheel_aim <dx> <dy>` moves the cursor (for scripts).

You can't open a wheel during camera scenes or intermissions, the same as the re-release.

## How it works

For coders: when the map starts, the game tells clients what each wheel holds with configstrings (`CS_WHEEL_WEAPONS`, `CS_WHEEL_AMMO`, `CS_WHEEL_POWERUPS`). What you're carrying is sent in the re-release's stat layout: stats 32-47, with ammo counts in 9 bits each and powerups in 2 bits each. The re-release's 12 ammo types come first; extra ammo types a mod adds show no count on the wheel. Letting go of the key sends `use_index_only <item>`.

These configstrings came with protocol 2026 (see [[Networking]]).

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![Bug hyperblaster wheel icon](images/bug_hyperblaster_wheel_icon.png)

![M2: Fix wheel dimmed icons](images/m2_fix_wheel_dimmed_icons.png)

![M2: Re-release HUD wheel](images/m2_rr_hud_wheel.png)

![M2: Site wheel at 1440p](images/m2_site_wheel_1440p.png)
