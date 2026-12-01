# Using Style Grid

## Quick start

1. Open txt2img or img2img.
2. Click the **Style Grid** button to open the panel.
3. Pick a source in the dropdown: **All Sources** or one CSV file.
4. Search, or pick a category in the left sidebar.
5. Click a style card to apply it; click it again to remove it.

The panel works the same way in txt2img and img2img. A small badge in the header shows which tab it belongs to. img2img uses the txt2img source until you pick a source in the img2img panel.

The panel follows the light or dark theme of the WebUI, including live theme changes.

## The header

The top row of the panel holds, from left to right: the title and tab badge, the source dropdown, the search box, the **Grid / Gallery** switch, and icon buttons. Hover an icon to see its label.

| Control | What it does |
|---|---|
| Grid / Gallery | Grid shows compact text tiles. Gallery shows each style's preview image as a square tile with the name below. The choice is remembered in this browser. |
| Clear prompts and selection (eraser) | Empties the positive and negative prompts and the selection. |
| New style | Creates a style in the currently selected CSV. Disabled until a specific, writable source is selected. |
| More (⋯) | **Import / Export…** and **Backup & restore…** (see [[Style Packs and Data]]). |
| Fetch LoRA titles | Shown only in the LoRA view (see [[LoRA Cards]]). |
| Fullscreen / Exit fullscreen | Switches between the floating panel and an edge-to-edge layout. |
| Close | Closes the panel. |

The floating panel can be resized from any edge; its size and position are remembered. Presets are in the left sidebar, not in the header.

![Header icon buttons](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/top-bar-icons.png)

![Gallery view](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/gallery-view.png)

## Browsing and search

- The left sidebar filters by category; the source dropdown filters by CSV file.
- Typing in the search box filters the grid as you type. Words are matched case-insensitively and every word must match. Search looks at the style name and its description (the `Combos:` and `Conflicts:` lists in a description are ignored).
- Autocomplete shows up to 8 suggestions and respects the source filter. Use the arrow keys and Enter, or click a suggestion.
- The Favorites and Presets views also respect search and the source filter.
- In the grid, the arrow keys move between tiles and Enter or Space toggles the focused style. Nothing is focused when the panel opens: press Tab or click a tile first.

![Browse and filter](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/browse-and-filter.png)

![Search autocomplete](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/search-autocomplete.png)

Grid tiles are one line high and cut long names with an ellipsis. Hovering such a tile, or reaching it with the keyboard, shows the whole name on top of its neighbours without moving the grid. The gallery and slice-selection mode do not expand tiles.

![Long name shown on hover](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/tile-expand.png)

## Selecting styles

- Clicking a card toggles the style and adds or removes its text in the prompt.
- Selected styles appear as chips in the selection tray at the bottom. Drag chips to reorder them. The tray has its own **Clear**.
- The tray follows the prompt: if you edit, erase or paste prompt text by hand (or bring it in with Send to txt2img or pasted infotext), the chips update. A style leaves the selection when all the tags it added to the positive prompt are gone. A style from the active pack joins the selection when its whole positive and negative text is in the prompt.
- In the gallery, hovering a card shows **★** (favorite) and **⋯** (style menu). Neither one selects the card.

![Selection and the selection tray](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/apply-and-reorder.png)

### Same name in several CSV files

With **All Sources** selected, the grid shows one card per style name even if the name exists in several files. The first click on such a card opens a small source picker listing each file name (without folder or `.csv`). Pick one to apply that variant, or click outside to close it. When a specific source is selected, you only see that file's styles and the picker is not used.

### Style conflicts

If a selected style's negative prompt removes another selected style's tags, an amber **N conflicts** chip appears in the tray and the styles involved get an amber border. Click the chip to see each pair, then **Remove** either style or choose **Keep both**, which hides that pair until one of its styles leaves the selection.

## Favorites

- Right-click a card and choose **Add to favorites** / **Remove from favorites**, or use the **★** on a gallery tile.
- Favorited tiles show a small star in the top-right corner.
- Favorites are stored per name and CSV source, so the same name from two files can be favorited separately.
- **Favorites** in the left sidebar shows only favorited styles.

![Favorites view](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/favorites-view.png)

## Presets

Presets live in the left sidebar. The **Presets** view shows each saved set as a card with its styles and wildcards (styles that no longer exist are marked), an **Apply** or **Applied · Remove** button and a **⋯** menu with **Rename…** and **Delete…**. The last tile saves the current selection as a new preset.

## Style card menu

Right-click a style card to open its menu. A selected style shows a check badge on its tile.

| Item | What it does |
|---|---|
| Select / Deselect | Same as a left-click, but never opens the source picker. |
| Add to / Remove from favorites | Toggles the favorite for this style (name + source). |
| Copy prompt | Copies the style's `prompt` to the clipboard. |
| Edit… | Opens the style editor. |
| Duplicate | Duplicates the style. |
| Move to category… | Changes the style's `category` field. |
| Generate preview | Renders a thumbnail for this style. |
| Upload preview… | Sets a custom thumbnail from an image file. |
| Remove preview | Shown only when a thumbnail exists; deletes it. |
| Delete… | Removes the style from its CSV after confirmation. |

Styles from the shipped `samples/` pack are read-only and cannot be edited or deleted. LoRA cards only offer Select, Favorites and Copy prompt. A renamed style keeps its thumbnail, favorite and preset entries. Click outside the menu to close it.

![Style card menu](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/style-card-context-menu.png)

## Category menu

Right-click a category in the left sidebar (or press the ContextMenu key or Shift+F10 on it) to get **Random**, **Shuffle**, **Pick styles…** and **Generate previews…**. Escape closes the menu. The first three insert wildcards and are described on [[Wildcards]]. The LoRA entry has the same menu without **Generate previews…**. Left-clicking a category header inside the grid collapses or expands that section.

## Previews (thumbnails)

- **One style:** style menu → **Generate preview**. The WebUI renders an image and stores it in the user-data `thumbnails/` folder. A spinner on the tile (or a **Generating** overlay in the gallery) shows progress; errors appear as a toast.
- **A whole category:** category menu → **Generate previews…**. Only styles without a preview are queued. Progress appears in the category header (with **Skip** and **Cancel**) and at the bottom of the sidebar, followed by a short result summary. One batch runs at a time.
- **Custom image:** style menu → **Upload preview…**.

Previews are stored per name and source, so same-named styles in different packs keep separate previews. Grid tiles do not show the image; switch to **Gallery** to see previews.

When upgrading from builds that stored previews by name only, old previews are copied to the new name + source key automatically; the old files are never moved or deleted. A name that exists in more than one loaded pack is copied to every source when its prompt and negative prompt are identical in all of them. If the content differs between packs, or the style was renamed, generate the preview again.

![Category menu with Generate previews](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/category-context-wildcard-previews.png)

## Fullscreen

The **Fullscreen** button in the top-right corner switches between the floating panel and an edge-to-edge view with more room for the grid and sidebar. Click it again to go back.

![Fullscreen mode](https://raw.githubusercontent.com/KazeKaze93/sd-webui-style-organizer/master/docs/screenshots/fullscreen-mode.png)
