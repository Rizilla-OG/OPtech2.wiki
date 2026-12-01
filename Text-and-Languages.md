# Text and Languages

OpenTech2 draws text from TrueType fonts at the exact size it appears on screen, in any language a font
covers. HUD text, the console, menus, centerprints and chat stay sharp at any scale, and accents, Greek,
Cyrillic, Japanese, Korean and the rest show as themselves. You can type them too, and the game's own text
can be switched between the languages the game data has.

![A centerprint in five scripts on base1: German, Russian, Japanese, Korean and Greek, sharp at HUD scale 3](images/text_unicode_centerprint.png)

*One centerprint, five scripts: Latin with accents, Cyrillic, Japanese, Korean, Greek (re-release data, GL3, HUD scale 3).*

## What you get

- **Sharp at any size.** Each character is drawn from the font at the size it's shown, instead of one
  small picture stretched. Turn `r_hudscale`, `r_consolescale` or `r_menuscale` up (or leave them on auto,
  `-1`, which follows the window's height) and the text stays crisp.
- **Every character a font has.** Strings are UTF-8 everywhere: the console, chat, centerprints, the HUD,
  menus, the re-release's own HUD and messages, and Lua scripts.
- **Quake's own glyphs still work.** Old Quake II text uses bytes 128 to 255 for "green" (alternate) text
  and a few special symbols, and 1 to 31 for the bars and arrows in the console. Any byte that isn't part of
  a valid UTF-8 character is still drawn the old way, so old mods, maps, the green "Outer Base" headings
  and the console's separator bars look exactly as before.
- **Typing in any language.** Your keyboard layout or input method (for Japanese, Korean, Chinese) types
  straight into the console, the chat line and menu text fields (your player name, a server address). The
  arrows, Backspace and Delete move and delete whole characters, not bytes.
- **The game's text in your language.** Options → **language** (with the re-release data).

## Fonts

Characters come from a chain of fonts. The first font in the chain that has a character draws it:

1. `r_ttffont`: **Hack** by default (shipped with OpenTech2 in `baseq2/fonts/`, MIT-style license beside
   it). It covers Latin, Greek and Cyrillic, and it's monospaced, which keeps the console's columns
   straight.
2. `r_ttffont_fallback`: a list separated by `;`, by default
   `NotoSans-Bold;NotoSansJP-Regular;NotoSansKR-Regular`. These come with the **re-release** data (in
   `Q2Game.kpf`), so with it Japanese and Korean (and the many symbols Noto Sans has) show; with the classic
   data alone those fonts aren't there and characters Hack lacks stay blank.

All fonts are matched to the same size, so a Japanese word in the middle of an English sentence sits at the
same height as the letters around it. A font name is looked for as `fonts/<name>.ttf`, then
`fonts/<name>.otf`, in every game and mod folder (and inside pak and pk3/kpf files).

| Setting | Default | What it does |
|---|---|---|
| `r_ttffont` | `Hack-Regular` | the first font. `""` uses the old 8x8 bitmap font instead (ASCII only). |
| `r_ttffont_fallback` | `NotoSans-Bold;NotoSansJP-Regular;NotoSansKR-Regular` | fonts that fill in characters the first one lacks, in order |
| `r_ttffont_menu` | `ShareTechMono-Regular` | **new in M3** the menus' font (the re-release look), in front of the chain above; `""` draws menus in the same fonts as everything else. Share Tech Mono ships in `baseq2/fonts/` under the SIL Open Font License. |

Both are saved in your config and take effect when the renderer starts again (`vid_restart`).

**Adding a font in a mod:** put `fonts/MyFont.ttf` in the mod folder and set `r_ttffont MyFont` (or add it
to `r_ttffont_fallback` to fill in one script). TrueType (`.ttf`) and OpenType with CFF outlines (`.otf`)
both work.

## Languages

With the re-release data, **Options → language** lists every translation the game has, each by its own
name: English, Français, Deutsch, Italiano, Русский, Español. Choosing one changes the game's text
(objectives, pickup and level messages, the re-release HUD, menu items that have translations) at once,
the open menu included. The classic data has no translations, so the choice doesn't appear there.

![The Options menu with the language set to Russian: the translated items (sound volume, music volume, look sensitivity, always run, invert look, crosshair style, reset settings) in Russian](images/text_language_menu.png)

*Options with the language on Русский: the items that have translations switch right away.*

The setting is the `language` cvar (`english`, `french`, `german`, `italian`, `russian`, `spanish`, or any
other translation file's name). From the console: `set language german`, then `menu_language` so the text
loads again.

**Adding a translation:** translations are text files named `localization/loc_<language>.txt`, one line a
message:

```
// generic menu
m_on = "On"
m_off = "Off"
m_back = "Back"
```

Copy the English one out of `Q2Game.kpf`, translate the quoted text (saved as UTF-8), and put it in your mod
or game folder as `localization/loc_mylanguage.txt`. It shows up in the language choice by its file name
(the known languages get their own names: 日本語, 한국어, 中文, Polski, Português, Čeština, Türkçe,
Українська...). Keys missing from a translation fall back to the text the game passed.

## Typing

Typing works as you'd expect in any text field. A few details:

- The console and chat lines keep UTF-8 text whole: what you type is what `say`, `echo`, `name` or a
  cvar gets, and what the terminal and `logfile` write.
- In the console, a long line wraps between characters, never in the middle of one.
- Japanese, Korean and Chinese input methods work through SDL's text input: the composed text goes in
  when you confirm it.
- For scripts and tests (with `developer 1`): `typetext <text>` types text as the keyboard would, and
  `presskey <key>` presses one key (`presskey BACKSPACE`, `presskey ENTER`, `presskey LEFTARROW`).

![The console with a line in five scripts and a typed say command, the cursor after it](images/text_console.png)

*The console: printed text in five scripts and a line being typed.*

## For mod and game makers

- **Send UTF-8.** Any string your game library, client game or Lua script hands the engine (centerprints,
  `cprint`, HUD layout strings, menu labels, map messages) can hold UTF-8 text.
- **Green text still works** the old way: set the high bit on ASCII letters, or use the layout `string2`
  and the alternate-text flags. Don't mix it into UTF-8 words (a high-bit letter followed by the right
  bytes can read as a UTF-8 character).
- **Measuring text:** the re-release client game API's `SCR_MeasureFontString` and the engine's centred
  drawing use the real width of each character now, so centred and right-aligned text lines up with any
  script. Renderers export `DrawStringWidth` (renderer API 14) for that.
- **The bitmap font** (`r_ttffont ""`) is ASCII and Quake's glyphs only. It's also what a window under 720
  lines tall draws its menus and console with (new in M3): the TrueType font is unreadable that small.

## How it works

The text code is shared by every renderer (Vulkan, GL3 and software; GL1, GL4 and GLES3 in the M2 download) in
`client/refresh/files/font.c`, using stb_truetype:

- Characters are made on demand in **pages** of 64 neighbouring characters at one pixel size (and one for
  green text). A page is an ordinary picture made with the renderer's own image loader, so no renderer needs
  special texture updates; it's made the first time one of its characters is drawn at that size and kept
  until the renderer restarts. Up to 256 pages exist at once.
- The size is the text's em on screen: 12 units at scale 1, times the scale. The layout units haven't
  changed (a line is 8 units high, the baseline 8 down), so nothing on screen moved.
- Strings are read with a strict UTF-8 decoder: a byte that doesn't start a valid, shortest-form sequence
  is a Quake glyph.
- The command parser and the terminal output used to treat bytes 128 and up as spaces or blank them; both
  keep UTF-8 now.

## Limits

- Scripts that need shaping (Arabic, Hebrew, Hindi and other Indic scripts, Thai) show their separate
  letters, not joined or reordered: there is no text shaping. Right-to-left text runs left to right.
- Chinese needs a font with Chinese characters in the chain; the re-release ships Japanese and Korean
  fonts, which cover many but not all of them.
- The copy of a centerprint printed in the console is cut at 40 characters a line, as in stock Quake II.
- Colour emoji aren't drawn (stb_truetype reads outlines only).

## More screenshots

Shots from the automated checks and A/B comparisons made while this was built.

![M2: Console modern OpenGL 3](images/m2_console_modern_gl3.png)

![M2: Site console at 1440p](images/m2_site_console_1440p.png)
