<h1 align="center">carb-grub-theme</h1>

<p align="center">
  <strong>English</strong> | <a href="doc/README_ZH_CN.md">简体中文</a>
</p>

<p align="center">A set of GRUB2 boot menu themes in the four <a href="https://github.com/catppuccin">Catppuccin</a> flavours: Latte, Frappé, Macchiato and Mocha.</p>

This project is **derived from [catppuccin/grub](https://github.com/catppuccin/grub)**. All credit for the original theme design, layout and colours goes to the Catppuccin GRUB theme authors and contributors.

## Themes

| Flavour | Directory | Background | Text |
| --- | --- | --- | --- |
| 🌻 Latte | `src/carb-latte-grub-theme` | `#EFF1F5` | `#4C4F69` |
| 🪴 Frappé | `src/carb-frappe-grub-theme` | `#303446` | `#C6D0F5` |
| 🌺 Macchiato | `src/carb-macchiato-grub-theme` | `#24273A` | `#CAD3F5` |
| 🌿 Mocha | `src/carb-mocha-grub-theme` | `#1E1E2E` | `#CDD6F4` |

## Changes from the original Catppuccin GRUB theme

- Renamed the theme directories to `carb-<flavour>-grub-theme`.
- Replaced `logo.png` with the Tux mascot logo in every flavour.
- Replaced the Unifont font with **Terminess Nerd Font Mono Bold 16** (`TerminessNerdFontMono16.pf2`), and updated `terminal-font` and `item_font` in each `theme.txt` to `TerminessNerdFontMono16`.
- Kept the original theme layout, icons and flavour colour palettes unchanged.

## Installation

1. Copy the theme directories to your GRUB themes folder:

   ```sh
   sudo mkdir -p /usr/share/grub/themes
   sudo cp -r src/* /usr/share/grub/themes/
   ```

   If your system keeps themes on the boot partition (common on Fedora and Arch with a separate `/boot`), use `/boot/grub/themes/` instead.

2. Edit `/etc/default/grub` and set `GRUB_THEME` to the theme you want, for example Mocha:

   ```sh
   GRUB_THEME="/usr/share/grub/themes/carb-mocha-grub-theme/theme.txt"
   ```

   If the theme does not appear, make sure `GRUB_TERMINAL_OUTPUT="console"` is commented out.

3. Regenerate the GRUB configuration:

   ```sh
   # Debian / Ubuntu / Arch / openSUSE
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   # Fedora / RHEL
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   ```

> Note: Each theme keeps its font file (`TerminessNerdFontMono16.pf2`) directly next to `theme.txt`, where GRUB picks it up automatically. The font reference in `theme.txt` follows the naming convention of the original project.

## Project layout

```text
src/
├── carb-latte-grub-theme/
├── carb-frappe-grub-theme/
├── carb-macchiato-grub-theme/
└── carb-mocha-grub-theme/
    ├── background.png
    ├── icons/
    ├── logo.png
    ├── select_c.png / select_e.png / select_w.png
    ├── TerminessNerdFontMono16.pf2
    └── theme.txt
```

## Credits

- Original GRUB theme: [catppuccin/grub](https://github.com/catppuccin/grub)
- Colour palette: [Catppuccin](https://github.com/catppuccin/catppuccin)
- Font: Terminess Nerd Font Mono (Nerd Fonts)
