---
type: reference
title: Multiblock render guide and feature spec
summary: "How the vault's interactive WebGL multiblock renders are structured, how to build a new one, and the feature contract every render must meet."
keywords:
  - voxel
  - render
  - webgl
  - html
  - multiblock
  - guide
  - feature spec
  - induction matrix
  - industrial turbine
  - thermoelectric boiler
tags:
  - meta
  - guide
  - render
verified: 2026-12-28
---
# Multiblock render guide and feature spec

> [!abstract] In one line
> The build guide and required-behaviour contract for the vault's standalone interactive WebGL multiblock studies.

The interactive renders are **single-file HTML visualisations**: the validator-derived layouts in [[04. Induction Matrix|Induction Matrix]], [[03. Industrial Turbine|Industrial Turbine]] and [[06. Thermoelectric Boiler|Thermoelectric Boiler]], plus the [[01. Draconic Evolution#Fusion Crafting|Fusion Crafting]] setup diagram. They are not game tests: every block count and functionality number is **My inference** from the validator bytecode, the mod source and the pack config, and the renders are generated and maintained as static vault files.

## On this page

- [[#Renders in the vault]]
- [[#Feature spec]]
- [[#HTML skeleton and shared runtime]]
- [[#Model object contract]]
- [[#Page-specific code contract]]
- [[#Optimal layout rules in the current renders]]
- [[#Creating a new render]]
- [[#Verification checklist]]
- [[#Known pitfalls]]
- [[#Sources]]

## Renders in the vault

| Render | Vault file | Covered sizes and controls | Detailed note |
|---|---|---|---|
| Industrial Turbine | `Mekanism/Industrial Turbine.html` | Odd footprints **3 → 17** (height fixed 18), ascending slider (smallest left, biggest right) with **− / +** buttons; optimal per-size layout; live flow, water, blade and FE/t numbers | [[03. Industrial Turbine\|Industrial Turbine]] |
| Induction Matrix | `Mekanism/Induction Matrix.html` | Cube sizes **3 → 18**, ascending slider (smallest left, biggest right) with **− / +**; independent **Cell** and **Provider** tier buttons (Basic, Advanced, Elite, Ultimate); optimal full-interior layout; live stored FE and transfer FE/t | [[04. Induction Matrix\|Induction Matrix]] |
| Thermoelectric Boiler and Turbine | `Mekanism/Thermoelectric Boiler and Turbine.html` | Structure switch **Thermoelectric Boiler / Industrial Turbine**; boiler cubes **4 → 18** and turbine footprints **3 → 17** (height 18), each with its own ascending slider (smallest left, biggest right) and **− / +** buttons; live heat, steam, tank and flow numbers | [[06. Thermoelectric Boiler\|Thermoelectric Boiler]] |
| Fusion Crafting setup | `Draconic Evolution/Fusion Crafting.html` | Fixed six-injector layout for the pack's Wyvern Axe recipe (core plus one injector on each of the six cardinal rays); **Injector distance** slider **2 → 17** (ascending, nearest left) with **− / +** — 2 is "too close", 3–16 links, 17 is out of range; **Injector tier** buttons (Draconium, Wyvern, Draconic, Chaotic); live status, energy, per-injector and per-tick numbers | [[01. Draconic Evolution\|Draconic Evolution]] |

The earlier workspace-only files (`turbine-voxel-study.html`, `induction-matrix-voxel-study.html`, `boiler-turbine-voxel-study.html`) are superseded by the vault files above and are no longer linked from notes.

## Feature spec

Every multiblock render must meet this contract.

### Packaging and dependencies

- One self-contained `.html` file: inline CSS, inline JavaScript, no external libraries, fonts, images or network requests.
- It must run from a local `file://` path and in a current browser. If WebGL2 cannot start, it shows a readable error instead of a blank page.
- The file lives in the **mod folder** under `Mekanism/` (or the relevant mod folder) with a human-readable name, not a `-voxel-study` working name.

### Visual layout

- Full-viewport `#gl` canvas with the shared sky, vignette, title block, stamp bar, legend, control panel and loading screen from an existing render.
- A **legend** lists every material used in the active model with its pattern swatch, name, role, block count and stack count; the legend can be hidden.
- A **block list / palette** repeats the per-block counts and shows the total stack count (`ceil(total / 64)`). Required items that are attached to blocks rather than placed as blocks (for example Turbine Blades) go in the separate **Attachments** line at the bottom of the block list, labelled with where they attach and the quantity per block.
- The renderer supports drag-orbit, wheel/pinch zoom, right-drag/Shift-drag pan and an **Auto-orbit** toggle.

### Controls

- **View presets:** `hero`, `front`, `side`, `top`, `inner`.
- **Build layer:** slider from `0` to `model.N` plus `−` and `+` buttons, with optional shortcut buttons from `model.cutButtons`; the maximum value means **off**.
- **Front cut:** a Z slider from `−zLim` to `+zLim`; the maximum value means **off**.
- **Size slider:** every render with a variable size uses the ascending **smallest → biggest** slider (smallest at the left, biggest at the right) plus `−` / `+` buttons. Every stop must:
  1. rebuild an **optimal valid layout** for that size;
  2. update dimensions, stamp, title copy, specs, note, build order, cut buttons, cut slider bounds, legend and palette;
  3. keep the current camera view (call `rebuild(true)`).
- **Structure switch:** a multi-structure render keeps each structure's selected size in its own state and swaps the size domain when switching.
- **Tier selectors:** the Induction Matrix render exposes independent Cell-tier and Provider-tier buttons; changing either rebuilds the same size with the new component values.

### Functionality numbers

- The **Specs** `<dl>` is the single place for the calculated numbers; every row states the formula or the count basis in `<small>`. Block counts live in the block list above — Specs must not repeat per-block counts or the total block count.
- Numbers must be recalculated on every rebuild from the active size and component tiers — never hard-coded for one size.
- The notes and guide must mark derived numbers **My inference**; the renderer itself is a visualisation, not an in-game test.
- A 7×7×7 Sodium reactor pairing check is included where relevant (boiler: 52,000,000 J/t, 10,400,000 mB/t Superheated Sodium, tank sufficiency; turbine: 1,040,000 mB/t steam and water, 28 effective blades).

### Debug and verification contract

- `rebuild()` writes a summary to `window.__multiblockRender` and logs `MULTIBLOCK_RENDER_STATS <JSON>` to the console.
- The summary contains at least `state`, `model`, `dims`, `total`, `byMat`, `byGroup` and `stats`.
- No uncaught console errors during load, size changes, structure/tier switches, view changes, cut changes or legend toggles.

### Filing

- HTML renders belong in the relevant mod folder and are listed in [[Vault map]]'s folder tree.
- The affected note links the render and explains any difference between its hand-built compact layout and the renderer's maximum/optimal layout.
- [[Sources]] records the render file and its console/stat basis.
- After changing a render, copy it to the vault only after confirming the remote file hash matches the expected old version, then run `publish-compendium`.

## HTML skeleton and shared runtime

Each render has three parts inside one `<script>` IIFE:

1. **Page-specific block** — `MAT`, `ORDER`, `hexToRgb`, sizing/build functions, `make…Model`, `state`, `buildModelFromState`, `syncControls` and `wireExtra`.
2. **Shared WebGL helper block** — copied verbatim from an existing render between the `// WebGL helpers` marker and `function main() {`. It defines `clamp`, `PATNAME`, `swatchURL`, `buildLegend`, `buildPaletteUI`, the shaders, matrix maths and `fmt` (comma formatting).
3. **Common runtime** — `main()` sets up WebGL2, buffers, camera, pointer/wheel/pinch input, `rebuild()`, `frame()` and the bootstrap error catcher.

Required DOM IDs used by the common runtime:

```
titleCopy, ledeEyebrow, ledeTitle, ledeCopy, stampSize, stampBlocks,
legend, legendRows, legendClose, legendToggle,
palette, paletteAttach, specDl, specNote, stepsOl, cutBtns,
views, viewState, cutY, cutYOut, layerMinus, layerPlus,
cutZ, cutZOut, auto, loading, gl
```

Page controls add `sizeSlider`, `sizeMinus`, `sizePlus`, `sizeState`, `sizeOut`; optional groups use `structBtns`, `cellTierBtns`, `provTierBtns`.

The renderer geometry is a block list of `{ x, y, z, m }` where `x` and `z` are centred block offsets, `y` is the layer index (0 at the floor) and `m` is an id in `MAT`. `MAT[id]` carries `{ key, name, hex, group, role, glow, pat }`; `group` selects one of the four visibility bands and `pat` selects one of the nine patterns listed in `PATNAME` (1–9). `ORDER` fixes legend/palette order.

## Model object contract

`buildModelFromState(state)` must return an object with these fields:

| Field | Meaning |
|---|---|
| `name`, `dims` | Debug identifiers (`"turbine"`, `"12 × 18 × 12"` etc.) |
| `N` | Maximum Build-layer value: model height / cube side (not the footprint for turbines) |
| `zLim` | Half-width for the Front-cut slider (`ceil((footprint − 1) / 2)`) |
| `rim`, `shadowR`, `lift` | Floor-grid rim, shadow radius and desktop vertical look lift |
| `build()` | Returns the voxel list for the active state |
| `eyebrow`, `title`, `copy`, `stamp` | Text written into the title/lede/stamp on rebuild |
| `views` | `{ hero, front, side, top, inner }`, each `{ yaw, pitch, dist, ty }` |
| `cutButtons` | Array of `[y, label]` shortcut buttons for Build layer |
| `specRows` | Array of `[term, html]` rows, or a function `(byMat) => rows`; calculated numbers only, no repeated block-list counts |
| `attachments` | Array of `{ name, role, qty, unit }` for required non-block items (for example Turbine Blades); shown under the palette as **Attachments — not placed blocks** |
| `note`, `steps` | HTML note and ordered build-order steps |
| `stats` | Plain number/string object mirrored into `window.__multiblockRender.stats` and the console log |

## Page-specific code contract

- Define `MAT` and `ORDER`, convert each `hex` with `hexToRgb`, and give every material a `key`, `name`, `role`, `group`, `glow` and `pat`.
- Write a `…Sizing(...)` function that returns all derived counts and numbers. The build function and the spec rows should both read from that singleton result so the drawn blocks and the displayed maths cannot drift apart.
- `state` holds the selected size/indices and any structure/tier selection. `syncControls()` writes `state` back into the slider value, outputs and active button classes.
- `wireExtra(rebuild)` attaches slider `input`, `−`/`+` click and structure/tier click listeners; every change calls `rebuild(true)`.
- An ascending size list is used directly: index `0` is the smallest size and the last index is the biggest. `+` moves toward a larger size (higher index), `−` toward a smaller size (lower index).

## Optimal layout rules in the current renders

| Render | Optimal layout rule | Main numbers shown |
|---|---|---|
| Industrial Turbine | Odd footprint `N` 3 → 17; height 18. Complex at `complexY = min(15, max(2, 2N − 7))` from the validator's too-narrow rule; `rotorBlocks = complexY − 1`, 2 blades per rotor; full Pressure Disperser square of radius `(N − 3)/2`; 3×3 Electromagnetic Coil crown at `complexY + 1`; all other legal interior cells above the complex are Saturating Condensers; top face and every legal side-wall panel at or above `complexY` are Turbine Vents. | `maxFlow = min(lowerVolume × dispersers × 1280, vents × 32000)`; `maxWater = condensers × 64000`; `effBlades = min(2 × rotorBlocks, 4 × coils)`; `perMB = 10 × effBlades ÷ 28`; `maxProdJ = perMB × maxFlow`; FE/t = J/t ÷ 2.5; steam tank `lowerVolume × 64000`; buffer `volume × 16,000,000 J` |
| Induction Matrix | Cube `N` 3 → 18; shell frame all Induction Casing with one Induction Port on the front wall centre; fill every interior slot with the selected Cell tier, except one Provider (when `slots ≥ 2`) at the bottom interior centre so transfer is non-zero. At 3×3×3 the single slot is a Cell and has 0 transfer. | Cell capacity and Provider output from `config/Mekanism/tiers.toml` ÷ 2.5 (Basic 3.2 GFE / 102,400 FE/t; Advanced 25.6 GFE / 819,200 FE/t; Elite 204.8 GFE / 6,553,600 FE/t; Ultimate 1.6 TFE / 52,428,800 FE/t); stored = cells × tier cell FE; transfer = one provider × tier FE/t; also shows the all-cell ceiling and placed block count |
| Thermoelectric Boiler | Cube `N` 4 → 18; full bottom interior layer of `E = (N − 2)²` Superheating Elements; full Pressure Disperser layer at `d = max(2, N − 3)`; 3 Boiler Valves (front input, right output coolant, left output steam); all other interior cells air. Shell: casing `N² + 8N − 12`, glass `shell − casing − 3`. | `waterVolume = N²d − E`; `steamVolume = N²(N − 1 − d)`; heat capacity `50 × shell`; temp limit `(100,000 − 373.15) × heatCapacity × 0.7`; element cap `16,000,000 × E`; max heat `min(elementCap, tempLimit)`; max steam `maxHeat ÷ 50 J/mB`; tanks `waterVolume × {16000, 256000}` and `steamVolume × {160000, 256000}`; 7×7×7 load check uses `52,000,000 J/t` and `10,400,000 mB/t` with equilibrium `T = 373.15 + Q ÷ (0.7 × heatCapacity)` and needed superheated storage `flow ÷ (0.4 × (1 − T ÷ 100000))` |
| Fusion Crafting setup | Fixed example, not an optimal-size search: the pack's **Wyvern Axe** recipe (catalyst Diamond Axe, six ingredients, WYVERN tier, 8,000,000 FE). The core sits `d` layers above the floor with one injector on each of the six cardinal rays at cardinal distance `d`, which keeps the downward ray above the floor grid; `d` 2 and 17 render the injectors as unlinked. | `perInjectorTarget = ⌊8,000,000 ÷ 6⌋ + 6 = 1,333,339 FE`; `chargeRate = ⌊target ÷ tierTicks⌋` (4,444 / 6,060 / 9,523 / 22,222 FE/t for 300 / 220 / 140 / 60 ticks); `chargeTicks = ceil(8,000,000 ÷ (rate × 6))` = 301 / 221 / 141 / 61; `craftTicks = tierTicks` (300 / 220 / 140 / 60) |

`Turbine` uses height 18 for every footprint because the maximum height gives the most legal vents, condensers, steam tank and energy buffer; its too-narrow rule still limits the rotor column for small footprints.

## Creating a new render

1. Copy the closest existing vault render from `Mekanism/` as a working file outside the vault (keep scratch outside the vault, e.g. in a temp directory). Rename it to the intended readable vault name.
2. Replace only the page-specific JS block (from `MAT` through `wireExtra`) and the page controls HTML section. Keep the shared WebGL helper block and common runtime verbatim; extract them from an existing render between the `// WebGL helpers` comment and `function main() {`.
3. Set `state`, `buildModelFromState`, `syncControls` and `wireExtra`; add any structure/tier button groups to the controls section and update `syncControls`/`wireExtra` to match.
4. Update the document title, canvas `aria-label`, eyebrow, `<h1>`, loading text and panel lede copy. Use a human-readable name (for example `Mekanism/Heat Exchanger.html`), not a `-voxel-study` suffix.
5. Verify locally in a browser: load the file, confirm no console errors, walk every size via the slider and the `−` / `+` buttons, test every tier/structure/view button, and read `window.__multiblockRender` after each change.
6. Write or update the mod note section that links the render, update the HTML inventory in [[Vault map]], add the render to [[Sources]], and update the note's `verified:` date.
7. Copy the new HTML and edited notes to Shizu only after comparing SHA-256 hashes with the remote files; then run `/shizu-files/Deepseek/bin/publish-compendium` and confirm the mirror commit and clean status.

## Verification checklist

- [ ] File has inline CSS/JS only, no external URLs or libraries; WebGL2 failure text is present.
- [ ] `node --check` passes on the embedded script (`awk '/<script>/{f=1;next}/<\/script>/{f=0}f' FILE | node --check -`).
- [ ] Page loads with no console errors and the loading text disappears.
- [ ] Default size renders and screenshot looks right.
- [ ] Every size stop, `−` and `+` button, view button, build-layer and front-cut slider, legend toggle and auto-orbit responds.
- [ ] Every structure/tier button rebuilds the layout and changes the legend names and stats.
- [ ] Counts in the console summary match the block list/palette and the constructed voxel list; Specs contains only calculated numbers, not repeated block counts.
- [ ] Every wikilink target and heading anchor exists; no stray files were written inside the vault.
- [ ] `Sources.md`, `Vault map.md`, `Home.md` (if a new folder/guide) and `Index for agents.md` (if a new question) are updated.
- [ ] Publish returns `CLEAN-CHECK-DONE`; mirror `git log` shows the new commit and `git status` is clean.

## Known pitfalls

- `fmtFE()` already appends a unit (`FE`, `kFE`, `MFE`, `GFE`, `TFE`, `PFE`). Do not add another `FE` after it.
- Keep block counts in the block list/legend and calculated performance numbers in Specs; do not duplicate block counts in `specRows`.
- Non-block required items belong in `model.attachments`, not in `specRows` or the placed-block palette.
- `model.N` is the **Build-layer maximum**, which is model height (18 for every turbine) — it is not the turbine footprint. Use `zLim` for the front cut.
- Variables used inside a model builder's template strings (for example valve coordinates) must be defined in that builder's scope; a missing `vx`/`vz` only surfaces at runtime.
- In browser test scripts, setting `slider.value` alone does not fire the page listener; dispatch `new Event('input', { bubbles: true })`.
- Ascending size lists (smallest at index 0, biggest at the last index) make `+` choose `index + 1` and `−` choose `index − 1`.
- The 3×3 turbine footprint has no pressure-disperser ring (`0` dispersers) and therefore `0` steam flow; it still forms.
- A 3×3×3 Induction Matrix has one interior slot: it holds a Cell, has no Provider and 0 FE/t transfer.
- The renderer's optimal boiler fills the whole bottom layer with Superheating Elements; the hand-built compact 7×7×7 boiler in [[06. Thermoelectric Boiler|Thermoelectric Boiler]] used 4 elements for the 7×7×7 reactor minimum, while the 11×18×11 compact turbine note uses 81 vents; the vault renderer shows the full-optimal (25 elements; 153 vents) variants — explain the difference when linking the render.

## Sources

> [!info] Sourced
> HTML sources: `Mekanism/Industrial Turbine.html`, `Mekanism/Induction Matrix.html`, `Mekanism/Thermoelectric Boiler and Turbine.html`; generated 28 Dec 2026 from the validator rules and config recorded in [[03. Industrial Turbine]], [[04. Induction Matrix]], [[06. Thermoelectric Boiler]] and [[Sources]]. Browser verification on 28 Dec 2026: all three pages loaded with `MULTIBLOCK_RENDER_STATS` console output, every size stop from the largest to the smallest was walked, `−`/`+` and view/structure/tier controls were exercised, and no console errors were reported. `Draconic Evolution/Fusion Crafting.html` was added 1 Jan 2027 from the Draconic Evolution 3.1.2.621 source and pack config recorded in [[01. Draconic Evolution]] and [[Sources]]: loaded with `MULTIBLOCK_RENDER_STATS` output (default 3-block / Wyvern state: 7 blocks, core 1 + injector 6, "Ready to craft"), every distance stop 2 → 17 walked (2 and 17 render six unlinked injectors; 3–16 link), all four tier buttons, the five views, build layer, cut buttons, front cut, layer − / +, legend toggle and auto-orbit exercised, and no console errors reported. The geometry and efficiency arithmetic in the tables above are **My inference** from those validator rules, mod source and config values, not an in-game build test.
