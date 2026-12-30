---
name: desktop-activity-forensics
description: Use to trace who or what opened a window on the desktop.
version: 1.0.0
author: Freedom Lab NYC
license: MIT
metadata:
  hermes:
    tags: [forensics, desktop, hyprland, omarchy, cron, debugging]
    related_skills: [wayland-desktop-app-ops]
---

# Desktop activity forensics (Omarchy / Hyprland)

## When to Use
The user reports something appeared on their desktop they didn't open (a game, emulator, browser window), asks what/who launched a window and when, or an agent/cron run needs attribution for GUI side effects. Also for "is anything still open?" verification after such an incident.

Answer "what opened X?" or "who did that on my screen?" by chaining cheap state checks into time-bounded log forensics, then attributing to a Hermes agent session or cron job. End by fixing the source, not just reporting.

## Procedure

1. **Confirm current state first** — the app may already have self-exited (agent smoke-tests do). `pgrep -af -i "<name|candidates>"` plus `ps -eo pid,etimes,cmd --sort=etimes | head` (recent exetimes hint at short-lived launches).

2. **List live windows from the agent shell** — the agent shell has no `HYPRLAND_INSTANCE_SIGNATURE`; discover it:
   ```bash
   export XDG_RUNTIME_DIR=/run/user/$(id -u)
   HIS=$(ls /run/user/$(id -u)/hypr | head -1)
   HYPRLAND_INSTANCE_SIGNATURE=$HIS hyprctl clients -j
   ```
   `clients -j` returns a JSON *array of [key, value] pair-lists*, not `{"clients": [...]}` — parse each entry with `dict(c)`, or you get `TypeError: list indices must be integers`.

3. **Time-bound the event** — the screen-lock daemon `owed` logs fullscreen transitions with exact timestamps:
   `journalctl --user --since "HH:MM" --until "HH:MM" --no-pager -g "owed.*policy"` → `reason=fullscreen` marks window start/stop. Same journal window reveals app scopes started (`Started app-Hyprland-<name>-…scope`, `org.chromium.Chromium`, `gtk-launch`) — grep for `scope|Started`.
   **Filter your own noise:** journalctl also logs every agent `systemd-run`/hermes-snap command line (they contain your grep patterns). Exclude `systemd-run|hermes` lines or the output drowns.

4. **Hyprland debug log** — `$XDG_RUNTIME_DIR/hypr/$HIS/hyprland.log` has libinput device events (`New device … Steam Controller` = gamepad traffic), DRM errors, GPU/backend chatter. Window create/map events are usually NOT logged unless debug logging is on — don't conclude absence means absence.

5. **Attribute to an agent session** — each Hermes profile logs only its own activity:
   ```bash
   grep -aE "^<date> <HH>:0" ~/.hermes/logs/agent.log ~/.hermes/profiles/*/logs/agent.log \
     | grep -aE "tool |Tool " | cut -c1-200
   ```
   Session ids `local-<sha>` with the cron profile pinpoint the culprit session; then hydrate it via session_search (discover mode with the topic terms) — cron sessions surface with their full tool-call arguments, which is how you see the exact launch command. Cross-check the job definition in `~/.hermes/profiles/<p>/cron/jobs.json` (the `prompt` field) and the skills it loads — a launch instruction may live in either.

6. **Browser traces** — visible Brave/Chromium profile history is a sqlite file; copy it first (live DB is locked). Schema: join `urls`–`visits` on `visits.url = urls.id` (older builds used `url_id` — catch OperationalError and retry the other join); `visit_time` is microseconds since 1601-01-01 UTC. **Stale visible history ≠ no agent browsing:** automated sessions use headless/CDP profiles — check `~/.config/chromium-headless` mtime and `browser.session_lifecycle`/`browser.supervisor` lines in agent.log instead.

7. **Fix at source and verify round-trip** — if a cron prompt or skill prescribes the offending action (e.g. a GUI "smoke test" that opens the app), edit that artifact: cron via `hermes -p <profile> cron edit <id> --prompt "$(cat file)"`, other-profile skills by patching their SKILL.md on disk. Read the prompt back and assert both the new rule present and the old instruction gone. Keep allowed side-effects explicit (stopping a process is fine; opening windows is not).

## Standing policy

- No agent/cron run ever opens games or emulator/game windows on the user's desktop — launching is the user-only. When forensics attributes such a window to an agent, the deliverable is the source fix (step 7), not just an explanation. Verified-clean state (`pgrep` empty) plus the fix is the minimum report.
