<h1 align="center">carb-grub-theme</h1>

<p align="center">
  <a href="../README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">一套基于四种 <a href="https://github.com/catppuccin">Catppuccin</a> 口味配色的 GRUB2 启动菜单主题：Latte、Frappé、Macchiato 与 Mocha。</p>

本项目**基于 [catppuccin/grub](https://github.com/catppuccin/grub) 修改而来**。原始主题的设计、布局与配色的所有版权归 Catppuccin GRUB 主题的作者及贡献者所有。

## 主题一览

| 口味 | 目录 | 背景色 | 文字色 |
| --- | --- | --- | --- |
| 🌻 Latte | `src/carb-latte-grub-theme` | `#EFF1F5` | `#4C4F69` |
| 🪴 Frappé | `src/carb-frappe-grub-theme` | `#303446` | `#C6D0F5` |
| 🌺 Macchiato | `src/carb-macchiato-grub-theme` | `#24273A` | `#CAD3F5` |
| 🌿 Mocha | `src/carb-mocha-grub-theme` | `#1E1E2E` | `#CDD6F4` |

## 相对原版 Catppuccin GRUB 主题的改动

- 主题目录重命名为 `carb-<口味>-grub-theme`。
- 所有口味的 `logo.png` 均替换为 Tux 企鹅图标。
- 字体由 Unifont 替换为 **Terminess Nerd Font Mono Bold 16**（`TerminessNerdFontMono16.pf2`），并将各主题 `theme.txt` 中的 `terminal-font` 与 `item_font` 更新为 `TerminessNerdFontMono16`。
- 原有主题布局、图标及各口味配色保持不变。

## 安装方法

1. 将主题目录复制到 GRUB 主题文件夹：

   ```sh
   sudo mkdir -p /usr/share/grub/themes
   sudo cp -r src/* /usr/share/grub/themes/
   ```

   如果系统将主题放在启动分区（Fedora 以及独立 `/boot` 分区的 Arch 等系统常见），请改用 `/boot/grub/themes/`。

2. 编辑 `/etc/default/grub`，将 `GRUB_THEME` 设置为你想要的主题，例如 Mocha：

   ```sh
   GRUB_THEME="/usr/share/grub/themes/carb-mocha-grub-theme/theme.txt"
   ```

   如果主题没有生效，请确认 `GRUB_TERMINAL_OUTPUT="console"` 已被注释掉。

3. 重新生成 GRUB 配置：

   ```sh
   # Debian / Ubuntu / Arch / openSUSE
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   # Fedora / RHEL
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   ```

> 说明：每个主题的字体文件（`TerminessNerdFontMono16.pf2`）直接放在 `theme.txt` 同级目录下，GRUB 会自动加载。`theme.txt` 中的字体引用沿用了原项目的命名约定。

## 项目结构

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

## 致谢

- 原始 GRUB 主题：[catppuccin/grub](https://github.com/catppuccin/grub)
- 配色方案：[Catppuccin](https://github.com/catppuccin/catppuccin)
- 字体：Terminess Nerd Font Mono（Nerd Fonts）
