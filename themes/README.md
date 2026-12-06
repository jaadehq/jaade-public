# Example Jaade themes

Third-party themes for [Jaade](https://jaade.app) 0.47.1 or later (the window wallpapers of the
last four need 0.48.1 or later; older ones load those themes without the picture). Each one
shows off a different part of what a theme can do; copy the closest one to start your own. The
authoring guide is [docs/themes.md](../docs/themes.md) ([简体中文](../docs/themes.zh-CN.md)).

| Theme                         | Base  | Demonstrates                                                                               |
| ----------------------------- | ----- | ------------------------------------------------------------------------------------------ |
| [Latte](latte/)               | light | Tokens only. Keeps your accent color (`lockAccent: false`), built-in terminal preset.      |
| [Dusk](dusk/)                 | dark  | Tokens plus a little chrome: title bar, active tab, menus, one swapped icon.               |
| [Forest](forest/)             | dark  | Compact spacing and a smaller type scale, muted status colors.                             |
| [Neon Grid](neon-grid/)       | dark  | Heavy chrome restyling with gradients and glows, full terminal and editor syntax palettes. |
| [Blueprint](blueprint/)       | dark  | A bundled font (IBM Plex Mono), square corners, hard shadows, a set of swapped icons.      |
| [Sakura Kawaii](sakura/)      | light | A window wallpaper with see-through panes, sticker pill buttons, three bundled fonts.      |
| [Neon Night](neon-night/)     | dark  | A skyline wallpaper, HUD bracket dialogs, clipped-corner buttons, neon glows.              |
| [Manga Ink](manga/)           | light | A speed-line wallpaper, screentone fills, speech-bubble tooltips and menus.                |
| [Visual Novel](visual-novel/) | dark  | A sky wallpaper, the chat composer as a VN dialog box, serif chat text.                    |

## Install

Themes live in `~/.jaade/themes/`, one folder per theme. The folder name is the theme's id.

**One theme:** copy its folder.

```sh
git clone --depth 1 https://github.com/jaadehq/jaade-public /tmp/jaade-public
mkdir -p ~/.jaade/themes
cp -R /tmp/jaade-public/themes/latte ~/.jaade/themes/
```

**All of them, kept up to date:** clone this repo once and link its `themes` folder in. Jaade
reads themes one folder deeper, so every example appears:

```sh
git clone https://github.com/jaadehq/jaade-public ~/src/jaade-public
mkdir -p ~/.jaade/themes
ln -s ~/src/jaade-public/themes ~/.jaade/themes/jaade-examples
```

Run `git pull` in `~/src/jaade-public` to update.

Then pick the theme in Settings → Appearance → **Installed themes**, or from the sidebar theme
menu. No restart is needed. **Open themes folder** in the same section opens `~/.jaade/themes`.

## Uninstall

Delete the theme's folder (or the `jaade-examples` link). If it was selected, Jaade falls back
to System; reinstalling the theme selects it again.

## License

The theme CSS, manifests and icons here are free to copy and adapt for your own themes.
Blueprint bundles IBM Plex Mono, © IBM Corp., under the SIL Open Font License 1.1
(`blueprint/fonts/OFL.txt`).
Sakura Kawaii, Neon Night, Manga Ink and Visual Novel bundle Latin subsets of open fonts from
Fontsource under the SIL Open Font License 1.1 (each license is in the theme's `fonts/`
folder). Their wallpapers are original art.
