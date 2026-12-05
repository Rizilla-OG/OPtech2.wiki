# Materials

A **material** is what a surface is made of: metal, wood, glass, carpet, grass. OpenTech2 gives every surface of a map a material, so the game can make it sound (and later look and behave) like what it is.

Right now materials only choose **footstep sounds**. Later milestones build on the same files: impact effects, physics, and the textures used for lighting (normal, specular and emissive maps in M4). The format exists now so that everything that cares about surfaces can use materials from the start.

The full reference is in the repo: [`mods/MATERIALS.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/mods/MATERIALS.md).

## Where materials come from

The engine works out each texture's material when a map loads, in this order:

1. **A materials file.** The last block whose `textures` pattern matches the texture wins.
2. **The re-release's `.mat` files.** The re-release ships `textures/<texture>.mat` for almost every texture (3909 of them), each holding just a material name. OpenTech2 has always read these.
3. **Nothing.** A surface without a material makes the stock footstep sounds.

On the classic (1997) data there are no `.mat` files, so surfaces have no material until a materials file gives them one.

## Materials files

Every folder in the mod stack can have `defs/<folder>.materials`. They're read lowest first (`baseq2`, then the `fs_mods` folders, then the `game` folder), and re-read on every map load: edit one, reload the map, and you'll see the change.

```
// mymod/defs/mymod.materials
{
"name" "metal"
"footsteps" "mymod/steps/metal"
"textures" "e1u1/metal* e1u1/floor1_* e2u3/grate?"
}
```

| Key | What it does |
|---|---|
| `name` | the material's name, up to 15 letters |
| `footsteps` | where its step sounds are, under `sound/`, without the number. `mymod/steps/metal` plays `metal1.wav` to `metal8.wav`, whichever exist. Default: `player/steps/<name>` |
| `textures` | the textures made of it. `*` matches any letters, `?` one letter. Use map texture names like `e1u1/metal3_5` |

- A block with a name that's already used **changes** that material, so a mod can give the stock `wood` new step sounds without repeating anything else.
- A new name **adds** a material.
- Mistakes are reported with the file and line, and that block is skipped.

## The shipped materials

The game ships `baseq2/defs/baseq2.materials` with the re-release's materials and the step sounds it has for them (in `sound/player/steps/`, re-release data only):

| | | | |
|---|---|---|---|
| `boot` | `carpet` | `clank` | `energy` |
| `flesh` | `glass` | `grass` | `junk` |
| `ladder` | `meat` | `mech` | `snow` |
| `splash` | `step` | `tile` | `wood` |

`ladder` plays while you climb a ladder, whatever the surface says.

On base1 the floor (`e1u1/metal3_5`) is `clank`.

## Commands

| Command | What it does |
|---|---|
| `materials` | lists every material: its footsteps, how many texture patterns name it, and which file last defined it |
| `material` | names the texture and material of the surface in front of you |

## Limits

- 256 materials and 2048 texture patterns in all.
- Up to 64 materials with step sounds in one level, 8 sound versions each.
- Quake III maps (IBSP 46) don't get materials from these files.

## For programmers

The material name is in every surface: `trace.surface->material` in the game, `csurface_t` in the engine. The engine side is `src/common/materials.c`; the map loader calls `Mat_TextureMaterial` for each texture, and step sounds come from `Mat_FootstepPrefix` through the effects extension's `FootstepSfx`.

The check `materials` covers the shipped file, a mod overriding a texture and a material, and broken blocks (see [[Testing]]).
