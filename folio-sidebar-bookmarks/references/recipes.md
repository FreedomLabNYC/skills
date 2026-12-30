# Recipes

## Add (or fix) a pinned folder, idempotent
```python
import json, os, urllib.parse
p = os.path.expanduser("~/.config/folio/bookmarks.json")
data = json.load(open(p))
u = lambda path: "file://" + urllib.parse.quote(path)
label, path = "MyProject", os.path.expanduser("~/Projects/MyProject")
for e in data:                       # repair empty/blank labels in place
    if e["uri"].rstrip("/") == u(path).rstrip("/"):
        e["uri"], e["label"] = u(path), label
if not any(e["uri"].rstrip("/") == u(path).rstrip("/") for e in data):
    i = next((j for j, e in enumerate(data) if e["label"] == "Projects"), 0) + 1
    data.insert(i, {"label": label, "uri": u(path)})
open(p, "w").write(json.dumps(data, indent=4) + "\n")
```
Then append `file://<uri> <label>` to `~/.config/gtk-3.0/bookmarks` if that URI is not already listed there.

## Examples of pinned folders
Fill in your own layout, e.g.
- Projects -> ~/Projects
- Website  -> ~/Projects/Website

