---
name: "brave-site-standalone-app"
description: "Turn a website into its own Brave app window on Omarchy."
version: 1.0.0
author: Freedom Lab NYC
license: MIT
metadata:
  hermes:
    tags: [brave, desktop, wayland, hyprland, pwa]
    related_skills: []
---

# Standalone Brave app for a site (Omarchy / Hyprland)

## When to Use
Use when a site (e.g. app.example.com) should behave as its own desktop app: dedicated window, launcher entry, isolated profile — without touching visible P1/P2 browser windows. Pattern: dedicated `--user-data-dir` + `--app=<url>` → real WebApp window. Pattern proven on Omarchy: one site = one .desktop entry + one private profile dir.

## Steps
1. Check PWA-ability: `curl -s <url>/manifest.webmanifest` + `<link rel="manifest">`. Any site works with `--app=` even without a manifest; a manifest gives proper app identity.
2. Icon: fetch the manifest icon — watch out, site-branding-style "cover" icons are JPEG despite .png claims. Convert: `/usr/sbin/magick in.png PNG:out.png` (plain `magick out.png` from a .tmp re-emits JPEG; PATH may need /usr/sbin). Save to `~/.local/share/icons/hicolor/512x512/apps/<name>.png`.
3. Launcher `~/.local/bin/<name>`:
   - `--user-data-dir="$HOME/.<name>-brave" --ozone-platform=wayland --app="<url>"` (Brave binary is `/opt/brave-bin/brave`).
   - Native Wayland works on Hyprland/Omarchy — the old `--ozone-platform=x11` note was Ubuntu-GNOME-only.
   - For agent/cron launches, borrow the session env: `eval "$(systemctl --user show-environment | grep -E '^(WAYLAND_DISPLAY|DISPLAY|XDG_RUNTIME_DIR|HYPRLAND_INSTANCE_SIGNATURE)=')"` — Chromium wipes its own /proc/<pid>/environ (0 bytes) and scrubs child cmdlines, so pid-borrowing fails.
   - Fall back to `--ozone-platform=x11` only if no WAYLAND_DISPLAY.
4. Launch via terminal(background=true) (setsid/nohup wrappers are blocked), then discover WM_CLASS:
   `XDG_RUNTIME_DIR=/run/user/$UID HYPRLAND_INSTANCE_SIGNATURE=$(ls /run/user/$UID/hypr/|head -1) hyprctl clients -j`
   App windows get class `brave-<host>_<route-slug>-Default` (e.g. `brave-app.example.com__chat_-_overview-Default`).
5. `~/.local/share/applications/<name>.desktop` with `Exec=$HOME/.local/bin/<name>`, `Icon=<name>`, `StartupWMClass=<exact class from step 4>`. Then `desktop-file-validate` + `update-desktop-database`.

- From the agent shell, `omarchy-notification-send` in remove/install prints `Call failed: The name is not activatable` (desktop portal unreachable); harmless — the file operations still complete. Verify by listing `~/.local/share/applications/`, not by exit code.

## Omarchy webapp launcher (simpler default)
For plain launcher-style web apps (shared default Brave profile, no isolated data-dir) use the built-in: `omarchy webapp install "<Name>" "<url>" ""` (3rd arg empty = auto-fetch site icon → `~/.local/share/icons/hicolor/256x256/apps/<name>.png`) and `omarchy webapp remove "<Name>"` (matches exact desktop-file basename; removes .desktop + icon). Launchers Exec `omarchy-launch-webapp`, which opens the default Chromium-family browser with `--app=<url>`. Use the custom recipe below only when isolation (own profile/data-dir) is needed.

## Gotchas
- Dedicated data-dir = fresh profile: one-time in-window sign-in required; session persists after. And because it's a SEPARATE browser instance, links clicked in the app window open bare profile-less windows in that side instance (looks like "a different browser") — it can never share tabs with the main profile.
- To keep a standalone app window but route links into the already-running personal Brave as tabs: launch WITHOUT `--user-data-dir`, WITH `--profile-directory="Profile N"` — the `--app` window attaches to the running instance (the site app did this 2026-10-29). WM_CLASS then carries the profile suffix (e.g. `...-Profile_2`); update StartupWMClass to match. User must sign in once in the pinned profile if its session lived in the old data-dir.
- Omarchy webapp launchers (shared default browser) open `--app=` windows in the browser's *last-used* profile — logins appear to vanish when another profile was used last. Pin the profile in the .desktop Exec: `omarchy-launch-webapp <url> --profile-directory="Default"` (honoured on both the singleton-handoff and fresh-launch paths). Diagnose which profile holds a session by querying `<profile>/Cookies` sqlite for host_key + auth cookie names with expiry.
- `--class=` flag is ignored once Brave treats it as a WebApp — don't fight the manifest-derived WM_CLASS.
- A second launch of the same user-data-dir opens another app window (single-instance per data-dir).
- Verify window via hyprctl, not pgrep -f: Chromium's cmdline scrubbing hides the flags of child processes, though the main process keeps them.