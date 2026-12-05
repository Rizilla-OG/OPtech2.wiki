# Animation

Two things here: **layers** (a second animation mixed into a skeletal model) and **frame events** (sounds tied to a model's frames). Both are set up in a small text file next to the model, `<model name>.anim`, and both run on the client.

## How models animate

Quake II models change frame ten times a second, and the client slides between the last two frames so the motion looks smooth. Models with a skeleton (IQM, MD5, MDR and a few more) can be drawn two ways:

- `r_skeletalanimation 1` (default): every frame you see, the renderer moves the bones and bends the mesh around them. Between animation frames, bones blend as rotations, so arms swing naturally instead of shrinking through the middle.
- `r_skeletalanimation 0`: every animation frame was turned into a plain mesh when the model loaded, and the renderer blends between those like an MD2.

IQM models load both ways: they keep their skeleton, and every frame is also baked for `r_skeletalanimation 0`.

Either way the work happens on the graphics card (`r_gpumodels 1`, the default): the model's frames and bone
weights are uploaded once, and each frame only the bones' positions are sent. `r_gpumodels 0` does it on the CPU.

Plain MD2 models have no bones. Layers do nothing on them; frame events work.

## Layers

A layer is a second animation playing on the same model at the same time:

| How | Looks like |
|---|---|
| over the whole body, at some weight | a blend between two animations: halfway between standing and crouching, a slow fade from one to the next |
| from one joint down | the upper body plays one animation while the legs play another: shooting while running |

The game turns a layer on per entity with two [[Net Fields]], `layer_frame` (which frame of the model) and `layer_weight` (0 to 100 percent). From Lua:

```lua
local guard = game.find("misc_model")[1]
game.set_layer(guard, 25, 1.0)   -- frame 25 on top, fully
game.set_layer(guard, 25, 0.5)   -- half and half
game.set_layer(guard, 0, 0)      -- off
```

To play an animation on the layer, change its frame over time (ten a second, like everything else), for example with `game.after`. The client slides between the layer's last two frames the same way it does for the main animation.

### Where the upper body starts

Put the joint's name in the model's `.anim` file:

```
// models/monsters/guard/tris.anim  (next to tris.iqm)
{
"layer_joint" "spine"
}
```

That joint and every joint below it play the layer; the rest keep the main animation. The named joint stays where the main animation puts it and only its rotation changes, and the joints below blend relative to their parents. So a shooting upper body sits on the running hips, instead of floating where the shooting animation had its hips.

Without a `layer_joint` (or without an `.anim` file) the layer blends over the whole body. A name the model doesn't have switches the layer off for that model, so check the joint names your exporter wrote.

## Frame events

The same file can play sounds on frames:

```
{
"event" "4 footstep"
"event" "10 footstep"
"event" "22 sound guard/swing.wav"
}
```

| Event | Does |
|---|---|
| `<frame> footstep` | the step sound of the floor under the model, picked by its [[Materials]] like the player's steps (nothing with `cl_footsteps 0`) |
| `<frame> sound <file>` | plays that sound (path under `sound/`) from the model |

- They fire when the model's frame **changes to** that frame, for the main animation and for the layer's.
- A model that comes into view, or is already on that frame when the level starts, doesn't fire it. Only frames it moves to count.
- Up to 32 events per model. They work on any model, MD2 included.
- `cl_showanimevents 1` prints each event as it fires (`anim event: entity 12 frame 4: 4 footstep`), which is the quick way to find the right frame numbers.
- A broken event (`"4 dance"`) is printed when the model is first seen, and left out.

## Where the file is read from

`models/guard/tris.iqm` looks for `models/guard/tris.anim`: the model's path with `.anim` as its extension, through the normal search path. A mod can ship an `.anim` for a model it doesn't own, and the top folder of the [[Mod Folders and Definitions|mod stack]] wins. It's read the first time the model shows up in a level; load the map again after editing it.

## Things that don't work (yet)

- Power-up shells on a skeletal model follow the main animation, not the layer.
- Events can't call game code; they're client side, for sounds. Game logic still hooks frames the Quake II way, in the monster's code.
- The server doesn't read `.anim` files, so a layer's joint can't change from the game. One model, one split joint.

Modder reference with the same detail: `mods/ANIMATION.md` in the engine repo.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Anim layer weights](images/m2_anim_layer_weights.png)
