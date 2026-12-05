# Classic vs re-release data

OpenTech2 runs on whichever data you point it at with `-datadir` (see [[Getting Started]]):

- **classic**: the 1997 Quake II `baseq2/` (pak0-pak2), optionally with the mission packs.
- **re-release**: the 2023 re-release's `rerelease/` folder (`baseq2/pak0.pak`, `Q2Game.kpf`, and the add-on episodes inside the same pak).

The engine and our game library check which files are there while running, and fall back to the classic behaviour when a re-release file is missing. You don't have to switch anything by hand.

![The same spot on base1 with the classic data (left) and the re-release data (right): the re-release has its own lighting, textures and gun model](images/classic_vs_rerelease_base1.png)

## How the engine tells them apart

For coders, the three checks it uses:

- **`Q2Game.kpf` mounted** (`FS_RereleaseData()`): the re-release's localization and UI file. When it's there:
  - menus default to the re-release look (`ui_menustyle -1` resolves to 1),
  - `$key` texts in prints and center messages are localized,
  - the crosshair list in options names the re-release's 29 crosshairs by shape (menu condition `"if" "rerelease"`).
- **A model's frame count** (`gi.GetModelInfo`, `M_ModelNumFrames` in the game): for monster moves whose animation frames only the re-release's models have.
- **Whether a file exists** (`gi.LoadFile(name, NULL)`): for gibs and models only the re-release has.

## Model replacements

When a re-release model isn't in the data, the model loader loads a classic one instead (`src/common/models/loadfile.c`, from upstream Yamagi). This swap only happens inside the model loader: asking `gi.LoadFile` for the re-release name still says the file is missing.

| Asked for (re-release) | Loaded on classic data |
|---|---|
| `models/monsters/soldierh/tris` | `models/monsters/soldier/tris` |
| `models/monsters/gladb/tris` | `models/monsters/gladiatr/tris` |
| `models/monsters/boss5/tris` | `models/monsters/boss1/tris` |
| `models/monsters/bitch2/tris` | `models/monsters/bitch/tris` |
| `models/vault/monsters/{tank,mutant,flyer,float}/tris` | the `models/monsters/` ones |
| `models/objects/r_explode2/tris` | `models/objects/r_explode/tris` |
| `models/weapons/grapple/tris` | `models/weapons/v_flareg/tris` |
| `models/weapons/grapple/hook/tris` | `models/weapons/g_flareg/tris` |
| `models/weapons/g_flare/tris`, `v_flare/tris` | `g_flareg`, `v_flareg` |
| `models/items/ammo/flares/tris` | `models/items/ammo/grenades/medium/tris` |
| `models/objects/grenade4/tris` | `models/objects/grenade/tris` |
| `models/objects/grenade3/tris` | `models/objects/grenade2/tris` |
| `models/objects/gibs/chest/tris` | `models/objects/gibs/bone2/tris` |
| `models/objects/gibs/skull/tris` | `models/objects/gibs/head/tris` |

## The flare gun

The flare gun is not a re-release weapon. The re-release game code has no flare gun (its `misc_flare` is Quake II 64's map flares, something else). Ours is Yamagi's version of a flare gun id Software made in 1997 and never used.

Its models, `models/weapons/v_flareg` and `g_flareg`, are byte for byte the same in **both** data sets (the re-release only touched up the skin). So it looks the same on either: a big tube held low on the right. Its animation frames match the weapon code: raise 0-8, fire 9-13, idle 14-49, put away 50-53.

A flare lasts 15 seconds, sparks green, and lights up the room (a slightly flickering green-white light, radius 320). The light is sent with the game's `light` net field (see [[Net Fields]]), so it only works with OpenTech2's protocol.

## Mission pack items on classic data

`give all`, `give weapons` and `give ammo` skip items whose model isn't in the data. On the classic paks without the mission packs, that's 15 items: Ground Zero's and The Reckoning's weapons and ammo (ETF rifle, prox launcher, plasma beam, chainfist, disintegrator, ionripper (`weapon_boomer`), phalanx, tesla, trap, and their ammo). `give` then prints one line: `15 weapons and ammo left out: the data in use has no models for them`.

On the re-release data they're all there (the add-on episodes are in its pak).

## Gameplay differences by data

These depend on which data you use, not on a setting:

| Feature | Classic data | Re-release data |
|---|---|---|
| Infantry | stock attacks | cocks the gun before each burst, 0.7-2 s bursts, run-and-shoot from 375 units (needs the model's 47 extra frames) |
| Tank death | stock | drops its left arm (needs `barm.md2`) |
| Gunner grenades | one animation | the model's second grenade animation half the time |
| Gunner Commander (`monster_guncmdr`) | stays a gunner | its own monster: flechette chaingun, mortar and grenade volleys, kick, slam (needs the gunner model's commander frames) |
| Plasma beam firing view | `v_beamer2` | normal model (the re-release has no `v_beamer2`; it changes the skin instead) |
| Episodes in the new game menu | easy / medium / hard | Quake II, Call of the Machine, The Reckoning, Ground Zero, Quake II 64 (from `mapdb.json`) |
| Menu look (default) | classic | re-release |
| Localized texts | n/a | `$key` texts filled in from `Q2Game.kpf` |
| Footsteps | stock | per material, from `player/steps/<material>N.wav` |

## Balance numbers

Our game uses the re-release's balance numbers on both data sets:

| | Re-release (default) | 1997 |
|---|---|---|
| Railgun, single player | 125 damage, 225 kick | 150, 250 |
| Disruptor | 135 single player, 45 deathmatch | 45, 30 |
| Jorg | 8000 health | 3000 |
| Ground Zero turret | 50 health | 240 |
| Infantry gib health | -65 | -40 |

`g_classic_balance 1` brings back the 1997 numbers (health changes take effect on the next map). The chainfist keeps its 1997 numbers either way (the re-release halved them because it fires faster there).
