# Troubleshooting

| Problem | What to check |
|---|---|
| Panel does not open | The extension is enabled, then do a full restart of the WebUI. On AUTOMATIC1111, the version must be 1.1.0 or newer (see [[Installation]]). |
| Styles are missing | The CSV location, encoding and header (see [[Style Packs and Data]]). |
| Source picker does not appear | The source dropdown must be on **All Sources**, and the style name must exist in more than one CSV. |
| Order looks wrong | Check the active source; category order is saved and differs between All Sources and a single source. |
| Thumbnails do not appear | Check whether generation or upload finished, and that the user-data `thumbnails/` folder is writable. Generation runs as a background job, so wait for it to complete. LoRA cards only show preview files that exist next to the model. |
| **LoRA** missing in the sidebar | No LoRAs were found. Check the WebUI LoRA folder or `config/lora_roots.json`, then reopen the panel so it rescans (see [[LoRA Cards]]). |
| LoRA titles still show file names after fetching | Wait for the fetch to finish (toast), then reopen the panel. HTTP 429 means a rate limit: try again later; failed entries are retried on the next run. |
| Some styles were skipped on import | The toast lists names that already exist. Rename them in the export file, or rename or delete the existing styles, then import again. |
| Cannot edit or delete a sample style | Expected: CSVs under `samples/` are read-only. Copy the style into your own CSV first. |
| Preset save blocked / HTTP 409 | `presets.json` (or another data file) is corrupt. Restore it from the `.bak` file next to it. Style Grid will not overwrite broken JSON. |
| `/style_grid/ui` returns HTTP 401 | Expected with `--gradio-auth` until you log in to the WebUI. |
| Previews made before 5.5.0 for a name shared by several packs look wrong | Older versions could save such a preview under the wrong pack. Generate the preview again. |

## Remote access

When the WebUI runs with `--listen` or `--share`, write actions in Style Grid need a per-session token that the panel handles itself. With `--gradio-auth`, the panel and write actions also require the WebUI login. If the WebUI is reachable from beyond your own machine, use `--gradio-auth`.

## Still stuck

Search or open an issue: https://github.com/KazeKaze93/sd-webui-style-organizer/issues
