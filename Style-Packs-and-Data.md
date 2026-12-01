# Style Packs and Data

## Where style packs are read from

Style Grid loads every CSV it finds in these places:

1. The extension's `styles/` folder.
2. The extension's `samples/` folder (a demo pack, read-only).
3. The WebUI styles file(s), typically `<data_path>/styles.csv`.
4. Any `*.csv` in the WebUI root folder (next to `styles.csv`).

Each file becomes a source in the source dropdown. The same style name can exist in several files; Style Grid keeps them apart by file. See [[Using Style Grid]] for the source picker.

## CSV format

| Column | Required | Meaning |
|---|---|---|
| `name` | yes | Style name. Rows with an empty name are skipped. |
| `prompt` | no | Positive prompt text. |
| `negative_prompt` | no | Negative prompt text. |
| `description` | no | Free text. A `Combos:` block here produces "Works with" chips. |
| `category` | no | Explicit category. If empty, the category comes from the name. |

- Files are read as UTF-8 (a BOM is fine).
- A first row starting with `name` is treated as a header; otherwise the first row is data.
- Values are trimmed. Missing trailing columns become empty.

Example:

```csv
name,prompt,negative_prompt,description,category
FURRY_BODY_Muscular,"muscular build, detailed fur","lowres, blurry","Athletic body style. Combos: FURRY_FACE_Sharp; LIGHTING_SOFT; COLOR_*. Conflicts: avoid realistic skin.",""
FURRY_FACE_Sharp,"sharp eyes, defined muzzle","","Face detail style.","FURRY_FACE"
Painterly-Soft,"painterly strokes, soft brushwork","","Painterly look. Combos: FURRY_BODY_Muscular.",""
```

### How categories are assigned

1. A non-empty `category` column is used as written.
2. Otherwise, if the name contains `_`, the part before the first `_` in upper case (`BODY_Tanned` → `BODY`).
3. Otherwise, if the name contains `-`, the part before the first `-` as written.
4. Otherwise, the CSV file name with the first letter in upper case (or `OTHER` if that is empty).

`CATEGORY_StyleName` is the naming pattern the extension is built around.

### "Works with" chips

A `Combos:` (or `Combo:`) block in the description, ending at the first period, lists styles that go well together. Entries are separated by `;`; `+` groups several styles into one chip, and `NAME (note)` adds a comment. An entry resolves only against styles in the same CSV: an exact name gives a style chip (click to toggle it), and a known category prefix such as `CATEGORY_*` gives a category chip (click to filter). A `Conflicts:` block is plain text and is not interpreted.

### Common mistakes

- **Duplicate names in one file:** only the first is loaded, but saving updates every row with that name. Keep names unique within a file.
- **Editing a `samples/` style:** refused. Copy it into your own CSV first.
- **Importing styles whose names already exist:** those styles are skipped and listed in a toast.

The full specification is in [docs/CSV_FORMAT.md](https://github.com/KazeKaze93/sd-webui-style-organizer/blob/master/docs/CSV_FORMAT.md).

## User data

User files are stored in a `style_grid/` folder inside the WebUI data directory (`--data-dir`), typically `<WebUI>/style_grid/`. If that is not available, the extension falls back to `<extension>/data/`.

| File / folder | Contents |
|---|---|
| `presets.json` | Saved presets |
| `category_order.json` | Category order |
| `favorites.json` | Favorites (name + source) |
| `recent.json` | Written by older versions; still exported and backed up, no longer updated |
| `backups/` | Backups (folder + `.zip`) |
| `thumbnails/` | Preview images for CSV styles |
| `lora_titles.json` | Cached LoRA titles |

The browser's local storage only keeps small UI state (active source, preview cache versions).

If `presets.json` or another data file is corrupt, Style Grid refuses to overwrite it (HTTP 409). Restore it from the `.bak` file next to it, then save again.

## Backup and restore

Header → **⋯ More** → **Backup & restore…**

- **Create backup** writes a timestamped snapshot (folder and `.zip`) to `backups/` with the loaded style CSVs plus `presets.json`, `category_order.json`, `favorites.json` and `recent.json`. Files from different folders with the same name are kept apart.
- Thumbnails are included only if you tick **Include thumbnails (large)**.
- **Restore** applies a listed snapshot. It first makes an automatic safety backup of the current state.

## Import and export

Header → **⋯ More** → **Import / Export…**

Export writes styles, presets, favorites and recent entries to a JSON file. On import, styles are written to a new CSV; styles whose names already exist are skipped and listed in a toast, and presets are merged.
