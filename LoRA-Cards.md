# LoRA Cards

Style Grid can show installed LoRAs as cards, so you can search, favorite and apply them like CSV styles. They appear in a separate **LoRA** view in the left sidebar, shown when at least one LoRA was found. LoRAs are not listed in the source dropdown or in normal categories.

![LoRA view](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/lora-view.png)

## Where LoRAs are found

Style Grid detects the WebUI's LoRA folders automatically (the `Lora` folder under the models path, plus the folders set by the `lora_dir` and `lyco_dir` command-line options), on a best-effort basis. To add more folders, copy `config/lora_roots.json.example` to `config/lora_roots.json` in the extension folder and list the paths:

```json
{
  "roots": [
    "D:/stable-diffusion-webui-forge/models/Lora",
    "E:/SD/SharedLoraLibrary"
  ],
  "max_depth": null
}
```

Folders are scanned fully recursively unless `max_depth` is set. The auto-detected folder is always included as well, and folders reached through junctions or symlinks are scanned only once. `config/lora_roots.json` is not tracked by git.

Cards are grouped by sub-folder. Reloading the panel rescans the folders when needed.

## What a card does

Applying a card inserts `<lora:name:weight>` plus activation text, if any. Data comes from the sibling `<name>.json` metadata file next to the model (as written by the WebUI's extra-networks editor): preferred weight, activation and negative text, description or notes, and `modelId`.

## Previews

LoRA cards only show preview images that already sit next to the model file (`*.preview.*` first, otherwise an image with the same name). Style Grid never generates previews for LoRAs.

## Read-only

LoRA cards cannot be edited, duplicated, moved or deleted, and they have no preview generation or upload. Select, Favorites and Copy prompt work.

## Fetch LoRA titles

In the LoRA view the header shows a **Fetch LoRA titles** button. It is manual and opt-in: for each LoRA whose `.json` metadata contains a `modelId`, it requests the model's title from the public model page API, one request at a time with throttling, and caches the results in `lora_titles.json` in the user-data folder. Fetched titles replace file names on the cards.

When the run finishes (a toast reports it), reopen the panel to see the new titles. If the server answers with a rate-limit error (HTTP 429), try again later; failed entries are retried on the next run.

![Fetch LoRA titles button](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/lora-fetch-titles.png)
