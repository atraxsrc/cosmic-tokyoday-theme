<div align="center">

# COSMIC · Tokyo Day

![Tokyo Day palette](assets/palette.png)

Pop!_OS 24.04 on COSMIC in Tokyo Night Light lavender grey, ink and blue: desktop,
terminal, shell, editor, Firefox, Brave, cursor, wallpapers. The light half of a pair;
the dark half is [cosmic-tokyonight-theme](https://github.com/atraxsrc/cosmic-tokyonight-theme).

![Pop!_OS](https://img.shields.io/badge/Pop!_OS-24.04_LTS-2959aa?style=for-the-badge&logo=popos&logoColor=white)
![COSMIC](https://img.shields.io/badge/COSMIC-1.0.0-33635c?style=for-the-badge)
![Tokyo Day](https://img.shields.io/badge/Theme-Tokyo_Day-e6e7ed?style=for-the-badge&labelColor=2959aa)
![Firefox](https://img.shields.io/badge/Firefox-Cosmic_Tokyo_Day-2959aa?style=for-the-badge&logo=firefox-browser&logoColor=white)
[![Gallery](https://img.shields.io/badge/Gallery-All_rices-2959aa?style=for-the-badge)](https://atraxsrc.github.io/cosmic-rices/)
![License](https://img.shields.io/badge/License-MIT-707280?style=for-the-badge)

</div>

---
![Pop!_OS COSMIC desktop with the Tokyo Day theme](assets/screenshot.png)

## Palette

Tokyo Night Light from the [Tokyo Night VS Code theme](https://github.com/tokyo-night/tokyo-night-vscode-theme),
the same project the dark half cites. Body text is navy ink, so no role needed
re-tinting: everything you read as text is 4.5:1 or better on the window
background ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED`. Muted and comment sit low on purpose, as upstream does.
The terminal is an opaque pane ![#D6D8DF](https://placehold.co/12x12/d6d8df/d6d8df.png) `#D6D8DF`, a step darker than the desktop,
where yellow, purple, cyan and the number colour land between 3.9 and 4.4:1.

| Role | Color | Hex |
|------|-------|-----|
| Background | ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) Lavender grey | ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED` |
| Containers | ![#DEE0E6](https://placehold.co/12x12/dee0e6/dee0e6.png) Mist / Pane | ![#DEE0E6](https://placehold.co/12x12/dee0e6/dee0e6.png) `#DEE0E6` / ![#D6D8DF](https://placehold.co/12x12/d6d8df/d6d8df.png) `#D6D8DF` |
| Terminal | ![#D6D8DF](https://placehold.co/12x12/d6d8df/d6d8df.png) Pane, opaque | ![#D6D8DF](https://placehold.co/12x12/d6d8df/d6d8df.png) `#D6D8DF` |
| Text | ![#343B59](https://placehold.co/12x12/343b59/343b59.png) Ink | ![#343B59](https://placehold.co/12x12/343b59/343b59.png) `#343B59` |
| Accent | ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) Blue | ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA` |
| Success | ![#33635C](https://placehold.co/12x12/33635c/33635c.png) Green | ![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` |
| Warning | ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) Yellow | ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15` |
| Error | ![#8C4351](https://placehold.co/12x12/8c4351/8c4351.png) Red | ![#8C4351](https://placehold.co/12x12/8c4351/8c4351.png) `#8C4351` |
| Purple | ![#7B43BA](https://placehold.co/12x12/7b43ba/7b43ba.png) Violet | ![#7B43BA](https://placehold.co/12x12/7b43ba/7b43ba.png) `#7B43BA` |
| Cyan | ![#006C86](https://placehold.co/12x12/006c86/006c86.png) Teal | ![#006C86](https://placehold.co/12x12/006c86/006c86.png) `#006C86` |
| String | ![#385F0D](https://placehold.co/12x12/385f0d/385f0d.png) Moss | ![#385F0D](https://placehold.co/12x12/385f0d/385f0d.png) `#385F0D` |
| Number | ![#965027](https://placehold.co/12x12/965027/965027.png) Umber | ![#965027](https://placehold.co/12x12/965027/965027.png) `#965027` |
| Keyword | ![#65359D](https://placehold.co/12x12/65359d/65359d.png) Grape | ![#65359D](https://placehold.co/12x12/65359d/65359d.png) `#65359D` |
| Muted | ![#707280](https://placehold.co/12x12/707280/707280.png) Slate | ![#707280](https://placehold.co/12x12/707280/707280.png) `#707280` |
| Comment | ![#888B94](https://placehold.co/12x12/888b94/888b94.png) Grey | ![#888B94](https://placehold.co/12x12/888b94/888b94.png) `#888B94` |
| Faint | ![#9DA0AB](https://placehold.co/12x12/9da0ab/9da0ab.png) btop inactive text | ![#9DA0AB](https://placehold.co/12x12/9da0ab/9da0ab.png) `#9DA0AB` |

Window hint ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`. Ratios per role are in `docs/showcase.md`, or run
`python3 scripts/contrast.py`.

| Role | Tokyo Day | Tokyo Night |
|------|-----------|-------------|
| Background | ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED` | ![#1A1B26](https://placehold.co/12x12/1a1b26/1a1b26.png) `#1A1B26` |
| Text | ![#343B59](https://placehold.co/12x12/343b59/343b59.png) `#343B59` | ![#C0CAF5](https://placehold.co/12x12/c0caf5/c0caf5.png) `#C0CAF5` |
| Accent | ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA` | ![#7AA2F7](https://placehold.co/12x12/7aa2f7/7aa2f7.png) `#7AA2F7` |
| Success | ![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` | ![#9ECE6A](https://placehold.co/12x12/9ece6a/9ece6a.png) `#9ECE6A` |

---

## Repo Structure

```
.
├── alacritty
│   ├── tokyoday.toml            # Alacritty colour scheme
│   └── install.sh
├── bat
│   ├── TokyoDay.tmTheme         # bat syntax theme (delta uses it too)
│   ├── config                   # --theme="TokyoDay"
│   └── install.sh
├── brave
│   ├── theme                    # Chromium theme (manifest + icons), Load unpacked
│   └── README.md
├── btop
│   └── TokyoDay.theme            # btop colour theme
├── claude-desktop
│   ├── cosmic-tokyo-night.jsonc # Claude Desktop theme (claude-desktop-extra), dark + light
│   └── install.sh
├── cosmic
│   ├── TokyoDay.ron              # COSMIC Appearance import (Light)
│   ├── config/                  # baseline settings: fonts, icons, terminal look
│   └── install.sh
├── cosmic-term
│   └── TokyoDay-term.ron         # COSMIC Terminal colour scheme (Light)
├── cursors
│   ├── Oxygen-TokyoDay-*/         # cursor themes, one per icon colour, patched for COSMIC apps
│   ├── install.sh
│   ├── uninstall.sh
│   └── README.md
├── delta
│   ├── tokyoday.gitconfig       # delta (git pager) colours, [include] it from ~/.gitconfig
│   └── install.sh
├── discord
│   ├── cosmic-tokyo-night.theme.css # Vencord / Vesktop theme, Tokyo Night (dark) + Tokyo Day (light)
│   └── install.sh
├── ghostty
│   ├── TokyoDay                 # Ghostty theme
│   └── install.sh
├── gtk
│   ├── tokyoday.css             # GTK 3 / 4 named colours for non-COSMIC apps
│   └── install.sh
├── helix
│   ├── tokyoday.toml            # Helix theme
│   └── install.sh
├── icons
│   └── install.sh               # Cosmic-TokyoDay icon pack from cosmic-icon-themes
├── fastfetch
│   ├── config.jsonc             # ink / blue fastfetch config
│   ├── cosmic.txt               # COSMIC logo
│   └── install.sh
├── firefox
│   ├── theme                    # Cosmic Tokyo Day theme add-on (manifest + icons)
│   ├── chrome
│   │   ├── userChrome.css       # rounded chrome, grey menus, blue hover
│   │   └── userContent.css      # new tab accents, blank tiles
│   ├── install.sh
│   └── README.md
├── kitty
│   ├── TokyoDay.conf            # kitty colour scheme
│   └── install.sh
├── lazygit
│   ├── tokyoday.yml             # lazygit colours only, stacked on your config.yml
│   └── install.sh
├── lsd
│   ├── config.yaml              # theme: custom
│   ├── colors.yaml              # permission / size / date / git columns
│   └── install.sh
├── notesnook
│   └── cosmic-tokyoday.json     # Notesnook theme, Tokyo Day (light)
├── nvim                         # Neovim colorscheme, LazyVim spec, RON syntax, install.sh
├── obsidian
│   ├── cosmic-tokyo-night.css   # CSS snippet, Tokyo Night (dark) + Tokyo Day (light)
│   └── install.sh
├── qt
│   ├── TokyoDay.conf            # qt5ct / qt6ct colour scheme
│   └── install.sh
├── starship
│   ├── starship.toml            # prompt, palette colours
│   └── install.sh
├── telegram
│   ├── colors.tdesktop-theme    # Telegram Desktop colour scheme (source)
│   ├── cosmic-tokyoday.tdesktop-theme  # built theme, open this in Telegram
│   └── build.sh                 # rebuilds it, optionally with a wallpaper
├── vscode
│   ├── themes/                  # Cursor / VS Code colour themes, Tokyo Night (dark) + Tokyo Day (light)
│   ├── package.json             # extension manifest
│   ├── install.sh               # packs a .vsix, installs it with cursor --install-extension
│   └── README.md
├── scripts
│   ├── update_system.sh         # nala + flatpak, dark ANSI for a light terminal
│   └── contrast.py              # palette contrast table, feeds the README
├── wezterm
│   ├── tokyoday.lua             # WezTerm colours, config.colors = require("tokyoday")
│   └── install.sh
├── zsh
│   ├── tokyoday.zsh              # LS_COLORS, highlighting colours, aliases, starship, lazygit
│   └── install.sh
├── assets
│   ├── cursors/                 # cursor preview
│   ├── cosmic-term/             # scheme previews for cosmic-term/README.md
│   ├── palette.png              # the 16 terminal colours, under the title
│   ├── screenshot.png           # README screenshot
│   └── wallpaper.png            # the car on the bare desktop
├── backgrounds/                 # wallpapers, tokyoday-<subject>.png (see Icons and wallpaper)
├── docs
│   └── showcase.md              # the rice describing itself, for the Postilla pane of the screenshot
├── LICENSE
└── README.md
```

---

## COSMIC Desktop

**Theme pack (COSMIC 1.12 or later):** download
[Tokyo-Day.zip](https://github.com/atraxsrc/cosmic-tokyoday-theme/releases/latest/download/Tokyo-Day.zip),
then Settings → Desktop → Appearance → **Import** and pick it. One file
sets the theme, wallpaper and fonts, and adds Tokyo Day to the Light themes there.
Icons still come from `./icons/install.sh` (see Icons below), and the
terminals, apps and cursor from their own sections.

Without the pack:

This is a **Light** theme, so it goes in COSMIC's Light slot:

Settings → Desktop → Appearance → **Light** → **Import** → `cosmic/TokyoDay.ron`

Or from a terminal in this folder, which takes the whole file:

```bash
cosmic-settings appearance import cosmic/TokyoDay.ron
```

Since the COSMIC builds after 1.11.0 the **Import** button keeps your current
frosted glass (level, on/off per surface, opacity), gaps and active hint, and
takes only the colours, corners, fonts and icons from the file. The terminal
command applies this rice's frosted glass too, and so does `themebox flip`.

Accent is blue ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`; the window hint border is the same blue, matching
the dark half.
Use the `+` control if you want a custom swatch.

Frosted glass is on in the `.ron` at `frosted: Low` with an opacity table of
0.66 to 0.96, tinted with the palette's middle neutral ![#898EA0](https://placehold.co/12x12/898ea0/898ea0.png) `#898EA0`, for windows, panel,
applets and system UI (maximized apps stay solid), and corners are squared
(`radius_*: 2.0`), the same as the DarkGold baseline. Adjust frosted glass on
Appearance → Style → Frosted glass after import; the Import button keeps those sliders.

**Known COSMIC bug:** moving the frosted glass opacity / thickness sliders can
reset `text_tint` to ![#FFFFFF](https://placehold.co/12x12/ffffff/ffffff.png) `#FFFFFF`, which on a light theme makes every label
unreadable. If your text turns white, re-import `cosmic/TokyoDay.ron`: it
carries the ink tint and the whole frosted block, so one import restores both.
Upstream fix proposed in [libcosmic#1450](https://github.com/pop-os/libcosmic/pull/1450),
not merged.

Export from Appearance if you tweak backgrounds / tints so you do not lose them.

Pairing tip: import `TokyoNight.ron` from
[cosmic-tokyonight-theme](https://github.com/atraxsrc/cosmic-tokyonight-theme) into the
Dark slot and COSMIC's Dark / Light toggle flips between the two. Wallpaper,
Firefox and the shell layer do not follow the toggle; those are per-rice files.

### Baseline settings

`cosmic/config/` holds the settings that make up the look and rarely change
(panel, dock, applets and shortcuts are left out on purpose):

| Where | Setting |
|-------|---------|
| Fonts | Interface `Maple Normal UI`, monospace `Maple Mono Normal`, both in `fonts/` |
| Icons | Cosmic-TokyoDay-Ink |
| Windows | Minimize / maximize buttons hidden, theme applied to GNOME apps |
| Terminal | Maple Mono 15 (weights 500 / bold 800 / dim 300), opaque, no header bar, Tokyo Day (light scheme) |

Run `./fonts/install.sh` (the two COSMIC fonts, shipped in this repo), install the
Cosmic-TokyoDay icons (see Icons below) and import the terminal scheme first, then:

```bash
./cosmic/install.sh
```

It backs up each file it replaces to `*.bak` and COSMIC applies it live.

---

## COSMIC Terminal

The desktop `.ron` does not colour ANSI text.

1. COSMIC Terminal → **View → Color schemes…** (not Settings → Appearance)
2. **Light** tab → **Import** → `cosmic-term/TokyoDay-term.ron`
3. View → Settings → Appearance → Color scheme (light) → **Tokyo Day**

If a profile is set as default, set the scheme on that profile too or the
dropdown will look like it did nothing.

Ink text on an opaque pane ![#D6D8DF](https://placehold.co/12x12/d6d8df/d6d8df.png) `#D6D8DF`, a step darker than the desktop; red for
errors, green for strings and success, yellow in its own slot, blue for
commands and directories, cyan for symlinks, purple for magenta. Bright colours
are deeper, dim colours lighter, so bold and dim still read on a light
background. On the pane yellow, purple, cyan and the number colour land between
3.9 and 4.4:1, a little under the 4.5:1 the window background keeps; drop the
`background` line from the scheme to get the window colour back.

If ink is not the plain text you want, there are five other variants
with the same ANSI colours, from Slate ![#5F616D](https://placehold.co/12x12/5f616d/5f616d.png) `#5F616D` to
Storm ![#4F566F](https://placehold.co/12x12/4f566f/4f566f.png) `#4F566F`. Previews and which to
pick: [`cosmic-term/README.md`](cosmic-term/README.md).

---

## Firefox

Two layers:

1. **Theme (colours):** install
   **[cosmic-tokyoday-theme on addons.mozilla.org](https://addons.mozilla.org/en-US/firefox/addon/cosmic-tokyoday-theme/)**.
   This is the main look.
2. **Stylesheets (optional):** `firefox/chrome/` adds rounded corners, blue
   menu hover, blue accents and blank new-tab tiles on top of the add-on
   (they also work with Firefox's built-in Light theme):

```bash
./firefox/install.sh
```

Fully quit Firefox afterward. Details and CSS rules: [`firefox/README.md`](firefox/README.md).

---

## Brave

`brave/theme` is a Chromium theme with the Firefox theme's colours: lavender-grey
frame, grey toolbar, green icons and inactive tabs, blue on the active tab.
Brave, Chrome, Chromium and Edge take it, and it loads straight from the
clone, so no Chrome Web Store or Google account is needed:

`brave://extensions` → **Developer mode** → **Load unpacked** → `brave/theme`

Leave the clone in place, Brave keeps reading the folder. Colours, limits and
packing a `.crx`: [`brave/README.md`](brave/README.md).

---

## Claude Desktop

For the unofficial [claude-desktop-extra](https://github.com/patrickjaja/claude-desktop-extra)
Linux build. `claude-desktop/cosmic-tokyo-night.jsonc` is one theme with both halves:
Tokyo Night in dark mode and Tokyo Day in light mode, so Claude's own
Settings → Appearance toggle switches between the two rices.
Colours come from `cosmic/*.ron`, contrast-checked (text and button text
4.5:1, accents 3:1).

```bash
./claude-desktop/install.sh
```

It copies the file into `~/.config/Claude/themes.d/`. Then press
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> in Claude Desktop and pick **cosmic-tokyo-night**.

The same file ships in [`cosmic-tokyonight-theme`](https://github.com/atraxsrc/cosmic-tokyonight-theme),
so installing from either repo gives the same theme.

---

## Cursor editor

`vscode/` is a colour theme extension for [Cursor](https://cursor.com) with
both halves of the pair: **Cosmic Tokyo Night** and **Cosmic Tokyo Day**. It is a plain
VS Code theme extension, so VS Code and VSCodium take it too, and the same
folder ships in cosmic-tokyonight-theme. Code is coloured the way Neovim is in
each rice; the workbench takes the desktop's window and container colours,
with the accent on the active tab, buttons and menu highlight, and the
integrated terminal uses the COSMIC Terminal scheme. Cursor builds its Agent
and chat panels from the same theme colours, so they follow along.

```bash
./vscode/install.sh
```

It packs `vscode/` into a `.vsix` and installs it with
`cursor --install-extension`; run it again after editing the theme. Then press
<kbd>Ctrl</kbd>+<kbd>K</kbd> <kbd>Ctrl</kbd>+<kbd>T</kbd> in Cursor and pick
**Cosmic Tokyo Day**. Three lines in Cursor's `settings.json` make it follow
COSMIC's Dark / Light toggle between Tokyo Night and Tokyo Day; they, the colours and
the contrast notes are in [`vscode/README.md`](vscode/README.md).

---

## Telegram

`telegram/cosmic-tokyoday.tdesktop-theme` is a Telegram Desktop theme:
lavender-grey chat list and background, mist incoming and pale-green outgoing
bubbles, blue for the accent, links, unread badges and buttons (with
lavender-grey text on them), green for online status and read ticks. Group
member names use the rice's terminal colours. Text and badge colours are
contrast-checked at 4.5:1 or better, except disabled menu items.

Settings → Chat Settings → Chat wallpaper → **Choose from file** →
`telegram/cosmic-tokyoday.tdesktop-theme` → **Apply this theme**.

The colours live in `telegram/colors.tdesktop-theme`, which is plain text;
`build.sh` zips it with the chat background into the `.tdesktop-theme`. The
background is the plain window colour; to put a wallpaper behind the chat instead
(ImageMagick re-encodes it to a 2560px JPEG, Telegram caps theme files at 5 MB):

```bash
./telegram/build.sh --wallpaper backgrounds/tokyoday-anime.png
```

Built against Telegram Desktop 7.3.1. Calls, group calls, statistics charts and
premium badges keep Telegram's own colours.

Telegram has no dark / light pairing, so Tokyo Night, the dark half, ships its
own theme.

---

## GTK and Qt apps

COSMIC colours GTK apps itself when Appearance → **Apply theme to GNOME apps**
is on (the baseline config turns it on). `gtk/tokyoday.css` is the same palette
pinned by hand for GTK 3 and GTK 4 / libadwaita apps: windows and lists on
![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED`, cards, popovers and dialogs on ![#DEE0E6](https://placehold.co/12x12/dee0e6/dee0e6.png) `#DEE0E6`, text in ![#343B59](https://placehold.co/12x12/343b59/343b59.png) `#343B59`, selection
and accent in ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA` with ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED` text on it, ![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` for
success and ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15` for warnings. It only sets the named colours, so
widgets keep their stock shapes, and it also works where COSMIC's toggle does
not reach (another desktop, Flatpak apps given access to `~/.config/gtk-4.0`).

```bash
./gtk/install.sh
```

It copies the file to `~/.config/gtk-3.0/` and `~/.config/gtk-4.0/` and adds
`@import url("tokyoday.css");` to `gtk.css` there, after COSMIC's own import so
these colours win (backup in `gtk.css.bak`); another rice's import is
commented out. Restart GTK apps.

`qt/TokyoDay.conf` is a colour scheme for [qt5ct](https://github.com/desktop-app/qt5ct)
/ [qt6ct](https://github.com/trialuser02/qt6ct): windows on ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED`, text
fields and lists on ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED`, buttons and tooltips on ![#DEE0E6](https://placehold.co/12x12/dee0e6/dee0e6.png) `#DEE0E6`, text in
![#343B59](https://placehold.co/12x12/343b59/343b59.png) `#343B59`, ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA` for the highlight and links, placeholders in ![#707280](https://placehold.co/12x12/707280/707280.png) `#707280`,
disabled text in ![#888B94](https://placehold.co/12x12/888b94/888b94.png) `#888B94`.

```bash
./qt/install.sh
# qt6ct → Appearance → Color scheme → TokyoDay, Palette: Custom → Apply
```

Qt apps read it with `QT_QPA_PLATFORMTHEME=qt6ct` (or `qt5ct`) in the
environment; `~/.config/environment.d/` or your `~/.zshrc` is the place.

Text and secondary text read at 4.5:1 or better on the window, container and
field colours; disabled, placeholder and dim text, like comments elsewhere in
the rice, at 2.6:1.

---

## Obsidian

`obsidian/cosmic-tokyo-night.css` is a CSS snippet with both halves of the pair:
Tokyo Night in dark mode, Tokyo Day in light mode, so with Settings →
Appearance → Base color scheme → **Adapt to system** Obsidian follows COSMIC's
Dark / Light toggle. Editor on ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED`, sidebars on ![#DEE0E6](https://placehold.co/12x12/dee0e6/dee0e6.png) `#DEE0E6`, text in ![#343B59](https://placehold.co/12x12/343b59/343b59.png) `#343B59`,
links and accent in ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`, headings coloured like Neovim's
(![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA` / ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA` / ![#006C86](https://placehold.co/12x12/006c86/006c86.png) `#006C86`), code and checkboxes in ![#385F0D](https://placehold.co/12x12/385f0d/385f0d.png) `#385F0D`, tags
in ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`. The same file ships in cosmic-tokyonight-theme.

```bash
./obsidian/install.sh ~/path/to/vault
# Settings → Appearance → CSS snippets → cosmic-tokyo-night
```

It copies the file into the vault's `.obsidian/snippets/`. Snippets are per
vault, so run it once per vault.

---

## Notesnook

`notesnook/cosmic-tokyoday.json` is a [Notesnook](https://notesnook.com/) theme for Tokyo Day,
built from the same palette as the Obsidian snippet: window, list and sidebar
backgrounds, text, accent, selection and the error / success colours. A
Notesnook theme holds one colour scheme, so the Tokyo Night half ships as
`notesnook/cosmic-tokyonight.json` in cosmic-tokyonight-theme; load both if you switch between
dark and light.

```text
Notesnook → Settings → Appearance → Themes → Load from file
→ pick notesnook/cosmic-tokyoday.json → Set as default
```

---

## Discord

`discord/cosmic-tokyo-night.theme.css` is a theme for [Vencord](https://vencord.dev/)
and [Vesktop](https://github.com/Vencord/Vesktop), colours only: chat on
![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED`, sidebars and inputs on ![#DEE0E6](https://placehold.co/12x12/dee0e6/dee0e6.png) `#DEE0E6`, server list on ![#C5C7CD](https://placehold.co/12x12/c5c7cd/c5c7cd.png) `#C5C7CD`, text in
![#343B59](https://placehold.co/12x12/343b59/343b59.png) `#343B59`, channel names in ![#5C5E69](https://placehold.co/12x12/5c5e69/5c5e69.png) `#5C5E69`, accent, mentions and links in
![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`, ![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` for online and positive, ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15` for
warnings. The light half is Tokyo Day and the dark half Tokyo Night, so
with Appearance → Theme → **Sync with computer** it follows COSMIC's toggle.
The same file ships in cosmic-tokyonight-theme.

```bash
./discord/install.sh
# Settings → Vencord → Themes → Load missing themes → Cosmic Tokyo Night
```

It copies the file into every Vencord and Vesktop config folder it finds:
`~/.config/Vencord/themes/`, `~/.config/vesktop/themes/`, and for the Flatpak
builds `~/.var/app/com.discordapp.Discord/config/Vencord/themes/` and
`~/.var/app/dev.vencord.Vesktop/config/vesktop/themes/`. Discord renames its CSS
variables now and then; the file sets both the long-standing names and the
2025 visual-refresh names. Text on the surfaces is 4.5:1 or better; the text on
Discord's own accent-coloured buttons stays its white, at 6.8:1.

---

## Cursor

**Oxygen** cursors recoloured to the icon colours, one per folder colour of the
Cosmic-TokyoDay icon pack: **Blue** (default), **Purple**, **Green**, **Ink**. Patched with the cursor
names COSMIC apps ask for. COSMIC has no cursor picker yet, so the script sets it:

```bash
./cursors/install.sh                      # Blue
./cursors/install.sh --variant Purple    # or another, see --list
reboot
```

Previews, what the script touches, how to undo it and how the colours are made:
[`cursors/README.md`](cursors/README.md).

---

## Scripts

### `update_system.sh`

nala + flatpak updater. Headers in ink, info in blue, success in green,
errors in red; the banner ramps from ink to blue. All dark enough for a light
terminal.

```bash
chmod +x scripts/update_system.sh
./scripts/update_system.sh
```

---

## Terminal extras

Need a [Nerd Font](https://www.nerdfonts.com/) in the terminal for the icons
(Maple Mono NFM in the baseline above).

### kitty, Alacritty, WezTerm, Ghostty

The COSMIC Terminal scheme for other terminals, one file each with the same
sixteen ANSI colours, text in ![#343B59](https://placehold.co/12x12/343b59/343b59.png) `#343B59`, the cursor in ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA` and the
selection on ![#B6B9C1](https://placehold.co/12x12/b6b9c1/b6b9c1.png) `#B6B9C1`. Each installer copies the file next to that terminal's
config and backs up what it replaces; the one include line you add is
printed, and is in the comment at the top of each file:

```bash
./kitty/install.sh        # ~/.config/kitty/themes/TokyoDay.conf       kitty.conf:     include themes/TokyoDay.conf
./alacritty/install.sh    # ~/.config/alacritty/themes/tokyoday.toml   alacritty.toml: [general] import = ["~/.config/alacritty/themes/tokyoday.toml"]
./wezterm/install.sh      # ~/.config/wezterm/tokyoday.lua             wezterm.lua:    config.colors = require("tokyoday")
./ghostty/install.sh      # ~/.config/ghostty/themes/TokyoDay          config:         theme = TokyoDay
```

Ghostty and WezTerm can follow COSMIC's Dark / Light toggle once the Tokyo Night
half is installed from its repo as well: `theme = dark:TokyoNight,light:TokyoDay` in
Ghostty, and in WezTerm

```lua
local dark = (wezterm.gui and wezterm.gui.get_appearance() or "Dark"):find("Dark")
config.colors = require(dark and "tokyonight" or "tokyoday")
```

kitty and Alacritty have no such switch; include the other file instead.

### starship

`starship/starship.toml` is close to the defaults with the palette declared
once as `[palettes.tokyoday]` and used by name: the directory in ![#5C5E69](https://placehold.co/12x12/5c5e69/5c5e69.png) `#5C5E69`,
the branch in ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15`, ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15` for a dirty tree, a ![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` prompt
character that turns ![#8C4351](https://placehold.co/12x12/8c4351/8c4351.png) `#8C4351` after a failed command. Modules it does not style keep their defaults, which use the ANSI
slots the COSMIC Terminal scheme colours. `zsh/tokyoday.zsh` already runs
`starship init`. `install.sh` backs up any existing `~/.config/starship.toml`
to `starship.toml.bak`.

```bash
./starship/install.sh
```

### bat

`bat/TokyoDay.tmTheme` is a syntax theme coloured the way Neovim is in this
rice: keywords in ![#65359D](https://placehold.co/12x12/65359d/65359d.png) `#65359D`, strings in ![#385F0D](https://placehold.co/12x12/385f0d/385f0d.png) `#385F0D`, functions in ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`, numbers
in ![#965027](https://placehold.co/12x12/965027/965027.png) `#965027`, types in ![#006C86](https://placehold.co/12x12/006c86/006c86.png) `#006C86`, imports and escapes in ![#965027](https://placehold.co/12x12/965027/965027.png) `#965027`, italic
comments in ![#888B94](https://placehold.co/12x12/888b94/888b94.png) `#888B94`, on the editor background ![#D6D8DF](https://placehold.co/12x12/d6d8df/d6d8df.png) `#D6D8DF`. `zsh/tokyoday.zsh`
aliases `cat` to bat. `install.sh` copies the theme to `~/.config/bat/themes/`,
rebuilds bat's cache so bat and delta can find it, and sets `--theme="TokyoDay"`
in `~/.config/bat/config` (backup in `config.bak`).

```bash
./bat/install.sh
batcat README.md
```

### delta

`delta/tokyoday.gitconfig` colours [delta](https://github.com/dandavison/delta),
the git diff pager: removed lines in ![#8C4351](https://placehold.co/12x12/8c4351/8c4351.png) `#8C4351` and added lines in
![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` on the container ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED`, changed words on a solid block of
those two colours with ![#D6D8DF](https://placehold.co/12x12/d6d8df/d6d8df.png) `#D6D8DF` text, the same as Neovim's diff highlights;
file names in ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`, commit hashes in ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15`, hunk headers in
![#5C5E69](https://placehold.co/12x12/5c5e69/5c5e69.png) `#5C5E69` inside ![#B6B9C1](https://placehold.co/12x12/b6b9c1/b6b9c1.png) `#B6B9C1` boxes, line numbers. Code inside the diff
uses the bat theme above, so install that first. `install.sh` copies the file
to `~/.config/delta/` and prints the `[include]` to add to `~/.gitconfig`; it
never edits that file.

```bash
./delta/install.sh
```

```ini
# ~/.gitconfig
[include]
    path = ~/.config/delta/tokyoday.gitconfig
[core]
    pager = delta
[interactive]
    diffFilter = delta --color-only
```

### lazygit

`lazygit/tokyoday.yml` holds only the `gui.theme` block: active border in
![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`, inactive borders in ![#B6B9C1](https://placehold.co/12x12/b6b9c1/b6b9c1.png) `#B6B9C1`, the selected line on ![#C5C7CD](https://placehold.co/12x12/c5c7cd/c5c7cd.png) `#C5C7CD`,
![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15` and ![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` marks for cherry-picked and base commits,
unstaged changes in ![#8C4351](https://placehold.co/12x12/8c4351/8c4351.png) `#8C4351`, author names in ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15`. lazygit reads one
config file, so instead of replacing your `~/.config/lazygit/config.yml` the
installer drops the theme beside it and `zsh/tokyoday.zsh` sets `LG_CONFIG_FILE`
to both, your file first, so the colours win and your keybindings stay.

```bash
./lazygit/install.sh
exec zsh
```

Without the zsh layer, export it yourself:
`LG_CONFIG_FILE="$HOME/.config/lazygit/config.yml,$HOME/.config/lazygit/tokyoday.yml"`.

### Helix

`helix/tokyoday.toml` is the Neovim colorscheme for [Helix](https://helix-editor.com/):
same syntax roles, editor on ![#D6D8DF](https://placehold.co/12x12/d6d8df/d6d8df.png) `#D6D8DF`, status line and popups on ![#E6E7ED](https://placehold.co/12x12/e6e7ed/e6e7ed.png) `#E6E7ED`,
cursor and current line number in ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`, the mode shown as a solid
![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA` / ![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` / ![#8F5E15](https://placehold.co/12x12/8f5e15/8f5e15.png) `#8F5E15` block. `install.sh` copies it to
`~/.config/helix/themes/`.

```bash
./helix/install.sh
# ~/.config/helix/config.toml:  theme = "tokyoday"
```

### zsh

`zsh/tokyoday.zsh` is the rice part of the shell only: `LS_COLORS` (also used
by lsd for file names and by the completion menu), blue / green / red colours
for zsh-autosuggestions and zsh-syntax-highlighting, lsd / bat / nvim aliases,
the lazygit theme file and the starship prompt. Your own `~/.zshrc` stays private and sources it.

Needs zsh + [oh-my-zsh](https://ohmyz.sh/). `install.sh` clones the two
plugins if missing and appends one `source` line to `~/.zshrc` (backup in
`~/.zshrc.bak`):

```bash
./zsh/install.sh
exec zsh
```

In `~/.zshrc` keep `ZSH_THEME=""` and
`plugins=(git sudo zsh-autosuggestions zsh-syntax-highlighting)`.

### lsd

File names are coloured by `LS_COLORS` from `zsh/tokyoday.zsh`;
`lsd/colors.yaml` colours the other columns with the 256-colour codes nearest
the palette (25 blue, 24 cyan, 23 green, 94 yellow, 95 red, 97 purple,
243 muted, 245 comment, 238 ink). lsd 1.0.0 does not accept `#hex` there.

```bash
./lsd/install.sh
lsd -l
```

### fastfetch

COSMIC logo in ink, Hardware / Software / Age boxes in pale grey with blue
keys. `install.sh` backs up any existing `~/.config/fastfetch/config.jsonc`
to `config.jsonc.bak`.

```bash
./fastfetch/install.sh
fastfetch
```

### Neovim

`nvim/` carries the rice into Neovim: a dependency-free colorscheme built from
the palette (`nvim/colors/tokyoday.lua`), a LazyVim spec that selects it and makes
sure the treesitter parsers for the files in this repo are installed
(`nvim/lua/plugins/tokyoday.lua`), and a small RON syntax file so `cosmic/*.ron`
is coloured even before the parser exists. `:terminal` inside Neovim uses the
Tokyo Day scheme.

```bash
./nvim/install.sh
# restart nvim; LazyVim switches to the tokyoday colorscheme
```

Without LazyVim, copy `nvim/colors/tokyoday.lua` to `~/.config/nvim/colors/` and
run `:colorscheme tokyoday`.

### btop

`btop/TokyoDay.theme`: terminal background, ink boxes, blue highlights,
meters ramp from green through blue to red.

```bash
mkdir -p ~/.config/btop/themes
cp btop/TokyoDay.theme ~/.config/btop/themes/
# btop → Esc → Options → Color theme → Tokyo Day
```

---

## Icons and wallpaper

Icons: **Cosmic-TokyoDay**, the [Kanagawa icons](https://github.com/Fausto-Korpsvart/Kanagawa-GKT-Theme/tree/main/icons/Kanagawa)
by Fausto Korpsvart recolored to this palette in
[cosmic-icon-themes](https://github.com/atraxsrc/cosmic-icon-themes). Folders come in
four colors: **Blue** ![#2959AA](https://placehold.co/12x12/2959aa/2959aa.png) `#2959AA`, **Purple** ![#7B43BA](https://placehold.co/12x12/7b43ba/7b43ba.png) `#7B43BA`, **Green** ![#33635C](https://placehold.co/12x12/33635c/33635c.png) `#33635C` and **Ink** ![#343B59](https://placehold.co/12x12/343b59/343b59.png) `#343B59` (default) with blue symbols.

![Cosmic-TokyoDay folder colors](https://raw.githubusercontent.com/atraxsrc/cosmic-icon-themes/main/previews/Cosmic-TokyoDay.png)

```bash
./icons/install.sh                 # Ink folders
./icons/install.sh --variant Blue  # or Purple, Green
```

It downloads the pack from the latest cosmic-icon-themes release, checks its SHA256,
installs it to `~/.local/share/icons/` and sets it as the COSMIC icon theme.
Restart open apps afterwards (Files caches icons per window).
Add `--system` to install to `/usr/share/icons` instead, for every user and the
login screen (asks for sudo); `--user` is the default.

Wallpapers ship in [`backgrounds/`](backgrounds/), named `tokyoday-<subject>.png`:
a car (the one in the screenshot), a city, a city on water and the Hyundai
blueprint, recoloured in GIMP with `tokyoday.gpl`, the palette file next to
them. More subjects (eagle, samurai, reaper, geisha, sushi switch) land as
they are rendered.

Settings → Wallpaper → Add image → a file from `backgrounds/`.

![The car wallpaper on the Tokyo Day desktop, panel only](assets/wallpaper.png)

---

## Setup

```bash
git clone https://github.com/atraxsrc/cosmic-tokyoday-theme.git
cd cosmic-tokyoday-theme

# desktop
# Settings → Appearance → Light → Import cosmic/TokyoDay.ron

# terminal
# View → Color schemes → Light tab → Import cosmic-term/TokyoDay-term.ron

# firefox add-on
# https://addons.mozilla.org/en-US/firefox/addon/cosmic-tokyoday-theme/

# optional extra chrome
./firefox/install.sh

# brave: brave://extensions → Developer mode → Load unpacked → brave/theme

# claude desktop (claude-desktop-extra), then Ctrl+Shift+T
./claude-desktop/install.sh

# cursor editor, then Ctrl+K Ctrl+T → Cosmic Tokyo Day
./vscode/install.sh

# telegram desktop
# Settings → Chat Settings → Chat wallpaper → Choose from file → telegram/cosmic-tokyoday.tdesktop-theme

# cursor (then reboot), see cursors/README.md
./cursors/install.sh                      # Blue
./cursors/install.sh --variant Purple    # or another, see --list
reboot

# shell + terminal tools (see Terminal extras above)
./zsh/install.sh
./lsd/install.sh
./fastfetch/install.sh
./nvim/install.sh
mkdir -p ~/.config/btop/themes && cp btop/TokyoDay.theme ~/.config/btop/themes/

./starship/install.sh
./bat/install.sh
./delta/install.sh          # then the [include] it prints, in ~/.gitconfig
./lazygit/install.sh
./helix/install.sh          # then theme = "tokyoday" in helix/config.toml

# other terminals, one include line each (see Terminal extras above)
./kitty/install.sh
./alacritty/install.sh
./wezterm/install.sh
./ghostty/install.sh

# gtk + qt apps (see GTK and Qt apps above)
./gtk/install.sh
./qt/install.sh             # then qt6ct → Color scheme → TokyoDay

# obsidian + discord, both halves in one file (see above)
./obsidian/install.sh ~/path/to/vault
./discord/install.sh

# wallpaper
# Settings → Wallpaper → Add image → a file from backgrounds/ (see Icons and wallpaper above)

./icons/install.sh                  # icons (see Icons above)
./fonts/install.sh                  # Maple Normal UI + Maple Mono Normal for COSMIC
# Maple Mono Normal NFM for the terminals (https://github.com/subframe7536/maple-font), then
# fonts, icons, terminal look from cosmic/config/
./cosmic/install.sh
```

---

## Switching rice

The installers replace what they own (with a `*.bak` copy), but some things
pile up instead: shell layers in `~/.zshrc`, LazyVim specs, the updater link and
btop's theme setting. [themebox](https://github.com/atraxsrc/themebox) makes
Tokyo Day the active rice, coming from any other `cosmic-*-theme` rice, and
tidies those up. It installs with one command, see its README.

```bash
themebox switch tokyoday               # switch, icons included
themebox switch tokyoday --keep-icons  # leave the current icon theme alone
```

It backs up every file it replaces, then:

- copies `cosmic/config/` (fonts, terminal look, icons) and turns light mode on.
  The terminal scheme and icon theme are only replaced when the current one is
  not already a Tokyo Day variant, so a dimmer text variant or another icon colour
  survives. Icons stay as they are until `./icons/install.sh` has run.
- runs the fastfetch, lsd, bat, starship, delta, lazygit, kitty, Alacritty,
  WezTerm, Ghostty, Helix, GTK, Qt, Discord, Neovim and Claude Desktop
  installers and sets btop's `color_theme`. The terminal, editor and Qt
  installers only copy theme files; the include line you added once stays,
  switch it by hand when the file name differs between rices
- moves every other rice's LazyVim spec from `~/.config/nvim/lua/plugins/` to
  `~/.config/nvim/rice-off/` (LazyVim loads every spec there and the last
  colorscheme wins); your own specs stay
- comments out every other rice's `source` line in `~/.zshrc`, and
  cosmic-ricing's `ricing/zsh/colors.zsh`, then uncomments Tokyo Day's or adds it
- points `~/update_system.sh` at this repo's updater
- installs the Firefox userChrome / userContent

The GUI steps it cannot do are printed at the end:

1. Settings → Desktop → Appearance → Light → Import `cosmic/TokyoDay.ron`
2. COSMIC Terminal → View → Color schemes → Light tab → Import `cosmic-term/TokyoDay-term.ron`
3. Firefox: disable the old rice's add-on, enable [this one](https://addons.mozilla.org/en-US/firefox/addon/cosmic-tokyoday-theme/), restart Firefox
4. Settings → Wallpaper → a file from `backgrounds/`
5. Claude Desktop: Ctrl+Shift+T → `cosmic-tokyo-night`, Appearance → Light
6. `exec zsh`, restart Neovim (`:Lazy clean` drops plugins only the old specs used)
7. Obsidian: `./obsidian/install.sh <vault>`; delta: the `[include]` path in `~/.gitconfig`

Skip 1 and 2 when that slot already holds Tokyo Day. The first time on this rice,
run [Setup](#setup) once for the fonts, icons and cursor.

**Within the pair** (Tokyo Day ↔ [Tokyo Night](https://github.com/atraxsrc/cosmic-tokyonight-theme)): the two halves
sit side by side in COSMIC's Dark and Light slots and share one Claude Desktop
theme, so after the first time only the Firefox add-on and the wallpaper are
left by hand. Add `--keep-icons` to keep one icon colour across the pair.

Leaving Tokyo Day is `themebox switch <the next rice>`. `./cursors/uninstall.sh`
puts the Pop cursor back.

---

## Stack

| Tool | What it does |
|------|-------------|
| [Pop!_OS 24.04](https://pop.system76.com/) | Base OS by System76 |
| [COSMIC DE](https://system76.com/cosmic) | Desktop environment |
| [oh-my-zsh](https://ohmyz.sh/) | zsh framework + plugins |
| [lsd](https://github.com/lsd-rs/lsd) | `ls` with icons and colours |
| [fastfetch](https://github.com/fastfetch-cli/fastfetch) | System info |
| [btop](https://github.com/aristocratos/btop) | Resource monitor |
| [starship](https://starship.rs/) | Prompt |
| [bat](https://github.com/sharkdp/bat) | `cat` with syntax highlighting |
| [delta](https://github.com/dandavison/delta) | git diff pager |
| [lazygit](https://github.com/jesseduffield/lazygit) | git TUI |
| [Helix](https://helix-editor.com/) | Editor |
| [kitty](https://sw.kovidgoyal.net/kitty/), [Alacritty](https://alacritty.org/), [WezTerm](https://wezterm.org/), [Ghostty](https://ghostty.org/) | Other terminals |
| [qt6ct](https://github.com/trialuser02/qt6ct) | Qt colour scheme |
| [Vencord](https://vencord.dev/) / [Vesktop](https://github.com/Vencord/Vesktop) | Discord theme host |
| [cosmic-icon-themes](https://github.com/atraxsrc/cosmic-icon-themes) | Icon pack (Cosmic-TokyoDay), recolored from [Kanagawa icons](https://github.com/Fausto-Korpsvart/Kanagawa-GKT-Theme/tree/main/icons/Kanagawa) |
| [Oxygen-Cursors](https://github.com/wo2ni/Oxygen-Cursors) | Cursor, recoloured to the icon colours |

## Credits

- Palette: Tokyo Night Light from
  [tokyo-night-vscode-theme](https://github.com/tokyo-night/tokyo-night-vscode-theme) (MIT).
  This repo is a COSMIC port; the ANSI set is upstream's, bright and dim are
  derived from it.
- Dark half: [cosmic-tokyonight-theme](https://github.com/atraxsrc/cosmic-tokyonight-theme).
  Shared baseline (frosted glass, squared corners, fonts) from
  [cosmic-darkgold-theme](https://github.com/atraxsrc/cosmic-darkgold-theme).

## License

MIT for the configs and scripts. The cursor artwork keeps the terms of KDE's
Oxygen project, see [`cursors/README.md`](cursors/README.md). The wallpapers in
`backgrounds/` are recoloured from other people's artwork and keep their
original terms unless Credits says otherwise; open an issue to have one credited
or removed.
