# 制作 Jaade 主题

[English](themes.md) | 简体中文

Jaade（0.47.1 及以上）会从 `~/.jaade/themes/` 加载第三方主题。一个主题就是一个文件夹（通常是一个
git 仓库），里面有 `theme.json` 清单、可选的 `theme.css`，以及主题用到的字体和图标。主题会出现在
设置 → 外观 → **已安装主题**和侧边栏的主题菜单中，无需重启。Jaade 会监视这个文件夹，保存文件后所有
窗口立即更新。

内置完整主题（终端、Windows 98、经典 Mac、纸张）能做到的，第三方主题都能做到：颜色、界面字体、字号、
间距、圆角、阴影、窗口外观、图标、代码编辑器，以及终端的 “Match app”（跟随应用）配色。

本仓库中的[示例主题](../themes/)都是完整可用的，可以直接复制来改：

| 示例                                    | 适合用来学习                               |
| --------------------------------------- | ------------------------------------------ |
| [Latte](../themes/latte/)               | 只设置变量的小主题，保留用户自选的强调色。 |
| [Dusk](../themes/dusk/)                 | 变量加少量外观样式，替换了一个图标。       |
| [Forest](../themes/forest/)             | 界面密度和字号。                           |
| [Neon Grid](../themes/neon-grid/)       | 用渐变和光晕大幅改造外观，不用任何图片。   |
| [Blueprint](../themes/blueprint/)       | 内置字体，以及一组替换后的图标。           |
| [Sakura Kawaii](../themes/sakura/)      | 窗口壁纸、半透明面板和柔和的胶囊按钮。     |
| [Neon Night](../themes/neon-night/)     | 带壁纸的深色主题，切角外形和霓虹光晕。     |
| [Manga Ink](../themes/manga/)           | 图案化外观：网点填充和对话气泡式菜单。     |
| [Visual Novel](../themes/visual-novel/) | 在明亮壁纸上重新设计聊天输入框。           |

## 快速上手

```sh
mkdir -p ~/.jaade/themes
cp -R themes/latte ~/.jaade/themes/my-theme   # 在本仓库的克隆中执行
```

1. 打开 `~/.jaade/themes/my-theme/theme.json`，修改 `"name"`。
2. 在设置 → 外观 → 已安装主题中选择它。
3. 编辑 `theme.css` 和 `theme.json`，每次保存都会立即生效。

文件夹名（`my-theme`）就是主题的 id，只能使用小写字母、数字和 `-`。

### 在其他位置开发主题

主题仓库可以放在任何地方，再用符号链接接入。Jaade 会跟随并监视符号链接的文件夹：

```sh
ln -s ~/src/jaade-theme-my-theme ~/.jaade/themes/my-theme
```

如果 `theme.json` 有错误，设置 → 外观中会在 **N 个主题无法加载**下列出该主题和原因。同一处的
**打开主题文件夹**按钮会打开 `~/.jaade/themes`。

## 目录结构

```
~/.jaade/themes/
  dusk/                 # 文件夹名就是主题 id：a-z、0-9 和 "-"
    theme.json          # 必需
    theme.css           # 可选
    fonts/…  icons/…    # theme.css 或 theme.json 引用的任何文件
  my-theme-pack/        # 包含多个主题的仓库，主题放在下一层
    noon/theme.json
    midnight/theme.json
```

Jaade 会在每个文件夹中查找 `theme.json`，找不到时再查找它的各个子文件夹，不会更深。设置中保存的值是
`user:<文件夹名>`，例如 `appearance.theme: "user:dusk"`。如果两个文件夹同名，层级较浅的生效，另一个
会作为错误列出。

## `theme.json`

| 字段                               | 必需 | 说明                                                                                                                                                                                                               |
| ---------------------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `name`                             | 是   | 显示名称（不超过 64 个字符）。                                                                                                                                                                                     |
| `base`                             | 是   | `"light"` 或 `"dark"`：应用自身变量的基础。没有设置的部分都取自它。                                                                                                                                                |
| `description`、`author`、`version` |      | 显示在主题卡片的提示中（各不超过 200 个字符）。                                                                                                                                                                    |
| `homepage`                         |      | 一个 `http(s)` 网址。                                                                                                                                                                                              |
| `accent`                           |      | `green`、`pine`、`default`、`orange`、`yellow`、`blue`、`pink` 或 `purple`。用于应用读取强调色 id 的地方。具体颜色请在 `theme.css` 中设置 `--accent`。默认为 `default`。                                           |
| `lockAccent`                       |      | 默认 `true`：强调色由主题决定，用户的强调色选择器会被禁用。设为 `false` 则使用用户的强调色，此时 `accent` 只是“自动”时的默认值，也不要再设置 `--accent`。                                                          |
| `codeFont`                         |      | 编辑器和终端使用的 CSS `font-family` 列表。在开启**在编辑器和终端中使用主题字体**时生效。                                                                                                                          |
| `fonts`                            |      | `[{ "family", "src", "weight"?, "style"? }]`，最多 16 个内置字体。`src` 是相对于主题文件夹的路径。Jaade 会自动生成 `@font-face` 规则，不要在 `theme.css` 中写 `@font-face`。                                       |
| `windowBackground`                 |      | `#hex` 颜色，新窗口在页面加载完成前显示，避免闪烁。                                                                                                                                                                |
| `swatch`                           |      | `["#底色", "#标志色"]`：侧边栏主题菜单中的色点。                                                                                                                                                                   |
| `terminal`                         |      | “Match app” 终端配色：一个内置预设 id（见下文），或完整的调色板：`background`、`foreground`、`cursor`、`selectionBackground`、`selectionForeground` 以及 16 种 ANSI 颜色（`black` … `brightWhite`），均为 `#hex`。 |
| `editor.surface`                   |      | 代码编辑器颜色，七项都必须提供：`bg`、`fg`、`muted`（行号）、`border`、`widgetBg`、`selection`、`lineHighlight`，格式为 `#rrggbb` 或 `#rrggbbaa`。没有 `editor` 时编辑器使用默认的浅色或深色主题。                 |
| `editor.syntax`                    |      | 覆盖 `base` 的语法高亮颜色，格式为 `#rrggbb`（见下文）。未列出的键保持默认。                                                                                                                                       |
| `wallpaper`                        |      | 窗口壁纸：主题文件夹内 `.png`、`.jpg`、`.jpeg`、`.webp`、`.svg` 或 `.gif` 图片的相对路径。它显示在整个窗口背后，各面板变为半透明（见[壁纸](#壁纸)）。需要 Jaade 0.48.1 及以上版本。                                |
| `wallpaperTint`                    |      | 面板盖在壁纸上的不透明度，40–95（百分比），默认 80。图案较花时调高，文字更易读。                                                                                                                                   |

**终端预设：**`default-dark`、`default-light`、`linen`、`dracula`、`gruvbox-dark`、`nord`、`monokai`、
`tokyo-night`、`one-dark`、`catppuccin-mocha`、`ghostty`、`solarized-dark`、`solarized-light`、`desert`、
`phosphor`、`win98`、`classic-mac`、`paper`。

**语法高亮键：**`fg`（普通文本）、`keyword`、`control`（`if`、`return` 等）、`type`、`func`、`parameter`、
`key`（对象键、属性名）、`number`、`string`、`escape`、`regexp`、`comment`、`tag`、`constant`、`invalid`、
`heading` 和 `inlineCode`（Markdown）。

最小的清单：

```json
{
  "name": "My Theme",
  "base": "dark",
  "accent": "blue"
}
```

## `theme.css`

Jaade 会把你的文件包在

```css
@scope ([data-theme='user:<folder>']) to ([data-theme]) {
  /* your theme.css */
}
```

之中。因此：

- `:scope` 就是应用主题的元素：窗口根元素，或设置中的预览卡片。变量写在这里。
- 其他选择器只匹配主题内部的元素，并在遇到另一个主题的嵌套预览时停止。直接写 `.ui-titlebar` 这样的
  普通选择器，不要写 `:root`、`html`、`body` 或 `[data-theme=…]`。
- 相对 `url()` 以主题文件夹为基准：`url('icons/folder.svg')`。
- 样式表中的花括号、方括号和圆括号必须配对。格式错误的 CSS 会被整个跳过。

```css
:scope {
  color-scheme: dark;
  --bg-primary: #1b1530;
  --text-main: #e8e0f5;
  --accent: #a98bff;
}
```

### 变量

在 `:scope` 上设置这些变量。没有设置的变量会回退到 `base` 的值，所以可以先设置表面和文字颜色，再按需
补充其他变量。

| 分组         | 变量                                                                                                                                                                           |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 表面         | `--bg-primary`、`--bg-secondary`、`--bg-tertiary`、`--border-subtle`、`--hover-bg`、`--active-bg`、`--shell-bg`                                                                |
| 侧边栏       | `--sidebar-nav-text`、`--sidebar-hover-bg`、`--sidebar-nav-active-bg`                                                                                                          |
| 面板、毛玻璃 | `--panel-bg`、`--panel-bg-strong`、`--panel-bg-glass`、`--panel-border`、`--panel-border-strong`、`--panel-hover`、`--panel-active`、`--glass-bg`、`--glass-border`            |
| 渐变         | `--gradient-surface`、`--gradient-titlebar`、`--gradient-accent`（也可以用纯色）                                                                                               |
| 文字         | `--text-main`、`--text-muted`、`--md-link`                                                                                                                                     |
| 强调色       | `--accent`、`--accent-muted`、`--accent-subtle`                                                                                                                                |
| 状态         | `--status-{danger,warning,success,info}` 及其 `-fg`（文字）变体；`-muted` 背景色会自动由它们混合得出                                                                           |
| 字体与字号   | `--font-sans`（界面）、`--terminal-workbench-ui`、`--text-micro`、`--text-caption`、`--text-label`、`--text-body`、`--text-body-lg`、`--text-title`                            |
| 密度         | `--spacing`（默认 `0.25rem`；所有内边距和间隙都是它的倍数）                                                                                                                    |
| 形状         | `--radius-inner`、`--radius-element`、`--radius-container`、`--radius-surface`                                                                                                 |
| 阴影         | `--shadow-xs`、`--shadow-sm`、`--shadow-md`、`--shadow-lg`、`--shadow-xl`                                                                                                      |
| 焦点         | `--focus-ring-color`、`--focus-ring-width`、`--focus-ring-offset`                                                                                                              |
| 编辑器边栏   | `--editor-git-added`、`--editor-git-modified`、`--editor-git-removed`、`--editor-blame-author`、`--editor-blame-date`、`--editor-blame-band-0` … `-5`                          |
| 任务看板     | `--kanban-page-bg`、`--kanban-column-bg`、`--kanban-column-border`、`--kanban-card-bg`、`--kanban-card-border`、`--kanban-card-hover-*`、`--kanban-{blue,green,orange,red}` 等 |
| 知识库       | `--kb-tone-1` … `--kb-tone-6`（页面和标签颜色）                                                                                                                                |

自定义变量请加上前缀（如 `--dusk-sky`、`--bp-ink`），避免与应用的变量冲突。

### 外观挂钩类

共享组件带有不含样式的类名，专门供主题重新设计样式：

| 类名                                     | 元素                                       |
| ---------------------------------------- | ------------------------------------------ |
| `.ui-titlebar`                           | 窗口标题栏                                 |
| `.ui-tabstrip`、`.ui-tab`                | 标签栏和标签；当前标签带有 `[data-active]` |
| `[data-tab-bar]`                         | 当前标签的指示条                           |
| `.ui-menu`、`.ui-popover`、`.ui-tooltip` | 菜单、弹出框、工具提示                     |
| `.ui-dialog`、`.ui-dialog-header`        | 对话框及其标题区                           |
| `.chrome-button`                         | 工具栏和标题栏中的小图标按钮               |
| `.accent-gradient-button`                | 主要操作按钮                               |

应用中的其他类名并不稳定，任何版本都可能改变。请只使用变量和上面这些挂钩类。

### 图标

图标来自 [Lucide](https://lucide.dev/icons/)，渲染为 `svg.lucide.lucide-<名称>`，例如
`svg.lucide-folder`、`svg.lucide-git-branch`、`svg.lucide-settings`。统一调整所有图标：

```css
svg.lucide {
  stroke-width: 1.5;
}
```

替换某个图标：隐藏它原有的路径，再把你自己的图形作为遮罩绘制，这样图标仍然跟随当前文字颜色：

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

只有 SVG 的形状（透明度）起作用，颜色无关紧要。请使用与 Lucide 相同的 24 × 24 网格绘制。
[Blueprint](../themes/blueprint/theme.css) 就用这种方法替换了多个图标。

### 字体

在 `theme.json` 中列出内置字体文件，然后在 `theme.css` 中使用该字体族名：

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

给字体族起一个自己的名字，避免与用户系统中已安装的字体冲突。`.woff2` 是体积最小的格式。

### 滚动条

在 `@scope` 中，Chromium 不会匹配滚动条部件上的 `:hover` 或 `:active`，所以 `theme.css` 中的
`::-webkit-scrollbar-thumb:hover` 规则不会生效。请改为在 `:scope` 上设置下面这些变量，应用自身的
滚动条规则会读取它们（需要 Jaade 0.48.1 及以上版本）：

| 变量                                                   | 默认值                                                                    |
| ------------------------------------------------------ | ------------------------------------------------------------------------- |
| `--scrollbar-size`                                     | `7px`                                                                     |
| `--scrollbar-track`                                    | `transparent`                                                             |
| `--scrollbar-thumb`、`--scrollbar-thumb-hover`         | `--border-subtle`、`--text-muted`（任何 `background` 值都可以，包括渐变） |
| `--scrollbar-thumb-radius`、`--scrollbar-thumb-border` | `100px`、`1px solid transparent`                                          |
| `--scrollbar-thumb-clip`                               | `content-box`（设为 `border-box` 时边框下方也会填充）                     |

```css
:scope {
  --scrollbar-size: 10px;
  --scrollbar-thumb: #ffc4d8;
  --scrollbar-thumb-hover: #e889ad;
}
```

## 壁纸

在 `theme.json` 中设置 `wallpaper`，即可在整个主窗口背后显示一张图片（需要 Jaade 0.48.1 及以上版本；
旧版本会正常加载主题，只是没有壁纸）：

```json
"wallpaper": "wallpaper.svg",
"wallpaperTint": 82
```

图片加载完成后，Jaade 会给主题根元素加上 `data-wallpaper`。底色（`--shell-bg`）变为透明，侧边栏、
标签栏、右侧面板和各窗格会使用你的 `--bg-primary` / `--bg-secondary`，并按 `wallpaperTint` 混入
透明度。菜单、对话框、输入框、代码编辑器和终端保持不透明。需要在壁纸上呈现不同样式的部分，可以写
`:scope[data-wallpaper] …` 规则。此时聊天输入框（`.command-bar-panel`）也会变为半透明；你自己的
`.command-bar-panel` 规则优先于应用的规则。

请提供大屏幕尺寸（约 1920×1200）的图片或 SVG，图片会被裁剪以铺满窗口。画面中间保持简洁，文字才易读。
用户可以在设置 → 外观 → **窗口壁纸**中换成其他图片或视频、调整不透明度和模糊，或关闭壁纸，选择按主题
分别记住。

[Sakura Kawaii](../themes/sakura/)、[Neon Night](../themes/neon-night/)、
[Manga Ink](../themes/manga/) 和 [Visual Novel](../themes/visual-novel/) 都带有壁纸、内置字体和
滚动条变量。

## 发布

把主题放进一个 git 仓库，`theme.json` 放在仓库根目录。用户一条命令就能安装，克隆到的文件夹名就是
主题 id：

```sh
git clone https://github.com/you/jaade-theme-dusk ~/.jaade/themes/dusk
```

之后在该文件夹中执行 `git pull` 即可更新。如果一个仓库包含多个主题，把每个主题放在仓库根目录下各自的
文件夹中（`noon/theme.json`、`midnight/theme.json`），并让用户把仓库克隆到
`~/.jaade/themes/<任意名称>`。

请附上带截图的 README，以及适用于你的 CSS 和图形的 `LICENSE`。把 `theme.json` 中的 `homepage` 设为
仓库地址。

## 限制与安全

- Jaade 只提供限定作用域后的 `theme.css` 和本地字体、图片文件（`.woff`、`.woff2`、`.ttf`、`.otf`、
  `.svg`、`.png`、`.jpg`、`.jpeg`、`.webp` 和 `.gif`）。指向这些文件的符号链接必须解析到主题文件夹
  内部。`theme.json` 不超过 64 KB，`theme.css` 不超过 512 KB，其他文件不超过 5 MB。
- `@import` 会被移除，指向文件夹以外的 `url()` 或 URL 字符串（`http(s):`、`//host`、`file:` 及其他
  协议）也会被移除。`data:` URL 会保留。请把网络字体打包进主题，而不是从字体服务加载。
- 主题 CSS 不能运行代码，但可以修改或隐藏应用中的任何内容。只安装你信任的主题。
- 如果主题导致界面异常，删除它的文件夹即可。所选主题被卸载后会回退到“跟随系统”，但设置会保留，
  重新安装后会再次生效。

## 疑难解答

| 现象                                | 原因                                                                                     |
| ----------------------------------- | ---------------------------------------------------------------------------------------- |
| 列表中没有该主题                    | `theme.json` 所在位置超过一层子文件夹，或文件夹名包含大写字母或其他符号。                |
| 出现在“无法加载”列表中              | 原因中会指出出错的字段，修正后保存即可。                                                 |
| 主题出现了，但 `theme.css` 完全无效 | 花括号、方括号或圆括号没有配对，整个文件被跳过。                                         |
| 部分规则不起作用                    | 它们针对的是 `:root`、`html`、`body` 或 `[data-theme]`。请使用 `:scope` 和普通类选择器。 |
| 字体或图片无法加载                  | 路径在文件夹之外、扩展名不受支持，或使用了远程 URL。                                     |
| 强调色选择器被禁用                  | `lockAccent` 为 `true`（默认值）。将其设为 `false`，并从 `theme.css` 中删除 `--accent`。 |
| 编辑器或终端仍使用默认字体          | **在编辑器和终端中使用主题字体**已关闭，或没有设置 `codeFont`。                          |
| 窗口背后没有壁纸                    | Jaade 版本低于 0.48.1，用户在**窗口壁纸**中选择了“无”，或图片加载失败。                  |
| 滚动条的 `:hover` 规则不起作用      | Chromium 在 `@scope` 中会忽略它。请改用 `--scrollbar-thumb-hover`。                      |

## 许可

只发布你有权再分发的字体和图形：附带许可文件的 [OFL](https://openfontlicense.org/) 字体，或你自己
绘制的图形。Blueprint 内置了 IBM Plex Mono，并附带 `fonts/OFL.txt`。Sakura Kawaii、Neon Night、
Manga Ink 和 Visual Novel 内置了 OFL 字体的拉丁字符子集（许可文件在各主题的 `fonts/` 文件夹中），
壁纸均为原创图形。
