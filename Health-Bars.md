# Health bars

OpenTech2 can draw a small health bar over monsters, so you can see how close a fight is to being over.

They're **off by default**. Open the console and type one of these:

| Command | What you get |
|---|---|
| `cl_healthbars 1` | a bar over monsters that are hurt |
| `cl_healthbars 2` | a bar over every monster, even at full health |
| `cl_healthbars 0` | no bars (the default) |

The setting is saved in your `config.cfg`, so it sticks between sessions.

![Three monsters on base1 with cl_healthbars 2: a soldier, an infantry and a gunner, each with a green bar over its head](images/healthbars.png)

## What the bar shows

- **Green** while the monster has more than half its health, **yellow** below half, **red** below a quarter.
- When you hit something, the chunk of health it just lost stays on the bar as a **pale strip** for a moment, then drains away. That way you can see how much each hit took.
- The bar is about as wide as the monster, within limits, so a Tank's bar is wider than a soldier's.

## When a bar appears

A monster gets a bar only when all of these are true:

- you could actually see it: nothing of the map is in between (other monsters and props don't block it),
- it's within 2048 units. Bars fade out over the last 512 of that,
- it's alive,
- with `cl_healthbars 1`, it has taken some damage.

Bars are drawn under the HUD, so your health and ammo numbers always stay on top. Nearer bars are drawn over farther ones.

## Things to know

- Bars only work on an OpenTech2 server running our game. They come from the monster's health, which the server sends with the game's own [[Net Fields]]. On a server running another game, or the re-release's game library, there's no health to show, so there are no bars.
- Big monsters' bars can sit a little high. The engine only knows a monster's size in steps of 8 units, rounded up.
- At HUD scale 1 the bar is only 2 pixels tall.

## For modders

The bars are game code, not engine code, so a mod can change them freely:

- `src/game/cgame_fx/fx_healthbars.c` finds which monsters get a bar and where (range, fading, the damage trail).
- `src/game/rerelease/cg_screen.cpp` (`CG_DrawHealthBars`) draws them: size, colors, the backing.

They use three calls the [[Effects Library]] gained in version 10: `EntityCount`, `EntityBox` and `ProjectToScreen`.

The check `health-bars` in the [[Testing]] suite takes four screenshots (full health with mode 1, mode 2, after a railgun hit, turned off) and counts the bar's colors in each.
