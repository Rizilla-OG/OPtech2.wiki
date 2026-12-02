# Data menus

Every menu in OpenTech2 is a text file, with an optional Lua script for anything that needs logic. A mod changes a menu by shipping its own copy of the file, with no C and no rebuild.

The full reference (every page key, item key, condition, Lua function and command) is in the repo: [`mods/MENUS.md`](https://github.com/Rizilla-OG/OPtech2/blob/main/mods/MENUS.md).

## Where they live

- The stock pages ship in `baseq2/menus/` (copied there from `stuff/menus/` on every build).
- A page is `menus/<name>.menu`, in the game folder or any mod folder. The topmost folder's copy wins.
- A page named like a stock menu replaces it everywhere it opens from: `menus/options.menu` replaces `menu_options`, whether you get there from ESC's main menu or from another menu's link.
- `menu <name>` opens a page. `menu_builtin <name>` opens the old C menu anyway. The C menus are all still in the engine, as a fallback.

Every stock menu has a data page: main, single player, multiplayer, options, video, game and HUD options, key bindings (four pages), gamepad, sticks and gyro, load and save, join server, start server, address book, player setup, mods, level select, download options, deathmatch flags, credits and quit.

## What a page looks like

Pages use the same `"key" "value"` blocks as map entities and the definition files:

```
{
"title" "Game"
}
{
"type" "slider"
"label" "mouse speed"
"cvar" "sensitivity"
"min" "1"
"max" "20"
}
{
"type" "action"
"label" "video options"
"command" "menu video"
}
```

Item types: `slider`, `choice`, `toggle`, `action`, `field`, `bind`, `label`, `space`, and `list` (filled by a Lua function).

**Disabled items (new in M3):** any item takes `disabled`, a condition written like `if`. While it holds, the
item is shown dimmed and still selectable, but does nothing, and `disabled_status` replaces its help line to say
why. The video menu uses it for options that can't work right now:

```
{
"type" "choice"
"label" "upscaler"
"cvar" "r_upscaler"
"options" "AMD FSR 1=1;nearest=0"
"disabled" "lua:native_scale"
"disabled_status" "nothing to upscale at render scale 1"
}
```

**Tabs (new in M3):** the page keys `tabs` (`label=page;label=page;...`), `tab_cvar` and `tab_lua` put tabs in
the re-release look's top bar. TAB, the number keys and a click switch them: the tab's page goes into `tab_cvar`
and the page script's `tab_lua` runs (with no `tab_lua`, the tab's page simply replaces this one). An item with
`"if" "!styled"` shows only in the classic look, as the video pages' own "page" row does.

A tab whose page file isn't there is left out (checked as the page opens), so a page can name a tab that a mod
may fill in. A `choice` with `"options" "$tabs"` lists the page's tabs as its top bar shows them: the classic
look's "page" row.

**Key bindings (new in M3):** Options → key bindings has the re-release's binds in four tabs: **player**,
**weapon** (including the weapon wheel and one key per weapon slot: pressing it again cycles the slot's
weapons), **inventory** (the inventory wheel) and **multiplayer** (chat, scoreboard, gestures and point/ping).
TAB or 1-4 switch tabs; while a row waits for its key, TAB and the number keys go to the bind instead. A fifth tab,
**game**, shows when a mod ships `menus/keys_game.menu` with its own commands (q2arpg does: its loot, skills and
gun slot keys). How to write one: `mods/MENUS.md` in the engine repo, "Your own key bindings tab".

![Key bindings](https://raw.githubusercontent.com/Rizilla-OG/OPtech2/main/docs/screenshots/m3_menu_keys_tabs.png)

`menu_cursor <n>` puts the top page's cursor on its item `n`: the video pages switch tabs with a `page` choice
whose Lua opens the next page in place of this one and keeps the cursor on that row.

**The shipped pages in the default look (M3):**

![The main menu: single player, multiplayer, options, video, mods, achievements, quit, with the info box](images/menu_main.png)

![Options: sound, mouse, look and crosshair settings, the language choice and the game and HUD page](images/menu_options.png)

![Load game: restart level, the quicksave and the save slots, with pages](images/menu_loadgame.png)

![Player setup: name, model, skin and handedness, with the turning player model beside it](images/menu_playerconfig.png)

## Lua on a page

A page can come with `menus/<name>.lua`. It runs every time the page opens, in its own environment, inside the same sandbox as gameplay scripts but with tighter limits: 1,000,000 instructions per call and 16 MB.

- `"type" "list" "source" "fn"`: `fn()` returns the entries (`label`, `command`, `status`, `action = function`, or a `type` to make a real slider, choice and so on).
- `"lua" "fn"` on an action runs `fn()` when it's picked.
- `"if" "lua:fn"` shows the item only when `fn()` says so.
- The page key `"open" "fn"` runs before the items are built; `"keys" "fn"` gets asked about each key press first.

A script error or endless loop is reported and the page carries on.

## The two looks

| `ui_menustyle` | Look |
|---|---|
| `-1` (default) | follows the data: re-release look on re-release data, classic on classic |
| `0` | classic: the 1997 pictures and bitmap font |
| `1` | re-release look: a dark panel with an amber edge, 14-unit rows, a bar on the selected row, labels left and values right, TrueType text |

In the re-release look the mouse works everywhere: hovering selects, clicking picks (a click on a slider's bar sets that value), the right button goes back and the wheel scrolls. The stock C menus are drawn in that look too.

## For checks

`presskey <key>`, `typetext <text>` and `menu_pointer <x> <y>` (all need `developer 1`) press a key or place the mouse pointer as if you did, so automated checks can drive menus. The check `data-menus` compares each data page with the stock one pixel for pixel and works through saving, binding and the like.

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![Datamenu dmoptions](images/datamenu-dmoptions.png)

![Datamenu options](images/datamenu-options.png)

![Datamenu re-release style](images/datamenu-rr-style.png)

![Menus main](images/menus-main.png)

![Menus options](images/menus-options.png)

![Menus player](images/menus-player.png)
