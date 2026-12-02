# Saves

## Saving and loading

| | |
|---|---|
| `save <name>` / `load <name>` | save or load by name |
| quicksave / quickload | from the menu or bound keys |
| `autosave` | the autosave slot (`save0`), used by maps' `target_autosave` |
| `restart_level` | loads the level's autosave; with none, starts the map over |

Saves go in `save/` inside the game folder, in your user folder (see [[Getting Started]]).

- Loading pauses the server before the level runs (`cl_loadpaused 1`), so nothing moves or hurts you before you see the level.
- A save whose map is gone (a removed mod, an old test map) is refused with a message before anything changes. It used to end in a fatal error.
- Re-release game libraries save in their own JSON format, in the same folders. See [[Re-release Game Libraries]].

![The load game page: restart level, the quicksave, a save made on entering Outer Base, and empty slots over four pages](images/menu_loadgame.png)

## The save format

OpenTech2 saves use a tagged format, version `OPT2-1`. Every saved field (about 517 of them, across entities, clients, the level and the game) is stored with its name, kind and size, and matched by name when loading.

What that means for you: **saves keep loading after engine updates.** A field added later gets its default; a field removed or resized is skipped. Level saves are also about 12% smaller.

Old Yamagi saves (`YQ2-x`) still load if they come from a build with the same game structures. If not, you get a message saying so (it used to be a confusing "bad string length" error).

For developers: `tools/gen_save_fields.py` generates the field table (`src/game/savegame/tables/savefields.h`) from the game headers. Run it after changing a saved struct; the pre-commit hook refuses a stale table. A pointer it doesn't know stops it, so nothing is dropped silently.

## Saves and mods

Game and level saves end with a table of item classnames. Loading maps the saved item numbers onto the current ones: inventories, the weapon in hand, items lying in the level. So a save keeps loading when a mod adds or removes items.
- An item the game no longer has is dropped, with a message.
- If the weapon in your hand is gone, you get the Blaster.

Lua scripts' `game.state` tables are saved too, as plain data, up to 1 MB. See [[Lua Scripting]].

## What isn't saved

- [[Net Fields]]. Game code sets them again (the flare sets its light every think).
- Level files from before the configstring table grew still load; they're told apart by their length.

## Testing

The check `savegame` saves on base1 (health, weapons, spawned soldiers), loads in the same session and in a fresh game, and compares the player and every entity exactly. `--save-to DIR` and `--load-from DIR` test saves across builds.
