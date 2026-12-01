# Installation

## Requirements

| Host | Minimum |
|------|---------|
| AUTOMATIC1111 | 1.1.0 |
| Forge / reForge | any release |

Style Grid's host script is an ES module (`javascript/*.mjs`). AUTOMATIC1111 versions older than 1.1.0 do not load such scripts, so the extension will not start there.

## Install from URL (recommended)

1. Open **Extensions** in your WebUI.
2. Go to **Install from URL**.
3. Paste the repository URL: `https://github.com/KazeKaze93/sd-webui-style-organizer.git`
4. Install, then restart the UI.

## Manual install

Clone the repository into the host's `extensions/` folder under the name `sd-webui-style-organizer`, then restart the UI.

| Host | Extensions path |
|------|-----------------|
| Forge | `stable-diffusion-webui-forge/extensions/` |
| reForge | `stable-diffusion-webui-reForge/extensions/` (or your reForge root's `extensions/`) |
| AUTOMATIC1111 | `stable-diffusion-webui/extensions/` |

```bash
cd /path/to/<webui-root>/extensions
git clone https://github.com/KazeKaze93/sd-webui-style-organizer.git sd-webui-style-organizer
```

## After installing

- Open txt2img or img2img and click the **Style Grid** button to open the panel. See [[Using Style Grid]].
- The extension ships a small read-only demo pack in `samples/`. Your own packs go in the extension's `styles/` folder or next to the WebUI's `styles.csv`. See [[Style Packs and Data]].
- If the panel does not open, make sure the extension is enabled and do a full restart of the WebUI. See [[Troubleshooting]].

## Updating

User data (presets, favorites, thumbnails, backups) is stored under the WebUI data directory, not inside the extension folder, so it survives a reinstall. On the first launch after upgrading from an older version that kept data in `<extension>/data/`, that folder is copied once into the new location; the old folder is not deleted.
