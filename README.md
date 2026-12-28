# Endless Sky Compat Maker (web)

Makes an Endless Sky plugin that stocks certain mods' shops with outfits and ships from the base game and your other plugins. It runs in your browser. Your files are not uploaded and your existing plugins are not changed.

## What gets stocked

| Plugin (matched by name) | Where items are added |
|---|---|
| Ruin the Fun | Its own "All ..." outfitters and shipyards, or all its real shops if it has none |
| World Forge | The planet `Forge` (you can change this) |
| Omnis | The planet `Everything` (you can change this) |

You need at least one of these installed. Items a shop or planet already sells are skipped. Ship variants are only added if they use a different sprite, unless you tick the box to include them all.

## How to use it

1. Open the page.
2. Choose your **plugins folder**. On Windows this is usually `%APPDATA%\endless-sky\plugins`.
3. Optionally choose the game's **data folder** to include base game items. For Steam this is usually `C:\Program Files (x86)\Steam\steamapps\common\Endless Sky\data`.
4. Press **Preview** to check the counts.
5. Press **Download compat plugin**.
6. If you already have a `Shop Compat (generated)` folder, delete it. Then unzip the download into your plugins folder.
7. Start the game and check that the plugin is enabled.

Your browser may say it is "uploading" the folder. The files are only read on your computer.

Only one plugins folder can be picked. If your mods are split between the game folder and `%APPDATA%`, put them in one place first.

## What's in the download

- `data/<plugin name>/full-list.txt`: the shop additions
- `data/inventory.txt`: every outfit, ship and attribute found
- `data/special_attributes.txt` and `special_attributes_detail.txt`: non-standard outfit attributes

To undo everything, delete the `Shop Compat (generated)` folder.

## Hosting on GitHub Pages

1. Upload `index.html` and `README.md` to the top level of a repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. The page appears at `https://YOUR-NAME.github.io/REPO-NAME/`.

The page loads [JSZip](https://stuk.github.io/jszip/) from cdnjs, so it needs an internet connection.
