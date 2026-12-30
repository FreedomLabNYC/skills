---
name: omarchy-theming
description: Use when building, installing, or switching Omarchy themes.
version: 1.0.0
author: Freedom Lab NYC
license: MIT
metadata:
  hermes:
    tags: [omarchy, theming, themes]
    related_skills: [omarchy-shell-ipc-ops]
---

# Omarchy theming

Themes live in `~/.config/omarchy/themes/<slug>/` (user) and `/usr/share/omarchy/themes/<slug>/` (stock, lowercase dirs). Anything in the user dir auto-appears in `omarchy theme list` and the switcher (Super+Ctrl+T). Official guide: `omarchy.org/manual/making-your-own-theme/` — docs are under `/manual/`, not `/guide/`.

## Finding & switching themes (user-facing)
When the user wants to CHANGE the look (not build one):
- `omarchy theme list` is the authoritative inventory (stock ~24 + installed) and `omarchy theme current` the active pick. A user undercounting ("I only have 2 themes") or attributing them to "a plugin we installed" is usually misremembering a picker view or the lock-explorer plugin — verify with `theme list` and `omarchy plugin list` BEFORE hunting for a theme plugin; extra themes need no plugin, only the commands below.
- Switching: Super+Ctrl+T (theme switcher) or menu route `appearance.theme` (image-picker with source themes); `omarchy theme set "<Display Name>"` headlessly (display names, not slugs).
- Community hub: themes.omarchy.org, backed by GitHub repo `omacom/omarchy-theme-registry` (~170 themes). Enumerate every installable slug programmatically: `curl -s https://api.github.com/repos/omacom/omarchy-theme-registry/contents/themes` and strip `.json` — group suggestions by vibe and offer to install rather than sending the user to the site.
- Installing: menu route `install.style.theme` launches `omarchy-theme-install` (git-URL prompt). `omarchy theme browse` exists only on newer releases — check `omarchy theme --help` before offering it. The registry documents name-based `omarchy theme install <slug>` on current Omarchy; if name resolution errors, install from the theme's own repo URL instead.
- An installed-from-repo theme drops `.lua`, terminal configs, and `vscode.json` at install time (code-execution guard) — expect those files to vanish vs the upstream repo; that is by design, not corruption.

## Workflow

1. Ask the user for the look/inspiration, theme name, and accent color BEFORE building; do not start generating files from an unanswered question. If an interactive form goes unanswered, ask again in plain chat.
2. Note the current theme for rollback: `omarchy theme current` (prints the display name, e.g. "Everforest", not the dir slug).
3. Copy a stock theme as base — read its files with `find /usr/share/omarchy/themes/<slug> -maxdepth 1`, then write the new dir under `~/.config/omarchy/themes/<new-slug>/`.
4. Author `colors.toml` (schema below). Omarchy generates everything else from it: Foot/Alacritty/Ghostty/Kitty, btop, Chromium, Hyprland, Neovim, Helix, VSCode, Obsidian, and the whole shell (top bar, menu, notifications, OSD, lock screen). No need to hand-write terminal configs.
5. Add wallpapers to `backgrounds/`, plus optional component overrides (below).
6. Apply: `omarchy theme set <New Name>`. Re-run `omarchy theme bg set <path>` right after — a theme switch overrides the current wallpaper. Verify: `omarchy theme current`, `omarchy theme bg current`, and `omarchy screenshot` for a visual check.
7. After edits to the applied theme's files, `omarchy theme refresh` re-renders configs from its templates.

## colors.toml schema

- `mode` — `"dark"` or `"light"` (light themes need only this; the old empty `light.mode` file still works).
- Core: `accent`, `selection`, `muted`.
- Backgrounds: `background`, `dark_background`, `darker_background`, `lighter_background` (progressively deeper for bar/menu/OSD layering).
- Foregrounds: `foreground`, `dark_foreground`, `light_foreground`, `bright_foreground`.
- 16 ANSI-style colors: `red yellow orange green cyan blue magenta brown` + `bright_*` for the first eight (no bright_orange/bright_brown).
- `hyprland_active_border` — accepts hex or a gradient string like `rgba(26a269ee) rgba(2ec27eee) 45deg`.

Copy `templates/colors.toml` (known-good dark stock palette) and edit values.

## Optional theme files

- `icons.theme` — one line, an installed icon theme name (e.g. `Yaru-blue`).
- `backgrounds/` — images with numeric prefixes (`1-name.webp`, jpg/webp), `backgrounds/intros/<same-basename>.mp4` for the switch intro, `backgrounds/omarchy.webp` for the lock screen.
- `preview.png`, `preview-unlock.png`, `unlock.png` — Plymouth boot-decryption art; regenerate previews with `omarchy plymouth preview`.
- `btop.theme`, `chromium.theme`, `hyprland.lua`, `keyboard.rgb`, `shell.lock.toml` — per-component overrides when the generated palette isn't enough (lumon/tokyo-night have examples).
- `neovim.lua` — returns a Lazy spec pinning a plugin colorscheme; `vscode.json` — `{name, extension}` installer hook. Only include these if a real extension exists; hand-rolled palettes need neither.
- `theme.jsonc` — used by extension-backed stock themes (e.g. everforest points at a plugin that ships the palette). A self-authored theme does NOT need it — skip it.

## Bar not showing
If the top bar vanishes while quickshell still runs, it is usually the `bar-off` toggle flag — triage steps in `references/bar-visibility-triage.md`.

## Shell plugins
Enable/verify quickshell shell plugins (`omarchy plugin …`) — including the trap that `plugin list`'s `active` flag lies — in `references/shell-plugin-ops.md`.

## Pitfalls

- `omarchy theme dir <name>` can print a nonexistent path — confirm locations with `ls ~/.config/omarchy/themes/` / `ls /usr/share/omarchy/themes/` instead.
- `theme list`/`set`/`current` use display names ("Tokyo Night"); dirs are slugs ("tokyo-night"). `theme set` wants the display name as listed.
- Distributing: push to a public git repo named `omarchy-<name>-theme`; installs via `omarchy theme install <git-url>` (or menu Install → Style → Theme). Hub publishing (`omarchy theme new`/`validate`/`publish`) accepts palette data only — scripts, Lua, and extension installers can't be published there; keep those in the git-distributed copy.
