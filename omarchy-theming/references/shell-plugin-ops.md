# Shell plugins — enable & verify

## State map
- Installed plugin folders: `~/.config/omarchy/plugins/<id>/`, each with `manifest.json` (kinds: `service`, `overlay`, `bar-widget`).
- `~/.config/omarchy/shell.json`: `plugins` = registered user plugins; `disabledPlugins` = switched off (built-ins replaced by clones land here too).
- CLI: `omarchy plugin add|list|enable|disable|clone|remove|update|validate`; `enable` takes a bar-widget placement (`--after <id>`, `--section`).

## Enable
1. `omarchy plugin list --json` → check `enabled`. If false: `omarchy plugin enable <id>`.
2. Never conclude load-state from the JSON `active` field — it reports `false` even for widgets visibly rendering on the bar. Verify empirically instead.

## Verify a plugin is live (do at least one)
- Journal: `journalctl --user | grep omarchy-shell` — quickshell logs plugin QML under the `omarchy-shell` unit; service heartbeats/DEBUG lines prove it loaded, and their first timestamp proves *when*.
- Live-service IPC: git plugins often ship an entry command (check their README); running it (e.g. `omarchy-shell lock explore`) and getting `ok`/rc=0 proves the live shell has the service loaded.
- grim screenshot round for anything that draws (needs `XDG_RUNTIME_DIR=/run/user/1000 WAYLAND_DISPLAY=wayland-1`; see bar-visibility-triage.md). Delete screenshots after viewing.

## Notes
- A plugin's BAR WIDGET needs placement separately: `omarchy bar put <id> [placement]` (`omarchy bar --help` for grammar); the shell can announce "N Widgets Available To Add" on the bar for discovered-but-unplaced widgets.
- A plugin cloned from a built-in (manifest `omarchy.clonedFrom`) disables that built-in by design — do not re-enable the original.
- A service+overlay plugin's UI only appears via its own trigger (CLI, menu entry); silent load with no journal errors is normal.
