---
name: folio-sidebar-bookmarks
category: devops
version: 1.0.0
description: Use when adding folders to the Files (Folio) sidebar.
author: Freedom Lab NYC
license: MIT
metadata:
  hermes:
    tags: [omarchy, folio, files, gtk, bookmarks]
    related_skills: [wayland-desktop-app-ops]
---

# Files (Folio) sidebar bookmarks on Omarchy

## When to Use
Use when the user asks to put a folder in the "quick access" / left-hand sidebar of Files, complains a bookmark they added is missing, or wants a folder reachable from save/open dialogs.

Omarchy's "Files" is **Folio**, not Nautilus (`xdg-mime query default inode/directory` → `folio.desktop`, binary `/usr/sbin/folio`). Nautilus/gtk-3.0 edits alone will NOT put anything in its sidebar.

## Where the sidebar list lives
`~/.config/folio/bookmarks.json` — a JSON array, one object per entry:
```json
{ "label": "MyProject", "uri": "file:///home/<you>/Projects/MyProject" }
```
- Entries render under the **PINNED** heading (below the HOME section: Documents/Downloads/Pictures/Videos, which come from XDG dirs).
- **`label` must be non-empty.** An empty `"label": ""` silently produces no visible row — the usual cause of "I added the bookmark but it doesn't show". Fix by setting the label, not by re-adding.
- Percent-encode spaces in the URI (`Startup%20Ideas`), and normalize trailing slashes when de-duping.
- Folio re-reads the file live: an already-open window shows new entries without a restart. Verify visually rather than restarting the user's window.

## Mirror for save/open dialogs
GTK file choosers use `~/.config/gtk-3.0/bookmarks`, line format `file://<uri> <label>`. Append there too so the same folders appear in other apps' dialogs (Folio also imports from it).

## Verify the result (no focus stealing)
```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u) WAYLAND_DISPLAY=wayland-1
hyprctl clients -j        # folio window: class 'folio', at/size -> grab region
grim -g "<x>,<y> <w>x<h>" $BH_AGENT_WORKSPACE/folio.png
```
`computer_use` capture fails here (agent env has no $DISPLAY) — use grim. Delete the PNG after viewing (standing rule).

## Also check
`~/.config/user-dirs.dirs` maps XDG dirs and drives what Folio's HOME section shows; those rows are not editable in bookmarks.json. Do not confuse them with PINNED bookmarks.