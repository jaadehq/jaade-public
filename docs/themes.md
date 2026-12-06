# Making a Jaade theme

English | [简体中文](themes.zh-CN.md)

Jaade (0.47.1 or later) loads third-party themes from `~/.jaade/themes/`. A theme is a folder,
usually a git repo, holding a `theme.json` manifest, an optional `theme.css`, and any fonts or
icons it uses. It shows up in Settings → Appearance → **Installed themes** and in the sidebar
theme menu with no restart, and Jaade watches the folder, so saving a file updates every window
right away.

A theme can do everything the built-in full themes (Terminal, Windows 98, Classic Mac, Paper)
do: colors, UI font, type sizes, spacing, corners, shadows, chrome, icons, the code editor and
the "Match app" terminal palette.

The [example themes](../themes/) in this repo are complete and meant to be copied:

| Example                                 | Start from it for                                             |
| --------------------------------------- | ------------------------------------------------------------- |
| [Latte](../themes/latte/)               | A small tokens-only theme that keeps the user's accent color. |
| [Dusk](../themes/dusk/)                 | Tokens plus a little chrome and one swapped icon.             |
| [Forest](../themes/forest/)             | Density and type scale.                                       |
| [Neon Grid](../themes/neon-grid/)       | Heavy chrome restyling with gradients and glows, no images.   |
| [Blueprint](../themes/blueprint/)       | A bundled font and a set of swapped icons.                    |
| [Sakura Kawaii](../themes/sakura/)      | A window wallpaper, see-through panes and soft pill buttons.  |
| [Neon Night](../themes/neon-night/)     | A dark wallpaper theme with clipped corners and glows.        |
| [Manga Ink](../themes/manga/)           | Patterned chrome: screentone fills and speech-bubble menus.   |
| [Visual Novel](../themes/visual-novel/) | Restyling the chat composer over a bright wallpaper.          |

## Quick start

```sh
mkdir -p ~/.jaade/themes
cp -R themes/latte ~/.jaade/themes/my-theme   # from a clone of this repo
```

1. Open `~/.jaade/themes/my-theme/theme.json` and change `"name"`.
2. Pick it in Settings → Appearance → Installed themes.
3. Edit `theme.css` and `theme.json`. Each save applies immediately.

The folder name (`my-theme`) is the theme's id. Keep it to lowercase letters, digits and `-`.

### Working on a theme that lives elsewhere

Keep your theme repo wherever you like and symlink it in. Jaade follows and watches symlinked
folders:

```sh
ln -s ~/src/jaade-theme-my-theme ~/.jaade/themes/my-theme
```

If `theme.json` has a mistake, the theme is listed with the reason under **N themes could not
be loaded** in Settings → Appearance. **Open themes folder** there opens `~/.jaade/themes`.

## Layout

```
~/.jaade/themes/
  dusk/                 # the folder name is the theme id: a-z, 0-9 and "-"
    theme.json          # required
    theme.css           # optional
    fonts/…  icons/…    # anything theme.css or theme.json references
  my-theme-pack/        # a repo with several themes, one level deeper
    noon/theme.json
    midnight/theme.json
```

Jaade looks for `theme.json` in each folder and, failing that, in each of its subfolders, no
deeper. The setting value is `user:<folder>`, for example `appearance.theme: "user:dusk"`. If
two folders share a name, the shallower one wins and the other is listed as an error.

## `theme.json`

| Field                              | Required | Meaning                                                                                                                                                                                                                                |
| ---------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                             | yes      | Display name (≤ 64 characters).                                                                                                                                                                                                        |
| `base`                             | yes      | `"light"` or `"dark"`: the base the app's own tokens start from. Anything you don't set comes from it.                                                                                                                                 |
| `description`, `author`, `version` |          | Shown as the tile's tooltip (≤ 200 characters each).                                                                                                                                                                                   |
| `homepage`                         |          | An `http(s)` URL.                                                                                                                                                                                                                      |
| `accent`                           |          | `green`, `pine`, `default`, `orange`, `yellow`, `blue`, `pink` or `purple`. Used where the app reads the accent id. Set `--accent` in `theme.css` for the exact color. Default `default`.                                              |
| `lockAccent`                       |          | Default `true`: the theme owns the accent, so the user's accent pickers are disabled. Set it to `false` to let the user's accent apply; `accent` is then only the `auto` default. Don't set `--accent` in that case.                   |
| `codeFont`                         |          | CSS `font-family` list for the editor and terminal. Applies while **Use theme fonts in editor and terminal** is on.                                                                                                                    |
| `fonts`                            |          | `[{ "family", "src", "weight"?, "style"? }]`, up to 16 bundled faces. `src` is relative to the folder. Jaade writes the `@font-face` rules for you; don't put `@font-face` in `theme.css`.                                             |
| `windowBackground`                 |          | `#hex` color a new window shows before the page loads, so it doesn't flash.                                                                                                                                                            |
| `swatch`                           |          | `["#ground", "#signature"]`: the dot in the sidebar theme menu.                                                                                                                                                                        |
| `terminal`                         |          | "Match app" terminal colors: a built-in preset id (see below) or a full palette of `background`, `foreground`, `cursor`, `selectionBackground`, `selectionForeground` and the 16 ANSI colors (`black` … `brightWhite`), all `#hex`.    |
| `editor.surface`                   |          | Code editor colors. All seven are required: `bg`, `fg`, `muted` (line numbers), `border`, `widgetBg`, `selection`, `lineHighlight`, each `#rrggbb` or `#rrggbbaa`. Without `editor` the editor uses the default light or dark theme.   |
| `editor.syntax`                    |          | Overrides for the syntax palette of `base`, each `#rrggbb` (see below). Keys you leave out keep the default.                                                                                                                           |
| `wallpaper`                        |          | Window wallpaper: a relative path to a `.png`, `.jpg`, `.jpeg`, `.webp`, `.svg` or `.gif` in the folder. It shows behind the whole window and the panes turn see-through (see [Wallpaper](#wallpaper)). Needs Jaade newer than 0.48.0. |
| `wallpaperTint`                    |          | Pane opacity over the wallpaper, 40–95 (percent). Default 80. Higher keeps text easier to read over busy art.                                                                                                                          |

**Terminal presets:** `default-dark`, `default-light`, `linen`, `dracula`, `gruvbox-dark`,
`nord`, `monokai`, `tokyo-night`, `one-dark`, `catppuccin-mocha`, `ghostty`, `solarized-dark`,
`solarized-light`, `desert`, `phosphor`, `win98`, `classic-mac`, `paper`.

**Syntax keys:** `fg` (plain text), `keyword`, `control` (`if`, `return`, …), `type`, `func`,
`parameter`, `key` (object keys, attributes), `number`, `string`, `escape`, `regexp`,
`comment`, `tag`, `constant`, `invalid`, `heading` and `inlineCode` (Markdown).

A minimal manifest:

```json
{
  "name": "My Theme",
  "base": "dark",
  "accent": "blue"
}
```

## `theme.css`

Jaade wraps your file in

```css
@scope ([data-theme='user:<folder>']) to ([data-theme]) {
  /* your theme.css */
}
```

So:

- `:scope` is the themed element: the window root, or a preview tile in Settings. Put your
  tokens there.
- Every other selector only matches inside the theme and stops at a nested preview of another
  theme. Write plain selectors like `.ui-titlebar`, never `:root`, `html`, `body` or
  `[data-theme=…]`.
- Relative `url()`s resolve against your folder: `url('icons/folder.svg')`.
- The stylesheet needs balanced braces, brackets and parentheses. Jaade skips malformed CSS.

```css
:scope {
  color-scheme: dark;
  --bg-primary: #1b1530;
  --text-main: #e8e0f5;
  --accent: #a98bff;
}
```

### Tokens

Set these on `:scope`. Each falls back to the `base` value when you leave it out, so start with
the surfaces and text colors and add the rest as needed.

| Group          | Tokens                                                                                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Surfaces       | `--bg-primary`, `--bg-secondary`, `--bg-tertiary`, `--border-subtle`, `--hover-bg`, `--active-bg`, `--shell-bg`                                                                |
| Sidebar        | `--sidebar-nav-text`, `--sidebar-hover-bg`, `--sidebar-nav-active-bg`                                                                                                          |
| Panels, glass  | `--panel-bg`, `--panel-bg-strong`, `--panel-bg-glass`, `--panel-border`, `--panel-border-strong`, `--panel-hover`, `--panel-active`, `--glass-bg`, `--glass-border`            |
| Gradients      | `--gradient-surface`, `--gradient-titlebar`, `--gradient-accent` (plain colors work too)                                                                                       |
| Text           | `--text-main`, `--text-muted`, `--md-link`                                                                                                                                     |
| Accent         | `--accent`, `--accent-muted`, `--accent-subtle`                                                                                                                                |
| Status         | `--status-{danger,warning,success,info}` and their `-fg` (text) variants; the `-muted` backgrounds are mixed from them automatically                                           |
| Type           | `--font-sans` (UI), `--terminal-workbench-ui`, `--text-micro`, `--text-caption`, `--text-label`, `--text-body`, `--text-body-lg`, `--text-title`                               |
| Density        | `--spacing` (default `0.25rem`; every padding and gap is a multiple of it)                                                                                                     |
| Shape          | `--radius-inner`, `--radius-element`, `--radius-container`, `--radius-surface`                                                                                                 |
| Elevation      | `--shadow-xs`, `--shadow-sm`, `--shadow-md`, `--shadow-lg`, `--shadow-xl`                                                                                                      |
| Focus          | `--focus-ring-color`, `--focus-ring-width`, `--focus-ring-offset`                                                                                                              |
| Editor gutter  | `--editor-git-added`, `--editor-git-modified`, `--editor-git-removed`, `--editor-blame-author`, `--editor-blame-date`, `--editor-blame-band-0` … `-5`                          |
| Task board     | `--kanban-page-bg`, `--kanban-column-bg`, `--kanban-column-border`, `--kanban-card-bg`, `--kanban-card-border`, `--kanban-card-hover-*`, `--kanban-{blue,green,orange,red}`, … |
| Knowledge base | `--kb-tone-1` … `--kb-tone-6` (page and tag colors)                                                                                                                            |

Use a prefix for your own variables (`--dusk-sky`, `--bp-ink`) so they can't collide with the
app's.

### Chrome hook classes

Shared components carry style-free classes that exist so themes can restyle them:

| Class                                    | Element                                                 |
| ---------------------------------------- | ------------------------------------------------------- |
| `.ui-titlebar`                           | The window title bar                                    |
| `.ui-tabstrip`, `.ui-tab`                | Tab strips and tabs; the active tab has `[data-active]` |
| `[data-tab-bar]`                         | The active tab's indicator bar                          |
| `.ui-menu`, `.ui-popover`, `.ui-tooltip` | Menus, popovers, tooltips                               |
| `.ui-dialog`, `.ui-dialog-header`        | Dialogs and their header                                |
| `.chrome-button`                         | Small icon buttons in toolbars and title bars           |
| `.accent-gradient-button`                | Primary call-to-action buttons                          |

Other class names in the app are not stable and can change in any release. Stick to tokens and
the hook classes above.

### Icons

Icons are [Lucide](https://lucide.dev/icons/) and render as `svg.lucide.lucide-<name>`, for
example `svg.lucide-folder`, `svg.lucide-git-branch`, `svg.lucide-settings`. To restyle all of
them:

```css
svg.lucide {
  stroke-width: 1.5;
}
```

To swap one, hide its paths and paint your own drawing as a mask, so it keeps the current text
color:

```css
svg.lucide-folder > * {
  display: none;
}
svg.lucide-folder {
  -webkit-mask: url('icons/folder.svg') center / contain no-repeat;
  mask: url('icons/folder.svg') center / contain no-repeat;
  background: currentColor;
}
```

Only the shape of the SVG matters (its alpha), not its colors. Draw on the same 24 × 24 grid
as Lucide. [Blueprint](../themes/blueprint/theme.css) swaps several icons this way.

### Fonts

List bundled font files in `theme.json` and use the family name in `theme.css`:

```json
"fonts": [
  { "family": "Blueprint Mono", "src": "fonts/IBMPlexMono-Regular.woff2", "weight": "400" },
  { "family": "Blueprint Mono", "src": "fonts/IBMPlexMono-Bold.woff2", "weight": "700" }
],
"codeFont": "\"Blueprint Mono\", ui-monospace, monospace"
```

```css
:scope {
  --font-sans: 'Blueprint Mono', ui-monospace, monospace;
}
```

Give the family a name of your own so it can't clash with a font installed on the user's
system. `.woff2` is the smallest format.

### Scrollbars

Chromium never matches `:hover` or `:active` on scrollbar parts inside `@scope`, so a
`::-webkit-scrollbar-thumb:hover` rule in `theme.css` does nothing. Set these tokens on
`:scope` instead; the app's own scrollbar rules read them (Jaade newer than 0.48.0):

| Token                                                  | Default                                                                   |
| ------------------------------------------------------ | ------------------------------------------------------------------------- |
| `--scrollbar-size`                                     | `7px`                                                                     |
| `--scrollbar-track`                                    | `transparent`                                                             |
| `--scrollbar-thumb`, `--scrollbar-thumb-hover`         | `--border-subtle`, `--text-muted` (any `background` value, gradients too) |
| `--scrollbar-thumb-radius`, `--scrollbar-thumb-border` | `100px`, `1px solid transparent`                                          |
| `--scrollbar-thumb-clip`                               | `content-box` (`border-box` fills under the border)                       |

```css
:scope {
  --scrollbar-size: 10px;
  --scrollbar-thumb: #ffc4d8;
  --scrollbar-thumb-hover: #e889ad;
}
```

## Wallpaper

Set `wallpaper` in `theme.json` to draw a picture behind the whole main window (Jaade newer
than 0.48.0; older versions load the theme without it):

```json
"wallpaper": "wallpaper.svg",
"wallpaperTint": 82
```

Once the picture has loaded, Jaade marks the theme root with `data-wallpaper`. The ground
(`--shell-bg`) goes clear, and the sidebar, tab strip, right panel and panes become your
`--bg-primary` / `--bg-secondary` mixed with transparency at `wallpaperTint`. Menus, dialogs,
inputs, the code editor and terminals stay solid. Write `:scope[data-wallpaper] …` rules for
anything that should look different over the picture. The chat composer (`.command-bar-panel`)
is also translucent then; your own `.command-bar-panel` rule wins over the app's.

Ship an image the size of a large screen (1920×1200 or so) or an SVG; it is cropped to cover the
window. Keep the middle calm so text stays readable. Settings → Appearance → **Window
wallpaper** lets the user pick another image or video, change the opacity and blur, or turn it
off. The choice is remembered per theme.

[Sakura Kawaii](../themes/sakura/), [Neon Night](../themes/neon-night/),
[Manga Ink](../themes/manga/) and [Visual Novel](../themes/visual-novel/) each ship a
wallpaper, bundled fonts and scrollbar tokens.

## Publishing

Put the theme in a git repo with `theme.json` at the root. Users install it with one command,
and the folder name they clone into becomes the id:

```sh
git clone https://github.com/you/jaade-theme-dusk ~/.jaade/themes/dusk
```

and update it with `git pull` in that folder. For several themes in one repo, put each in its
own folder at the repo root (`noon/theme.json`, `midnight/theme.json`) and tell users to clone
the repo into `~/.jaade/themes/<anything>`.

Include a README with a screenshot, and a `LICENSE` for your CSS and art. Set `homepage` in
`theme.json` to the repo URL.

## Limits and safety

- Jaade serves the scoped `theme.css` and local font and image assets (`.woff`, `.woff2`,
  `.ttf`, `.otf`, `.svg`, `.png`, `.jpg`, `.jpeg`, `.webp` and `.gif`). Symlinks to these
  files must resolve inside the theme folder. `theme.json` must be at most 64 KB, `theme.css`
  at most 512 KB and any other file at most 5 MB.
- `@import` is removed, and so is any `url()` or URL string that points outside the folder
  (`http(s):`, `//host`, `file:`, other schemes). `data:` URLs are kept. Bundle web fonts
  instead of loading them from a font service.
- Theme CSS can't run code, but it can restyle or hide anything in the app. Only install themes
  you trust.
- If a theme breaks the UI, delete its folder. A selected theme that is no longer installed
  falls back to System, and the setting stays, so reinstalling the theme brings it back.

## Troubleshooting

| Symptom                                       | Cause                                                                                                   |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Theme missing from the list                   | `theme.json` is more than one folder deep, or the folder name has uppercase letters or other symbols.   |
| Listed under "could not be loaded"            | The reason names the bad field: fix it and save.                                                        |
| Theme appears but none of `theme.css` applies | Unbalanced braces, brackets or parentheses. Jaade skips the whole file.                                 |
| Some rules do nothing                         | They target `:root`, `html`, `body` or `[data-theme]`. Use `:scope` and plain class selectors.          |
| A font or image doesn't load                  | Path is outside the folder, has an unsupported extension, or is a remote URL.                           |
| The accent picker is disabled                 | `lockAccent` is `true` (the default). Set it to `false` and remove `--accent` from `theme.css`.         |
| Editor or terminal keep the default font      | **Use theme fonts in editor and terminal** is off, or `codeFont` is not set.                            |
| No wallpaper behind the window                | Jaade is 0.48.0 or older, the user picked None under **Window wallpaper**, or the image failed to load. |
| A scrollbar `:hover` rule does nothing        | Chromium ignores it inside `@scope`. Set `--scrollbar-thumb-hover` instead.                             |

## Licensing

Ship only fonts and art you can redistribute: [OFL](https://openfontlicense.org/) fonts with
their license file, your own drawings. Blueprint bundles IBM Plex Mono with `fonts/OFL.txt`.
Sakura Kawaii, Neon Night, Manga Ink and Visual Novel bundle Latin subsets of OFL fonts, with
the licenses in each theme's `fonts/` folder, and original wallpaper art.
