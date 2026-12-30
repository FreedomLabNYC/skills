# Bar not visible — triage

Omarchy's top bar is quickshell (`quickshell -n -p /usr/share/omarchy/shell`), layer namespace `omarchy-bar`. It can be ALIVE but hidden: a `bar-off` flag file at `~/.local/state/omarchy/toggles/bar-off` hides the bar (created by `omarchy-toggle-bar`; no default Hyprland keybind invokes it, so a stray flag means a menu action or command toggled it — check the flag's mtime against when the user noticed).

## Steps
1. `ls ~/.local/state/omarchy/toggles/` — if `bar-off` exists, that's the cause; check its mtime against when the user noticed.
2. Fix: run `omarchy-toggle-bar` (removes flag AND nudges the shell's IPC `omarchy.bar syncHidden` so the stuck watch re-reads; plain `rm` of the file can leave the bar off-screen because the FileView watch dies after rapid toggles — then a quickshell restart is needed).
3. Verify by geometry, not vibes: `hyprctl layers` (needs `HYPRLAND_INSTANCE_SIGNATURE=$(ls /run/user/1000/hypr | head -1)`) — a hidden bar sits at negative y (e.g. `0 -1200`); restored bar is at `0 0`.
4. Visual verify: `grim` with `XDG_RUNTIME_DIR=/run/user/1000 WAYLAND_DISPLAY=wayland-1` (`omarchy screenshot --silent` aborts; bare `omarchy screenshot` wants interactive slurp). Delete screenshots after viewing.

## Other bar-hiding causes (rule out in order)
- Real fullscreen window on active workspace (`fullscreen & 2` in `hyprctl -j clients`) fades the bar out by design.
- `bar` config in `~/.config/omarchy/shell.json` (`position`, layout) — `omarchy bar position top` to reset.
- quickshell process dead → restart session; check `ps -u $USER | grep quickshell` first.
