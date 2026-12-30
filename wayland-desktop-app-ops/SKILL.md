---
name: wayland-desktop-app-ops
category: devops
version: 1.0.0
description: Install/launch GUI apps from the agent shell on Hyprland.
author: Freedom Lab NYC
license: MIT
metadata:
  hermes:
    tags: [wayland, hyprland, desktop, appimage, gui]
    related_skills: [brave-site-standalone-app]
---

# Wayland/Hyprland desktop GUI app ops (agent shell)

## When to Use
Any GUI desktop app (Qt/GTK/AppImage/flatpak bundle; Electron-specific quirks live elsewhere) that must be installed or launched on an Omarchy box from a terminal/agent context, any app dying instantly with a wl_display/Qt platform error, and any install needing sudo the agent cannot supply.

Class: installing and launching native desktop GUI apps (Qt/GTK/AppImage) for the user on the Omarchy Hyprland box from a terminal/agent context, and getting their windows on screen.

## The agent shell is NOT in the graphical session — export the session env before launching
Symptom: app aborts instantly with `Failed to create wl_display (No such file or directory)` + `Could not load the Qt platform plugin "wayland"` (core dump). That is NOT a broken app — never reinstall or debug the app for it. Fix by discovering the live session socket and exporting it in the SAME command that launches the app:
```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)
export WAYLAND_DISPLAY=$(ls "$XDG_RUNTIME_DIR" | grep -m1 -E '^wayland-[0-9]+$')
export HYPRLAND_INSTANCE_SIGNATURE=$(ls "$XDG_RUNTIME_DIR/hypr" | grep -m1 -v '\.sock')
~/Applications/<App>/<binary>
```
Launch via terminal(background=true) — foreground commands reject `setsid`/`nohup`/trailing `&` wrappers, and a GUI app that stays alive would time out foreground anyway. When the app must OUTLIVE the chat session — relaunching the user's own app after a config change, restarting a tray app — hand it to the session manager instead of the agent's process tree:
```bash
systemd-run --user --unit=<app>-manual --collect \
  --setenv=DISPLAY=:0 --setenv=XDG_RUNTIME_DIR=/run/user/$(id -u) \
  --setenv=WAYLAND_DISPLAY=wayland-1 \
  --setenv=DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus \
  <binary> <flags>
```
It survives session end, and its stdout lands in `journalctl --user -u <app>-manual` — that log is where you read back whether the app accepted the config it just loaded. The XWayland display is usually `:0` (sockets under /tmp/.X11-unix).

If the socket-discovery subshell comes back EMPTY (symptom: foot exits 230 with `failed to connect to wayland; no compositor running?`), do not re-debug the app — `ls /run/user/$(id -u)` directly and hardcode what you find (`export XDG_RUNTIME_DIR=/run/user/$(id -u) WAYLAND_DISPLAY=wayland-1`). Discovery failing is a shell/snapshot artefact, not an absent session.

## Verify the window actually mapped — process existence lies
AppImage/binaries fork spawner processes, so a live PID does not prove a visible window. Check:
```bash
hyprctl clients | grep -i -A3 <app-name>   # requires mapped: 1, visible: 1
```
The WM_CLASS printed here (e.g. `org.telegram.desktop.<hash>`) is what the `.desktop` entry's `StartupWMClass` should match.

`hyprctl clients -j` is the authoritative window probe and it lists XWayland windows too — an Electron app started with `--ozone-platform=x11` appears under its own class (e.g. `teams-for-linux`) with `mapped`/`hidden`/`at`/`size`. No entry means the window is genuinely hidden (tray/minimised), and re-running the binary is what brings it back, not a hunt through the tray. Treat a desktop-automation driver that reports 0 windows as a targeting problem in the driver's own env (it needs `$DISPLAY`/`$WAYLAND_DISPLAY` in ITS process env) — confirm with `hyprctl clients -j` before concluding anything about the window.

## Hyprland dispatch on Omarchy is LUA — verify window state BEFORE dispatching anything
Omarchy's Lua config wraps every dispatch argument as `return hl.dispatch(<raw string>)`, so legacy keyword syntax fails through BOTH `dispatch` and `dispatch2`, comma-separated forms included — typical errors: `')' expected near '0x...'`, `<name> expected`, `hl.dispatch: expected a dispatcher (e.g. hl.dsp.window.close())`. The error text names the expected Lua form (`hl.dsp.*`). Do not spend retry cycles on dispatch syntax when the real question is placement: read where the window ACTUALLY is first (`hyprctl clients -j`, per-client `workspace.name`) — workspace/tiling rules frequently already parked it where the user wanted, and a dispatch error alongside an already-correct workspace means success, not failure. Never report 'the move failed' from the dispatch error alone; verify the post-state.
When a dispatch IS genuinely needed, pass a real Lua expression — dispatchers take an options TABLE and their side effect runs while the value is computed (a trailing `expected a dispatcher` complaint can be ignored if verification shows it worked). Verified working, move a window by class to a workspace:
`hyprctl dispatch '(function() local w for _,x in ipairs(hl.get_windows()) do if (x.class or ""):find("AppClass") then w=x break end end return hl.dsp.window.move({window=w, workspace=5}) end)()'`
Pitfalls: wrong option keys print `ok` but silently no-op — always re-check with `hyprctl clients -j`; `HL.Window` proxies fail `pairs()` and aren't enumerable; introspect valid namespaces via `hyprctl dispatch 'error((function() local t={} for k in pairs(hl.dsp) do t[#t+1]=k end return table.concat(t,",") end)())'` (top-levels: window, workspace, focus, exec_cmd, exec_raw…). A second verified (simpler) form — focus by class then move, results smuggled through the error channel: `hyprctl dispatch 'error((function() hl.dsp.focus({class="App"}) hl.dsp.workspace.move({id=5}) end)())'` prints `moved-ok`; wrap each call in `pcall` when trying unknown option shapes (`workspace.move` takes `{id=N}`; `window.move` takes `{window=…, workspace=…}`). Known subtables: `workspace.{change_id,toggle_special,move,rename,swap_monitors}`, `window.{close,kill,move,set_prop,center,pin,float,fullscreen,…}`. If shell quoting mangles the expression, send raw `dispatch <expr>` lines over AF_UNIX to `$XDG_RUNTIME_DIR/hypr/<sig>/.socket.sock` from Python. `keyword` writes are rejected under lua-dispatch ('Use eval') — window-rule changes go through config, not runtime keyword.

## "Show me" a folder/file: open a mapped file-manager window, not a screenshot
When asked to show the user a directory or its results, launch the file manager with the session env (`export XDG_RUNTIME_DIR WAYLAND_DISPLAY HYPRLAND_INSTANCE_SIGNATURE; nautilus ~/some/dir`, background=true) and verify its window mapped via `hyprctl clients`. A mapped window is the proof of "shown". Avoid grim screenshots for this — capture approvals can stall the turn, and the user repositions windows himself anyway.

## Repository-first installation and password handoff
1. Identify the actual application before installing. For a redirect to a distribution change, inspect the destination and its diff for the package and upstream project; install the requested app, not the entire migration. Do not remove an older utility merely because the upstream migration does.
2. Check `command -v <binary>`, `pacman -Q <package>`, and `pacman -Si <package>`. Prefer a package available in the configured repositories over an AUR build or a parallel unmanaged installation.
3. If `sudo -n true` requires a password, preserve the package-managed route by opening a visible terminal after discovering/exporting the graphical session environment:
   ```bash
   foot -a app-install -T 'Install application' bash -lc 'sudo pacman -S --needed <package>; result=$?; printf "\nPress Enter to close.\n"; read -r; exit "$result"'
   ```
   Run this with `terminal(background=true)`. Leave package confirmation interactive; the user types the sudo password directly into the terminal. Verify the handoff using `hyprctl clients -j`: the matching class must have `mapped: true` and `hidden: false`.
4. Verify installation independently with `pacman -Q <package>` after the handoff. A terminal-wrapper exit code or SIGHUP does not establish package failure: closing its window can terminate the shell after pacman already succeeded. Check package state before retrying or reporting failure.
5. Launch the installed app separately with the graphical session environment and verify its own mapped window. Keep installation success distinct from launch success; neither a mapped installer window nor a package database entry proves the application opened.
6. When the install source is a CI/workflow URL (a GitHub Actions run or artifact page), it is NOT a public download: artifact zips require a logged-in GitHub session (the API returns 401 even on public repos, and the agent-spawned browser copy lacks the user's profile cookies — the local profile is locked while the user's browser runs). Before handing anything to the user to log in, list the repo's public releases — `curl -s https://api.github.com/repos/<owner>/<repo>/releases?per_page=5` — CI-built binaries are frequently published as release assets (AppImage/tar.gz/zip) downloadable with plain curl. Pick the newest release whose assets cover the platform; state the commit gap to the linked run honestly.

## Installing a .flatpak bundle
1. `file` labels flatpak bundles as plain `data` — confirm instead with `head -c 200 bundle.flatpak | strings`: a genuine bundle shows the `flatpak` magic, a `refs/app/<app-id>/...` line, and a `[Application]` metadata block with `name=`/`runtime=`.
2. Install the flatpak engine via the repository route above (pacman handoff); Omarchy ships the flathub system remote already (`flatpak remotes`).
3. A plain `flatpak install <bundle>` dies with `Flatpak system operation ConfigureRemote not allowed for user` — that is the unprivileged user hitting the system helper, not a broken bundle. Install per-user: `flatpak install -y --user --noninteractive <bundle>` (pulls the runtime from flathub automatically; no sudo needed).
4. Launch `flatpak run <app-id>` via background=true with the session env exported (XDG_RUNTIME_DIR, WAYLAND_DISPLAY, DBUS_SESSION_BUS_ADDRESS, HYPRLAND_INSTANCE_SIGNATURE). Verify with `hyprctl clients -j` — the WM_CLASS is the full app id (e.g. `ai.storyteller.artcraft-launcher`). The bundle auto-registers its menu .desktop entry; no manual entry needed.

## Rootless install pattern (when a user-local install is wanted)
Use the vendor's official AppImage/tarball when the user prefers no system installation or the repository route is unsuitable. A sudo password prompt alone is not a reason to switch installation methods:
1. Download to scratch: `curl -sL -o app.tar.xz <vendor link>`; `file` it before extracting (links often mislabel gzip/xz).
2. When the vendor ships both an AppImage and a tarball, prefer the AppImage — it bundles every shared library while the tarball typically needs system Qt/GTK add-ons the host may lack (an `error while loading shared libraries: libQt6*.so` from the tarball binary means exactly this). If the host has no libfuse2, never execute an `.AppImage` directly: run `./app.AppImage --appimage-extract` once, move `squashfs-root` to `~/Applications/<App>/`, and use its `AppRun` as the binary (`--appimage-extract-and-run` also works but re-extracts on every launch). Otherwise extract the app dir into `~/Applications/<App>/`; chmod +x is usually already set.
3. Expose a CLI name as a wrapper script `~/.local/bin/<cmd>` — `cd <appdir> && exec ./AppRun "$@"` — not a bare symlink: AppRun resolves resources relative to its own directory, so pin the cwd.
4. Write `~/.local/share/applications/<app>.desktop` with `Exec=<abs path> %U`, `Type=Application`, `Terminal=false`, `StartupWMClass=<hyprctl class>` for menu launchers. Do NOT install the `.desktop` bundled inside the app as-is — its `Exec=` usually names a PATH-only binary and its `StartupWMClass` case can differ from what `hyprctl clients` reports (case-sensitive match). Rewrite BOTH Exec and TryExec to the absolute path — launchers pre-check TryExec and silently refuse to start the entry when it resolves to nothing, so a leftover placeholder looks exactly like "clicking the app does nothing"; `desktop-file-validate` passes even when the path doesn't exist on disk, so grep the rendered Exec/TryExec/Icon lines yourself. Copy StartupWMClass verbatim from the live hyprctl output, and copy the bundled PNG icon into `~/.local/share/icons/` referenced by absolute path; run `update-desktop-database ~/.local/share/applications` after. Prove the entry end-to-end with `gtk-launch <basename-without-.desktop>` run via background=true — it blocks until the app exits, and a foreground `timeout ... | tail` hangs past its kill because the app's children keep the pipe open; the app survives the wrapper's death, so confirm the window mapped via `hyprctl clients` instead. If the user launches by double-clicking data files, check the entry's MimeType actually lists the extension of the files they use (vendor entries lag behind new container formats) and add the missing ones.
5. Offer the user the pacman-managed alternative (`sudo pacman -S <pkg>`) as a one-liner — they run it themselves if they want auto-updates; user data carries over untouched. Do NOT uninstall the AppImage when they take it unless asked.

## Capture the live screen from the agent shell (verify what the bar/desktop actually draws)
`computer_use` captures fail here (agent env has no $DISPLAY/$WAYLAND_DISPLAY) — that is the env, not a broken tool; do not conclude screenshots are impossible. Use grim against the discovered session socket, then magnify small UI text before viewing (1x bar text is illegible to vision). Prefer grim over the `omarchy screenshot`/`omarchy capture` wrappers — they fail with jq parse errors from the agent shell; grim needs only `XDG_RUNTIME_DIR` + `WAYLAND_DISPLAY` (no HYPRLAND_INSTANCE_SIGNATURE):
```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)
export WAYLAND_DISPLAY=$(ls "$XDG_RUNTIME_DIR" | grep -m1 -E '^wayland-[0-9]+$')
grim -g "0,0 2560x50" bar.png                       # region grab (top bar strip)
magick bar.png -crop 1280x50+1280+0 +repage -resize 300% bar_right.png
```
View the crop, then delete the PNGs (standing rule: screenshots deleted after viewing; scratch dir also self-prunes in 24h). Use this whenever a claim about what the user "should see" must be verified without disturbing their windows.

## Launching an interactive TUI for the user to sign into (login handoff)
For a CLI/TUI login the user must complete themselves (e.g. a coding CLI's sign-in), launch it in a visible terminal window and hand off — never drive the login from the agent shell:
```bash
foot -a <app>-login -e <cli>     # background=true; the -a sets a findable WM_CLASS
```
Then verify the window really mapped (`hyprctl clients` → `mapped: 1 visible: 1`, class `<app>-login`) and read its state back from the session's own files rather than from the window text. Where the credential lands is the whole point: check BOTH the legacy per-tool dir and any newer XDG path before reporting "logged in" — a login can succeed into a path the consumer does not read.

## Login/sign-in flows
Launch the window, then hand off: phone numbers, auth codes, passwords, and 2FA belong to the user's side of the screen. State the exact steps (where the code lands — usually the existing mobile app, SMS only as fallback) and stop; never guess credentials or type them from chat.
When the user pushes back on the TOOL rather than the login ("I don't want to use X"), separate the two out loud: a credential mint is one-time and does not commit them to adopting that tool. If the tool has a token-export subcommand, prefer it over a full login when the goal is only to feed another agent.

## Support files
- `references/telegram-desktop-appimage.md` — verified end-to-end install+launch recipe for Telegram Desktop (official CDN link, layout, desktop entry, login handoff script).
