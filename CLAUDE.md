# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static, client-side cheatsheet for the game *Against the Storm*, published at https://frankruis.github.io/ats_cheatsheet/. It has no server, build step, linter or tests. It must keep working when `index.html` is opened directly from disk.

All app code is one `<script type="text/babel">` block in `index.html`. React 17 (production build), Babel standalone, `react-beautiful-dnd` and Font Awesome (CSS only) come from CDNs.

After a data update, set `DATA_VERSION` and `DATA_UPDATED` in `index.html` (and the static fallback text and README). `VersionStatus` compares `DATA_VERSION` with release titles in Steam's news feed, fetched by JSONP, and warns visitors when the game is newer.

## Running

Open `index.html`, or serve the folder with `python -m http.server`. Verify changes by hand in the browser.

## Data

`js/goods.json` and `js/buildings.json` are committed files that the page loads with `<script src>`. Despite the extension they are JavaScript, each assigning a JSON string to a global (`goods_data`, `buildings_data`). After changing either one, bump its `?v=` query string in `index.html` (likewise for `css/style.css`).

The Python scripts in `src/` use relative paths, so run them from inside `src/`. They need `pandas`, `numpy`, `requests` and `tqdm` (there is no requirements file).

| Script | Input | Output |
|---|---|---|
| `get_recipes.py` | `data/Goods.csv`, `data/Workshops.json` | `js/goods.json` |
| `buildings.py` | the building `data/*.json` files | `js/buildings.json` |
| `download_images.py` | `iconName` column of `data/Goods.csv` or `Perks.csv` | `img/goods/` or `img/perks/` |

Make data changes in `data/` and regenerate; do not edit the files in `js/` by hand. `proficiencyTags` and `comfortTags` (worker bonuses) were added by hand to the building sources, so replacing those files with fresh wiki exports may drop them.

`get_recipes.py` builds `ingredient_sets` through `set()`, so group order (and therefore highlight colors) can change between runs, even for unchanged goods.

Source data comes from the [official wiki](https://hoodedhorse.com/wiki/Against_the_Storm): CSV templates and JSON from the `Module` namespace. Some CSVs are outdated compared with the JSON, and the wiki lags behind the game. The installed game is the authoritative source: its definitions are Unity ScriptableObjects in `Against the Storm_Data/sharedassets0.assets`, readable with `UnityPy` plus `TypeTreeGeneratorAPI` (loading the DLLs from `Managed/`). It uses internal names, e.g. `Cloth` for Tailoring and `Bloodthirst` for Brawling.

The site covers normal play, so World Event buildings (Field Engineering Station, Flame Altar) are deliberately left out. Feast Hall is the exception: it is unlocked through a World Event but stays usable in later settlements, so it is listed.

## Architecture of `index.html`

One React tree mounted in `#app`. `App` owns the selections that several components use (ingredient, reverse toggle, species, building categories) and renders two blocks:

- `#block_1`: `DraggableContainer`, holding `IngredientGrid` and `NeedsGrid`. It stores only the panel order; `App` passes the panels in.
- `#block_2`: `TabsComponent`, with `DataTable` (Buildings), `OverlappingNeeds` (Needs Info), `SuggestorContent` and `BestBuildings`. Only the active tab is mounted.

Every icon click goes through `App`'s `select(name)`, which takes a species, need or good name. Components get state and `onSelect` as props; do not reach into another component through the DOM.

`SuggestorContent` keeps its own species selection, independent of `NeedsGrid`, plus the map resources, goods in production and goods the player wants, all for the current settlement. `missingCount` decides what is available. With fertile soil, products of unlocked farms (`FARMS`, derived from recipes with a `plantingTime`) count as map resources; farms marked as always unlocked survive "New settlement". Hallowed farms are haunted-ruin rewards: they can be ticked, but are never suggested or marked as always unlocked. A product that only a new farm can grow (`growable`) counts as obtainable, and that farm is listed like a prerequisite above the first good needing it. Rows are ranked in tiers (wanted, makeable needs, needs lacking a resource), and each prerequisite is placed above the first good that uses it.

`FORMATTED_BUILDINGS` is built once at load and shared by the building tables. Building it also adds `icon_path` and `grade` to the recipe products in `BUILDINGS`.

Selections persist in `localStorage` under `ats-cheatsheet:v1` through `loadSavedState` and `saveState`. New persisted state should use these and validate what it loads, because saved names may no longer exist after a data update.

## Hand-maintained game knowledge

These are constants in `index.html`, not generated from `data/`: `SPECIES`, `NEEDS`, `NEEDTRANS`, `SPECIES_ICONS`, `SPECIES_PROFICIENCY`, `SPECIES_COMFORT` and `RAW_RESOURCES`. A new species, need or raw resource has to be added there.

A need and the good that fulfills it can have different names (`Treatment` is `Tea`, `Leisure` is `Ale`); translate with `NEEDTRANS` before looking anything up in `GOODS`.

`src/needs_matrix.py` holds an old copy of the species needs (no Bats) and feeds nothing.
