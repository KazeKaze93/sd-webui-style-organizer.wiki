# Wildcards

Style Grid has its own wildcard tokens that pick a style from a category at generation time. They are built into the extension; no other wildcard extension is needed.

| Token | Kind |
|---|---|
| `{sg:<category>}` | **Random**: one random style from the category, repeats are possible. |
| `{sgd:<category>}` | **Shuffle**: goes through the category without repeats across batches. |
| `{sg:<category>:<spec>}` / `{sgd:<category>:<spec>}` | The same, limited to a **slice** of the category. |

The prefix is case-insensitive (`{SG:…}` works), and so is the category name (`ACCESSORY` and `accessory` both match).

## Inserting tokens

Right-click a category in the left sidebar:

- **Random** inserts `{sg:<category>}` into the positive prompt.
- **Shuffle** inserts `{sgd:<category>}`.
- **Pick styles…** opens slice-selection mode: tick styles with checkboxes, choose Random or Shuffle in the mode bar (Random by default; switching keeps the ticked styles), then **Add wildcard**. Search and the source filter keep working; **Select all** covers only the visible styles. **Cancel** discards the selection.

You can also type or paste tokens by hand. The menu only inserts the same formats.

![Slice-selection mode](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/slice-selection-mode.png)

## Slice syntax

The spec is a comma-separated list of style-name suffixes, written without the category prefix:

- `{sg:body:Tanned,Shortstack}` picks from those two styles (not `BODY_Tanned`).
- A leading `-` excludes: `{sg:body:-Tanned}` is the whole category minus that style.
- A trailing `*` is a prefix match: `{sg:body:Male_*}`.

Includes are combined first, then excludes are removed. If none of the listed names exist, the token falls back to the whole category. The panel writes whichever form is shortest, so picking almost a whole category often produces a short exclude token.

## How a token resolves

- Tokens are expanded when you generate, before the rest of the prompt is processed.
- A token in the positive prompt is replaced by the picked style's `prompt`; a token in the negative prompt by its `negative_prompt`.
- A token in the positive prompt also adds the picked style's `negative_prompt` to that image's negative, after your own negative text. Duplicates are merged, and a negative tag that also appears in the expanded positive is dropped.
- A token in the negative prompt that also appears in the positive reuses the positive pick.
- The pick follows the seed: a fixed seed repeats the same picks, seed -1 gives new ones.
- Images inside one batch share the same pick.
- If a specific CSV is selected in the source filter, only styles from that file are used; with **All Sources**, the merged pool is used.
- An empty field resolves to an empty string.
- Nested tokens resolve in up to 3 passes. Unknown categories and leftovers are removed from the final prompt, with a warning in the console.
- The infotext records the picks as `Style Grid styles: "NAME (file.csv), …"`.

## Shuffle details

`{sgd:…}` uses every style in its pool once before any comes back, moving one position per batch (batch count), not per image.

- To get a different style on every image, set batch size 1 and raise batch count.
- A fixed seed repeats the same order; seed -1 gives a new order on every run.
- Repeating the same shuffle token in one prompt draws a different style for each occurrence.
- The same shuffle token in the positive and negative prompts resolves to the same style for a given image.
- Styles with identical prompt and negative prompt in different packs count once.
- Random and shuffle tokens in the same prompt do not affect each other.
- Presets save shuffle chips. Older versions of the extension load them as random wildcards.

## Hires fix

The built-in hires pass reuses the first-pass pick and negative. The post-process button re-reads the prompt field unless the expanded prompt of the selected image is available, so a token may then resolve to a different style.

## Chips

Each active token shows as a chip in the selection tray. Slice chips show how many styles the token can resolve to, with the names in a tooltip; a slice of one style shows that style's name. Shuffle chips have their own icon. Wildcard chips can be reordered, removed and saved in presets like style chips.

![Wildcard chips](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/wildcard-slice-chips.png)

## Other wildcard extensions

Extensions such as stable-diffusion-webui-wildcards or Dynamic Prompts use different syntax, typically `__name__`. Style Grid only reads `{sg:…}` and `{sgd:…}`, so the two do not interfere.
