---
type: reference
title: Extended Pattern Provider
summary: "How to get and use ExtendedAE's ME Extended Pattern Provider — a pattern provider with 36 pattern slots: crafting recipes, upgrade item, push direction, blocking mode, lock crafting, priority, pattern order and its use with a subnet."
keywords:
  - extended pattern provider
  - ex_pattern_provider
  - ex_pattern_provider_part
  - expatternprovider
  - extendedae
  - pattern provider
  - pattern provider upgrade
  - blocking mode
  - lock crafting
  - 36 patterns
  - subnet
  - pattern upload
  - auto upload
  - unique provider
  - pattern access terminal
  - extendedae plus
  - ae2
mod: ExtendedAE
mod_version: 1.20-1.4.22-forge
mod_id: expatternprovider
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - mod/extendedae
  - ae2
  - automation
  - guide
---

# Extended Pattern Provider

> [!abstract] In one line
> How to get and use ExtendedAE's ME Extended Pattern Provider — a pattern provider with 36 pattern slots: crafting recipes, upgrade item, push direction, blocking mode, lock crafting, priority, pattern order and its use with a subnet.

The **ME Extended Pattern Provider** (`expatternprovider:ex_pattern_provider`, plus the flat cable part `expatternprovider:ex_pattern_provider_part`) is **ExtendedAE**'s upgrade of AE2's pattern provider. Its own guide page describes it in one sentence: *"The ME Extended Pattern Provider is a ME Pattern Provider with a larger pattern inventory."* The only functional difference from AE2's pattern provider is the pattern inventory: **36 pattern slots instead of 9**. Everything else — pushing, blocking mode, lock crafting, priority, directional and flat variants — is AE2's own pattern-provider logic.

## On this page

- [[#At a glance]]
- [[#Getting one]]
- [[#How it works]]
- [[#Settings and GUI]]
- [[#Pattern order matters]]
- [[#Automatic pattern upload (ExtendedAE Plus)]]
- [[#Using it with a subnet]]
- [[#Extended Pattern Provider vs AE2 Pattern Provider]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Full block | `expatternprovider:ex_pattern_provider` — **ME Extended Pattern Provider** |
| Flat cable part | `expatternprovider:ex_pattern_provider_part` — same block as a cable subpart |
| Pattern slots | **36** (AE2's pattern provider has 9) — `new PatternProviderLogic(node, host, 36)` |
| Logic | AE2's `PatternProviderLogic` — identical behaviour, only the inventory size differs |
| Push direction | All faces by default; **certus quartz wrench** right-click a face to set/rotate the one push face; wrench again cycles back to all faces |
| Network connection on push face | **None** when a single push face is selected — lets it push into an interface on a subnet without joining the networks |
| Blocking Mode | Default **off**; stops pushing a new batch while any of its pattern inputs is present in the target |
| Lock Crafting | Default **Never**; other modes: with redstone signal, without redstone signal, until redstone pulse, until primary crafting result is returned |
| Priority | Set with the wrench button in the top-right of the GUI |
| Shown on Pattern Access Terminal | Default **yes**; can be hidden |
| Hidden on Pattern Access Terminal | Also removes the provider from ExtendedAE Plus pattern uploads (auto match and the upload dialog) — see [[#Automatic pattern upload (ExtendedAE Plus)]] |
| Item returned to the provider | Returned to the ME network (return inventory) |

> [!info] Sourced
> `ExtendedAE-1.20-1.4.22-forge.jar` → `assets/expatternprovider/ae2guide/epp_intro/extended_pattern_provider.md` (the "larger pattern inventory" line and "Who needs a subnet when you can put all patterns in one block?"), `assets/expatternprovider/lang/en_us.json` (display names), `data/expatternprovider/recipes/{epp,epp_part,epp_upgrade}.json`, `com/glodblock/github/extendedae/common/tileentities/TileExPatternProvider.java` (`createLogic()` → `new PatternProviderLogic(this.getMainNode(), this, 36)`). AE2 behaviour: `appliedenergistics2-forge-15.4.12.jar` → `assets/ae2/ae2guide/items-blocks-machines/pattern_provider.md`, `appeng/helpers/patternprovider/PatternProviderLogic.java` (`registerSetting(Settings.BLOCKING_MODE, YesNo.NO)`, `LOCK_CRAFTING_MODE` default `NONE`, `PRIORITY`/settings). Wrench rotation: `BlockExPatternProvider.setSide` (right-click with a wrench-capable item).

## Getting one

ExtendedAE 0.0.53.3 ships three ExtendedAE recipes for it (the pack does not override them):

| Recipe | Ingredients | Result |
|---|---|---|
| **Craft the block** — 2×2 shaped `P C / C Z` | `P` = any `ae2:pattern_provider` (the tag accepts the block or the cable part), `C` = 2× **Capacity Card**, `Z` = 1× **Engineering Processor** | 1× `expatternprovider:ex_pattern_provider` |
| **Make the flat part** — shapeless | 1× `expatternprovider:ex_pattern_provider` | 1× `expatternprovider:ex_pattern_provider_part` |
| **Upgrade in place** — shapeless | 2× **Capacity Card** + 1× **Engineering Processor** → **Pattern Provider Upgrade** (`expatternprovider:pattern_provider_upgrade`) | Sneak + right-click an AE2 pattern provider (block or cable part) with the upgrade: it becomes the Extended version and keeps all settings and its pattern inventory |

> [!info] Sourced
> `ExtendedAE-1.20-1.4.22-forge.jar` → `data/expatternprovider/recipes/epp.json` (pattern `PC/CZ`, keys `P` = tag `ae2:pattern_provider`, `C` = `ae2:capacity_card`, `Z` = `ae2:engineering_processor`), `epp_part.json` (shapeless block → part), `epp_upgrade.json` (`pattern_provider_upgrade` = 2× capacity card + engineering processor). Upgrade behaviour: `assets/expatternprovider/ae2guide/epp_intro/upgrade_items.md` ("Sneak + Right-click these devices with the corresponding upgrade to turn them into their extended versions. All device settings and inventory will be kept."). Pack: no `expatternprovider` recipe override or removal in `kubejs/` except the unrelated `expatternprovider:cobblestone_cell` and `expatternprovider:water_cell` in `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 563–564.

## How it works

The Extended Pattern Provider behaves exactly like AE2's Pattern Provider (the guide's Pattern Provider page is the manual for both):

- **It pushes ingredients; it never holds them.** When the ME system runs a craft that matches one of its patterns, the provider pushes the ingredients straight from the crafting CPU to an adjacent inventory. Items inserted into the provider are returned to the network. You cannot pipe the ingredients out of the provider.
- **All of a pattern's inputs are pushed together to one target.** A provider does not split one pattern across several inventories. It looks for an adjacent target that will accept every input of the pattern; if none will, the pattern is not pushed.
- **Multiple faces / round-robin.** In all-faces mode it round-robins batches across the faces that can accept them. A **directional** provider (wrench) only pushes to the selected face.
- **Directional and flat variants do not connect networks through their working face.** A directional block provider "only pushes ingredients to the selected side, receives inputs from all sides, and specifically doesn't provide a network connection on the selected side". A flat cable part behaves similarly on its face and lets several parts share one cable. This is what lets a provider on the main network push into an unconfigured interface on a subnet without joining the two grids.
- **It cannot push into a cable.** Cables have no inventory; the provider must face a real inventory (machine, barrel, interface…).
- **Parallelism.** Multiple pattern providers holding identical patterns work in parallel.
- **Priority.** When several patterns produce the same item, patterns in providers with higher priority are used over lower ones, unless the network lacks the ingredients for the higher-priority pattern. Priority is set via the top-right wrench in the GUI.
- **Blocking Mode.** With blocking on, the provider will not push a new batch while any of its pattern inputs is already present in the target — it waits for the previous batch to be consumed.
- **Lock Crafting.** Lock modes: `Never` (default), `With redstone signal`, `Without redstone signal`, `Until redstone pulse is received`, `Until primary crafting result is returned` (the provider unlocks when the previous craft's primary result arrives back at that provider).
- **Pattern Access Terminal.** The provider can be shown or hidden on the Pattern Access Terminal.

> [!info] Sourced
> AE2 in-game guide `items-blocks-machines/pattern_provider.md` (push behaviour, never contains ingredients, vectors, blocking mode, lock crafting, priority, cables are not pipes, parallel providers); `assets/expatternprovider/ae2guide/epp_intro/extended_pattern_provider.md`; `PatternProviderLogic.java` (`pushPattern`, `adapterAcceptsAll`, `onPushPatternSuccess`, `onStackReturnedToNetwork`, `getActiveSides`).

## Settings and GUI

Open the block (or part) to get the AE2 pattern-provider screen. The Extended Pattern Provider adds no new buttons — the screen is the same pattern-provider screen with 36 pattern slots:

| Control | Where / what it does |
|---|---|
| **Pattern slots** | Put encoded patterns here. 36 slots accept any encoded processing, crafting, smithing or stonecutting pattern; the provider only pushes the ones relevant to a requested craft |
| **Blocking Mode** button | Left side of the GUI. Toggle **on** when the machine needs one batch at a time — it stops a second batch being pushed until the first batch's inputs are gone. Default off |
| **Lock Crafting** button | Cycles the lock modes above; default Never |
| **Priority** (wrench icon, top right) | Opens the priority setting; higher priority patterns win when several providers offer the same output |
| **Pattern Access Terminal visibility** | Toggle whether this provider's patterns show on Pattern Access Terminals |
| **Return slots** | The pattern provider shows a few of its internal return slots; anything inserted into the provider is sent back to the ME network |

Exact GUI placement of the blocking/lock/visibility buttons is shared with the vanilla Pattern Provider screen, so in-game the tooltips read **Blocking Mode**, **Lock Crafting** and the lock labels (`Never`, `With redstone signal`, etc.).

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar` → `assets/ae2/lang/en_us.json` (`gui.tooltips.ae2.InterfaceBlockingMode` = "Blocking Mode"; `gui.tooltips.ae2.LockCraftingMode` = "Lock Crafting"; `LockCraftingModeNone`, `LockCraftingWhileRedstoneHigh/Low`, `LockCraftingUntilRedstonePulse`, `LockCraftingUntilResultReturned`); `assets/ae2/ae2guide/items-blocks-machines/pattern_provider.md` (Settings, Priority); `PatternProviderLogic.java`; `PatternProviderMenu.java` (pattern inventory slots, blocking mode, show in access terminal, lock crafting mode).

## Pattern order matters

AE2 pushes a processing pattern's inputs **in the order of the pattern's input slots** (the sparse input order stored when the pattern is encoded in the Pattern Encoding Terminal — the input slots are read in slot index order). This normally does not matter for a machine that accepts any ingredients in any order, but it is essential when a machine processes slots **in sequence**, as the [[Potion Brewer]] does: the first ingredient you put in the encoding input slots is pushed and inserted first, so it reaches brewing slot 0, the second goes to slot 1, and so on.

Two related facts:

- Each input is pushed as a separate `insert` in that order; the target's insertion order then decides which physical slot each one lands in (for the Potion Brewer subnet, the storage buses and machine filters do that).
- If a pattern uses the same item in two input slots, they are separate sparse inputs in order, but an inventory that stacks them will merge them into one slot. Potion recipes use one of each ingredient, so this does not arise there.

> [!info] Sourced
> AE2 source, branch `forge/1.20.1`: `appeng/crafting/pattern/AEProcessingPattern.java` (`pushInputsToExternalInventory`: "Push according to sparse input order"), `ProcessingPatternEncoding.java` (`encodeStackList` keeps slot positions; `getMixedList` skips empty slots), `PatternEncodingTermMenu.java` (`encodeProcessingPattern` loops input slots 0…n in order), `appeng/api/crafting/IPatternDetails.java` (`pushInputsToExternalInventory`).

## Automatic pattern upload (ExtendedAE Plus)

**ExtendedAE Plus** (`extendedae_plus` 1.6.4) adds a pattern upload feature to the Pattern Encoding Terminal: an upload button beside Encode, and **auto upload on unique match** — with `uniqueProviderAutoUploadEnable: true` (the default, and the value in this instance's `config/extendedae_plus.yaml`) pressing **Encode** on a processing pattern also tries to put the encoded pattern straight into a pattern provider. Its guide describes it as: *"Directly upload patterns to the corresponding machine's pattern provider via the upload button. JEI-pulled recipes detect the machine name and automatically search for matching providers. Automatic search uses a mapping table; mapping keys can be added in the upload interface."*

**Priority is not part of the choice.** The upload code never reads a provider's priority — priority is only used by AE2's crafting service when it picks between patterns at craft time. A provider at priority **−1000** is still a candidate for uploads. What the upload looks at:

| Step | Rule | Where |
|---|---|---|
| Candidate | Active `PatternContainer` on the **same grid as the encoding terminal**, **visible in the Pattern Access Terminal** (`isVisibleInTerminal()`), pattern inventory has **at least one empty slot** | `PatternTerminalUtil.listAvailableProvidersFromGrid` |
| Search term | The recipe type of the recipe pulled into the terminal maps to a provider search term — `config/extendedae_plus/recipe_type_names.json` when present, else derived from the recipe type id | `RecipeTypeNameConfig.mapRecipeTypeToSearchKey` |
| Provider name | The provider's Pattern Access Terminal group name (`PatternContainer.getTerminalGroup()`): its **custom name** if it has one, else the **name of the machine it faces** when it faces exactly one group, else its own item name | `PatternProviderLogic.getTerminalGroup` / `PatternProviderDataUtil.getProviderDisplayName` |
| Match | Case-insensitive substring: `displayName.toLowerCase().contains(term.toLowerCase())`. No JECharacters jar in this pack, so no pinyin matching | `RecipeTypeNameConfig.matchesProviderName` |
| Unique | Providers are merged by display name; upload runs only when **exactly one display name** matches (two different matching names ⇒ nothing uploaded); the matching provider with the most available slots takes the pattern | `ProviderListCache.findUniqueMatch`, `ProviderUploadUtil.uploadFromEncodingMenuToNamedProvider` |

### Stopping uploads to one provider

- **Per provider — hide it from the Pattern Access Terminal.** In that provider's GUI, turn off the **Pattern Access Terminal** toggle (left-toolbar button; label "Pattern Access Terminal", tooltip **"Show Or Hide on Pattern Access Terminal."**; AE2 setting `Settings.PATTERN_ACCESS_TERMINAL`, default `YES`). `isVisibleInTerminal()` is then false, and the provider drops out of every upload path: `listAvailableProvidersFromGrid` skips it (so it is absent from the auto-match list, the upload dialog and the named-provider upload) and `PatternProviderDataUtil.isProviderAvailable` returns false. It still crafts normally; the only other effect is that its patterns no longer show on Pattern Access Terminals. The Extended Pattern Provider has the same toggle — its screen and menu are AE2's (`GuiExPatternProvider extends PatternProviderScreen`, `ContainerExPatternProvider extends PatternProviderMenu`).
- **Globally — turn the feature off.** `uniqueProviderAutoUploadEnable: false` in `config/extendedae_plus.yaml` stops auto upload on unique match for every provider; the upload button still works manually. (The config is read at startup.)
- **Per encode — hold Shift** while clicking Encode: the terminal sends `shiftDown = true`, `findUniqueProvider(true)` returns null and the server handler returns before uploading, so it is a plain encode with no upload.
- **Or change the match.** Edit that recipe type's search term in `config/extendedae_plus/recipe_type_names.json` (or the provider's display name) so the name no longer matches — but that changes what every such recipe targets, so it is not a per-provider exclusion.

> [!info] Sourced
> - `extendedae_plus-1.6.4.jar` → guide `assets/extendedae_plus/ae2guide/introduction/features/features.md` ("Upload Feature… Automatic search uses a mapping table"); `com/extendedae_plus/mixin/ae2/client/gui/PatternEncodingTermScreenMixin` (Encode button wrapped; `eap$findUniqueProvider(shiftDown)` is null when Shift is held or `ModConfig.uniqueProviderAutoUploadEnable` is false, else `ProviderListCache.findUniqueMatch(peekLastProviderSearchKey())`); `com/extendedae_plus/mixin/ae2/menu/ContainerPatternEncodingTermMenuMixin` (`eap$serverUploadAfterEncode` returns when `shiftDown`, otherwise calls `uploadFromEncodingMenuToNamedProvider` or the matrix upload); `com/extendedae_plus/client/ProviderListCache` (`findUniqueMatch` merges by display name, needs exactly one matching name, keeps most empty slots); `com/extendedae_plus/util/PatternTerminalUtil` (`listAvailableProvidersFromGrid`: `getActiveMachines`, `isVisibleInTerminal`, non-empty inventory, at least one empty slot); `com/extendedae_plus/util/uploadPattern/ProviderUploadUtil` (`uploadFromEncodingMenuToProvider` and `uploadFromEncodingMenuToNamedProvider` skip `!isVisibleInTerminal()`, sort by available slots); `com/extendedae_plus/util/uploadPattern/RecipeTypeNameConfig` (`matchesProviderName` = case-insensitive `contains`, JECharacters optional); `com/extendedae_plus/util/PatternProviderDataUtil` (`getProviderDisplayName` = `getTerminalGroup().name()`; `isProviderAvailable` requires `isVisibleInTerminal`); `com/extendedae_plus/config/ModConfig` (`uniqueProviderAutoUploadEnable`, default `true`); lang `extendedae_plus.upload_to_provider.success`.
> - Pack files: `config/extendedae_plus.yaml` (`uniqueProviderAutoUploadEnable: true`); `config/extendedae_plus/recipe_type_names.json` (`minecraft:smelting` → 熔炉, `minecraft:blasting` → 高炉, `minecraft:campfire_cooking` → 营火, `minecraft:smoking` → 烟熏, `gtceu:assembler` and `assembler` → 组装机); `config/extendedae_plus/pinned_providers.json` (`pinned: []`); `mods/` has no JECharacters jar.
> - `appliedenergistics2-forge-15.4.12.jar` → `appeng/helpers/patternprovider/PatternProviderLogic` (`getTerminalGroup`: custom name → single adjacent machine group → item name; `registerSetting(Settings.PATTERN_ACCESS_TERMINAL, YesNo.YES)`); `PatternProviderLogicHost.isVisibleInTerminal`; `appeng/client/gui/implementations/PatternProviderScreen` (`showInPatternAccessTerminalButton`, `GuiText.PatternAccessTerminal` / `PatternAccessTerminalHint`); `PatternProviderMenu`; `assets/ae2/lang/en_us.json` (`gui.ae2.PatternAccessTerminalHint` = "Show Or Hide on Pattern Access Terminal."); guide `items-blocks-machines/pattern_provider.md` ("The provider can be shown or hidden on Pattern Access Terminals").
> - `ExtendedAE-1.20-1.4.22-forge.jar` → `com/glodblock/github/extendedae/client/gui/GuiExPatternProvider` (`extends PatternProviderScreen<ContainerExPatternProvider>`) and `container/ContainerExPatternProvider` (`extends PatternProviderMenu`) — the Extended Pattern Provider uses the same screen and toggle.

## Using it with a subnet

The Extended Pattern Provider's 36 slots make it the natural place to keep a whole family of patterns (for example every potion recipe) in **one block on the main network**, while the machine it drives needs ingredients delivered to **different faces** and its output returned to the ME system:

1. Keep the **Extended Pattern Provider on the main network**, with its **push face set by certus quartz wrench toward an unconfigured ME Interface** on the subnet (or use the flat `ex_pattern_provider_part`). Because the push face provides no network connection (and/or the interface is the flat part), the two grids stay separate.
2. The provider pushes the whole pattern into the interface; the interface is unconfigured, so the provider **skips the interface's slots and inserts into the subnet's storage** — the subnet's storage buses on the machine's faces.
3. Turn **Blocking Mode on** so the provider waits until the previous batch's ingredients have been consumed from the subnet-visible machine slots before pushing the next pattern. For this to see items the machine will not let you extract, set **Report Inaccessible Items: Yes** on those subnet storage buses.
4. Keep the provider's **Lock Crafting at Never** unless you want a specific lock behaviour; priority only matters if another provider also has patterns for the same potions.

The complete layout, filters, output import bus and pattern examples are in [[Potion Brewer#The subnet and Extended Pattern Provider build]]. The general subnet rules are in [[Subnets]].

> [!info] Sourced
> AE2 guide `items-blocks-machines/interface.md` and `items-blocks-machines/pattern_provider.md` (interface bypass, blocking mode); `PatternProviderLogic.java` (blocking checks `containsPatternInput` against the adapter's storage; `getActiveSides` skips same-grid interfaces); `StorageBusPart.java` / `MEInventoryHandler.java` (`Report Inaccessible Items` and its role in `getAvailableStacks`). The "Report Inaccessible Items: Yes" requirement is **My inference** from that code: with the default `EXTRACTABLE_ONLY`, a storage bus on machine slots that refuse extraction reports nothing to `getAvailableStacks`, so blocking mode cannot see ingredients waiting there.

## Extended Pattern Provider vs AE2 Pattern Provider

| | AE2 Pattern Provider | Extended Pattern Provider |
|---|---|---|
| Mod | Applied Energistics 2 15.4.12 (`ae2`) | ExtendedAE 1.20-1.4.22-forge (`expatternprovider`) |
| Pattern slots | **9** | **36** |
| Logic / settings | AE2 `PatternProviderLogic` | The **same** AE2 `PatternProviderLogic`; only the slot count (36) differs |
| Variants | Block, directional (wrench), flat cable part | Block, directional (wrench), flat cable part |
| In-place upgrade | — | **Pattern Provider Upgrade** (2 capacity cards + engineering processor), sneak + right-click |
| Cost | AE2 recipe | 2×2 recipe: pattern provider + 2 capacity cards + engineering processor |

The ExtendedAE guide page itself puts the trade-off as: *"Who needs a subnet when you can put all patterns in one block?"* — the 36 slots save space and let one provider hold a whole family of patterns, but they do **not** give you multi-face routing; an interface + subnet storage is still how one provider feeds several faces or machines. That is exactly what the [[Potion Brewer]] build does.

> [!info] Sourced
> `ExtendedAE-1.20-1.4.22-forge.jar` → `TileExPatternProvider.class` (`PatternProviderLogic(..., 36)`), `epp_intro/extended_pattern_provider.md`, `epp_intro/upgrade_items.md`, recipes. AE2 9-slot default: `PatternProviderLogic(PatternProviderLogicHost)` calls `this(mainNode, host, 9)`.

## Project Infinity notes

- **Version:** ExtendedAE **1.20-1.4.22-forge** (mod id `expatternprovider`, `META-INF/mods.toml`). `config/expatternprovider-common.toml` covers ExtendedAE's other devices; nothing in it changes the pattern provider's slot count or push logic. The pack's `remove_recipes.js` removes only `expatternprovider:cobblestone_cell` and `expatternprovider:water_cell` (lines 563–564), so the three recipes above are intact.
- **Quest mention:** the pack's *AE2 Addons* chapter describes the Mirror Pattern Provider in terms of mirroring "Pattern Providers or Extended Pattern Providers" — the quest text confirms both names are in use in the pack.
- **Not measured in game:** the recipes, slot count and settings above come from the installed jars, the mod's source and AE2's in-game guide, not from placing one in a world.

> [!info] Sourced
> `ExtendedAE-1.20-1.4.22-forge.jar` → `META-INF/mods.toml`, `data/expatternprovider/recipes/*.json`, `assets/expatternprovider/ae2guide/epp_intro/*.md`. Pack: `config/expatternprovider-common.toml`; `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 563–564; `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.ae2_addons.quest22.description1`).

## Sources

| Source | Supports |
|---|---|
| `ExtendedAE-1.20-1.4.22-forge.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml`; guide `assets/expatternprovider/ae2guide/epp_intro/{extended_pattern_provider,upgrade_items,epp_intro-index}.md`; recipes `data/expatternprovider/recipes/{epp,epp_part,epp_upgrade}.json`; lang; `TileExPatternProvider.class`; `BlockExPatternProvider.class`; `assets/ae2/screens/ex_pattern_provider.json` |
| `appliedenergistics2-forge-15.4.12.jar` (local instance) | AE2 Pattern Provider guide (`items-blocks-machines/pattern_provider.md`), AE2 lang strings for Blocking Mode / Lock Crafting, `PatternProviderMenu`; source on branch `forge/1.20.1`: `PatternProviderLogic.java`, `PatternProviderTargetCache.java`, `AEProcessingPattern.java`, `ProcessingPatternEncoding.java`, `PatternEncodingTermMenu.java` |
| `github.com/GlodBlock/ExtendedAE`, branch `1.20.1-forge` | `TileExPatternProvider.java` (`new PatternProviderLogic(this.getMainNode(), this, 36)`), `BlockExPatternProvider.java` (`setSide` wrench rotation), guide markdown |
| Pack 0.0.53.3 files (local instance) | `config/expatternprovider-common.toml`; `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 563–564; AE2 Addons quest localizer strings |
| `extendedae_plus-1.6.4.jar` (local instance), pattern upload (26 Dec 2026) | Guide `assets/extendedae_plus/ae2guide/introduction/features/features.md`; `com/extendedae_plus/mixin/ae2/client/gui/PatternEncodingTermScreenMixin`, `mixin/ae2/menu/ContainerPatternEncodingTermMenuMixin`; `client/ProviderListCache`; `util/{PatternTerminalUtil,PatternProviderDataUtil}`; `util/uploadPattern/{ProviderUploadUtil,RecipeTypeNameConfig}`; `config/ModConfig` (`uniqueProviderAutoUploadEnable`) — see [[#Automatic pattern upload (ExtendedAE Plus)]] |
| Pack 0.0.53.3 files — pattern upload (local instance) | `config/extendedae_plus.yaml` (`uniqueProviderAutoUploadEnable: true`); `config/extendedae_plus/recipe_type_names.json`; `config/extendedae_plus/pinned_providers.json`; `mods/` (no JECharacters jar) |
| `appliedenergistics2-forge-15.4.12.jar` — terminal visibility (local instance) | `PatternProviderLogic.getTerminalGroup` and `registerSetting(Settings.PATTERN_ACCESS_TERMINAL, YesNo.YES)`; `PatternProviderLogicHost.isVisibleInTerminal`; `PatternProviderScreen` (`showInPatternAccessTerminalButton`); `PatternProviderMenu`; lang `gui.ae2.PatternAccessTerminalHint` |
| `ExtendedAE-1.20-1.4.22-forge.jar` — provider GUI (local instance) | `GuiExPatternProvider extends PatternProviderScreen`; `ContainerExPatternProvider extends PatternProviderMenu` |

## Related

- [[Applied Energistics]] — the hub note for AE2 in this pack
- [[Subnets]] — how subnets work, including the interface bypass this provider uses
- [[Potion Brewer]] — the build that uses an Extended Pattern Provider on a subnet
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
