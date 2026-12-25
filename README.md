<div align="center">

# Azure Automaton — 天青機偶

A light-blue watercolor theme for [Omarchy Linux](https://omarchy.org/) 4.6 and [Ghostty](https://ghostty.org/), built for clear daytime reading.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/azure-automaton)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-1A6CB2?style=flat-square&labelColor=E3EFF9)](https://omarchy.org/)
[![Light Theme](https://img.shields.io/badge/Mode-Light%20Blue-2781CA?style=flat-square&labelColor=E3EFF9)](#color-palette)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Standalone%20Theme-137583?style=flat-square&labelColor=E3EFF9)](#2-standalone-ghostty-theme)
[![FFmpeg Zoom Effect](https://img.shields.io/badge/Intro-FFmpeg%20Zoom-287742?style=flat-square&labelColor=E3EFF9)](#3-zoom-intro)
[![MIT License](https://img.shields.io/badge/License-MIT-6C51A6?style=flat-square&labelColor=E3EFF9)](LICENSE)

</div>

![Azure Automaton live desktop](screenshots/desktop-hero.png)

## The automaton in the high meadow

High above a quiet mountain valley sits a small stone cottage with warm terracotta roof tiles and pale blue shutters. A little porcelain-and-enamel automaton lives there alone. Her shell matches the clear summer sky, with neat slate joints that click softly when she steps outside.

Every bright morning she walks down the cream flagstone path through the meadow. White daisies, golden buttercups, and spikes of blue mountain wildflowers brush against her ankles as she goes. Halfway along the ridge she pauses to watch white clouds drift over the distant blue peaks and counts the tiny red rooftops down in the green valley.

By late morning she walks back with a small bundle of herbs and waters the pink roses along her front wall. Then she sweeps her workshop floor in the cool mountain breeze. Nothing hurries on this hillside. The sky stays wide and blue, and the cottage door stays open to the sun.

## Gallery

| Ghostty light-blue theme, Neovim, and btop | Tiled Hyprland workspace, Omarchy menu, and notifications |
|---|---|
| ![Ghostty coding and btop](screenshots/ghostty-coding.png) | ![Tiled workspace and Omarchy Shell menu](screenshots/workflow-tiled.png) |

### Zoom-in load effect

The theme includes a 5-second, 60 fps zoom intro. It starts slightly closer and eases out to the full wallpaper. The last frame matches the wallpaper. Omarchy plays it at login and when you select the theme.

![Zoom-in load effect preview](screenshots/zoom-preview.webp)

### Palette overview

![Azure Automaton color palette](screenshots/palette.png)

## Color palette

Every tone comes directly from the watercolor pigments in `backgrounds/01-azure-automaton.jpeg`. Body text (`#172E47`) hits 12.24:1 WCAG 2.1 AAA contrast on the `#EAF2FA` calm sky-washed canvas. All normal ANSI colors clear 5.35:1 on the canvas and 4.94:1 on the `#DCEAF7` frosted bar.

### Surfaces, ink, and borders

| Token | Role | Hex | OKLCH | Contrast on `#EAF2FA` | Painting source |
|---|---|---|---|---|---|
| `background` | Primary canvas | `#EAF2FA` | `oklch(0.957 0.0137 248.0)` | 1.00:1 | Sky-washed watercolor paper |
| `lighter_background` | Tooltips and cards | `#F4F9FD` | `oklch(0.979 0.0075 241.7)` | 1.07:1 | Sunlit cumulus cloud edge |
| `dark_background` | Frosted top bar (`0.86` alpha) | `#DCEAF7` | `oklch(0.930 0.0232 246.0)` | 1.08:1 | Pale ice horizon wash |
| `darker_background` | Tracks and depressed surfaces | `#C8DFF2` | `oklch(0.893 0.0359 243.0)` | 1.21:1 | Shaded cloud underside |
| `selection` | Active selection wash | `#BEDBF2` | `oklch(0.878 0.0444 242.0)` | 1.27:1 | Soft daytime sky reflection |
| `selection_foreground` | Selected text | `#112438` | `oklch(0.255 0.0455 251.1)` | 13.94:1 | Deep indigo shadow |
| `foreground` | Primary text | `#172E47` | `oklch(0.296 0.0543 251.9)` | 12.24:1 | Dark cobalt-slate ink |
| `bright_foreground` | Bold ink and emphasis | `#0F2236` | `oklch(0.247 0.0458 251.3)` | 14.27:1 | Deep mountain pine ink |
| `light_foreground` | Secondary text | `#31506E` | `oklch(0.421 0.0624 248.7)` | 7.42:1 | Slate automaton joints |
| `muted` | Comments and dimmed labels | `#456482` | `oklch(0.492 0.0605 248.3)` | 5.47:1 | Distant misty ridge |
| `accent` / `icon_mark` | Active focus and app icons | `#1864AB` | `oklch(0.497 0.1334 251.6)` | 5.39:1 | Summer cerulean sky |
| `hyprland_active_border` | Active window border | `#247BC4` to `#64B5EC` | `oklch(0.569 0.1381 248.8)` to `oklch(0.744 0.1127 240.3)` | border | Zenith sky gradient |
| `hyprland_inactive_border` | Inactive window border | `#B8D6EE` | `oklch(0.862 0.0463 242.3)` | border | Cloud-washed powder blue |

### Semantic and ANSI 16 colors

| Slot | Name | Hex | OKLCH | Contrast on `#EAF2FA` | Painting source |
|---|---|---|---|---|---|
| Black (`0`) | Cobalt ink | `#172E47` | `oklch(0.296 0.0543 251.9)` | 12.24:1 | Deep slate shadow |
| Bright Black (`8`) | Misty slate | `#456482` | `oklch(0.492 0.0605 248.3)` | 5.47:1 | Distant mountain haze |
| Red (`1`) | Terracotta clay | `#B03931` | `oklch(0.517 0.1562 27.7)` | 5.35:1 | Cottage roof tiles |
| Bright Red (`9`) | Bright roof clay | `#C44940` | `oklch(0.571 0.1593 27.4)` | 4.25:1 | Sunlit terracotta eaves |
| Green (`2`) | Meadow pine | `#256E3D` | `oklch(0.480 0.1063 151.0)` | 5.50:1 | Hillside grass and conifers |
| Bright Green (`10`) | Fresh grass | `#32854D` | `oklch(0.551 0.1181 151.2)` | 4.04:1 | Sunlit meadow clover |
| Yellow (`3`) | Buttercup ochre | `#825B0A` | `oklch(0.500 0.1005 78.4)` | 5.39:1 | Darkened buttercup petals |
| Bright Yellow (`11`) | Sun ochre | `#996C12` | `oklch(0.564 0.1118 78.2)` | 4.12:1 | Daisy centers |
| Blue (`4`) | Summer cerulean | `#1864AB` | `oklch(0.497 0.1334 251.6)` | 5.39:1 | Overhead sky and enamel |
| Bright Blue (`12`) | Bright sky | `#2477C4` | `oklch(0.560 0.1422 250.8)` | 4.12:1 | Cottage blue shutters |
| Magenta (`5`) | Cornflower iris | `#664AA0` | `oklch(0.481 0.1344 296.0)` | 6.09:1 | Mountain wildflowers |
| Bright Magenta (`13`) | Alpine iris | `#7A5DB5` | `oklch(0.548 0.1347 296.9)` | 4.58:1 | Sunlit wildflower spikes |
| Cyan (`6`) | Alpine glacier | `#0E6C78` | `oklch(0.488 0.0806 208.7)` | 5.41:1 | Blue-green distant peaks |
| Bright Cyan (`14`) | Spring cyan | `#17828F` | `oklch(0.557 0.0906 207.8)` | 4.02:1 | Valley mist |
| White (`7`) | Cloud wash | `#DCEAF7` | `oklch(0.930 0.0232 246.0)` | 1.08:1 | Pale sky cloud |
| Bright White (`15`) | Sunlit mist | `#F4F9FD` | `oklch(0.979 0.0075 241.7)` | 1.07:1 | Bright cloud highlight |
| Orange | Sunlit clay | `#9E4919` | `oklch(0.507 0.1274 46.1)` | 5.43:1 | Warm terracotta ridge |
| Brown | Stone and timber | `#6D4C33` | `oklch(0.446 0.0586 57.7)` | 6.80:1 | Cottage beams and path edge |

## What this theme ships

This repository follows Omarchy 4.6 security rules. It keeps Lua and terminal config files out of the root directory so `omarchy-theme-install` completes with zero warnings.

- `colors.toml`: Complete light-blue palette (`mode = "light"`). Omarchy generates configs for Hyprland borders, Alacritty, Kitty, Ghostty, Foot, Neovim, Helix, VS Code, Obsidian, Qt, GTK, Chromium, and CLI tools from this file.
- `shell.toml`: Omarchy Shell overrides for the frosted `#E3EFF9` top bar (`0.86` alpha), `#247BC4` focus borders, `#64B5EC` notification countdowns, `#C4DFF5` launcher selections, tooltips, menus, polkit dialogs, and lock screen.
- `btop.theme`: Light-blue palette for `btop` CPU, memory, disk, network, and process views.
- `chromium.theme`: Frosted sky-blue window frame tint (`227,239,249`) for Chromium.
- `light.mode`: Empty light-mode marker file for compatibility across Omarchy versions.
- `backgrounds/01-azure-automaton.jpeg`: Full-resolution `2688x1512` watercolor artwork.
- `backgrounds/intros/01-azure-automaton.mp4`: 5-second zoom intro (2560x1440, 60 fps, H.264).
- `extras/ghostty/azure-automaton`: Standalone drop-in Ghostty light-blue theme with all 16 ANSI colors, cursor, selection, and split divider colors.
- `extras/fastfetch/`: Fastfetch layout (`config.jsonc`) and pixel art (`logo.txt`) that match the Ghostty theme, and a compact version of both (`config-compact.jsonc`, `logo-compact.txt`).
- `preview.png` and `screenshots/`: Live desktop hero, Ghostty coding view, tiled Hyprland layout with Omarchy menu, palette card, and looping WebP zoom preview.

## Installation

### 1. Omarchy Linux 4.6

Run the Omarchy theme installer:

```bash
omarchy-theme-install https://github.com/hexawulf/omarchy-azure-automaton
```

Or use the newer `omarchy` CLI syntax:

```bash
omarchy theme install https://github.com/hexawulf/omarchy-azure-automaton
omarchy theme set azure-automaton
```

You can also install it from the Omarchy menu. Open **Install > Style > Theme**, paste `https://github.com/hexawulf/omarchy-azure-automaton`, and select **Azure Automaton** under **Appearance > Theme**.

### 2. Standalone Ghostty theme

Use `extras/ghostty/azure-automaton` on any Linux or macOS system running Ghostty, with or without Omarchy.

1. Copy the theme file into your Ghostty themes directory:

```bash
mkdir -p ~/.config/ghostty/themes
cp ~/.config/omarchy/themes/azure-automaton/extras/ghostty/azure-automaton \
  ~/.config/ghostty/themes/azure-automaton
```

If you cloned this repository directly, copy `extras/ghostty/azure-automaton` from your clone instead.

2. Select the theme in `~/.config/ghostty/config`:

```ini
theme = azure-automaton
```

3. Reload open Ghostty windows with `Ctrl + Shift + ,` or `omarchy-restart-terminal`.

### 3. Zoom intro

You do not need to install anything. Omarchy plays `backgrounds/intros/01-azure-automaton.mp4` at login and when you select the theme.

The video is 2560x1440. To make another size, use `render-intro.sh` from [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras). It needs `ffmpeg`. This example replaces the video with a 4K version:

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
./render-intro.sh azure-automaton --res 3840x2160
```

To turn all Omarchy intros off, run `omarchy theme bg intro disable`.

### 4. Optional Fastfetch theme

[`extras/fastfetch/`](extras/fastfetch) holds a [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout with true-color pixel art. It shows the porcelain automaton on the stone path, the cottage with the red roof, and the blue mountains. The text colors come from the Ghostty theme in this repository.

![Azure Automaton Fastfetch theme in Ghostty](screenshots/fastfetch.png)

The [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras) repository has an installer. It adds this layout and an Omarchy hook. Fastfetch then uses the layout while the theme is active and returns to your own layout with other themes. It keeps a copy of your current config as `default.jsonc`.

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
./fastfetch-theme.sh install azure-automaton --dry-run
./fastfetch-theme.sh install azure-automaton
```

Run `./fastfetch-theme.sh uninstall azure-automaton` to remove it. The layout needs a Nerd Font and a terminal with true color. This also works if you installed the theme from the Omarchy Marketplace.

#### Compact layout for small screens

The compact layout needs only 61 columns and 18 rows. It fits half of a 1366x768 laptop screen.

![Azure Automaton compact Fastfetch layout](screenshots/fastfetch-compact.png)

```bash
./fastfetch-theme.sh install azure-automaton --compact
```

To go back to the full layout, run the same command without `--compact`.

## Credits and license

Artwork: `天青機偶 / Azure Automaton` (`backgrounds/01-azure-automaton.jpeg`).
Built for [Omarchy Linux](https://omarchy.org/) and [Ghostty](https://ghostty.org/).
Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`).
Licensed under the [MIT License](LICENSE).
