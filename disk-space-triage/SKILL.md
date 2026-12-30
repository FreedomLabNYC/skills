---
name: disk-space-triage
description: "Use to free disk space: triage, clear caches, gate deletes."
version: 1.0.0
author: Freedom Lab NYC
license: MIT
metadata:
  hermes:
    tags: [disk, cleanup, omarchy, caches]
    related_skills: []
---

# Disk Space Triage

## When to Use
The user asks to free disk space, a partition crosses ~80% full, or a write/download fails for lack of room. Not for organizing the Downloads/inbox folder.

Free space on the Omarchy host without touching anything the user values. All deletes go through explicit consent first — never auto-wipe, even caches.

## Procedure
1. `df -h` (skip pseudo-fs) to find the real partition and headline free %.
2. `du -xh --max-depth=1` on `/`, `~`, `/var`; recurse only into the top consumers. Surprise mass usually hides in `~/.local/share` (Steam lives there) and `~/.cache`; check `/var/lib` (ollama, libvirt) and `/root` (sudo-created installs).
3. Classify every finding into two lists BEFORE touching anything:
   - **Safe** — regenerable or stale: app caches, tool download caches, shader caches, agent checkpoints, old restore snapshots.
   - **User decision** — installed games, model weights, VM disks, the vault.
4. Present both lists with per-item sizes and ask which set to clear. Define "safe" per item explicitly (what gets deleted, what the cost is, e.g. "re-downloads on next install", "rebuilds in-game first minutes") — the user will ask what the label means; pre-empt it.
5. Pre-delete gates:
   - `pgrep` the owning app first. Never pull a live browser's cache dir out from under it — skip it and hand the user a one-liner to run after closing the app.
   - Steam shadercache is wipeable with the Steam client running only if no game is playing: `pgrep -af 'pressure|proton|games/'` shows runtime-container noise; a real game appears as a game/proton executable.
   - List any unfamiliar root-owned path before deleting (sudo ls) and confirm it's separate from the user-side counterpart (e.g. `/root/.platformio` vs `~/.platformio` are independent installs).
6. Prefer native cleaners over raw rm: `mise cache clean` (keeps installed tools, drops downloads), `uv cache clean`, `ollama rm <model>` for weights.
7. Checkpoint prune keeps recent rollback: `find ~/.hermes/checkpoints -mindepth 1 -maxdepth 1 -mtime +3 -exec rm -rf {} +`.
8. Verify: df before/after plus `du -sh` spot-check that targets emptied. Report GB freed, new free %, and the remaining big levers (games, models) without touching them.

## Typical consumers
- `~/.local/share/Steam/steamapps` — installed games, often 100+ GB (user decision); `shadercache/` ~10 GB (safe, rebuilds per game launch).
- `/var/lib/ollama` — model weights; check `ollama list` MODIFIED column for stale models.
- `~/.cache/mise` — compressed downloads of every tool version ever installed (safe).
- `/var/lib/libvirt` — VM disks; needed, never propose deleting.
- `~/.hermes.before-restore` — stale pre-restore snapshot; safe once the restore has settled.
- `/root/.platformio` — PlatformIO from a sudo'd build; separate from the user install.

## Pitfalls
- `~/.cache/ms-playwright` holds installed browser binaries that OpenClaw depends on — not a disposable cache; keep it.
- pacman cache and journald are usual suspects but often tiny here — measure with du before proposing `pacman -Sc` / journal vacuum.
