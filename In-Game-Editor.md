# In-Game Editor

OpenTech2 has a map entity editor built into the game. You can move, turn, add,
delete and change the entities of the map you're playing (monsters, items,
lights, triggers, doors and the rest), then play the level again with the
changes. Brushes (walls, floors, doors' shapes) aren't edited here: that stays
in your map editor (TrenchBroom, J.A.C.K., NetRadiant).

The editor works with every game: the stock game, mods, and re-release game
libraries such as q2arpg. In the M2 download it needs the GL3 or GL4 renderer
(`vid_renderer gl3`); M3 brings it to Vulkan.

![The editor open on base1: the main window and the Entities list on the left, the Entity window with a dead soldier's keys on the right, coloured boxes around the map's entities, and the move and turn gizmo on the picked soldier](images/editor_gizmo_inspector.png)

*The editor on base1, with a dead soldier picked: its keys on the right, the arrows and ring to move and turn it.*

> **The editor is experimental.** Treat it as unsafe for now: only use it on maps and game folders you have
> backed up. If anything goes wrong, please [open an issue on GitHub](https://github.com/Rizilla-OG/OPtech2/issues)
> so it doesn't get lost.

## Opening it

Press **F8**, or type `editor` in the console. Single player pauses while the
editor is open; press F8 again to go back to the game.

| To | Do |
|---|---|
| Look around | hold the right mouse button and move the mouse |
| Fly | W A S D, Space up, C down, hold Shift to go faster |
| Pick an entity | click its box, or click it in the Entities list |
| Pick more than one | Ctrl+click boxes (Ctrl+click again takes one out); in the list, Ctrl+click or Shift+click a run |
| Pick every shown one | Ctrl+A (the kinds the Show checkboxes show) |
| Unpick | Esc, or click empty space |
| Move them | drag one of the arrows (red X, green Y, blue Z): every picked entity moves together |
| Turn them | drag the ring (changes each one's `angle`) |
| Move or turn freely | hold Ctrl while dragging (else grid steps and 15 degree steps) |
| Copy and move the copies | hold Shift when you start dragging an arrow |
| Nudge them one grid step | arrow keys (along the world axis nearest to where you look), Page Up / Page Down for up and down |
| Change the grid | `[` halves it, `]` doubles it (1 to 256, starts at 8), or the Grid box |
| Drop them to the floor | End, or Drop in the Entity window |
| Fly to them | F, Focus in the Entity window, or double-click in the Entities list |
| Link them | L (or Link), then click the entity they should trigger |
| Place a new entity | P (or Click to place), then click where it goes; Shift+click keeps placing |
| Undo, redo | Ctrl+Z, Ctrl+Y (or Ctrl+Shift+Z) |
| Copy them | Ctrl+D, or Copy in the Entity window (one grid step over, 16 at least) |
| Delete them | Delete, or Delete in the Entity window |
| Save | Ctrl+S, or Save |

Each entity has a box coloured by kind: red monsters, green items, blue player
starts, yellow lights, cyan triggers, purple brush entities (doors, lifts),
grey everything else. The Show checkboxes hide kinds (triggers and brush
entities start hidden), and the Distance slider hides boxes further away. The
picked entities are drawn in white and always shown.

Lines show what triggers what (`target`, `killtarget`, `pathtarget`,
`combattarget`, `deathtarget`, `healthtarget`, `itemtarget` pointing at a
`targetname`): yellow from the picked entities to what they trigger, cyan
from whatever triggers them. The **Links** checkbox draws every shown
entity's lines, in grey.

![Three health packs picked at once, drawn in white, with yellow lines to the dead soldier they trigger](images/editor_multiselect_links.png)

*Three entities picked at once: the gizmo moves all of them, and the yellow lines go to what they trigger.*

![The same three health packs after Copy and a nudge: the copies are picked in white, the originals are green again](images/editor_copy_nudge.png)

*After Copy and a nudge: the copies are picked, the originals stay where they were.*

### The Entities list

**Find** keeps the entities whose class or any key value has every word you
type: `monster` finds every monster, `target=t1` finds what triggers `t1`,
`monster spawnflags=256` finds monsters with that flag. **Pick all found**
picks them all (to move or delete them together). Entities with a
`targetname` show it in brackets.

### Linking

Pick what should do the triggering (a button, a trigger, several monsters),
press **L**, then click what should be triggered (a door, a light). The
picked entities' `target` is set to its `targetname`; if it has none it gets
a free one (`t1`, `t2`, ...). One undo step takes it all back.

### Placing

**P** (or **Click to place** under New entity) places the class in the
classname box where you click: it flies along the pointer until it touches
the world, snaps to the grid where it fits, and drops to the floor. Hold
Shift while clicking to place several; Esc stops.

### The Entity window

It lists the last picked entity's keys (and how many more are picked). Click a value to change it; the change
shows at once, and one visit to a field is one undo step. **x** removes a key.
**Add a key** adds one (or changes it, if it's there). **New entity** places
an entity of any class 128 units in front of the camera.

Brush entities can't be copied or added: their brushes are in the map file.
They can be changed, moved (an `origin` key moves the whole brush model) and
deleted.

## Box volumes: triggers with no brushes

In a normal map a trigger is a brush: you draw its shape in TrenchBroom and compile. In OpenTech2 a
trigger can also be a plain **box** around a point, set by two keys:

| Key | Means |
|---|---|
| `mins` | the box's low corner, measured from the entity's `origin` (for example `-64 -64 0`) |
| `maxs` | the box's high corner, measured from the `origin` (for example `64 64 96`) |

That means you can place triggers right in the editor, with no compile at all:

1. Type a trigger's class in **New entity** (say `trigger_multiple`) and press **Place ahead**, or
   press **P** and click where it should go. It arrives as a 64 unit cube (`mins -32 -32 -32`,
   `maxs 32 32 32`), already working in the running level.
2. With the box picked, a small coloured square sits in the middle of each of its six faces (red for
   the X faces, green for Y, blue for Z). Drag one and that face moves, on the grid (hold **Ctrl** for
   whole units). The opposite face stays put, so you can stretch a box over a doorway or a whole room.
   A box never gets thinner than 1 unit.
3. The move arrows and the ring still move and turn the whole box. Give it a `target` (or press **L**
   and click what it should fire) and it works like any trigger.

![A trigger_multiple box picked in the editor: a white box with a small square handle on each face, the move arrows in the middle, and its mins and maxs keys in the Entity window](images/editor_box_volume.png)

*A `trigger_multiple` as a box volume: the handles on its faces stretch it, its `mins` and `maxs` keys show the corners.*

Every trigger in OpenTech2's game takes a box: `trigger_multiple`, `trigger_once`, `trigger_push`,
`trigger_hurt`, `trigger_gravity`, `trigger_monsterjump`, `trigger_teleport`, `trigger_disguise` and the
rest of the triggers that normally need brushes. A trigger with no brushes **and** no box gets a small
16 unit box and a warning in the developer console, so a mistake shows up instead of vanishing.

Box volumes are saved in the edits file like any other keys, and they bake into the map and export to its
source the same way (the source gets the two keys; TrenchBroom shows the entity as a point there).

**Re-release game libraries** (id's own game, q2arpg and other mods built on the re-release code) already
read `mins` and `maxs` on their triggers, so box triggers work in them too.

## Monster spawn zones

`misc_spawn_zone` is a box volume that spawns monsters. Every few seconds it picks a free spot on the floor
somewhere inside its box (never inside a wall, and never on someone's head), and a monster appears there
with the teleport flash.

| Key | Means |
|---|---|
| `mins`, `maxs` | the box, as above |
| `monsters` | the classes to pick from at random, separated by `;` (commas or spaces work too). Default `monster_soldier`. Example: `monster_soldier;monster_infantry;monster_gunner` |
| `count` | how many of its monsters can be alive at once (default 3). When one dies, another comes. |
| `total` | how many it spawns in all, then it stops. `0` (the default) never stops. |
| `wait` | seconds between spawns (default 5) |
| `target` | fired once, when its `total` has spawned and every one of them is dead: open the door when the wave is cleared |
| `targetname` | using it turns it on and off |
| spawnflag 1, **Start off** | it waits until something uses it (a trigger, a button) before it spawns anything |

![The editor with a misc_spawn_zone picked: a big white box over the start room of base1, its keys (monsters, count, wait) in the Entity window](images/editor_spawn_zone.png)

*A spawn zone over base1's start room: light soldiers and infantry, four at a time.*

Some things to know:
- The zone does nothing in deathmatch.
- Single player pauses while the editor is open, so the zone doesn't spawn either. Close the editor
  (F8) to watch it fill up.
- If a spot is taken or blocked it tries another, up to a dozen times per spawn, and waits half a second
  before trying again, so a zone over a crowded room just fills more slowly.
- A zone that crosses a wall spawns on both sides of it: keep the box inside the room.
- Monsters it spawns count for the level's monster total, like monsters from any other spawner.
- q2arpg has the same entity with the same keys, plus `loot_zone` (kills inside it drop better loot):
  see its MODDING.md.

## Lua zones

`trigger_lua` tells your mod's Lua script when a player walks into it and out of it. It's a trigger, so
it can be brushes in the map or a box volume placed in the editor.

| Key | Means |
|---|---|
| `zone` | the name your script sees (default: its `targetname`) |
| `targetname` | using it turns it on and off |
| spawnflag 1, **Start off** | it does nothing until it's used |

The script gets two events, each with the zone's name and the player's number:

```lua
game.on("zone_enter", function(zone, player)
  if zone == "armory" then
    game.centerprint(player, "The armory. Take what you need.")
  end
end)

game.on("zone_leave", function(zone, player)
  if zone == "armory" then game.cprint(player, "Leaving the armory") end
end)
```

`zone_leave` also comes when a player inside dies or leaves the game, or when the zone is turned off.
Only players count for now (not monsters). See [[Lua Scripting]] for the rest of the script API.

## The TrenchBroom loop

Brushes (walls, floors, the shapes of doors) stay in your map editor. The loop takes the waiting out of
it: save the map in TrenchBroom and OpenTech2 compiles it in the background and loads it again, with you
standing where you were. The full guide is on its own page: [[TrenchBroom Loop]].

## Live editing

What you change happens in the game right away. Drag a soldier's arrow and the real soldier slides
along with it. Change a key, say its spawnflags, and the soldier respawns with the new value. Placing,
copying, deleting, undo and redo all show up in the level at once, so you can try things and see them
straight away.

There's a **Live** checkbox in the editor window. Untick it when you'd rather only move the boxes for a
while (with a pack of monsters awake nearby, for example); whatever you changed meanwhile goes through
when you tick it again.

A few things to know:
- Live changes are in the running level only until you **save**. Reload the map without saving and
  they're gone.
- The world's own keys (sky, fog, music) need a reload.
- It works on the machine running the level: single player, or the host of a game.
- The game library has to help (it does the respawning). OpenTech2's own game does, and so does q2arpg
  (from 0.9.12). Mods that don't still get the boxes, and Save and reload.

For mod makers: the game library answers `OPtech2_GetExtension("optech2_edit")` with three functions:
find the entity a map entity spawned as (map entities are numbered by their place in the level's
entity text), spawn or respawn an entity from its keys, and remove one. See `optech2_edit_ext_t` in
`common/header/optech2_ext.h`.

## Entity definitions (FGD files)

The editor knows what every class is and which keys it takes from **FGD files**, the same entity
definition format TrenchBroom and other map editors use. It reads every `fgd/<name>.fgd` in the game
folders in play: baseq2, any `fs_mods` folders, and the game folder. When two folders define the same
class, the one higher up the stack wins, so a mod can change the stock classes too.

OpenTech2 ships `fgd/optech2.fgd` for the stock game. It's written from the game code itself (the
entity notes id left above each spawn function, and the tables of keys the game reads), so it lists
exactly what our game spawns: 459 classes. Mods ship their own; q2arpg's re-release FGD works as it is.

With definitions, each key gets the right kind of field:

| Key type | You get |
|---|---|
| classname | a searchable list of the defined classes (point classes for point entities, brush classes for brush entities) |
| choices | a dropdown with each value's name |
| flags (spawnflags) | the number, plus a named checkbox for each bit: Ambush, Trigger spawn, Not in Easy, Coop only... |
| color | a colour picker (keeps a light's fourth number, its brightness) |
| target_destination | type a name, or pick one of the map's targetnames from the list |
| integer, float | number-only fields |

Hover over a key's name for its label, help text, type and default. **Add a key this class has...**
lists the keys the class takes that the entity doesn't have yet, filled with their defaults. Boxes in
the view take the definition's size and colour where the class gives one. Keys the definitions don't
know stay plain text fields, so anything a mod reads still works.

![The Entity window with a soldier picked: its spawnflags as named checkboxes, Trigger spawn ticked](images/editor_fgd_spawnflags.png)

*A soldier's spawnflags as checkboxes; the classname is a dropdown.*

![The Entity window with the world picked: fog colours as red, green and blue numbers with a colour swatch](images/editor_fgd_colors.png)

*The world's fog colours get colour pickers.*

## How changes are kept: edit files

The editor doesn't change the map file. It saves the changes to a list of
edits, `maps/<map>.edits`, in your game folder (on Linux
`~/.local/share/OpenTech2/baseq2/maps/`, or the mod's folder). When a map
loads, the server reads its edits file and applies it to the map's entities
before the game spawns anything. So:

- the original map is never touched, and deleting the `.edits` file undoes
  everything;
- an edits file can be shared on its own, small, next to a map someone else
  made;
- it works with any game library, because the game only sees the edited
  entity list.

**Save** writes the file. **Save and reload the level** writes it and starts
the map again, so you play the changed level; the editor stays open with its
camera where it was. A change you didn't save is only in the editor.

### The file

It looks like the entities in a map file. Each block is one edit:

```
// OpenTech2 editor changes to maps/base1.bsp, applied when it loads.
{
"edit" "change"
"entity" "9"
"was_classname" "misc_deadsoldier"
"was_origin" "-150 1424 -128"
"origin" "128 -250 40"
"angle" "90"
}
{
"edit" "delete"
"entity" "7"
"was_classname" "monster_infantry"
"was_origin" "-1824 1288 120"
}
{
"edit" "add"
"classname" "item_armor_shard"
"origin" "160 -300 40"
}
```

- `"edit"`: `change`, `delete` or `add`.
- `change` and `delete` name the entity: `"entity"` is its number in the
  map (the first entity, the world, is 0), `"was_classname"` and
  `"was_origin"` its class and origin in the map. An edit is applied to that
  number if the class (and origin) still match there; if the map was rebuilt
  and the numbers moved, to the entity of that class at that origin. One that
  matches nothing is skipped, with a message in the console.
- `change` sets every other key it has; a key written `"-name" ""` removes
  that key.
- `add` makes a new entity with its keys.

`//` starts a comment. You can write or change the file by hand.

## Making the changes part of the map

When you're happy with the changes, there are three ways to keep them:

**Bake into the map** (`editor_bake`) writes a copy of the map with the
changes in its entities, `maps/<map>.bsp`, to your game folder, where the
game loads it in place of the original. Everything else in the map (lighting,
BSPX data) is copied unchanged. The edits file is renamed `<map>.edits.baked`,
since its changes are in the map now. Delete the copied `.bsp` to go back to
the original map.

**Export entities** (`editor_export`) writes the whole edited entity list to
`maps/<map>.ent`. The engine loads a map's `.ent` file in place of the
entities in the map, so this works like a bake without copying the map. The
edits file is renamed `<map>.edits.baked` too.

**Export into the map's source** (`editor_export <path to the .map file>`)
puts the changes into your map's source file, for your map editor and
compiler. It writes `<name>_edited.map` next to the source and doesn't change
the source itself. Each compiled entity is found in the source by its class,
in order (compilers keep the order; func_group and the like are left out),
and checked by its origin. Only the keys that changed are written in, so the
source keeps its brushes and any keys of its own. Added entities go at the
end. The console says if a changed entity couldn't be found in the source.

## Console commands

All of these work with the editor open or closed, so scripts and tests can use
them.

| Command | Does |
|---|---|
| `editor` | opens or closes the editor (F8) |
| `editor_select <number or classname>` | picks an entity by its number, or the first of a class |
| `editor_set <key> <value>` | sets a key on the picked entity; `""` removes it |
| `editor_add <classname> [x y z]` | adds an entity there (else in front of the camera) and picks it |
| `editor_select_add <number or classname>` | picks one more, or every entity of a class |
| `editor_picked` | prints the picked entities (number, class, origin, target, targetname) |
| `editor_nudge <x> <y> <z>` | moves the picked entities |
| `editor_drop` | drops the picked point entities to the floor |
| `editor_copy` | copies the picked point entities one grid step over, and picks the copies |
| `editor_link <number>` | the picked entities trigger that one (`target` = its `targetname`) |
| `editor_grid [size]` | shows or sets the grid (1 to 256) |
| `editor_focus` | flies the camera to the picked entities (F) |
| `editor_camera <x> <y> <z> [pitch yaw]` | puts the editor camera there (scripts, screenshots) |
| `editor_source [path]` | shows or sets the level's `.map` for the [[TrenchBroom Loop]] |
| `editor_compile [full]` | compiles the level's `.map` now (fast, or at release quality) and reloads it |
| `editor_delete` | deletes the picked entities |
| `editor_undo`, `editor_redo` | undo, redo |
| `editor_save` | writes `maps/<map>.edits` |
| `editor_reload` | saves and starts the map again |
| `editor_bake` | saves, then writes the changes into a copy of the map |
| `editor_export [source.map]` | writes `maps/<map>.ent`, or the changes into a copy of the source |

Example, in a config file:

```
editor_select misc_deadsoldier
editor_set origin "128 -320 24"
editor_set angle "90"
editor_add item_armor_shard 160 -300 40
editor_reload
```

## How it's built

The editor's windows are [Dear ImGui](https://github.com/ocornut/imgui) (v1.93.1, MIT license), bundled
with the engine. The renderer draws them through two calls added to the renderer interface
(`UITexture` and `DrawUITriangles`, renderer API 13), which GL3 and GL4 have in the M2 download;
Vulkan gets them in M3.

The boxes and the gizmo are drawn over the view in screen space. Picking casts a ray from the
mouse through the view and takes the nearest box it hits (a point entity inside a brush entity
wins, so you can pick a monster standing in a trigger).

The edits file is applied in the server (`common/edits.c`), right before the map's entities go
to the game library, so the game never knows the entities were edited. The editor reads the same
file the same way to show the edited map.

Box volumes are plain keys: the game reads `mins` and `maxs` when a trigger has no brush model
(`G_SetTriggerShape` in `g_trigger.c`). The editor draws their boxes from the same keys and turns a
face handle drag into new `mins`/`maxs` values. The TrenchBroom loop (`client/editor/map_loop.cpp`)
runs every frame, editor open or closed: it checks the `.map` file's time twice a second and runs
the compilers as separate processes, one after another, so the game never waits for them.

## Still to come

- the editor on Vulkan (M3; GL1, GL4 and GLES3 retire in M3, and the software renderer stays only for tests)
- monsters (not just players) in Lua zones
- more box volume kinds as the game needs them

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Spawn zone ingame](images/m2_spawn_zone_ingame.png)

![M3: Editor vulkan](images/m3_editor_vulkan.png)

![M3: Editor vulkan box](images/m3_editor_vulkan_box.png)
