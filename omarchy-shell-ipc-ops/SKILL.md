---
name: omarchy-shell-ipc-ops
description: Use when debugging the Omarchy shell bar or its IPC.
version: 1.0.0
author: Freedom Lab NYC
license: MIT
metadata:
  hermes:
    tags: [omarchy, quickshell, ipc, shell]
    related_skills: []
---

# Omarchy quickshell IPC & config ops

Shell = `quickshell -p /usr/share/omarchy/shell`. Drive it from any shell with:
`export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus XDG_RUNTIME_DIR=/run/user/$(id -u) OMARCHY_PATH=/usr/share/omarchy`
then `omarchy-shell <target> <method> [args]` (e.g. `shell ping`, `notifications isDnd`).

## Pitfalls
- `omarchy-refresh-shell` is DESTRUCTIVE: it resets ~/.config/omarchy/shell.json to defaults (custom bar layout lost) and restarts. To reload config after an edit, use `omarchy-restart-shell` only. If you did refresh it, the pre-reset config is auto-backed up as `shell.json.bak.<epoch>` — diff the `bar.layout` widget ids against the default to pick the right backup, restore, `omarchy-restart-shell`.
- Bar plugin enable/disable state lives in shell.json; flip live via `omarchy-shell shell setPluginEnabled <id> true|false`, then `omarchy-restart-shell` so bar bindings (e.g. `firstPartyServiceFor`) re-resolve — they are non-reactive once built.
- A missing/disabled first-party service makes bar widgets silently no-op (null-safe handlers, no error).

## Notifications triage (bell/DnD button dead)
- Bell = `plugins/bar/indicators/Dnd.qml`; needs `omarchy.notifications` service enabled. Inactive indicators only render on hover over the indicators area.
- Verify: `omarchy-shell notifications isDnd|toggleDnd|count|probe|dismissAll`. `probe` shows targetDisplay — toasts appear on the FOCUSED monitor (grim -o <name> to screenshot it).
- DnD proof: toggleDnd on → notify-send → count stays 0; off → count 1.
- If `notifications` target says "Target not found", the service plugin is disabled — that is the fix, not the widget.

## Screenshots
grim geometry format: `-g "x,y WxH"` or `-o <output-name>`; hyprctl -j piping needs jq (may be absent).
