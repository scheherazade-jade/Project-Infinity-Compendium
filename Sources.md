---
type: index
title: Sources
summary: "Every source used in the vault, what it supports and how far it can be trusted."
keywords:
  - sources
  - citations
  - references
  - trust
  - links
---

# Sources

> [!abstract] In one line
> Every source used in the vault, what it supports and how far it can be trusted.

Every source used in this vault, what it supports, and how far it can be trusted. Accessed 12 Dec 2026; 0.0.53.3 update checked 14 Dec 2026.

## On this page

- [[#The pack itself]]
- [[#The mod]]
- [[#Blood Magic]]
- [[#BMAddon (BloodMagic AE2 Addition)]]
- [[#Masterful Machinery]]
- [[#Botania]]
- [[#Water supply machines]]
- [[#Sanguine Neural Networks]]
- [[#AdvancedAE — ME Stock Export Bus]]
- [[#Mutant Monsters]]
- [[#Mystical Agriculture]]
- [[#Light producing blocks]]
- [[#Extended Crafting — Crafting Core]]
- [[#Blocks by colour]]
- [[#Ex Deorum — Porcelain Crucible]]
- [[#NPCs — Enderman]]
- [[#PneumaticCraft — Pressure Chamber]]
- [[#Foods]]
- [[#Flowline]]
- [[#Mob spawners]]
- [[#Spawn eggs]]
- [[#Experience farms]]
- [[#Actually Additions]]
- [[#Apotheosis — enchanting]]
- [[#Armor and weapon upgrades]]
- [[#Gateways]]
- [[#Honeycomb]]
- [[#L_Ender's Cataclysm — Ancient Factory]]
- [[#L_Ender's Cataclysm — Ancient Remnant]]
- [[#Bosses — the boss-bar fights of every world]]
- [[#Hostile Neural Networks and LP per interval]]
- [[#Allthemodium — The Other]]
- [[#Industrial Foregoing — Ether Gas]]
- [[#Industrial Foregoing — Stasis Chamber]]
- [[#Industrial Foregoing — Big Dissolution Chamber]]
- [[#Industrial Foregoing — Fluid Laser Base]]
- [[#Industrial Foregoing: Extra Upgrades — Liquid Sculk Matter]]
- [[#Applied Energistics, Extended Pattern Provider and Potion Brewer]]
- [[#Draconic Evolution]]
- [[#Tools]]
- [[#Not yet checked]]

## The pack itself

| Source | Link | Supports | Trust |
|---|---|---|---|
| ForgeBase — Project Infinity 0.1 pack page | <https://forgebase.johnhalls.com/projectinfinity/> | Pack identity, latest version 0.0.53.3 (released 12 Dec 2026), MC 1.20.1 / Forge, author BOLT_M4G1C, mod count, release list | Fan project by John Hall, built from the published pack files and a running server. Not official. |
| ForgeBase — ArmorPlus guide | <https://forgebase.johnhalls.com/projectinfinity/mods/armorplus> | ArmorPlus 1.20.1-20.2.3 in this pack; crystal ore heights; how crystals and infused crystals work; pack recipe changes | Same as above; heights come from the mod's in-game guide text. |
| ForgeBase — ArmorPlus recipe changes | <https://forgebase.johnhalls.com/projectinfinity/tweaks/armorplus> | Which ArmorPlus recipes the pack rewrites or removes (all armour/weapons; no crystal block recipes) | Same as above. |
| ForgeBase — Just Another Mining Dimension | <https://forgebase.johnhalls.com/projectinfinity/mods/just-another-mining-dimension> | Mining Dimension exists; pack's `config/jamd/mining.json` ore list includes all three Lava Crystal Ore variants | Same as above; config values quoted from the pack. |
| JAMD source, branch `1.20.1` | <https://github.com/nanite/JAMD/tree/1.20.1> | Mining dimension `min_y: -64`, `height: 384`; ore config fed to vanilla `PlacementModifier` codec | Primary source (mod author's repository). |
| Project Infinity 0.1 0.0.53.2 pack zip | <https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip> | KubeJS smelting recipes, Mechanical Empowerer bulk recipes, Powah energizing recipe, `config/jamd/mining.json`, ProjectE EMC files, quest data | Primary pack files, downloaded and read directly (28.5 MB). |
| Project Infinity 0.1 0.0.53.3 pack archive (local copy, 28.4 MB) | Local archive, downloaded 14 Dec 2026 | 0.0.53.3 `overrides/` and `manifest.json`: mod set, recipe/tag/quest/EMC changes, removed Blood Altar guide overrides; compared file-by-file with the 0.0.53.2 zip | Primary pack files, read directly. |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | 0.0.53.3 `overrides/` read again 16 Dec 2026 for the spark-variety notes: `config/botanicalextramachinery/{server,client}.json5`, `botanic.snbt`, `pregenerated_emc.json`, endgame recipe scripts and FAQ | Primary pack files, read directly. |
| Project Infinity 0.1 `mods_info.md` (pack author) | <https://github.com/BOLTMAGIC/Project-Infinity-0.1/blob/main/mods_info.md> | Per-release mod version changes: 0.0.53.3 updated 10 mods, none documented in this vault; Botanical Extra Machinery Reforged went 1.3.0.5 → 1.3.0.7 in 0.0.53.0 | Primary (pack author's changelog). |
| ForgeBase — item pages | <https://forgebase.johnhalls.com/projectinfinity/items/armorplus/block_lava_crystal> (and sibling pages) | Recipes and uses per block, read from the pack's 0.0.53.2 recipe dump | Same as above. The dump is the server's final recipes after KubeJS ran. |

### 0.0.53.3 update — checked 14 Dec 2026

The 0.0.53.3 archive was compared with 0.0.53.2 file by file. What changed, and whether a note here depends on it:

- **Mods:** 10 updated in 0.0.53.3 per `mods_info.md` — Better P2P, Bygone Nether, Collections Of Optimizations, FastChunkGen, Fastvancements, MoogsNetherStructures, Packaged Exact Inputs, Sophisticated Backpacks, Sophisticated Storage, Void Lords. None is documented in this vault. Every mod version quoted by a note is unchanged in the 0.0.53.3 instance's mods folder: Blood Magic 3.3.8-50, Botania 1.20.1-456-FORGE, Botanical Machinery 1.20.1-3.0.10, Botanical Extra Machinery Reforged 1.3.0.7, Masterful Machinery 3-1.20.1-0.1.36.9, Mekanism 10.4.16.80, Hostile Neural Networks 1.20.1-5.3.3, Sanguine Neural Networks 1.20.1-2.0.1, AdvancedAE 1.3.6-1.20.1, ArmorPlus 1.20.1-20.2.3, Applied Botanics Fork 1.5.2, Applied Energistics 2 15.4.12.
- **Recipes and tags:** gear recipes and tags now use `thermal:*_gear` (`replace_items.js`, `tags.js`, `industrialforegoing/add_dissolution_chamber.js`); `mekanism:oxidizing/lithium` and duplicate gear recipes removed (`remove_recipes.js`); Botania's 2×2 cobblestone → `botania:pebble` recipe removed (`mods_recipes/botania/add.js`); `mm:infinity_cell_factory_controller` recipe and assets removed. None of these is cited by a note, and the `remove_recipes.js` entries cited by [[Alchemy arrays]], [[Alchemical Reaction Chamber]], [[Botanical Machinery]] and [[Mana generation]] are unchanged.
- **Quests:** The Beginning's pebble task now asks for `exdeorum:stone_pebble` (`welcome.snbt`); Hostile Neural Networks quest tasks gain `weak_nbt_match: true` (`hostile_neural_networks.snbt`); `ftbquestlocalizer` changes only two CrazyAE2/Endgame description lines. `blood_magic.snbt`, `botania.snbt`, `botanic.snbt` and `ae2_addons.snbt` are unchanged.
- **ProjectE:** `custom_emc.json` adds EMC 0 entries for `ae2:cell_component_1k`, `appflux:core_1k`, `ae2omnicells:omni_cell_component_1k`, `ae2omnicells:complex_omni_cell_component_1k` and `ae2omnicells:quantum_omni_cell_component_1k`; there is still no `armorplus:lava_crystal` entry ([[Lava Crystal Ore]] holds), and `pregenerated_emc.json` is unchanged (the flowers stay EMC 16).
- **Blood Altar guide:** the pack's `kubejs/assets/bloodmagic/.../altar/blood_altar.json` and `kubejs/data/bloodmagic/.../altar/blood_altar.json` overrides were removed in 0.0.53.3. The mod's own `assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json` inside `BloodMagic-1.18-1.20.1-3.3.8-50.jar` carries the same *"Tau Fruit, found via the Edge of the Hidden Realm ritual"* wording, so [[Tau Fruit]] still holds.
- **Other cited pack files:** unchanged — `botanicalmachinery/server.json5`, `botanicalextramachinery/server.json5`, `Mekanism/{general,machine-usage,machine-storage}.toml`, `nuclearcraft/processors.toml`, `industrialforegoing/machine-resource-production.toml`, `bmaddon-common.toml`, `bloodmagic-common.toml`, `sanguine_networks-common.toml`, `jamd/mining.json`, `jei/blacklist.json`, `tooltips.js`, `mechanical_empowerer_*`, `reverse_floating.js`, `add_pedestal_craft.js`, the `sanguine_networks` recipes and `blood_magic/add.js`.

### Game-files audit — 23 Dec 2026

The owner opened the installed game files for the compendium: the PrismLauncher instance folder `Project Infinity 0.1-0.0.52.1` (`instance.cfg`: `ManagedPackName=Project Infinity 0.1-0.0.53.3`; `mods/` holds 373 jars; `kubejs/`, `config/`, the KubeJS data and FTB Quests chapters are the 0.0.53.3 pack's files). The notes marked `pack_version: 0.0.53.2` were re-checked against this instance and their frontmatter moved to 0.0.53.3 / `verified: 2026-12-23` where the checks passed:

- **Mod versions:** every `mod_version` quoted in note frontmatter matches the jar in `mods/` (versions read from each jar's `META-INF/mods.toml`; e.g. `BloodMagic-1.18-1.20.1-3.3.8-50.jar`, `Botania-1.20.1-456-FORGE.jar`, `botanicalextramachinery-1.3.0.7.jar`, `MasterfulMachinery-3-1.20.1-0.1.36.9.jar`, `Mekanism-1.20.1-10.4.16.80.jar`, `sanguine_networks-1.20.1-2.0.1.jar`, `armorplus-1.20.1-20.2.3.jar`).
- **ArmorPlus crystal notes (5):** `armorplus-1.20.1-20.2.3.jar` worldgen JSONs, loot tables and storage recipes; `config/jamd/mining.json`; `kubejs/server_scripts/mods_recipes/armorplus/add.js`; `masterfull_machinery/mechanical_empowerer/mechanical_empowerer_recipes_tier{1,2}.js`; `kubejs/data/powah/recipes/energizing/armorplus/lavacrystal.json`; ProjectE EMC files (no Lava Crystal entry) — all as the notes state.
- **Blood Magic (14 notes):** `config/bloodmagic-common.toml` (sacrifice values, `[sigil_cost]` values, `[Geode Ritual]` values, `makeDungeonRitualCreativeOnly = false`), `config/bmaddon-common.toml`, `kubejs/data/bloodmagic/recipes/{altar/slate.json,meteor/*.json}`, `kubejs/server_scripts/mods_recipes/blood_magic/{add,add_altar,tartaric_gems_souls}.js`, `kubejs/server_scripts/recipe_change/remove_recipes.js` (lines 545, 604, 698) and the BloodMagic jar's 32 `ritual/types/Ritual*.class` classes, recipes and guide entries — all as the notes state. The running game's `logs/latest.log` (launch 23 Dec 06:47) also logs `Guidebook missing ... bloodmagic:arc/reversion/netherite_ingot`, `bloodmagic:array/updraft` and the `bmaddon:` altar/soulforge recipes, matching the pack removals.
- **Botania (Elven Gateway Core, generating-flower notes and indexes, Mechanical Apothecary):** Botania jar recipes and flower counts, `pregenerated_emc.json` (EMC 16), `botanicalextramachinery/server.json5` `Flowers` map, `reverse_floating.js` (52 flowers), `add_pedestal_craft.js` and the matching `remove_recipes.js` lines, `botanic.snbt` metadata — as stated.
- **Masterful Machinery:** `mechanical_empowerer_layout.js`, the two process scripts and `ports_and_controllers.js` line 737 (controller recipe) — one correction: Tier 1 processes mostly run **4 ticks** (`TICKS = 4`), and only the `createRecipe21` family (including Lava Crystal) runs 1 tick; every Tier 2 process is 1 tick. **Fire Attuned**, checked 23 Dec 2026: `fire_attuned/fire_attuned_layout.js` (`mm:fire_attuned_structure1` / `_structure2`), `fire_attuned_recipes_1.js` (`.create('mm:blood_recipe1')` L42), `fire_attuned_recipes_2.js` (`.create('mm:blood_recipe2')` L42), `kubejs/startup_scripts/masterfull_machinery/mm_controller_fire_attuned.js`, `ports_and_controllers.js` L725 (controller recipe), `kubejs/server_scripts/functions.js` L46 (`create3x3`), `masterful_machinery.snbt` quests 3–4 (`3F6F01364D47157D`, `11A1BCC8C45E26A9`), `blood_magic.snbt` quest 48 (`0E6CF1623061ED9A`) and `ftbquestlocalizer/lang/en_us.json`.
- **Mekanism and Sanguine Neural Networks:** `config/Mekanism/{general,machine-usage,machine-storage}.toml`, `config/sanguine_networks-common.toml`, the 35 blanked blood recipes and `add_blood.js` tier tables — as stated.
- **Quest counts corrected from the instance** (`config/ftbquests/quests/chapters/`, 43 chapter files): Masterful Machinery **36** quests (was 35); Botania **80** quests (was 79); Blood Magic chapter has **61** quest objects and **53** quests whose tasks name a `bloodmagic:`/`bmaddon:` item (was "7 quests" and "35"). Corrected in place with dated callouts on the relevant notes.

## The mod

| Source | Link | Supports | Trust |
|---|---|---|---|
| ArmorPlus source, branch `1.20.1` | <https://github.com/sokratis12GR/ArmorPlus/tree/1.20.1> | Block properties, loot tables, tool tags, ore biome modifier, in-game guide text | Primary source (mod author's repository). |

Specific files read:

- `ModBlocks.java` — block registration and IDs.
- `block/APLavaBlock.java` — storage-block properties (hardness 5, blast 1000, light 8).
- `block/ore/CrystalOreBlock.java` and `block/ore/Variant.java` — ore hardness, blast resistance, light per variant.
- `datagen/ModBlockLootTableProvider.java` — drops and silk-touch/fortune behaviour.
- `datagen/ModBlockTagProvider.java` — pickaxe tags and required tool tier.
- `data/armorplus/forge/biome_modifier/ore_lava_crystal*.json` — Overworld-only generation.
- `data/armorplus/worldgen/placed_feature/ore_lava_crystal*.json` — placement counts and height ranges.
- `data/armorplus/patchouli_books/guide_book/en_us/entries/blocks/ore_lava_crystal.json` — the in-game guide's Y bands.

## Blood Magic

| Source | Link | Supports | Trust |
|---|---|---|---|
| ForgeBase — Blood Magic guide | <https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic> | Version 3.3.8-50, LP/sacrifice values, sigil costs, altar/Alchemy Table behaviour, Demon Will, Living Armour, anointments, meteors, dungeon-ritual config, geode values | Fan project, read from the pack's config and in-game guide. Not official. |
| ForgeBase — Blood Magic recipe changes | <https://forgebase.johnhalls.com/projectinfinity/tweaks/blood-magic> | 34 rewritten, 7 added, 2 removed recipes; no ritual construction recipe changed; meteor recipes affect Mark of the Falling Tower | Same as above. |
| ForgeBase — ritual item pages | <https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/masterritualstone> (and siblings) | Pack recipes for Master Ritual Stone, Ritual Stone, Diviner, Weak Activation Crystal; quest links | Same as above. |
| ForgeBase — inscription tool pages | <https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/airscribetool> (and `earthscribetool`, `firescribetool`, `waterscribetool`, `duskscribetool`) | 0.0.53.3 pack recipes: the five altar recipes are mod recipes; each tool used in one Diviner recipe; quest links | Fan project, read from the pack's 0.0.53.3 recipe dump. Not official. |
| ForgeBase — Tau Fruit | <https://forgebase.johnhalls.com/projectinfinity/items/bloodmagic/weak_tau> | Pack recipe dump: no recipe produces Tau Fruit; its six uses | Same as above. The page's at-a-glance line "not an ingredient in any recipe" contradicts its own recipe table; the table is right. |
| Blood Magic source, branch `1.20.1` | <https://github.com/WayofTime/BloodMagic/tree/1.20.1> | The 32 ritual classes, activation costs, crystal levels, will types, Tartaric Gem and Sentient tool behaviour, guide text, rune types and multipliers | Primary source. Its `gradle.properties` says `mod_version=3.3.8-50` — the exact build this pack ships. |
| Minecraft 1.20.1 decompiled source (Mojang mappings), external mirror | <https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/tree/1.20.1> | Vanilla anvil material repair (25% per material), combine (+12%), repair-cost growth, `Item.Properties.defaultDurability`, `TieredItem` repair/enchant hooks, `SwordItem`/`DiggerItem`/`HoeItem` durability costs and `HoeItem` being a `DiggerItem` | Unofficial decompiled mirror of the vanilla 1.20.1 classes; used only for the vanilla mechanics the mod relies on. |
| Guide: Blood Runes | <https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_rune> | The nine functional rune descriptions, their per-rune effects, and the reinforced doubles | Primary source (the mod's own guide). |
| Guide: Routing Nodes | <https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/item_routing> | The four node types, the one-Master rule, the Node Router's 16-block link, the node GUI and filters | Primary source (the mod's own guide). |

Specific files read for the ritual pages:

- `ritual/types/` — the complete list of 32 implemented rituals.
- `ritual/Ritual.java` and `common/item/ItemActivationCrystal.java` — cost/crystal-tier model.
- `ritual/types/RitualWater.java`, `RitualWellOfSuffering.java` — quoted activation/upkeep values.
- `api/compat/EnumDemonWillType.java` — the five Will types.
- `assets/bloodmagic/lang/en_us.json` (generated) — ritual names, functions and Will variant text.
- `patchouli_books/guide/en_us/entries/rituals/` — ritual basics, activation crystals, stones, Diviner, Tinkerer.
- `patchouli_books/guide/en_us/entries/rituals/ritual_list/` — the 32 documented rituals.

Files read for **[[Demon Will crystals]]**:

- `patchouli_books/guide/en_us/entries/demon_will/will_manipulation/` — `demon_will`, `aura`, `crystallized_will`, `aspected_will`, `will_catalysts`, `soul_gem`, `soul_forge`.
- `common/tile/TileDemonCrystallizer.java`, `TileDemonCrystal.java`, `TileDemonCrucible.java`, `TileDemonPylon.java`; `common/block/BlockDemonCrystal.java` — formation, growth rates, catalyst fields, harvest rules, aura caps.
- `ritual/types/RitualCrystalSplit.java`, `RitualCrystalHarvest.java`, `RitualForsakenSoul.java`, `RitualZephyr.java` — split geometry, one-crystal-per-activation limit, catalyst application, pickup.
- `common/item/BloodMagicItems.java`, `ItemCrystalCatalyst.java`, `ItemDemonCrystal.java`; `common/tile/TileSoulForge.java` — tool/catalyst stats, crystal will value, Hellfire Forge will costs.
- Generated recipes `soulforge/{raw,steadfast,corrosive,destructive,vengeful}_catalyst.json` and `*_crystal_block.json`; `alchemytable/tau_oil.json`.
- `assets/bloodmagic/lang/en_us.json` — crystal and block display names; the harvest ritual's own text, which conflicts with its code (noted on the page).

Files read for **[[Tartaric gems]]**:

- `common/item/soul/ItemSoulGem.java` — one-aspect storage, `demonWillType`/`souls` tags, `getMaxWill`/`fillWill` type matching (including the 0-will lock and the `doFill` retune), the right-click `use` transfer of `min(stored, maxWill / 10)` into other gems.
- `common/item/BloodMagicItems.java` — `soulgempetty` (64), `soulgemlesser` (256), `soulgemcommon` (1,024), `soulgemgreater` (4,096).
- `will/PlayerDemonWillHandler.java` — totals from gems and monster souls, `getLargestWillType`, `addDemonWill` excluding the held stack, `consumeDemonWill`.
- `common/item/soul/ItemSentientSword.java`, `ItemSentientPickaxe.java`, `ItemSentientAxe.java`, `ItemSentientShovel.java`, `ItemSentientScythe.java`, `SentientTooltipHelper.java` — attunement, the seven will brackets, per-aspect damage/speed/effects and per-swing drain.
- `common/item/ItemIronThrowingDagger.java` — largest-aspect will drop and its bracket table.
- `common/tile/TileDemonCrucible.java` — 10/tick gem drain, 100-per-type cap, and the powered `willMap` branch whose map nothing in 3.3.8-50 writes to.
- `common/tile/TileSoulForge.java` — gem and soul will totals in input slots 0–4, most plentiful aspect, minimum-souls check and drain, the 1/tick aura-to-Gem-Slot fill (L108-L131, L400-L421), `moveRemainingWillInConsumedInv` (L303-L331) and upgrade recipes.
- `util/helper/InventoryHelper.java`, `impl/BloodMagicCorePlugin.java`, `compat/CuriosCompat.java` — which inventories gem totals search.
- `patchouli_books/guide/en_us/entries/demon_will/will_manipulation/soul_gem.json`, `demonic_items/sentient_sword.json`, `sentient_tools.json` — guide text for gems and Sentient tools.
- `util/Constants.java` — the `souls` (L99) and `demonWillType` (L108) NBT keys.
- `common/item/soul/ItemMonsterSoul.java`, `will/PlayerDemonWillHandler.java`, `util/handler/event/WillHandler.java` — the exact-type monster-soul fill (`fillDemonWillGem`) and the hand-transfer path into `fillWill`.
- `patchouli_books/guide/en_us/entries/demon_will/will_manipulation/{soul_gem,soul_forge,demon_will,aspected_will,aura}.json` — guide text: an EMPTY gem in a Hellfire Forge fills from the chunk aura; the forge's Gem Slot.
- Generated `recipes/soulforge/{petty,lesser,common,greater}tartaricgem.json` — upgrade inputs and minimum drains.
- Pack zips 0.0.53.2 and 0.0.53.3 — `kubejs/server_scripts/mods_recipes/blood_magic/tartaric_gems_souls.js`: gem + Base Monster Soul rebuilt with `{souls}` only, dropping `demonWillType`.

Files read for **[[Sentient tools]]**:

- `common/item/soul/ItemSentientSword.java`, `ItemSentientPickaxe.java`, `ItemSentientAxe.java`, `ItemSentientShovel.java`, `ItemSentientScythe.java`, `SentientTooltipHelper.java` — every per-level/per-aspect array, base constants, the `durability(520)` constructors, repair hooks (crystal tag + tier ingredient), recalculation triggers, wear costs, the Scythe's sweep box and damage formula, its Sharpness allowance, and the tooltip's Raw "Inactive" quirk.
- `will/PlayerDemonWillHandler.java` and `api/compat/EnumDemonWillType.java` — totals across inventories and the `getLargestWillType` loop (its running max is set from Raw once and never updated) and the enum order.
- `util/handler/event/WillHandler.java`, `util/Constants.java`, `client/ClientEvents.java` — soul drops on kill feeding gems, NBT keys, the sword's `active` model property.
- `common/item/BMItemTier.java`, `common/item/BloodMagicItems.java`, generated `data/bloodmagic/tags/items/crystals/demon.json`, `recipes/soulforge/sentient*.json`, `assets/bloodmagic/lang/en_us.json` — tier stats 4/512/6.0/2.0/50, Imbued Slate id `infusedslate`, item registrations, repair tag, recipes and display names.
- `patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_sword.json`, `sentient_tools.json`, `will_manipulation/crystallized_will.json` — guide text: powered by carried will, right-click to update, repair with Crystallized Will, "highly enchantable".
- Vanilla 1.20.1 decompiled source (Mojang mappings, mirror `MCFireworkDev/MinecraftDeobfuscated-Mojang`, tag `1.20.1`): `AnvilMenu.java` (25% per material repair, +12% combine, repair-cost growth), `Item.java` (`defaultDurability` only fills an unset value), `TieredItem.java` (tier repair ingredient and enchantability), `SwordItem.java` / `DiggerItem.java` / `HoeItem.java` (durability costs; `HoeItem` is a `DiggerItem` for `mineable/hoe`).
- Pack 0.0.53.3 instance, checked 19 Dec 2026: `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` (recipes, tag, lang, guide pages and `ItemSentient*` / `PlayerDemonWillHandler` bytecode extracted — the jar matches the GitHub source), `config/bloodmagic-common.toml` (no Sentient settings), `config/universalenchants/minecraft/sharpness.json` (lists `bloodmagic:soulscythe`), `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/infinity_{sword,pickaxe,axe,shovel}.js` (each consumes the matching Sentient tool), `config/ftbquests/quests/chapters/blood_magic.snbt` (Sentient Sword task).

Files read for **[[Tau Fruit]]**:

- `common/block/BlockTau.java` — farmland-only placement, light 9, 8 ages, `TRANSFORM_CHANCE = 0.2`, the cactus-type hit for 2, the `inflate(1, 0, 1)` mob box, `doGrow = !isStrong`, and the `isBonemealSuccess` signature that misses the 1.20.1 override.
- `ritual/types/RitualSimpleDungeon.java`, `ritual/Ritual.java`, `common/item/ItemRitualDiviner.java` — 80,000 LP activation, crystal level 0, the four elemental rune types, and what the base Diviner may place.
- `common/item/BloodMagicItems.java` — `weak_tau`/`strong_tau` as `BlockItem`s, and orb tiers 1–5 against each recipe's `upgradeLevel`.
- Generated loot tables `blocks/weak_tau.json`, `blocks/strong_tau.json`, `chests/simple_dungeon/{farm_parts,farm_tools}.json`, `chests/standard_dungeon/{poor_loot,great_loot}.json` — drop counts, the maturity gate, weights and roll ranges.
- Generated recipes `alchemytable/{tau_oil,mundane_lengthening,average_lengthening,explosive_cell}.json`, `arc/{strengthen_tau,weakbloodshard_tau}.json`, `largebloodstonebrick.json` — inputs, LP, ticks, `upgradeLevel`, bonus-shard chance.
- `patchouli_books/guide/en_us/entries/dungeons/{tau_fruit,lobby}.json` and `utility/bloodstone_bricks.json` — finding, farming, the two varieties, the shard chain.
- Pack zip 0.0.53.2 — `config/ftbquests/quests/chapters/blood_magic.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (the Edge of the Hidden Realm quest text and its strong-Tau task), `kubejs/assets/bloodmagic/.../altar/blood_altar.json` (the pack's own "found via the ritual" wording), `config/bloodmagic-common.toml` (no tau tuning), and the `kubejs/` recipe scripts (none touch a tau recipe).
- Pack zip 0.0.53.3 — the pack's two Blood Altar guide overrides (`kubejs/assets/...` and `kubejs/data/...`) are gone; the quoted wording is still in the mod jar's own `assets/bloodmagic/patchouli_books/guide/en_us/entries/altar/blood_altar.json`; `blood_magic.snbt` and `bloodmagic-common.toml` are unchanged. Checked 14 Dec 2026.

Files read for ritual **selection and execution**:

- `common/item/ItemRitualDiviner.java` — cycling, facing, Diviner tier rule, one-rune-per-use, stone consumption, blocked message.
- `common/item/ItemRitualReader.java` (the Ritual Tinkerer) — the three modes and their right-click behaviour.
- `common/item/ItemActivationCrystal.java`, `common/tile/TileMasterRitualStone.java`, `common/block/BlockMasterRitualStone.java` — crystal levels, binding, activation cost, redstone stop and automatic restart.
- `util/helper/RitualHelper.java` — `canCrystalActivate`; pattern detection.

Files read for **[[Inscription tools]]**:

- `common/item/ItemInscriptionTool.java` — stack size 1, durability 40, `useOn` repaint logic and `hurtAndBreak`, tooltip.
- `common/item/BloodMagicItems.java` — the five `*scribetool` registrations; no Dawn tool.
- `common/block/BlockRitualStone.java`, `common/block/BlockMasterRitualStone.java` — `isRuneType`/`setRuneType` block swap; Master is not a Ritual Stone.
- `ritual/EnumRuneType.java` — seven rune types including Dawn.
- `common/recipe/BloodAltarRecipeProvider.java` and generated `recipes/altar/{air,earth,fire,water,dusk}_tool.json` — recipes, tiers, LP, rates.
- `common/data/GeneratorRecipes.java` and generated `recipes/ritual_diviner_{0,1}.json` — both Diviner recipes.
- `common/item/ItemRitualDiviner.java` — `stacksTo(1)`, no durability.
- `data/bloodmagic/tags/items/arc/{sieve,tool}.json` — Air tool's ARC sieve tag.
- `patchouli_books/guide/en_us/entries/rituals/{ritual_diviner,ritual_stones}.json` — costs, tiers, hand painting, the "never run out" / "last forever" claims that conflict with the code.
- ForgeBase item pages (0.0.53.3, 13 Dec 2026) for the five tools and both Diviners — mod recipes, uses, quests.

Files read for **[[Soul network]]**:

- `patchouli_books/guide/en_us/entries/altar/soul_network.json` — orb capacities, both filling routes, bound-item behaviour.
- `patchouli_books/guide/en_us/entries/altar/blood_altar.json` — altar recipe, knife, tier rune counts.
- `core/data/SoulNetwork.java`, `core/data/BMWorldSavedData.java`, `util/helper/NetworkHelper.java` — per-player storage, add/syphon, damage on shortfall.
- `common/item/ItemBloodOrb.java`, `ItemSigil.java`, `ItemActivationCrystal.java` — binding, 200 LP per right-click, 1 heart, capacity cap.
- `util/helper/PlayerSacrificeHelper.java`, `common/item/ItemSacrificialDagger.java` — knife drains to 10%, 100 LP per HP, altar search box.
- `altar/BloodAltar.java` — orb absorption (altar → orb only; no network syphon), fill rates, capacity and rune multipliers.
- `common/tile/TileAlchemyTable.java` — orb in the side slot picks the network and recipe tier.
- Generated recipes `altar/{weak,apprentice,magician,master,archmage}bloodorb.json`; `recipes/blood_altar.json`; `recipes/sacrificial_dagger.json`.
- `overrides/config/bloodmagic-common.toml` in the pack zip — `sacrificialDaggerConversion = 100`, `defaultSacrificeValue = 25`, per-entity values.

Files read for **[[Alchemy arrays]]**:

- `patchouli_books/guide/en_us/entries/alchemy_array/functional_arrays/` — `arcane_ash` (basics), `crafting_array`, `movement_arrays`, `spike_array`, `time_arrays`.
- `common/item/ItemArcaneAshes.java`, `common/block/BlockAlchemyArray.java`, `common/tile/TileAlchemyArray.java` — drawing, base/catalyst slots, craft trigger, item drops, 20-use ashes.
- `common/alchemyarray/` — `AlchemyArrayEffectCrafting`, `AlchemyArrayEffectBinding`, `AlchemyArrayEffectMovement`, `AlchemyArrayEffectSpike`, `AlchemyArrayEffectDay`, `AlchemyArrayEffectNight`.
- `core/registry/AlchemyArrayRegistry.java`, `impl/BloodMagicRecipeRegistrar.java` — effect selection, partial base match that changes the design.
- Generated recipes `alchemytable/arcane_ash.json`; `array/divinationsigil.json`, `watersigil`, `lavasigil`, `airsigil`, `fastminersigil`, `holdingsigil`, `living_helmet/plate/leggings/boots`, `movement`, `updraft`, `spike`, `day`, `night`.
- Pack `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js` — `bloodmagic:array/updraft` removed.

Files read for **[[Divination sigil]]**:

- `patchouli_books/guide/en_us/entries/alchemy_array/sigil/` — `divination` and `seer`.
- `common/item/sigil/ItemSigilDivination.java`, `ItemSigilBase.java`, `ItemSigil.java` — chat readouts, altar/incense branches, HUD editor, zero LP cost.
- `client/hud/Elements.java`, `client/hud/element/ElementDivinedInformation.java`, `util/helper/InventoryHelper.java` — the 2-line and 5-line panels, the "active slots" rule (Curios + both hands).
- `generated/.../recipes/array/divinationsigil.json`, `array/seersigil.json`, `alchemytable/reagent_sight.json`.

Files read for **[[Alchemical Reaction Chamber]]**:

- `patchouli_books/guide/en_us/entries/utility/alchemical_reaction_chamber.json` — uses and sidedness.
- `common/tile/TileAlchemicalReactionChamber.java` — slots, tanks, tick order (ARC recipe then furnace fallback), progress, tool damage.
- `recipe/RecipeARC.java` — input/tool/fluid/output fields and bonus outputs.
- `compat/jei/arc/ARCRecipeCategory.java`, `ARCFurnaceRecipeCategory.java` — the two JEI categories; the furnace one is built from `SmeltingRecipe`.
- `common/item/BloodMagicItems.java` (tools), `ItemLavaCrystal.java` (50 LP per smelt), `common/tags/BloodMagicTags.java` (tool tags).
- `generated/.../tags/items/arc/tool.json`, `arc/hydrate.json` — the Primitive Hydration Cell is in `arc/hydrate`, included by `arc/tool`, the tag the top face checks.
- `api/compat/EnumDemonWillType.java` — the cosmetic tool will type.
- Pack `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js` — the `bloodmagic:arcfurnace` entry and the netherite reversion removal.

Files read for **[[Runes]]**:

- `block/enums/BloodRuneType.java`, `common/block/BlockBloodRune.java`, `BloodMagicBlocks.java` — the ten rune types, block ids, the reinforced `getRuneCount` of 2, and the unused EFFICIENCY type.
- `altar/AltarTier.java`, `AltarUtil.java`, `AltarUpgrade.java`, `BloodAltar.java` — rune positions and upgrade slots, tier counting, capacity/speed/sacrifice/displacement/orb/acceleration/charging multipliers (L269-L292, L335-L385, L476-L489, L515-L527).
- `impl/BloodMagicCorePlugin.java` — the commented-out Tier 6 crystal capstone, which makes the sixth tier unreachable.
- `common/item/ItemBloodOrb.java` — `getCraftingRemainingItem` returns the orb, so it is a tier gate, not a consumed ingredient.
- `patchouli_books/guide/en_us/entries/altar/blood_rune/` — all nine rune entries; `entries/altar/blood_altar.json` for the tier counts and the Tier-2 cardinal rule.
- Generated recipes `blood_rune_*.json` and `blood_rune_*_2.json` — every base and reinforced recipe.
- `ritual/EnumRuneType.java`, `common/item/ItemRitualDiviner.java` — the seven ritual runes and what the Diviner can paint.
- Pack `overrides/kubejs/server_scripts/mods_recipes/blood_magic/add.js`, `config/ftbquests/quests/chapters/blood_magic.snbt`, `kubejs/assets/ftbquestlocalizer/lang/en_us.json` — the recycling recipes and the Tier 2 / Tier 3 rune quests.

Files read for **[[Generating blood]]**:

- `common/item/ItemSacrificialDagger.java`, `ItemDaggerOfSacrifice.java`, `util/helper/PlayerSacrificeHelper.java` — the normal 200 LP/one-heart tap vs the ceremonial 10%-max-health mode, the Dagger's value × current HP, the 2-block altar box, the FakePlayer guard.
- `ritual/types/RitualWellOfSuffering.java`, `RitualFeatheredKnife.java`, `RitualRegeneration.java` — 1 damage/25 ticks, per-hit sacrifice value, 2 LP upkeep, player thresholds, will modifiers, the healing loop.
- `ritual/Ritual.java` L300-L326 — the `addCornerRunes` / `addParallelRunes` / `addOffsetRunes` helpers, used to reconstruct the Well's 36-rune pattern.
- `common/item/ItemBloodOrb.java` — the 200 LP/one-heart network top-up.
- `patchouli_books/guide/en_us/entries/utility/incense_altar.json` and `common/tile/TileIncenseAltar.java` — tranquility caps, incense, the ceremonial knife.
- `config/bloodmagic-common.toml` (pack) — `sacrificialDaggerConversion = 100`, `defaultSacrificeValue = 25`, per-entity values.
- BMAddon `BloodGeneratorBlockEntity.java`, its guide entry and `config/bmaddon-common.toml` — 1M mB/op, 2.14G FE/op, 1-tick interval, auto-output.
- Pack `config/ftbquests/quests/chapters/blood_magic.snbt` and `ftbquestlocalizer` — the "Endgame Blood generator" quest text.
- ForgeBase [Blood Magic](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic) and [Woot addon](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic-woot-addon) pages — pack version, the Woot upgrade's 10-LP cost.

Files read for **[[Routing nodes]]**:

- `patchouli_books/guide/en_us/entries/demon_will/item_routing/routing_nodes.json` and `node_router.json` — network rules, node GUI and filters, the 16-block link.
- `common/block/BlockRoutingNode.java`, `BlockItemRoutingNode.java` — placement, adjacent-inventory connection, filter drops.
- `common/item/routing/ItemNodeRouter.java` — link range, same-node refusal, master linking and the messages.
- `common/tile/routing/TileMasterRoutingNode.java`, `TileInputRoutingNode.java`, `TileOutputRoutingNode.java`, `TileRoutingNode.java` — transfer cap, input/output direction, filter requirement.
- `altar/BloodAltar.java`, `common/tile/TileAltar.java` — the altar's one slot, the output replacing the input, and the orb's filling mode.
- Filter entries under `.../item_routing/` — Standard, Mod, Tag, Composite and Enchantment filters.

Files read for **[[Tips]]** (Alchemy Table empty bucket, 21 Dec 2026; Blood Magic branch `1.20.1` and the 0.0.53.3 pack zip):

- `common/tile/TileAlchemyTable.java` — slot ids 6 (orb) and 7 (output), default face flags per slot, `getSlotsForFace` / `canPlaceItemThroughFace` / `canTakeItemThroughFace` using `isSlotEnabled`, and `consumeInventory`: `IAlchemyItem` first, then the in-place crafting remainder (`setItem(i, getCraftingRemainingItem(inputStack))`), then durability, then `shrink(1)`.
- `impl/BloodMagicRecipeRegistrar.java` `getAlchemyTable` — equal non-empty input count check and order-independent `Ingredient.test` matching; no Water Sigil substitution.
- `common/item/sigil/ItemSigilWater.java` and `ItemSigilLava.java` — `onConsumeInput` returns the stack, `isStackChangedOnUse` false.
- Generated `data/bloodmagic/recipes/alchemytable/` — `clay_from_sand[_sigil].json`, `leather_from_flesh[_sigil].json`, `reagent_frost.json` / `reagent_frost_water_sigil.json`, `basic/intermediate/advance_cutting_fluid[_sigil].json`, `reagent_water.json`, `reagent_lava.json`, `sigil_water_bucket.json`, `sigil_water_bottle.json`, `sulfur_from_lava.json` / `sulfur_from_sigil.json` — the six sigil alternates, LP/ticks/tier, and the water/lava recipes with no sigil alternate.
- `patchouli_books/guide/en_us/entries/alchemy_table/alchemy_table.json` — the face buttons and the "any Alchemy Table Recipe" wording (conflicts with the generated recipes and code).
- Forge `common/extensions/IForgeItem.java` — `getCraftingRemainingItem(ItemStack)` default returns a one-item `new ItemStack(item)`.
- 0.0.53.3 pack zip — searched `overrides/kubejs/` for `alchemytable`, `watersigil`, `reagent_water` and `water_bucket`; no Blood Magic Alchemy Table recipe override.

## BMAddon (BloodMagic AE2 Addition)

| Source | Link | Supports | Trust |
|---|---|---|---|
| Mod source, branch `1.20.1` | <https://github.com/edgemq/BloodMagicAdditions/tree/1.20.1> | Blood Generator FE → Life Essence, tank, auto-output, config keys; the Blood Altar Assembler's Life Essence use | Primary source (mod author's repository). |
| ForgeBase — BMAddon | <https://forgebase.johnhalls.com/projectinfinity/mods/bmaddon> | Pack ships the mod; the "Endgame Blood generator" quest; Life Essence storage tiers | Fan project, read from the pack. Not official. |
| Pack `config/bmaddon-common.toml` | [0.0.53.2 pack](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | 1,000,000 mB/op, energy 2,147,483,647, tank 2,147,483,647, interval 1 tick, auto-output | Primary pack file. |

## Masterful Machinery

| Source | Link | Supports | Trust |
|---|---|---|---|
| ForgeBase — Masterful Machinery guide | <https://forgebase.johnhalls.com/projectinfinity/mods/masterful-machinery> | Mod version, multiblock mechanics, ports, controller settings, quest chapter, tier ladders | Fan project, read from the pack and in-game guide. Not official. |
| ForgeBase — Mechanical Empowerer Controller | <https://forgebase.johnhalls.com/projectinfinity/items/mm/mechanical_empowerer_controller> | Controller recipe, quest, item id | Same as above. |
| Project Infinity 0.1 0.0.53.2 pack zip | <https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip> | Structure layouts, process recipes, ports, energy and tick values | Primary pack files, read directly. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_{layout,recipes_1,recipes_2}.js`, `ports_and_controllers.js` L725, `kubejs/startup_scripts/masterfull_machinery/mm_controller_fire_attuned.js`, `kubejs/server_scripts/functions.js` (`create3x3`), `config/ftbquests/quests/chapters/{masterful_machinery,blood_magic}.snbt`, `kubejs/assets/ftbquestlocalizer/lang/en_us.json` | Primary pack files, read directly 23 Dec 2026. |

Specific pack files read:

- `kubejs/server_scripts/mods_recipes/masterfull_machinery/mechanical_empowerer/mechanical_empowerer_layout.js` — Tier 1/2 layouts.
- `.../mechanical_empowerer_recipes_tier1.js` and `..._tier2.js` — Lava Crystal processes, FE and tick values.
- `kubejs/startup_scripts/masterfull_machinery/mm_controller_mechanical_empowerer.js` — controller registration.
- `config/mm/pack/data/mm/loot_tables/blocks/mechanical_empowerer_controller.json` — controller block loot.
- `.../fire_attuned/fire_attuned_layout.js` — Tier 1 and Tier 2 Fire Attuned layouts (`portsAnywhere(true)`, 2×2 layers, keys 1–7, C).
- `.../fire_attuned/fire_attuned_recipes_1.js` and `..._recipes_2.js` — Fire Attuned processes, including `mm:blood_recipe1` / `mm:blood_recipe2` (Terrasteel → Life Essence).
- `kubejs/startup_scripts/masterfull_machinery/mm_controller_fire_attuned.js` — controller registration; `kubejs/server_scripts/functions.js` — `create3x3`; `ports_and_controllers.js` L725 — controller recipe.
- `config/ftbquests/quests/chapters/masterful_machinery.snbt` quests 3–4 and `blood_magic.snbt` quest 48 — Fire Attuned quest tasks and text.
- 0.0.53.3 instance pack files, checked 2026-12-23 for [[Fire Attuned]] and [[Blood from Terrasteel]].

Files read for **[[Blood from Terrasteel]]**:

- `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_1.js` L42–L67 and `fire_attuned_recipes_2.js` L42–L67 — `mm:blood_recipe1` (6 Terrasteel + 150,000 FE, 40 ticks → 30,000 mB) and `mm:blood_recipe2` (40 Terrasteel + 1,000,000 FE, 10 ticks → 200,000 mB).
- `config/ftbquests/quests/chapters/blood_magic.snbt` quest 48 (`0E6CF1623061ED9A`, "The second best blood generator") and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (the description lines and per-tick figures).
- `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` (`BloodAltar.class`, `TileAltar.class`, `BloodAltar$VariableSizeFluidHandler.class`) and [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java) — `update()` L269–L289 (transfer loop, 20 × dislocation per `max(20 − acceleration, 1)` ticks), `checkTier()` L485–L493 (1.2^DISPLACEMENT, 10,000 LP capacity, 1,000 mB buffer × capacityMultiplier), `fill()` L691–L736 (writes `fluidInput`), `getCurrentBlood()` (returns the fluid amount = LP), `VariableSizeFluidHandler` L815–L866, and `TileAltar.tick` calling `update()`.
- `config/ftbquests/quests/chapters/blood_magic.snbt` quest 51 (the "3 ways of generating Blood" quest listing the Fire Attuned multiblock among the machines).

## Botania

| Source | Link | Supports | Trust |
|---|---|---|---|
| ForgeBase — Botania guide | <https://forgebase.johnhalls.com/projectinfinity/mods/botania> | Botania 1.20.1-456-FORGE in this pack; 66 changed recipes; quest chapter; config | Fan project, read from the pack. Not official. |
| ForgeBase — mana tool item pages | <https://forgebase.johnhalls.com/projectinfinity/items/botania/mana_tablet> (and `mana_gun`, `dirt_rod`, `cobble_rod`, `terra_pick`, `flight_tiara`) | 0.0.53.3 item pages: sample tool recipes are marked Mod recipe; recipe links and quests | Same as above. |
| ForgeBase — item pages | <https://forgebase.johnhalls.com/projectinfinity/items/botania/alfheim_portal> (and Natura Pylon, Mana Pylon, Mana Pool, Wand of the Forest) | Pack recipes, display names, quests | Same as above. |
| ForgeBase — Botanical Machinery guide | <https://forgebase.johnhalls.com/projectinfinity/mods/botanical-machinery> | Version 1.20.1-3.0.10; machine roster and pack capacities; the "Botanical Machinery + Extra" chapter; one recipe changed and one removed | Fan project, read from the pack and a running game. Not official. |
| ForgeBase — Mechanical Apothecary | <https://forgebase.johnhalls.com/projectinfinity/items/botanicalmachinery/mechanical_apothecary> | Pack recipe unchanged; the block is an ingredient in the Basic Apothecary | Same as above. |
| ForgeBase — Botanical Extra Machinery Reforged | <https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged> | Version 1.3.0.7 (the page summary still says 1.3.0.5; its release table and the pack ship 1.3.0.7 since 0.0.53.0 — corrected 2026-12-14); the four-tier apothecary ladder and its water/craft numbers; the Basic Apothecary recipe | Same as above. |
| ForgeBase — Botanical Extra Machinery Reforged spark item pages and tweaks | <https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/base_spark> (and `malachite_spark`, `saffron_spark`, `shadow_spark`, `crimson_spark`, `aureate_spark`, `mazarine_spark`), <https://forgebase.johnhalls.com/projectinfinity/tweaks/botanical-extra-machinery-reforged> | 0.0.53.3 recipes, 15 changed / 5 removed Extra Machinery recipes, spark chain quests, per-spark pack uses; flags the shaped Base Spark recipe as changed although its displayed ingredients match the mod | Same as above. |
| Botanical Extra Machinery Reforked source, commit `fe7404fcab680352ff6b51c5b725dfd26f44c1ab` | <https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/tree/fe7404fcab680352ff6b51c5b725dfd26f44c1ab> | `mod_version=1.3.0.7`; the seven spark entity/item classes, shared `EntityManaSparkPattern`, `SparkTier` defaults, recipes, Lexica entry, lang, tooltip handler, Extra machinery attachable/Greenhouse classes | Primary source (pack author's fork of LMor's addon; commit matches the 1.3.0.7 jar). |
| Shipped `botanicalextramachinery-1.3.0.7.jar` | <https://www.curseforge.com/minecraft/mc-mods/botanical-machinery-extra-reforked/files/10086839> | Read directly from the jar: spark recipes, Lexica entry, lang names/tooltip string, class entries; matches the source commit | Primary mod jar (CurseForge project listed as *Botanical Machinery Extra Reforked*). |
| Botanical Machinery source, branch `1.20.x` | <https://github.com/ChaoticTrials/BotanicalMachinery/tree/1.20.x> | Apothecary slots, tank, per-craft costs and timing; no-mana gate; recipe and catalyst tag | Primary source (mod author's repository). |
| ForgeBase — Spectrolus | <https://forgebase.johnhalls.com/projectinfinity/items/botania/spectrolus> | Petal-apothecary recipe unchanged by the pack; the floating → normal recipe is pack-added; verified at 0.0.53.2 | Same as above. |
| ForgeBase — Pollidisiac and recipe-chain pages | <https://forgebase.johnhalls.com/projectinfinity/items/botania/pollidisiac> (and `rune_fire`, `rune_lust`, `rune_air`, `rune_earth`, `rune_summer`, `mana_diamond`, `manasteel_ingot`, `mana_powder`), <https://forgebase.johnhalls.com/projectinfinity/tweaks/botania> | 0.0.53.3 final recipes for Pollidisiac and the rune / mana-infusion chain; the Petal Apothecary recipe is the mod's own; Rune of Earth, Mana Diamond and Manasteel Ingot are marked changed by the pack | Fan project, read from the 0.0.53.3 recipe dump. Not official. |
| ForgeBase — Applied Botanics | <https://forgebase.johnhalls.com/projectinfinity/mods/applied-botanics> | Pack ships 1.5.2; ME mana cells, portable cells, Fluix Mana Pool, Mana P2P Tunnel; the 1k cell is the only quest item | Same as above. |
| ForgeBase — Spark and Spark Augment item pages | <https://forgebase.johnhalls.com/projectinfinity/items/botania/spark> (and `spark_upgrade_dispersive`, `spark_upgrade_dominant`, `spark_upgrade_recessive`, `spark_upgrade_isolated`, `spark_changer`) | Pack recipes at 0.0.53.3: Spark changed by the pack (Iron Nugget); the four Augments and the Spark Tinkerer are mod recipes; no recipe uses an Augment | Same as above. The dump is the server's final recipes after KubeJS ran. |
| Botania source, branch `1.20.x` | <https://github.com/VazkiiMods/Botania/tree/1.20.x> | Multiblock, activation, mana costs, elven trades, Lexica text | Primary source. |

Specific files read for **[[Elven Gateway Core]]**:

- `common/block/block_entity/AlfheimPortalBlockEntity.java` — the 5×5 multiblock, `MIN_REQUIRED_PYLONS = 2`, `MANA_COST_OPENING = 200000`, `MANA_COST = 500`, `consumeMana` (equal split), pylon-on-pool rule, invalid-item discard and the bread explosion.
- `common/block/AlfheimPortalBlock.java` — block states.
- `patchouli_books/lexicon/en_us/entries/alfhomancy/intro.json` and the `botania.page.aIntro*` lang strings — the 8+3 frame, 11×11×11 pylon area, Wand of the Forest activation.
- `ManaPoolBlockEntity.java` — 1,000,000 mana per pool (10,000 diluted).
- Generated recipes `alfheim_portal`, `natura_pylon`, `mana_pylon`, `mana_pool`, `glimmering_livingwood_log`, `twig_wand`, `livingwood_twig`.

Files read for **[[Spectrolus]]** (Botania at tag `release-1.20.1-456`, the build the pack ships):

- `common/block/flower/generating/SpectrolusBlockEntity.java` — `WOOL_GEN = 1200`, `SHEEP_GEN = 5000`, `BABY_SHEEP_GEN = 1`, `RANGE = 1`, 16,000 buffer, the white→black cycle, the unconditional wool `discard()` and sheep `setHealth(0)`, the wand HUD colour.
- `api/block_entity/GeneratingFlowerBlockEntity.java`, `SpecialFlowerBlockEntity.java`, `common/helper/DelayHelper.java` — `LINK_RANGE = 6`, `emptyManaIntoCollector`, the 0/5/10-tick soil delay and the 59/60-tick inherent delay the immediate check skips.
- `common/helper/ColorHelper.java` — `isWool` accepts only `minecraft:*_wool`; the per-colour wool map.
- `patchouli_books/lexicon/.../generating_flowers/spectrolus.json` and `challenges/spectrolus_setup.json` with the `botania.page.spectrolus*` / `botania.challenge.spectrolusSetup.desc` lang strings.
- Generated recipes `petal_apothecary/spectrolus.json`, `floating_spectrolus.json`.
- Pack zip 0.0.53.2: `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` (floating → normal for every flower), `config/ProjectE/pregenerated_emc.json` (EMC 16), `config/ftbquests/quests/chapters/botania.snbt` (no quest).

Files read for **[[Generating Flowers]]** and **[[Producing Flowers]]** (same Botania tag):

- `common/block/flower/generating/` — all 13 classes, for the fuel, payment, cycle, buffer and range of each flower, including `EndoflameBlockEntity` (1.5 mana/tick, 0.75× burn time), `KekimurusBlockEntity` (1,800 / 80 ticks), `RafflowsiaBlockEntity` (`STREAK_OUTPUTS`), `DandelifeonBlockEntity` (60 × age, 10-tick simulation) and `ShulkMeNotBlockEntity` (75,000).
- `FluidGeneratorBlockEntity.java` — water `40` ticks at 1 mana/tick, lava `600` at 1; the burn/cooldown loop.
- `RosaArcanaBlockEntity.java` — `MANA_PER_XP = 50`, player and orb paths.
- `common/block/flower/functional/` plus `PureDaisyBlockEntity` and `ManastarBlockEntity` — the 29 producing flowers; the chibi variants are the `*_chibi` registrations.
- `api/block_entity/SpecialFlowerBlockEntity.java` — the enchanted-soil second `tickFlower()` call, `isOvergrowthAffected`, `getModulatedDelay`.
- `common/block/mana/ManaSpreaderBlock.java` (`Variant`: burst 160/160/240/640, capacity, loss), `common/entity/ManaBurstEntity.java` (`calculateBurstVelocity`, 0.2 blocks/tick), `common/block/block_entity/mana/ManaSpreaderBlockEntity.java` (capacity, receive).
- `assets/botania/lang/en_us.json` — `botania.tagline.*` strings, used verbatim as the one-line descriptions.

Files read for **[[Mechanical Apothecary]]** and **[[Botanical Machinery]]**:

- `blocks/tiles/BlockEntityMechanicalApothecary.java` — 21 slots (0 seed, 1–16 inputs, 17–20 outputs), `FLUID_CAPACITY = 8000`, `WORKING_DURATION = 20`, 1,000 mB per craft, one seed per craft, water-only tank that cannot be drained, `canMatchRecipes`, `actAsMana`.
- `blocks/BlockMechanicalApothecary.java` — bucket fill before the menu, horizontal facing, stone properties, `shouldDropInventory = false`.
- `blocks/containers/ContainerMenuMechanicalApothecary.java` — the 4×4 input grid, centre seed slot, 2×2 output.
- `blocks/base/WorkingTile.java`, `RecipeTile.java`, `BotanicalTile.java` — progress, recipe matching and consumption, output space and auto-export, the `manaCap = 0` gate.
- Generated `recipes/mechanical_apothecary.json` and `tags/items/mechanical_apothecary_catalysts.json`; Lexica entry and `lang/en_us.json`.
- Botania `PetalApothecaryBlock.java`, `PetalApothecaryBlockEntity.java`, generated `tags/items/seed_apothecary_reagent.json` — the hand-fed baseline and reagent list.
- LibX `BlockBE.java`, `BaseItemStackHandler.java`, `RecipeHelper.java` — drop-on-break rule, 64-item slot limit, item-count matching.
- Pack `config/botanicalmachinery/server.json5`, `config/botanicalextramachinery/server.json5`, `kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js`, `kubejs/server_scripts/recipe_change/remove_recipes.js`, `config/jei/blacklist.json`, `config/ftbquests/quests/chapters/botanic.snbt`, `kubejs/assets/ftbquestlocalizer/lang/en_us.json`.
- Water supply for the same note: NuclearCraft `PumpBE.java`, generated `pump/water_collector.json`, `compact_water_collector.json`, `dense_water_collector.json`, `Processors.java`, and the pack's `config/nuclearcraft/processors.toml`, `quests/chapters/tips_and_tricks.snbt`, `kubejs/client_scripts/tooltips.js`; Mekanism `TileEntityElectricPump.java`, `MekanismBlockTypes.java` and the pack's `config/Mekanism/general.toml`, `machine-usage.toml`, `machine-storage.toml`; Industrial Foregoing `WaterCondensatorTile.java` and the pack's `config/industrialforegoing/machine-resource-production.toml`.

Files read for **[[Gourmaryllis]]** and **[[Mana generation]]** (same tag):

- `common/block/flower/generating/GourmaryllisBlockEntity.java` in full — `FOOD_MANA_FACTOR = 70`, `FOOD_COOLDOWN_FACTOR = 10`, `MAX_FOOD_VALUE = 12`, `STREAK_MULTIPLIERS`, the `getNutrition()`-based food value, the squared payout, the 6-entry `lastFoods` list (trimmed when `size() >= 7`; corrected 2026-12-18 from "7-deep streak window"), `isSameItemSameTags`, the `index == 0 → 1/++lastFoodCount` collapse and `item.discard()` outside the digesting check.
- `api/block_entity/GeneratingFlowerBlockEntity.java` — `LINK_RANGE = 6`, `addMana` clamped at `getMaxMana()`, `emptyManaIntoCollector`; `api/block_entity/SpecialFlowerBlockEntity.java` — `saveAdditional` calls `writeToPacketNBT` (the streak lives on the block entity) and the Enchanted Soil double tick.
- 0.0.53.3 pack zip, re-checked 2026-12-18 for the strategy section: `overrides/config/botanicalextramachinery/server.json5` (`Flowers` has no Gourmaryllis entry) and `overrides/kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js` (one Gourmaryllis among the Wither Aconite petal ingredients).
- `generating_flowers/gourmaryllis.json` plus the `botania.page.gourmaryllis0-3` strings — one meal at a time, extra food devoured for nothing, steak/apple/bread digest times.
- `common/block/mana/ManaSpreaderBlock.java`, `common/entity/ManaBurstEntity.java` and the 13 generating classes were re-read for the transport/production tables on [[Mana generation]]; the pack zip was checked for EMC 16 and the absence of a quest.
- For the machinery section of [[Mana generation]]: `overrides/config/botanicalmachinery/server.json5` (capacities), `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js` (the five removed Infuser recipes), `overrides/kubejs/data/botanicalextramachinery/recipes/cells/mana_storage_cell_*m.json` (cell tiers), and `modlist.html` (Applied Botanics Fork 1.5.2, Botanical Machinery, Botanical Machinery Extra Reforked).

Files read for **[[Kekimurus]]** (same tag):

- `common/block/flower/generating/KekimurusBlockEntity.java` — `mana = 1800`, `ticksExisted % 80 == 0`, `RANGE = 5`, the room-for-1,800 gate, the `CakeBlock.BITES` increment and `removeBlock` past six, `getMaxMana() = 9001`.
- `generating_flowers/kekimurus.json` and `botania.page.kekimurus0` — the placed-cake premise.
- Generated recipe `petal_apothecary/kekimurus.json`.
- `api/block_entity/SpecialFlowerBlockEntity.java` — `ticksExisted++` inside `tickFlower`, which is why Enchanted Soil halves the real-time cycle.

Files read for **[[Narslimmus]]** (same tag):

- `common/block/flower/generating/NarslimmusBlockEntity.java` — `MANA_BASE = 1200`, `manaForSize` = `1200 × 2^size` capped at 4, `RANGE = 2`, the 5-tick check, `slime.discard()`, and `onSpawn`'s `isSlimeChunk` test.
- `mixin/NaturalSpawnerMixin.java` — the `@ModifyArg` on `spawnCategoryForPosition`, which is why only natural-spawner slimes count.
- `Forge/.../internal_caps/ForgeInternalEntityCapabilities.java` — the saved `NarslimmusComponent` flag.
- `common/item/SlimeInABottleItem.java` — the slime-chunk query reused as an in-game check.
- `generating_flowers/narslimmus.json`, `botania.page.narslimmus0`, and the generated recipe `petal_apothecary/narslimmus.json`.

Files read for **[[Rosa Arcana]]** (same tag):

- `common/block/flower/generating/RosaArcanaBlockEntity.java` — `MANA_PER_XP = 50`, `RANGE = 1`, the 6,000 buffer, the player → orb → item order, `giveExperiencePoints(-1)`, the orb `value × 50` and count decrement, and the grindstone-copy `getEnchantmentXpValue` / `removeNonCurses`.
- `generating_flowers/arcanerose.json` and `botania.page.arcanerose0` — the three sources.
- Generated recipe `petal_apothecary/rosa_arcana.json`.

Files read for **[[Pollidisiac]]** (Botania tag `release-1.20.1-456`, the build the pack ships; 18 Dec 2026):

- `common/block/flower/functional/PollidisiacBlockEntity.java` in full — `RANGE = 6`, `MANA_COST = 12`, `getMaxMana() = 120`, the `Mode` enum (`FEED_ADULTS`, `FEED_BABIES`, `FEED_ALL`), `onUsedByWand`, `getRadius` / `getSecondaryRadius`, `getItems` (around `getBlockPos`) vs `getAnimals` (around `getEffectivePos`), the adult / baby / brown-mooshroom branches, `setInLoveTime(1200)`, `botania_setLoveCause(null)`, `EntityHelper.shrinkItem`, `addMana(-MANA_COST)`, and the `WandHud` mode text.
- `api/block_entity/FunctionalFlowerBlockEntity.java` — `LINK_RANGE = 10`, `drawManaFromPool()`, the 120-mana clamp; `BindableSpecialFlowerBlockEntity.java` — nearest-pool auto-bind on `ticksExisted == 1`.
- `api/block_entity/SpecialFlowerBlockEntity.java` — `getModulatedDelay()` (0 / 5 podzol / 10 mycelium) and the Enchanted Soil second `tickFlower()`; `common/helper/DelayHelper.java` — `FUNCTIONAL_INHERENT_DELAY = 60`; `common/internal_caps/ItemFlagsComponent.java` — `timeCounter` increments every tick; `common/helper/EntityHelper.java` — `shrinkItem`.
- `common/block/BotaniaFlowerBlocks.java` — Pollidisiac registration (no chibi; `MobEffects.DIG_SPEED, 369` stew effect); `Forge/src/main/java/vazkii/botania/forge/block/ForgeSpecialFlowerBlock.java` — the `FlowerBlock` superclass.
- Lexica `functional_flowers/pollidisiac.json`, `basics/flowers.json`, `basics/rune_altar.json` and the `botania.page.pollidisiac*` / `botania.page.flowers*` / `botaniamisc.pollidisiac.*` strings in `assets/botania/lang/en_us.json`.
- Generated `recipes/petal_apothecary/pollidisiac.json`, `recipes/floating_pollidisiac.json`, `recipes/runic_altar/{fire,air,earth,summer,lust}.json`, `recipes/mana_infusion/{mana_powder_dust,manasteel,mana_diamond}.json`, `tags/items/petals/{red,pink,orange}.json`, `tags/items/seed_apothecary_reagent.json`.
- Pack 0.0.53.3 zip: `overrides/kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` (the only KubeJS match for `pollidisiac`), `overrides/config/ProjectE/pregenerated_emc.json` (`botania:pollidisiac` 16), `overrides/config/ftbquests/quests/chapters/botania.snbt` (no Pollidisiac task); searched `overrides/` for `pollidisiac` and recipe overrides of the runes / mana infusions (none beyond the floating reversal).
- ForgeBase 0.0.53.3 pages: `items/botania/pollidisiac`, `rune_fire`, `rune_lust`, `rune_air`, `rune_earth`, `rune_summer`, `mana_diamond`, `manasteel_ingot`, `mana_powder`, and `tweaks/botania` (changed list names Rune of Earth, Mana Diamond and Manasteel Ingot).

Files read for **[[Spark Augments]]**, **[[Dispersive]]**, **[[Dominant]]**, **[[Recessive]]** and **[[Isolated]]** (Botania tag `release-1.20.1-456`, the build the pack ships):

- `common/entity/ManaSparkEntity.java` — `TRANSFER_RATE = 1000`, the 12-block scan box, `tick` (Dispersive player/item scan and one-item-per-tick charge; Dominant refresh while not full; outgoing/inbound transfer loops and share maths; the default/Isolated branch), `updateTransfers` (Recessive targets NONE/DISPERSIVE, Dominant sources NONE on `ManaPool`), `filterTransfers` (the `ManaPool` source check and the `!(arecv instanceof ManaPool)` keep-clause), `interact` (apply if `NONE`, dye, Phantom Ink, Wand of the Forest), `setUpgrade`, `dropAndKill`, save/load.
- `api/mana/spark/SparkHelper.java` — `SPARK_SCAN_RANGE = 12` and same-colour spark scan.
- `api/mana/spark/SparkUpgradeType.java`, `common/item/SparkAugmentItem.java`, `common/item/BotaniaItems.java` — the four upgrade types, item ids, banner-pattern tags.
- `common/item/ManaSparkItem.java`, `common/entity/SparkBaseEntity.java` — placement, offhand dye, default network colour, attach position.
- `common/block/SparkTinkererBlock.java`, `common/block/block_entity/SparkTinkererBlockEntity.java` — horizontal adjacency, right-click insert/remove, redstone rising-edge swap, stack size 1, `canPlaceItem`, comparator ordinal + 1.
- `common/block/block_entity/mana/ManaPoolBlockEntity.java`, `common/block/block_entity/TerrestrialAgglomerationPlateBlockEntity.java`, `common/block/block_entity/ManaEnchanterBlockEntity.java` — `SparkAttachable` implementations and `registerTransfer` from block side.
- `common/item/ManaTabletItem.java`, `common/item/equipment/bauble/BandOfManaItem.java`, `common/item/equipment/bauble/GreaterBandOfManaItem.java`, `common/item/equipment/tool/terrasteel/TerraShattererItem.java`, `common/item/ManaMirrorItem.java`, generated tag `tags/items/terra_pick_blacklist.json` — which ManaItems accept Dispersive charging (`botania:spark` is in the Terra Shatterer blacklist; the Mana Mirror refuses).
- Lexica `mana/sparks.json`, `mana/spark_upgrades.json`, `mana/spark_changer.json` and `assets/botania/lang/en_us.json` — item names, page text, taglines, the Mana Pools rule and banner strings.
- Generated recipes `spark.json`, `spark_changer.json`, `spark_upgrade_{dispersive,dominant,recessive,isolated}.json`; `runic_altar/{water,fire,earth,air}.json`; `elven_trade/pixie_dust.json`; tag `tags/items/manasteel_ingots.json`.
- Pack zip 0.0.53.2: `overrides/kubejs/server_scripts/recipe_change/replace_items.js` (Spark gold nugget → iron nugget), `overrides/kubejs/data/botania/recipes/runic_altar/water.json` (Rune of Water uses Mana String), `overrides/config/ftbquests/quests/chapters/botania.snbt` (quest 42 Sparks, quest 55 Spark Augments, quest 80 Mana Collector), `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json`, `overrides/config/ProjectE/pregenerated_emc.json` (`botania:spark` 1,580; no Augment or Spark Tinkerer entries), `overrides/kubejs/assets/kubejs/guides/kubejs/guide/faq/07.faq_mana_transport_botania.md`; checked for any other `spark_upgrade` / `spark_changer` recipe override (none).
- 0.0.53.3 checks on 16 Dec 2026: `mods_info.md` (Botania not in the 0.0.53.3 update list; 456 already current), main-branch `replace_items.js` still has the Spark gold → iron swap and `botania.snbt` still has quest 55; ForgeBase item pages verified for 0.0.53.3 (13 Dec 2026) list the Spark as pack-changed and the four Augments / Spark Tinkerer as mod recipes.

Files read for **[[Spark Varieties]]**, **[[Base Spark]]**, **[[Malachite Spark]]**, **[[Saffron Spark]]**, **[[Shadow Spark]]**, **[[Crimson Spark]]**, **[[Aureate Spark]]** and **[[Mazarine Spark]]** (Botanical Extra Machinery Reforged 1.3.0.7, source commit `fe7404f` and the shipped jar):

- `src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java` — shared spark tick: `TRANSFER_RATE` default, Dispersive player/item loop using `getSparkItem()`, Dominant `transfersTowardsSelfToRegister` one-donor-per-tick registration, outgoing transfer loop and `manaTotal = min(TRANSFER_RATE × transfers.size(), receiver mana)`, the `ExtraBotanicalTile` / `BlockEntityGreenhouse` send condition at L231, `updateTransfers` (Recessive targets NONE/DISPERSIVE, Dominant sources NONE on `ManaPool`), `filterTransfers`, `interact`, `dropAndKill`, `registerTransfer`.
- The seven `Entity{Base,Malachite,Saffron,Shadow,Crimson,Aureate,Mazarine}ManaSpark.java` — each sets `TRANSFER_RATE` from its `LibXServerConfig.SparkTier` field and returns its item from `getSparkItem`.
- The seven `Items/Item{Base,Malachite,Saffron,Shadow,Crimson,Aureate,Mazarine}ManaSpark.java` — top-face `useOn` placement, no offhand dye, entity spawn at +0.5/+1.25/+0.5.
- `config/LibXServerConfig.java` L14-L25 — `SparkTier` defaults (1000, 25000, 100000, 500000, 1000000, 2500000, 5000000); `events/TooltipHandler.java` — `Transfers %s mana` tooltip; `util/NumberFormatter.java` — dot-separated formatting.
- `ModItems.java`, `ModEntities.java`, `core/LibNames.java`, `core/LibResources.java` — item/entity registration and names; `blocks/base/ExtraBotanicalTile.java` (implements `ManaPool`, `SparkAttachable`; `actAsMana`, attachable checks) and `blocks/tiles/BlockEntityGreenhouse.java` (subclass referenced by the transfer condition); `blocks/pattern/BlockEntityRunicAltarPattern.java` (`BotaniaRecipeTypes.RUNE_TYPE` support on Extra Runic Altars).
- `src/main/resources/data/botanicalextramachinery/recipes/` and the jar: `base_spark_shapeless.json`, generated `base_spark.json`, `runic_altar/{malachite,saffron,shadow,crimson,aureate,mazarine}_spark.json`, `catalyst_speed.json`, `catalyst_mana_infinity.json`; Lexica `assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json`; `assets/botanicalextramachinery/lang/en_us.json`; `CHANGELOG.md`.
- 0.0.53.3 pack zip: `overrides/config/botanicalextramachinery/server.json5` (no `SparkTier` section), `client.json5` (`formattedNumberSuffix: false`), `overrides/config/ftbquests/quests/chapters/botanic.snbt` (seven spark quests chain), `overrides/config/ProjectE/pregenerated_emc.json` (only `botanicalextramachinery:base_spark` 1,580), `overrides/kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/{creative_mana_batterie,creative_thruster,creative_vending_upgrade,infinity_mana_catalyst}.js`, `recipe_change/{replace_items.js,remove_recipes.js}` (Rune of Winter; catalyst_mana_infinity removal), `kubejs/assets/kubejs/guides/kubejs/guide/faq/07.faq_mana_transport_botania.md`; searched for any recipe override touching the seven spark items (none besides the pack's endgame uses).
- ForgeBase checked for 0.0.53.3 (13 Dec 2026): the seven spark item pages and the `botanical-extra-machinery-reforged` tweaks page (changed/removed recipe list).

Files read for **[[Tips]]** (Warp Lens + Bore Lens + Force Relay, 16 Dec 2026; Botania tag `release-1.20.1-456` and the 0.0.53.3 pack zip):

- `common/item/lens/WarpLens.java` — bound-relay mapping lookup, `entity.setPos(dest.getCenter())`, `burst.setCollidedAt(dest)`, `burst.setWarped(true)`; an unbound relay kills the burst.
- `common/item/lens/BoreLens.java` — `warpItems` = composite is `lensWarp`, `canWarp` also accepts a Warp source lens, `doWarp = warpItems && !sourceless`, the `ManaSpreaderBlockEntity` source check, drop at source centre plus the inverse firing direction, the `!burst.hasAlreadyCollidedAt(collidePos)` gate, `mana >= 24`, harvest-level table.
- `common/item/lens/LensItem.java`, `common/crafting/recipe/CompositeLensRecipe.java` — base lens before composite in `collideBurst`, `Composite Lens: <first> <second>` name, shapeless first-in-slot-order base lens; generated tag `tags/items/lens_glue.json` (`#forge:slimeballs`, `minecraft:honey_bottle`).
- `common/block/ForceRelayBlock.java`, `common/item/WandOfTheForestItem.java` — `onUsedByWand` bind-mode relay record, `tryCompletePistonRelayBinding` mapping put, per-level `WorldData`, default bind mode on, function-mode beam when bound.
- `common/entity/ManaBurstEntity.java`, `common/block/block_entity/mana/ManaSpreaderBlockEntity.java` — `onReceiverImpact` refuses `hasWarped()`, `tryShootBurst` needs `receiver != null || redstone`.
- `test/item/lens/BoreWarpLensTest.java` and the `bore_warp_relay_interaction.snbt` template — both orders; `WarpForceTest.java` read for comparison.
- Lexica `ender/piston_relay.json` and the `botania.page.elvenLenses3` / `botania.page.pistonRelay0-1` strings — the wording "the Bore Lens must be first".
- 0.0.53.3 pack zip: `overrides/config/botania-common.toml` (`harvestLevels.boreLens = 3`), searched `overrides/kubejs/` for lens / Force Relay recipe overrides (none).
- Recipes: generated `lens_normal.json` (Forge — Mana Lens), `lens_mine.json` (Bore Lens), `lens_warp.json` (Warp Lens), `elven_trade/pixie_dust.json` (1 Mana Pearl → 1 Pixie Dust); `Forge/src/main/java/vazkii/botania/forge/data/ForgeRecipeProvider.java` (Mana Lens recipe); `common/crafting/recipe/SplitLensRecipe.java` (split back); pack searched for KubeJS overrides of these recipes (none).
- Excess-mana note: `common/block/mana/ManaVoidBlock.java` (`ManaReceiverImpl`, `canReceiveManaFromBursts() = true`), `ForgeCommonInitializer.java` (`MANA_RECEIVER` capability registration), generated `recipes/mana_void.json`; `common/block/mana/ManaSpreaderBlock.java` (`Variant` burst mana 160/160/240/640, pre-loss 60/60/80/120 ticks, loss per tick 4/4/4/20); `common/entity/ManaBurstEntity.java` (`onReceiverImpact` returns false for `hasWarped()`, tick loss and discard); pack searched for `mana_void` overrides (none).

Files read for **[[Flowers]]** — where Botania flowers can be planted (17 Dec 2026; Botania tag `release-1.20.1-456`, the 0.0.53.3 instance and the vanilla 1.20.1 client jar):

- `common/block/BotaniaFlowerBlock.java`, `BotaniaDoubleFlowerBlock.java`, `common/block/decor/FlowerMotifBlock.java`, `common/block/decor/FloatingFlowerBlock.java`, `common/block/BotaniaWaterloggedBlock.java` — flower superclasses and the floating form's lack of `canSurvive`/`mayPlaceOn`.
- `Forge/src/main/java/vazkii/botania/forge/block/ForgeSpecialFlowerBlock.java` — `mayPlaceOn` returns true for `BotaniaBlocks.redStringRelay` or `super.mayPlaceOn`; compiled jar bytecode matches.
- `Xplat/src/main/java/vazkii/botania/mixin/BushBlockMixin.java` — `mayPlaceOn` HEAD returns true for `EnchantedSoilBlock` and `BotaniaGrassBlock`; compiled jar bytecode matches.
- `common/block/BotaniaBlocks.java` — `enchantedSoil`, the six `BotaniaGrassBlock` registrations (`dry`, `golden`, `vivid`, `scorched`, `infused`, `mutated`), `redStringRelay = new RedStringSpooferBlock(...)`; generated `data/minecraft/tags/blocks/dirt.json` (six Botania grasses); `data/botania/tags/blocks/{mystical_flowers,shiny_flowers,double_mystical_flowers,mini_flowers}.json`.
- Rechiseled source, branch `forge-1.20`: `src/main/java/com/supermartijn642/rechiseled/mixin/BushBlockMixin.java` and `src/generated/resources/data/minecraft/tags/blocks/dirt.json`; shipped `rechiseled-1.2.6-forge-mc1.20.1.jar` bytecode matches — the `isFaceSturdy(level, pos, Direction.UP)` check and the 81 dirt entries.
- 0.0.53.3 instance mods folder, every `data/minecraft/tags/blocks/dirt.json`: Botania 1.20.1-456-FORGE (6), allthemodium 2.5.8 (2), chipped 3.0.7 (66), industrial-foregoing 3.5.28 (1), rechiseled 1.2.6 (81), twilightforest 4.3.2508 (1); `lang/en_us.json` for display names; block classes and models checked for full-cube shapes (Twilight Forest Uberous Soil is 15/16 high, Industrial Foregoing's Hydroponic Bed uses Titanium `BasicBlock` without custom boxes, Chipped models are `cube_all`/`cube_column`).
- Vanilla 1.20.1 client jar (SRG) — `BushBlock.m_6266_`/`m_7898_`, `DoublePlantBlock.m_7898_`, `Blocks`, `BlockTags`, `FarmBlock`, `MudBlock`, `MangroveRootsBlock`, `SupportType.FULL`, `Block.m_49918_`; read with `javap` from the local Prism instance. The `isFaceSturdy(UP)` shape results (full cube true; 15/16, 14/16 and a bottom slab false; a top slab true) were run on the vanilla `Shapes`/`VoxelShape` classes.

Files read for **[[Mana spending tools]]** (Botania tag `release-1.20.1-456`, the build the pack ships; 23 Dec 2026):

- `common/impl/mana/ManaItemHandlerImpl.java` — inventory/offhand/accessory draw order, exact vs partial requests, `getFullDiscountForTools` (armour discount + `unbreaking * 0.05F`), `hasProficiency`.
- `common/item/equipment/tool/ToolCommons.java` — `damageItemIfPossible`: mana-absorbed durability and the `1/(Unbreaking + 1)` payment roll.
- `common/item/ManaTabletItem.java`, `common/item/equipment/bauble/BandOfManaItem.java`, `common/item/equipment/bauble/GreaterBandOfManaItem.java`, `common/item/ManaMirrorItem.java`, `common/block/block_entity/mana/ManaPoolBlockEntity.java`, `common/crafting/recipe/ManaUpgradeRecipe.java`, `ShapelessManaUpgradeRecipe.java` — 500,000 / 2,000,000 capacities, 1,000 × (1 + bellows) pool transfer, mirror binding/backlog, mana-preserving upgrade.
- `common/item/ManaBlasterItem.java`, `common/item/lens/{Potency,Velocity,Messenger}Lens.java` — 120-mana burst, 30-tick cooldown and Haste formula, lens cost modifiers, six-slot clip.
- `common/item/rod/` — all thirteen rod classes for the cost, cooldown, range and proficiency constants, including `MoltenCoreRodItem` (`COST = 300`, `COST_PER_TICK = 30`, only 30 deducted on completion), `ShiftingCrustRodItem` hardness formula and range, `BifrostRodItem` 600/960-tick lifetime.
- `common/item/equipment/tool/terrasteel/{TerraShattererItem,TerraBladeItem,TerraTruncatorItem}.java` — ranks 0/10k/1M/10M/100M/1B, rank drain 1–5/tick, area maths, 100-mana durability, 100-mana beam and 33-per-hit, truncator range 32 / leaves 3 / 10 blocks per tick.
- `common/item/equipment/armor/{manasteel,elementium,terrasteel,manaweave}/` and `common/item/equipment/tool/{manasteel,elementium}/`, `bow/`, `VitreousPickaxeItem.java`, `StarcallerItem.java`, `ThundercallerItem.java` — 60/30 tool, 70 armour, Manaweave Cowl 30, repair doubles, Livingwood/Crystal 40/200, Terra 100, Starcaller 120, Thundercaller 60, Glass Pick 160; set discounts 10/10/20/40%.
- `common/item/equipment/bauble/{FlugelTiaraItem,SojournersSashItem,RingOfChordataItem,RingOfTheMantleItem,InvisibilityCloakItem,ThirdEyeItem,TaintedBloodPendantItem,CharmOfTheDivaItem,BenevolentGoddessCharmItem}.java`, `common/item/relic/{EyeOfTheFlugelItem,FruitOfGrisaiaItem,KeyOfTheKingsLawItem,RingOfLokiItem}.java`, `common/item/AstrolabeItem.java`, `common/item/EnderHandItem.java` — per-use bauble/relic/utility costs (35/tick Tiara, 10/block Eye, 3/tick Chordata, 5/swing Mantle, 2/tick Cloak, 2 Third Eye, 250 Diva, 1,000 Goddess, 500/tick Fruit, 150/sword Key, Loki cursor formula, Astrolabe 320 × size, Hand of Ender 250/5,000/5).
- Lexica `mana/{mana_tablet,mana_mirror}.json`, `mana/mana_ring.json`, `tools/*.json`, `baubles/*.json`, `ender/flight_tiara.json`, `alfhomancy/*.json`, plus `assets/botania/lang/en_us.json` — names, page text and taglines.
- 0.0.53.3 pack zip: `overrides/config/botania-common.toml` (`enderPickpocket = true`, `relics = true`, `harvestLevels.boreLens = 3`), `overrides/kubejs/server_scripts/mods_recipes/botania/add.js` (six Dice of Fate → relic `.noShrink()` recipes), `overrides/kubejs/data/botania/recipes/runic_altar/water.json` (Mana String in place of the Fishing Rod), `overrides/config/ftbquests/quests/chapters/botania.snbt` and `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json` (quests 27, 29–30, 33–34, 49, 65, 67, 68, 69–75; the 1,400 mana/s Flugel Tiara text), `overrides/config/mythicbotany.json5` (Alfsteel 5,200/100 armor, 4,600/200 tools), and a KubeJS search for overrides on the tool/rod/Band/Tablet/Mirror items (none besides ingredient uses).
- MythicBotany source `master` (1.20.1-4.0.4): `alftools/{AlfsteelPick,AlfsteelSword,AlfsteelAxe,AlfsteelArmor,AlfsteelHelm,GreatestManaRing}.java`, `bauble/ItemAndwariRingCursed.java`; ForgeBase item pages for `mana_tablet`, `mana_gun`, `dirt_rod`, `cobble_rod`, `terra_pick` and `flight_tiara` (sample recipes marked Mod recipe).

## Water supply machines

| Source | Link | Supports | Trust |
|---|---|---|---|
| NuclearCraft Neoteric source, branch `1.20` | <https://github.com/igentuman/NuclearCraft-Neoteric/tree/1.20> | Pump 1,000,000 mB tank; collector recipes at 200 / 2,000 / 10,000 mB; catalyst behaviour | Primary source (mod author's repository). |
| Pack `config/nuclearcraft/processors.toml`, `tips_and_tricks.snbt`, `kubejs/client_scripts/tooltips.js` | [0.0.53.2 pack](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | Pump `base_time` 200 and `base_power` 50; the "Infinite Water" quest; the collector tooltip numbers | Primary pack files, read directly. |
| Mekanism source, branch `1.20.x` | <https://github.com/mekanism/Mekanism/blob/1.20.x/src/main/java/mekanism/common/tile/machine/TileEntityElectricPump.java> | Pump 10,000 mB tank, `BASE_TICKS_REQUIRED = 19`, 1,000 mB per operation, 256 mB/t top output; with `pumpWaterSources = false` the source block stays in place (corrected 2026-12-12: this makes water **infinite**, not unavailable) | Primary source. |
| Pack `config/Mekanism/general.toml`, `machine-usage.toml`, `machine-storage.toml` | [0.0.53.2 pack](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | `pumpWaterSources = false`, `maxPumpRange = 80`, `pumpHeavyWaterAmount = 10`; 100 FE/t usage; 40,000 FE buffer | Primary pack files. |
| Industrial Foregoing source, branch `1.20` | <https://github.com/InnovativeOnlineIndustries/Industrial-Foregoing/blob/1.20/src/main/java/com/buuz135/industrial/block/resourceproduction/tile/WaterCondensatorTile.java> | Two-source minimum; `water × 100` mB per operation, `× 50` without power | Primary source. |
| Pack `config/industrialforegoing/machine-resource-production.toml` | [0.0.53.2 pack](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | 100-tick operation, 1,000 FE per operation, 16,000 mB tank | Primary pack file. |

## Sanguine Neural Networks

| Source | Link | Supports | Trust |
|---|---|---|---|
| Mod source, branch `1.20.1` | <https://github.com/MtcLeo05/Sanguine-Neural-Networks/tree/1.20.1> | `mod_version` 2.0.1; the block, the wrench, both recipe types, the tick loop, catalyst and model handling, config defaults | Primary source (mod author's repository). |
| ForgeBase — Sanguine Neural Networks guide | <https://forgebase.johnhalls.com/projectinfinity/mods/sanguine-neural-networks> | Mod version in the pack, pack tier tables, config values, quests | Fan project, read from the pack and a running game. Not official. |
| Project Infinity 0.1 0.0.53.2 pack zip | <https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip> | The pack's four blood tiers, the two Infinity catalysts, the config file | Primary pack files, read directly. |
| Hostile Neural Networks `model_tiers` | <https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20/src/main/resources/data/hostilenetworks/model_tiers> | Data needed per model tier (6 / 54 / 354 / 1254); the pack overrides none of these | Primary source. |
| Blood Magic `altar/BloodAltar.java` | <https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L479> | Sacrifice multiplier = 0.10 per Rune of Sacrifice | Primary source. |
| Forge `MultiPlayerGameMode` patch | <https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/patches/minecraft/net/minecraft/client/multiplayer/MultiPlayerGameMode.java.patch> | Sneaking skips the block's `use`, which is how the Wrench is reached | Primary source. |

Specific files read for **[[Sanguine Neural Networks]]**:

- `block/entity/VSBlockEntity.java` — two slots, FE per tick, the three stalls, altar lookup, catalyst and model resolution, data per cycle.
- `block/VSBlock.java`, `block/menu/VSacrificerMenu.java` — GUI on right-click, the slot 0/1 restrictions, drops on break.
- `item/WrenchItem.java` — altar position and dimension in NBT, the four messages.
- `datagen/ModRecipeProvider.java` — the two crafting recipes plus the mod's own default blood and catalyst values.
- `recipe/ModelRecipe.java`, `recipe/CatalystRecipe.java` — the JSON shape of both recipe types, the extra-tier extrapolation.
- `compat/ExtraHnnCompat.java` — combined models: ×10 energy, blood summed and extrapolated.
- Pack `overrides/config/sanguine_networks-common.toml` — 250 ticks, 15,000,000 FE, data 1, `faulty_data` false.
- Pack `overrides/kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` — the four blood tiers and the two Infinity catalysts.
- Pack `overrides/kubejs/data/sanguine_networks/recipes/blood/*.json` — 35 empty placeholders that blank every default.
- Pack `overrides/kubejs/data/sanguine_networks/recipes/catalyst/barrier.json` — the blanked Barrier catalyst.

## AdvancedAE — ME Stock Export Bus

| Source | Link | Supports | Trust |
|---|---|---|---|
| Mod source, branch `forge/1.20.1` (`mod_version` 1.3.6-1.20.1) | <https://github.com/pedroksl/AdvancedAE/tree/forge/1.20.1> | ME Stock Export Bus exact-count logic, GUI amount setting, filter capacity, upgrades, recipe, guide text | Primary source (mod author's repository). |
| ForgeBase — AdvancedAE | <https://forgebase.johnhalls.com/projectinfinity/mods/advancedae> | Pack ships AdvancedAE 1.3.6-1.20.1 (in 0.0.53.2 as well as 0.0.53.3); Stock Export Bus summary; quest list | Fan project, read from the pack and a running game. Not official. |
| Project Infinity 0.1 0.0.53.2 pack zip | <https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip> | `config/ftbquests/quests/chapters/ae2_addons.snbt` quest tasks for the stock export bus; no KubeJS override of its recipe found under `kubejs/` | Primary pack files, read directly. |

Specific files read for the **ME Stock Export Bus** tip:

- `src/main/java/net/pedroksl/advanced_ae/common/parts/StockExportBusPart.java` — `doBusWork` caps each transfer at `amount - getCurrentStock(what)`; `getCurrentStock` reads the target inventory; config `configStacks(..., 63, ..., true)`; `getUpgradeSlots()` = 6; `attemptCrafting` fills up to target.
- `src/main/java/net/pedroksl/advanced_ae/gui/StockExportBusMenu.java` — 2 base rows × 9 slots, 5 optional rows unlocked one per Capacity Card; middle-click handler; amount limit from the slot.
- `src/main/java/net/pedroksl/advanced_ae/client/gui/StockExportBusScreen.java` — pick-block key opens the amount menu; hint "Middle click to set the amount to keep in stock".
- `src/main/java/net/pedroksl/advanced_ae/datagen/AAERecipeProvider.java` — `stock_export_bus` recipe: Calculation Processor + Export Bus + Logic Processor in a row.
- `src/main/resources/assets/advanced_ae/ae2guide/aae_intro/stock_export_bus.md` — the mod's own guide entry.
- AE2 15.4.12 (`forge/v15.4.12`): `parts/automation/IOBusPart.java` (18 base filter slots, +9 per Capacity Card, cap 63; operations per tick), `parts/automation/UpgradeablePart.java` (`REQUIRE_CHANNEL`), `helpers/externalstorage/GenericStackInv.java` (`getCapacity` defaults to `Long.MAX_VALUE`), `util/ConfigMenuInventory.java` (`getSlotLimit` = `min(Integer.MAX_VALUE, capacity)`), `util/ConfigInventory.java` (`allowOverstacking` path).

## Mutant Monsters

| Source | Link | Supports | Trust |
|---|---|---|---|
| Mod source, branch `1.20.1` | <https://github.com/Fuzss/mutantmonsters/tree/1.20.1> | `modVersion=8.0.8`; egg, minion, tracker, Mutant Creeper egg drop; entity/item ids; tracker recipe | Primary source (mod author's repository). |
| ForgeBase — Mutant Monsters guide | <https://forgebase.johnhalls.com/projectinfinity/mods/mutant-monsters> | Pack ships 8.0.8 in 0.0.53.3; quests; pack uses; **overstates the Creeper Shard drop** from destroying an egg | Fan project, read from the pack and a running game. Not official. |
| ForgeBase — Creeper Minion Tracker | <https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_tracker> | Pack recipe (4 iron ingots + Creeper Shard), recipe id, Unobtainium Seeds use | Same as above. |
| ForgeBase — Creeper Minion Spawn Egg | <https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_spawn_egg> | No Project Infinity 0.1 recipe makes or uses it | Same as above. |
| ForgeBase — Mutant Monsters recipe changes | <https://forgebase.johnhalls.com/projectinfinity/tweaks/mutantmonsters> | Lists `mutantmonsters:creeper_minion_tracker` as rewritten; conflicts with the mod source, which shows the same recipe | Same as above. |
| Modrinth — Mutant Monsters | <https://modrinth.com/mod/mutant-monsters> | Mod description: Mutant Creeper drops a Creeper Minion Egg; Creeper Shard from destroying an egg | Official mod listing; the description simplifies the 1/3 drop roll. |

Specific files read for **[[Mutant Monsters]]**:

- `Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinionEgg.java` — health 8, hatch timer, owner/charged state, carrying and Shift dismount, explosion speed-up, drop rolls and death explosion.
- `Common/src/main/java/fuzs/mutantmonsters/world/entity/CreeperMinion.java` — attributes, defaults, `mobInteract` (tracker GUI, gunpowder, TNT, sit toggle, creative-only taming), ignition.
- `Common/src/main/java/fuzs/mutantmonsters/world/entity/mutant/MutantCreeper.java` — `tickDeath` egg drop and owner; `SpawnMinionsGoal` wild minions owned by the Mutant Creeper.
- `Common/src/main/java/fuzs/mutantmonsters/client/gui/screens/CreeperMinionTrackerScreen.java` — tracker GUI labels, toggle buttons, owner-only enable.
- `Common/src/main/java/fuzs/mutantmonsters/init/ModRegistry.java` — entity/item registrations and ids.
- `Forge/src/main/resources/data/mutantmonsters/recipes/creeper_minion_tracker.json` — mod-default tracker recipe (same cross as the pack's).
- `gradle.properties` — `modVersion=8.0.8`.

## Mystical Agriculture

| Source | Link | Supports | Trust |
|---|---|---|---|
| ForgeBase — Mystical Agriculture guide | <https://forgebase.johnhalls.com/projectinfinity/mods/mystical-agriculture> | Pack ships Mystical Agriculture 7.0.24; 207-quest chapter; `essenceFarmlandConversion`; seed and Essence Farmland basics | Fan project, read from the pack and a running game. Not official. |
| Mystical Agriculture source, branch `1.20` | <https://github.com/BlakeBr0/MysticalAgriculture/tree/1.20> | `MysticalCropBlock.mayPlaceOn`, `InferiumCropBlock`, `InfusedFarmlandBlock` | Primary source (mod author's repository); matches the pack's 7.0.24 jar. |
| Mystical Agriculture 7.0.24 jar | <https://cdn.modrinth.com/data/C95ReXie/versions/EEilTecF/MysticalAgriculture-1.20.1-7.0.24.jar> | The compiled `instanceof FarmBlock` check, five `*_farmland` blocks, lang names, guide text | Primary mod jar; identical copy in the 0.0.53.3 instance mods folder. |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/config/mysticalagriculture-common.toml` (`essenceFarmlandConversion = true`) | Primary pack files, read directly. |
| 0.0.53.3 instance mods folder | Local Prism instance | Mystical Agradditions 7.0.12 `InfusedFarmlandBlock`; Just Dire Things 1.2.1 `GooSoilBase`/`GooSoilTier1`–`4`; Re-Avaritia 1.4.5 `SoulFarmLandBlock`; Rechiseled 1.2.6 `BushBlockMixin` | Shipped mod jars, read directly. |

Files read for **[[Mystical Agriculture]]**:

- `src/main/java/com/blakebr0/mysticalagriculture/block/MysticalCropBlock.java` — `mayPlaceOn` returns `state.getBlock() instanceof FarmBlock`; the 7.0.24 jar's bytecode matches.
- `src/main/java/com/blakebr0/mysticalagriculture/block/InferiumCropBlock.java`, `InfusedFarmlandBlock.java` — the only crop subclass and the farmland class.
- MysticalAgradditions 7.0.12 `com/blakebr0/mysticalagradditions/block/InfusedFarmlandBlock.class` (`extends FarmBlock`), Just Dire Things 1.2.1 `GooSoilBase` (`extends FarmBlock`) and `GooSoilTier1`–`4`, Re-Avaritia 1.4.5 `SoulFarmLandBlock` (`extends BaseBlock`, not `FarmBlock`).
- Mystical Agriculture 7.0.24 `data/mysticalagriculture/recipes/*_farmland*`, `assets/mysticalagriculture/lang/en_us.json` (Essence Farmland page text), `data/minecraft/tags/blocks/crops.json` and `data/mysticalagriculture/tags/blocks/crops.json`.
- 0.0.53.3 pack zip: `overrides/config/mysticalagriculture-common.toml` (`essenceFarmlandConversion = true`).

## Light producing blocks

| Source | Link | Supports | Trust |
|---|---|---|---|
| Minecraft Wiki — Light and block pages | <https://minecraft.wiki/w/Light> (and the block pages linked on the note) | Vanilla light levels (0–15), candle counting, block behaviour and recipes | Community wiki; values cross-checked against the individual block pages |
| ForgeBase — Project Infinity 0.0.53.3 item pages | <https://forgebase.johnhalls.com/projectinfinity/items> | Pack recipes and "no recipe in 0.0.53.3" statements for the listed items | Fan project; reads the server's final 0.0.53.3 recipe dump |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/config/torchmaster.toml`, `bloodmagic-common.toml`, `pneumaticcraft-common.toml`; `overrides/kubejs/server_scripts/scripts/recipe_scripts/stonecutter/chipped.js` and `rechiseled.js` | Primary pack files, read directly |
| Actually Additions source, branch `1.20.1` | <https://github.com/Ellpeck/ActuallyAdditions/tree/1.20.1> | Lamp/tiny torch/controller behaviour; colour-change recipes; Lens of Color energy | Primary source (`mod_version=1.1.52`). The 0.0.53.3 manifest does not list an Actually Additions entry even though its config and items are in the pack |
| BetterBlockZ `betterblockz-0.2.10-1.20.1-forge.jar` | <https://modrinth.com/project/oPU4euBQ/version/jU3M3Rc4> | Light levels and redstone behaviour of Cyber Lights, Zeon and Flat Lamp | Primary shipped jar; class files read directly |
| Blood Magic source, branch `1.20.1` | <https://github.com/WayofTime/BloodMagic/tree/1.20.1> | Blood Light block, sigil use/cooldown/10-LP cost, reagent and sigil recipes | Primary source (`mod_version=3.3.8-50`) |
| Botania source, tag `release-1.20.1-456` | <https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456> | Animated Torch light 7; Luminizer family has no light emission | Primary source |
| Chipped `chipped-forge-1.20.1-3.0.7.jar` | <https://modrinth.com/project/BAscRYKm/version/pi3f4er3> | Variant properties copied from the vanilla base (`Properties.copy(base).noLootTable()`) | Primary shipped jar; class files read directly |
| Rechiseled `rechiseled-1.2.6-forge-mc1.20.1.jar` | <https://modrinth.com/project/B0g2vT6l/version/H9XQzWIp> | Glowstone pattern block properties light 15 | Primary shipped jar; class files read directly |
| Cyclic source, tag `v1.20.1-1.13.7` | <https://github.com/Lothrazar/Cyclic/tree/v1.20.1-1.13.7> | Lantern light levels; Waxed Lamp; Glowstone Facade; Peace/Water Candle | Primary source |
| Ender IO source, branch `1.20.1` | <https://github.com/Team-EnderIO/EnderIO/tree/1.20.1> | Light/Powered Light/Light Node properties, 1 FE/t draw, node spread | Primary source (6.2.18-beta) |
| Endless Biomes `EndlessBiomes 1.6.1 - 1.20.1.jar` | <https://mediafilez.forgecdn.net/files/8493/142/EndlessBiomes%201.6.1%20-%201.20.1.jar> | Radon Lamps 15, Penumbral Shoal Lamp 15, Twisted Shoal Lamp 12, Penumbral Bulb 11 | Exact pack jar (manifest 667688 / 8493142). ForgeBase's mod page says 1.6.0; the jar read is 1.6.1 — conflict noted on the note |
| FramedBlocks source, branch `1.20` | <https://github.com/XFactHD/FramedBlocks/tree/1.20> | Framed torch lights (14, redstone 7/0), glowing flag/camo light logic | Primary source; the shipped 9.4.3 jar was also read |
| Integrated Dynamics source, tag `1.20.1-1.31.5` | <https://github.com/CyclopsMC/IntegratedDynamics/tree/1.20.1-1.31.5> | Menril torches 14, Invisible Light 0–15, Static/Dynamic Light Panels | Primary source |
| L_Ender's Cataclysm `L_Enders_Cataclysm-3.31.jar` | <https://modrinth.com/project/46KJle7n/version/C3H0azzB> | Void Lantern Block light 15; no recipe | Exact pack jar; class files read directly |
| PneumaticCraft source, branch `1.20.1` | <https://github.com/TeamPneumatic/pnc-repressurized/tree/1.20.1> | Wall lamp states, Kerosene Lamp tank/range/fuel/light blocks | Primary source (6.0.23+mc1.20.1) |
| ProjectE source, branch `mc1.20.x` | <https://github.com/sinkillerj/ProjectE/tree/mc1.20.x> | Interdiction Torch light 14 and ±8 repulsion | Primary source (PE1.0.1 jar) |
| ProjectExtended source, branch `1.20.x` | <https://github.com/pupnewfster/ProjectExtended/tree/1.20.x> | Interdiction Lantern light 15 and ±8 repulsion | Primary source (1.5.0 jar) |
| Silent's Gems source, branch `1.20.x` | <https://github.com/SilentChaos512/SilentGems/tree/1.20.x> | Gem lamp states, light 15, recipes | Primary source (4.7.0 jar) |
| The Outer End `TheOuterEnd-1.0.13.jar` | <https://mediafilez.forgecdn.net/files/7753/949/TheOuterEnd-1.0.13.jar> | Crystal lamps 15, crystals 13, buds 8; 2×2 crystal → 4 lamps recipes | Exact pack jar (manifest 430404 / 7753949). ForgeBase's mod page says 1.0.0; the jar read is 1.0.13 — conflict noted on the note |
| Torchmaster source, tag `mc1.20.1-20.1.9` | <https://github.com/Xalcon/TorchMaster/tree/mc1.20.1-20.1.9> | Mega Torch/Dread Lamp filters, Feral Flare Lantern/Invisible Light light 15 and placement logic | Primary source (20.1.9) |
| The Twilight Forest source, branch `1.20.1` | <https://github.com/TeamTwilight/twilightforest/tree/1.20.1> | Firefly/Jar, Moonworm, Candelabra, skull candles, lighting/extinguishing and light values | Primary source (4.3.2508 jar) |
| Void Lords `void_lords-1.1.3.jar` | <https://mediafilez.forgecdn.net/files/10220/53/void_lords-1.1.3.jar> | Ancient Lamp 15, Ancient Light Strip 13, `LIT` handling | Exact pack jar; class files read directly |

Specific files read for **[[Light producing blocks]]**:

- Minecraft Wiki: [Light](https://minecraft.wiki/w/Light), plus the individual block pages linked in the vanilla callout on the note (Torch, Soul Torch, Redstone Torch, Lantern, Soul Lantern, Glowstone, Sea Lantern, Shroomlight, Jack o'Lantern, Froglight, End Rod, Redstone Lamp, Candle, Campfire, Soul Campfire, Beacon, Conduit).
- Actually Additions: `mod/blocks/BlockColoredLamp.java`, `BlockTinyTorch.java`, `BlockLampController.java`, `ActuallyBlocks.java`; `mod/crafting/ColorChangeRecipe.java`, `mod/items/lens/LensColor.java`, `data/ColorChangeGenerator.java`; `gradle.properties` (`1.20.1` branch, `mod_version=1.1.52`).
- BetterBlockZ jar: `net/ricmc/betterblockz/block/ModBlocks.class` (`getProps`, `registerCyberlights`, suppliers), `block/custom/GlowingBlock.class`, `CyberLightRedstoneControlBlock.class`, `WallOrFloorLightBlock.class`.
- Blood Magic: `common/block/BlockBloodLight.java`, `common/block/BloodMagicBlocks.java`, `common/item/sigil/ItemSigilBloodLight.java`, `common/recipe/AlchemyTableRecipeProvider.java`, `AlchemyArrayRecipeProvider.java`, `ConfigManager.java`; pack `overrides/config/bloodmagic-common.toml`.
- Botania: `Xplat/.../common/block/BotaniaBlocks.java`, `LuminizerBlock.java`, `LuminizerLauncherBlock.java`, `AnimatedTorchBlock.java`.
- Chipped / Rechiseled: Chipped jar `earth/terrarium/chipped/common/registry/ModBlocks.class` (`createProperties`, `registerSpecialLanterns`, `createTorchRegistry`); Rechiseled jar `com/supermartijn642/rechiseled/RechiseledBlocks.class` (glowstone properties/lambda); pack zip `overrides/kubejs/server_scripts/scripts/recipe_scripts/stonecutter/chipped.js` and `rechiseled.js`.
- Cyclic: `registry/BlockRegistry.java`, `block/phantom/MembraneLamp.java`, `MembraneLampTile.java`, `block/facade/light/BlockLightFacade.java`, `block/spawntriggers/CandlePeaceBlock.java`, `CandleWaterBlock.java`, `event/BlockSpawnEvents.java`, `cache/ServerCacheHolder.java`.
- Ender IO: `base/common/init/EIOBlocks.java`, `base/common/block/light/Light.java`, `PoweredLight.java`, `base/common/blockentity/PoweredLightBlockEntity.java`, `LightNodeBlockEntity.java`.
- Endless Biomes jar: `net/mcreator/endlessbiomes/block/*RadonLampBlock.class`, `PenumbralShoalLampBlock.class`, `TwistedShoalLampBlock.class`, `PenumbralBulbBlock.class`, `procedures/SpawnTwistedShoalLampsProcedure.class`.
- FramedBlocks: `common/block/torch/FramedTorchBlock.java`, `FramedSoulTorchBlock.java`, `FramedRedstoneTorchBlock.java` and wall classes; `common/block/cube/FramedGlowingCube.java`; `api/block/IFramedBlock.java`, `FramedBlockEntity.java`, `FramedProperties.java`; `client/model/cube/FramedGlowingCubeModel.java`.
- Integrated Dynamics: `block/BlockMenrilTorchConfig.java`, `BlockMenrilTorchStoneConfig.java`, `BlockMenrilTorchWallConfig.java`, `BlockMenrilTorchStoneWallConfig.java`, `BlockInvisibleLight.java`, `BlockInvisibleLightConfig.java`; `part/PartTypePanelLightStatic.java`, `PartTypePanelLightDynamic.java`.
- L_Ender's Cataclysm jar: `com/github/L_Ender/cataclysm/init/ModBlocks.class` (`void_lantern_block`, light lambda 15).
- PneumaticCraft: `common/block/WallLampBlock.java`, `KeroseneLampBlock.java`, `KeroseneLampLightBlock.java`, `common/block/entity/KeroseneLampBlockEntity.java`, `common/core/ModBlocks.java`, `common/config/CommonConfig.java`; pack `overrides/config/pneumaticcraft-common.toml`.
- ProjectE / ProjectExtended: `moze_intel/projecte/gameObjs/registries/PEBlocks.java`, `gameObjs/blocks/InterdictionTorchEntityBlock.java`, `gameObjs/block_entities/InterdictionTorchBlockEntity.java`; `gg/galaxygaming/projectextended/common/block/InterdictionLantern.java`, `common/registries/ProjectExtendedBlocks.java`, `common/block_entity/InterdictionLanternBlockEntity.java`.
- Silent's Gems: `block/GemLampBlock.java`, `util/Gems.java` (`registerLamp`), `data/recipe/GemsRecipeProvider.java`.
- The Outer End jar: `blueduck/outer_end/registry/OuterEndBlocks.class` (lamp/crystal/bud light lambdas) and `data/outer_end/recipes/{cobalt,mint,rose}_crystal_lamp.json`.
- Torchmaster: `ModRegistry.java`, `logic/entityblocking/megatorch/MegatorchEntityBlockingLight.java`, `logic/entityblocking/dreadlamp/DreadLampEntityBlockingLight.java`, `compat/VanillaCompat.java`, `blocks/FeralFlareLanternBlockEntity.java`, `config/ITorchmasterConfig.java`, `neoforge/.../TorchmasterNeoforgeConfig.java`; pack `overrides/config/torchmaster.toml`.
- The Twilight Forest: `init/TFBlocks.java`, `block/AbstractSkullCandleBlock.java`, `SkullCandleBlock.java`, `WallSkullCandleBlock.java`, `CandelabraBlock.java`, `LightableBlock.java`, `events/EntityEvents.java`, `dispenser/SkullCandleDispenseBehavior.java`, `block/FireflyBlock.java`, `JarBlock.java`, `MoonwormBlock.java`, `init/TFItems.java`, `data/BlockLootTables.java`.
- Void Lords jar: `com/yunus/voidlords/registry/ModBlocks.class` (`ancient_lamp`, `ancient_strip`, light lambdas 15 and 13), `com/yunus/voidlords/block/AncientLitBlock.class`.

## Extended Crafting — Crafting Core

| Source | Link | Supports | Trust |
|---|---|---|---|
| Extended Crafting: Expanded Reforked source, commit `bd79537293e1f28615daede62348deb6f0dcc99c` | <https://github.com/BOLTMAGIC/ExtendedCrafting/tree/bd79537293e1f28615daede62348deb6f0dcc99c> | `build.gradle` version `1.20.1-6.2.0`; `mods.toml` modId `extendedcrafting`, displayName "Extended Crafting: Expanded"; Crafting Core, Pedestal and Combination recipe classes (byte-identical to upstream BlakeBr0 `1.20` `6.0.11`); config defaults; guide, recipes, loot tables, tags | Primary source (pack author's fork matching the 6.2.0 build). |
| Cucumber source, branch `1.20` (`1.20.1-7.0.16`) | <https://github.com/BlakeBr0/Cucumber/tree/09262b844e02ef5bba1c3382c2fb98c346b88b88> | `ISpecialRecipe` shapeless matching via Forge `RecipeMatcher`; `BaseInventoryTileEntity` all-face item handler; `BaseEnergyStorage` capacity/max receive/max extract; `BaseBlock` properties; `BaseItemStackHandler` slot limits | Primary dependency source; the fork pins `cucumber_version=1.20.1-7.0.16`. |
| Forge `RecipeMatcher` (`1.20.x`) | <https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/src/main/java/net/minecraftforge/common/util/RecipeMatcher.java> | `findMatches` rejects unequal input/test counts and requires a 1:1 assignment | Primary source. |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | 0.0.53.3 `modlist.html` (Extended Crafting: Expanded Reforked), `overrides/config/extendedcrafting-common.toml`, KubeJS combination recipes (`add_crafting_core_recipes.js`, `creative_mana_batterie.js`), quest chapters `extended_crafting.snbt` / `package_mod.snbt`, localisation | Primary pack files, read directly. |
| ForgeBase — Extended Crafting guide | <https://forgebase.johnhalls.com/projectinfinity/mods/extended-crafting> | 0.0.53.3 header version 6.2.0 (body still says 6.1.8 — conflict noted on the note); Combination Crafting summary; config and quests | Fan project, read from the pack and a running game. Not official. |
| ForgeBase — Crafting Core item page | <https://forgebase.johnhalls.com/projectinfinity/items/extendedcrafting/crafting_core> | 0.0.53.3 recipe (`extendedcrafting:crafting_core`) and its one use, the Combination Package Crafter | Same as above; final recipe dump after KubeJS ran. |
| ForgeBase — Pedestal item page | <https://forgebase.johnhalls.com/projectinfinity/items/extendedcrafting/pedestal> | 0.0.53.3 Pedestal recipe (`extendedcrafting:pedestal`, 2×) and quest task | Same as above. |
| ForgeBase — Combination Package Crafter page | <https://forgebase.johnhalls.com/projectinfinity/items/packagedexcrafting/combination_crafter> | Pack recipe `packagedexcrafting:combination_crafter_ae` using Crafting Core | Same as above. |
| ForgeBase — Extended Crafting recipe changes | <https://forgebase.johnhalls.com/projectinfinity/tweaks/extended-crafting> | 5 rewritten, 5 added, 11 removed recipes; none is Crafting Core or Pedestal | Same as above. |

Specific files read for **[[Crafting Core]]**:

- `block/CraftingCoreBlock.java` — hardness/blast/sound/tool constructor, top-face insert/eject vs side GUI, drops on remove.
- `tileentity/CraftingCoreTileEntity.java` — 5,000,000 FE buffer, 1-slot item handler, 49-slot recipe check inventory, tick loop, completion shrink of pedestal items, `getPedestalsWithItems` 7×7 same-Y scan, energy capability on all sides.
- `block/PedestalBlock.java`, `tileentity/PedestalTileEntity.java` — one-slot pedestal, single-item right-click insert/eject, drops.
- `crafting/recipe/CombinationRecipe.java` — `input` + `ingredients` + `result` serializer, required `powerCost`, optional `powerRate` defaulting to config, shapeless matching.
- `config/ModConfigs.java` — `Combination Crafting.enabled`, `powerCapacity` 5,000,000, `powerRate` 500 defaults.
- `client/screen/CraftingCoreScreen.java`, `compat/JadeCompat.java`, `client/tesr/CraftingCoreRenderer.java`, `compat/jei/JeiCompat.java`, `compat/jei/category/CombinationCraftingCategory.java` — GUI labels/readings, Jade output, item render, JEI category.
- `src/main/resources/data/extendedcrafting/recipes/{crafting_core,pedestal}.json`, `data/minecraft/tags/blocks/{mineable/pickaxe,needs_stone_tool}.json`, `data/extendedcrafting/loot_tables/blocks/{crafting_core,pedestal}.json`, `assets/extendedcrafting/patchouli_books/guide/en_us/entries/crafting/combination.json`, `assets/extendedcrafting/lang/en_us.json`.
- `build.gradle`, `src/main/resources/META-INF/mods.toml` — version `1.20.1-6.2.0`, modId `extendedcrafting`, displayName `Extended Crafting: Expanded`.
- Cucumber (`1.20.1-7.0.16`): `crafting/ISpecialRecipe.java`, `tileentity/BaseInventoryTileEntity.java`, `energy/BaseEnergyStorage.java`, `block/BaseBlock.java`, `block/BaseTileEntityBlock.java`, `inventory/BaseItemStackHandler.java`.
- Pack zip 0.0.53.3: `modlist.html`, `overrides/config/extendedcrafting-common.toml`, `overrides/kubejs/server_scripts/mods_recipes/extendedcrafting/seed_crafting/tier4/add_crafting_core_recipes.js`, `overrides/kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/creative_mana_batterie.js`, `overrides/config/ftbquests/quests/chapters/{extended_crafting,package_mod}.snbt`, `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json`.

## Blocks by colour

| Source | Link | Supports | Trust |
|---|---|---|---|
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `manifest.json` (374 mod jars, each read for `assets/*/lang/en_us.json` and `assets/*/blockstates/`), `overrides/` language files, `overrides/mods/cc-tweaked-1.20.1-forge-1.122.0.jar` | Primary pack files, read directly 16 Dec 2026 |
| Minecraft 1.20.1 client jar | <https://piston-data.mojang.com/v1/objects/0c3ec587af28e5a785c0b4a7b8a30f9a8f78f838/client.jar> | Vanilla `assets/minecraft/lang/en_us.json` block names and `assets/minecraft/blockstates/` | Official Mojang jar, read directly 16 Dec 2026 |
| Project Infinity 0.0.53.3 mod jars — block textures (28 jars) | CurseForge CDN, exact file IDs from the pack `manifest.json` (listed below) | Model JSON and texture PNGs for the 1,001 blocks in [[Blocks by colour]]: lightness (CIELAB L*) measured per block from its model's textures, 22 Dec 2026; also `overrides/kubejs/assets/kubejs/textures/block/industrial_foregoing/pink_slime_block.png` from the pack zip for `kubejs:pink_slime_block` | Primary mod jars (the 0.0.53.3 release), read directly 22 Dec 2026 |
| Pack `overrides/kubejs/client_scripts/jei/hide_combined.js` and `overrides/kubejs/config/jei_config.json` | [0.0.53.3 pack](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | The pack's JEI item exclusions used to weed hidden blocks (chipped, rechiseled, betterblockz, enviromats, chisel_chipped_integration, compressium, botanypots, year cakes) out of the colour list; every hide flag is `true` | Primary pack files, read directly 16 Dec 2026 |
| Pack `overrides/config/jei/blacklist.json` | [0.0.53.3 pack](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | The pack's JEI item blacklist (7,399 entries) used to weed a further 769 colour-named blocks (enderio 640, armorplus 96, waystones 16, silentgems 16, exdeorum 1) out of the colour list | Primary pack file, read directly 18 Dec 2026 |

Specific files read for **[[Blocks by colour]]**: the `manifest.json` mod list; every listed jar's `assets/*/lang/en_us.json` and `assets/*/blockstates/*.json` paths; the pack's `overrides/kubejs/assets/*/lang/en_us.json` and `overrides/config/mm/pack/assets/mm/lang/en_us.json`; the vanilla jar's `assets/minecraft/lang/en_us.json` and `assets/minecraft/blockstates/`; the pack's `overrides/kubejs/client_scripts/jei/hide_combined.js` and `overrides/kubejs/config/jei_config.json` for the hidden-item exclusions; the pack's `overrides/config/jei/blacklist.json` for the JEI item blacklist re-checked 18 Dec 2026. The colour-word matching, the station-block exclusions and the primary / secondary / tertiary / neutral mapping are **My inference**, not statements in any file. The lighter/darker split (22 Dec 2026) also reads each block's blockstate, model JSON and texture PNGs from its mod jar (the 28 jars below) and the vanilla client jar; the texture averaging, the dye-tint rule and the median-L* cut are **My inference**, not statements in any file.

Mod jars read for the **[[Blocks by colour]]** textures on 22 Dec 2026 (28 jars, exact 0.0.53.3 file IDs from `manifest.json`; file names cross-checked against ForgeBase's 0.0.53.3 mod list):

- `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` (actuallyadditions) — <https://mediafilez.forgecdn.net/files/7656/648/ActuallySubtractions-1.20.1-1.2.14.20%2Bmc1.20.1.jar>
- `aether_dragon-1.4.3.jar` (aether_dragon) — <https://mediafilez.forgecdn.net/files/9750/17/aether_dragon-1.4.3.jar>
- `betterblockz-0.2.10-1.20.1-forge.jar` (betterblockz) — <https://mediafilez.forgecdn.net/files/8544/835/betterblockz-0.2.10-1.20.1-forge.jar>
- `Botania-1.20.1-456-FORGE.jar` (botania) — <https://mediafilez.forgecdn.net/files/8901/969/Botania-1.20.1-456-FORGE.jar>
- `chisel_chipped_integration-v1.1.6-1.20.1.jar` (chisel_chipped_integration) — <https://mediafilez.forgecdn.net/files/6639/933/chisel_chipped_integration-v1.1.6-1.20.1.jar>
- `Cyclic-1.20.1-1.13.7.jar` (cyclic) — <https://mediafilez.forgecdn.net/files/8089/280/Cyclic-1.20.1-1.13.7.jar>
- `elevatorid-1.20.1-1.9.2-forge.jar` (elevatorid) — <https://mediafilez.forgecdn.net/files/9635/495/elevatorid-1.20.1-1.9.2-forge.jar>
- `EnderIO-1.20.1-6.2.18-beta-all.jar` (enderio) — <https://mediafilez.forgecdn.net/files/7726/916/EnderIO-1.20.1-6.2.18-beta-all.jar>
- `EndlessBiomes 1.6.1 - 1.20.1.jar` (endlessbiomes) — <https://mediafilez.forgecdn.net/files/8493/142/EndlessBiomes%201.6.1%20-%201.20.1.jar>
- `enviromats-neoforge-1.20.1-2.2.1.jar` (enviromats) — <https://mediafilez.forgecdn.net/files/9514/279/enviromats-neoforge-1.20.1-2.2.1.jar>
- `exdeorum-1.53.jar` (exdeorum) — <https://mediafilez.forgecdn.net/files/8384/482/exdeorum-1.53.jar>
- `ExtendedCrafting-1.20.1-6.2.0.jar` (extendedcrafting) — <https://mediafilez.forgecdn.net/files/10062/827/ExtendedCrafting-1.20.1-6.2.0.jar>
- `industrial-foregoing-1.20.1-3.5.28.jar` (industrialforegoing) — <https://mediafilez.forgecdn.net/files/9664/707/industrial-foregoing-1.20.1-3.5.28.jar>
- `insaneae2addons-3.2.5.jar` (insaneae2addons) — <https://mediafilez.forgecdn.net/files/10147/232/insaneae2addons-3.2.5.jar>
- `kubejs-forge-2001.6.5-build.26.jar` (kubejs) — <https://mediafilez.forgecdn.net/files/8020/595/kubejs-forge-2001.6.5-build.26.jar>
- `L_Enders_Cataclysm-3.31.jar` (cataclysm) — <https://mediafilez.forgecdn.net/files/8246/47/L_Enders_Cataclysm-3.31.jar>
- `neoecoae-20.5.10.jar` (neoecoae) — <https://mediafilez.forgecdn.net/files/9733/702/neoecoae-20.5.10.jar>
- `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar` (pneumaticcraft) — <https://mediafilez.forgecdn.net/files/8411/196/pneumaticcraft-repressurized-6.0.23%2Bmc1.20.1.jar>
- `ProjectE-1.20.1-PE1.0.1.jar` (projecte) — <https://mediafilez.forgecdn.net/files/4901/949/ProjectE-1.20.1-PE1.0.1.jar>
- `projectexpansion-1.20.1-1.1.3.jar` (projectexpansion) — <https://mediafilez.forgecdn.net/files/7247/734/projectexpansion-1.20.1-1.1.3.jar>
- `rechiseled-1.2.6-forge-mc1.20.1.jar` (rechiseled) — <https://mediafilez.forgecdn.net/files/8875/661/rechiseled-1.2.6-forge-mc1.20.1.jar>
- `rftoolsbuilder-1.20-6.0.14.jar` (rftoolsbuilder) — <https://mediafilez.forgecdn.net/files/9969/293/rftoolsbuilder-1.20-6.0.14.jar>
- `silents-gems-1.20.1-4.7.0.jar` (silentgems) — <https://mediafilez.forgecdn.net/files/5193/708/silents-gems-1.20.1-4.7.0.jar>
- `Snad-20.1.0.jar` (snad) — <https://mediafilez.forgecdn.net/files/5432/114/Snad-20.1.0.jar>
- `thermal_expansion-1.20.1-11.0.1.29.jar` (thermal_expansion) — <https://mediafilez.forgecdn.net/files/5372/749/thermal_expansion-1.20.1-11.0.1.29.jar>
- `thermal_foundation-1.20.1-11.0.6.70.jar` (thermal_foundation) — <https://mediafilez.forgecdn.net/files/5443/583/thermal_foundation-1.20.1-11.0.6.70.jar>
- `twilightforest-1.20.1-4.3.2508-universal.jar` (twilightforest) — <https://mediafilez.forgecdn.net/files/5468/648/twilightforest-1.20.1-4.3.2508-universal.jar>
- `waystones-forge-1.20.1-14.1.21.jar` (waystones) — <https://mediafilez.forgecdn.net/files/8849/482/waystones-forge-1.20.1-14.1.21.jar>

## Ex Deorum — Porcelain Crucible

| Source | Link | Supports | Trust |
|---|---|---|---|
| Ex Deorum source, release 1.53 commit `22247c9c` | <https://github.com/thedarkcolour/ExDeorum/tree/22247c9cab7b6b4b35a8a10111041f4484252981> | Porcelain Crucible as a lava crucible; heat lookup below the block; 10-tick melting loop and capacities; KubeJS heat-value bindings; water-crucible rate | Primary source (mod author's repository at the 1.53 release commit). |
| ForgeBase — Ex Deorum guide | <https://forgebase.johnhalls.com/projectinfinity/mods/ex-deorum> | Pack ships Ex Deorum 1.53 in 0.0.53.3; porcelain crucible recipes; Ender IO alloy-smelting alternative; config and quest notes | Fan project, read from the pack and a running game. Not official. |
| ForgeBase — Soul Lava | <https://forgebase.johnhalls.com/projectinfinity/items/allthemodium/soul_lava> | `allthemodium:soul_lava` exists in 0.0.53.3 | Same as above. |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_heatValue.js` — nine heat sources and values, defaults removed; quest chapter and localisation; exdeorum configs | Primary pack files, read directly 16 Dec 2026. |

Files read for **[[Porcelain Crucible]]**:

- `src/main/java/thedarkcolour/exdeorum/blockentity/AbstractCrucibleBlockEntity.java` — `MAX_SOLIDS = 1000`, `MAX_FLUID_CAPACITY = 4000`, `solids += result.getAmount()` on insert, the 10-tick tick loop (`min(solids, meltingRate)`), and the skip when `meltingRate <= 0`.
- `src/main/java/thedarkcolour/exdeorum/blockentity/LavaCrucibleBlockEntity.java` — `getMeltingRate()` returns `RecipeUtil.getHeatValue(level.getBlockState(getBlockPos().below()))`.
- `src/main/java/thedarkcolour/exdeorum/blockentity/WaterCrucibleBlockEntity.java` — `getMeltingRate()` returns constant `4` and does not check heat.
- `src/main/java/thedarkcolour/exdeorum/recipe/crucible/CrucibleHeatRecipe.java`, `recipe/cache/CrucibleHeatRecipeCache.java`, `recipe/RecipeUtil.java` — heat-value recipes, per-state cache, `0` when no recipe matches.
- `src/main/java/thedarkcolour/exdeorum/recipe/BlockPredicate.java` — `SingleBlockPredicate` matches every state of the block.
- `src/main/java/thedarkcolour/exdeorum/material/DefaultMaterials.java` — `PORCELAIN_CRUCIBLE` is an `addDefaultLavaCrucible` (L151); wooden crucibles are water crucibles.
- `src/main/java/thedarkcolour/exdeorum/compat/kubejs/ExDeorumKubeJsBindings.java` — `setCrucibleHeatValue(Block, int)` builds a single-block predicate; `removeDefaultHeatSources()` removes `exdeorum`-namespace `crucible_heat_source` recipes.
- Generated recipes `lava_crucible/{cobblestone,stone,gravel,netherrack}.json` (250/250/250/500 mB) and `{porcelain_clay_ball,unfired_porcelain_crucible,porcelain_crucible}.json`.
- Pack 0.0.53.3: `overrides/kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_heatValue.js`; `overrides/config/ftbquests/quests/chapters/welcome.snbt` (quest 15 "Crucible" → quest 16 "Heat"); `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.welcome.quest15.description1`, `quest16.subtitle`, `quest19.description1`); `overrides/config/exdeorum-common.toml`, `overrides/defaultconfigs/exdeorum-server.toml` (no heat tuning; `crucibles_collect_rain_water = true`).

## NPCs — Enderman

| Source | Link | Supports | Trust |
|---|---|---|---|
| Minecraft Wiki — Enderman, 12 July 2023 revision (oldid 2290752) | <https://minecraft.wiki/w/Enderman?oldid=2290752> | Vanilla 1.20.1-era stats, spawning, drops, provocation, teleportation rules and moving blocks | Community wiki, read directly 17 Dec 2026; the text as of 12 July 2023 (between 1.20.1 and 1.20.2). Not cross-checked against decompiled vanilla source or in game. |
| Minecraft Wiki — Enderman (current) | <https://minecraft.wiki/w/Enderman> | Drowning; arrows and tridents bouncing off a riding Enderman in Java; current section anchors | Community wiki, read directly 17 Dec 2026. |
| Botania source, branch `release-1.20.1-456` | <https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456> | Vinculotus mechanics, the Forge `EntityTeleportEvent.EnderEntity` hook, the petal-apothecary recipe and the Lexica text; mod version 1.20.1-456-FORGE | Primary source (mod author's repository). |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/kubejs/data/hostilenetworks/data_models/enderman.json`; `overrides/kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js`; `overrides/config/bloodmagic-common.toml`; `overrides/config/mutantmonsters-common.toml`; `overrides/config/mutantmonsters-server.toml`; `overrides/kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` | Primary pack files, read directly 17 Dec 2026. |

Specific files read for **[[Enderman]]**:

- Botania: `Xplat/src/main/java/vazkii/botania/common/block/flower/functional/VinculotusBlockEntity.java`; `Forge/src/main/java/vazkii/botania/forge/ForgeCommonInitializer.java` (the `EnderEntity` listener); `Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/vinculotus.json`; `Xplat/src/main/resources/assets/botania/lang/en_us.json`.
- Pack 0.0.53.3: `overrides/kubejs/data/hostilenetworks/data_models/enderman.json`; `overrides/kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js`; `overrides/config/bloodmagic-common.toml`; `overrides/config/mutantmonsters-common.toml`; `overrides/config/mutantmonsters-server.toml`; `overrides/kubejs/server_scripts/mods_recipes/botania/reverse_floating.js`.
- Minecraft Wiki: the [12 July 2023 revision](https://minecraft.wiki/w/Enderman?oldid=2290752) and the [current Enderman page](https://minecraft.wiki/w/Enderman).

## PneumaticCraft — Pressure Chamber

| Source | Link | Supports | Trust |
|---|---|---|---|
| PneumaticCraft: Repressurized source, branch `1.20.1`, commit `2639a983eb9e3352517aed6dc03994a50e84883f` | <https://github.com/TeamPneumatic/pnc-repressurized/tree/2639a983eb9e3352517aed6dc03994a50e84883f> | Build rules, multiblock sizes, volume, air/pressure formula, danger/critical 5/7 bar, Interface transfer cost and modes, recipe matching and crafting, overpressure/leak/entity damage, enchanting and disenchanting, generated recipes, Patchouli entry | Primary source (mod author's repository; `gradle.properties` gives `mod_version_major=6`, `mod_version_minor=23`, matching the pack's 6.0.23+mc1.20.1). |
| ForgeBase — PneumaticCraft: Repressurized guide | <https://forgebase.johnhalls.com/projectinfinity/mods/pneumaticcraft-repressurized> | Pack ships `6.0.23+mc1.20.1`; quest order; 5×5×5 quest requirements; recipe summaries; one-chunk tip | Fan project, read from the pack and a running game. Not official. |
| ForgeBase — Pressure Chamber item pages | <https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/pressure_chamber_wall> (and `pressure_chamber_glass`, `pressure_chamber_interface`, `pressure_chamber_valve`) | 0.0.53.3 final recipes for the four chamber blocks; quest tasks | Same as above; final recipe dump after KubeJS ran. |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/kubejs/server_scripts/mods_recipes/pneumaticcraft/add_pressure_chamber.js` (pack-added recipes, default 4.0 bar); `overrides/config/pneumaticcraft-common.toml` (`disenchanting_blacklist`, no chamber tuning); `overrides/config/ftbquests/quests/chapters/pneumatic_craft.snbt` and `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json` | Primary pack files, read directly 18 Dec 2026. |

Specific files read for **[[Pressure Chamber]]**:

- PneumaticCraft 6.0.23 (`1.20.1` branch, commit `2639a983eb9e3352517aed6dc03994a50e84883f`): `common/block/entity/PressureChamberValveBlockEntity.java`, `PressureChamberWallBlockEntity.java`, `PressureChamberInterfaceBlockEntity.java`; `common/block/PressureChamberValveBlock.java`, `PressureChamberInterfaceBlock.java`, `PressureChamberWallBlock.java`, `PressureChamberGlassBlock.java`, `AbstractPressureWallBlock.java`, `AbstractPneumaticCraftBlock.java`; `common/inventory/PressureChamberValveMenu.java`, `PressureChamberInterfaceMenu.java`, `slot/UntouchableSlot.java`; `common/recipes/machine/PressureChamberRecipeImpl.java`, `PressureEnchantingRecipe.java`, `PressureDisenchantingRecipe.java`; `common/capabilities/BasicAirHandler.java`, `MachineAirHandler.java`; `common/block/entity/AbstractAirHandlingBlockEntity.java`; `lib/PneumaticValues.java`; `api/pressure/PressureTier.java`, `PressureHelper.java`; generated `recipes/pressure_chamber/*.json` (17 files) and `pressure_chamber_*.json`, `reinforced_stone.json`, `reinforced_bricks.json`, `pressure_tube.json`; `assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/pressure_chamber.json`; `assets/pneumaticcraft/lang/en_us.json`; `client/gui/PressureChamberScreen.java`, `PressureChamberInterfaceScreen.java`; `JEIPressureChamberRecipeCategory.java`.
- Pack 0.0.53.3: `overrides/kubejs/server_scripts/mods_recipes/pneumaticcraft/add_pressure_chamber.js`; `overrides/config/pneumaticcraft-common.toml`; `overrides/config/ftbquests/quests/chapters/pneumatic_craft.snbt`; `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json`.

## Foods

| Source | Link | Supports | Trust |
|---|---|---|---|
| Project Infinity 0.1 0.0.53.3 pack archive and instance | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `manifest.json`, the 371 mod jars in the 0.0.53.3 instance's `mods` folder — every class referencing `FoodProperties`/`Foods` decompiled, item registrations, `assets/*/lang/en_us.json`; `overrides/config/jei/blacklist.json`; `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js`; `overrides/kubejs/startup_scripts/kubejs/modify_items.js` | Primary pack files, read directly 18 Dec 2026. |
| Minecraft 1.20.1 client jar (Forge `1.20.1-47.4.29` client-srg and extra jars) | Local Prism library copy | Vanilla `net.minecraft.world.item.Items` / `net.minecraft.world.food.Foods` values for 40 foods; `CakeBlock` slice `FoodData.eat(2, 0.1f)` | Official Mojang jar, decompiled 18 Dec 2026. |
| `thermal_foundation-1.20.1-11.0.6.70.jar` → nested `thermal_core-1.20.1-11.0.6.24.jar` | Local instance jar | `TCoreItems` registers `thermal:syrup_bottle` with vanilla honey bottle food properties (6) | Primary mod jar. |
| Pack `config/jei/blacklist.json` and `kubejs/server_scripts/recipe_change/remove_recipes.js` | [0.0.53.3 pack](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | Four excluded foods: `cyclic:chorus_flight`, `cyclic:chorus_spectral`, `endlessbiomes:bottle_of_void`, `silentgems:iron_potato`; `apotheotic_additions:*apple` entries belong to an uninstalled mod | Primary pack files. |

Specific files read for **[[Foods]]**:

- Vanilla: `net/minecraft/world/food/Foods.class` and `net/minecraft/world/item/Items.class` (40 food items and values), `net/minecraft/world/level/block/CakeBlock.class` (slice `eat(2, 0.1f)`).
- `ActuallySubtractions...`: `ItemCoffee.class`, `ActuallyItems.class` (`actuallyadditions:coffee_cup`).
- `BOMD...`: `BMDFoods.class`, `BMDItems.class` (`bosses_of_mass_destruction:crystal_fruit`).
- `Botania...`: `BotaniaItems.class` (`mana_cookie`, `mana_bottle`).
- `Cyclic...`: `ItemRegistry.class`, `EdibleFlightItem.class`, `EdibleSpecItem.class` (15 registered foods; 2 excluded).
- `Draconic-Additions...`: `DAContent.class`, `Hermal.class` (`draconicadditions:hermal`).
- `EnderIO...`: `EnderiosItem.class` (`enderio:enderios`).
- `EndlessBiomes...`: `AnklorFleshItem.class`, `BottleOfVoidItem.class`, `EndurianItem.class`, `MarulaSliceItem.class`.
- `IntegratedDynamics...`: `ItemMenrilBerriesConfig.class` (`integrateddynamics:menril_berries`).
- `L_Enders_Cataclysm...`: `ModItems.class` (`lionfish`, `amethyst_crab_meat`, `blessed_amethyst_crab_meat`).
- `MysticalAgradditions...`: `EssenceAppleItem.class`, `EssenceAppleTier.class`, `ModItems.class` (six essence apples).
- `MythicBotany...`: `ModItems.class` (`mythicbotany:dream_cherry`).
- `NuclearCraft...`: `NCItems.class` (`registerFood`: nine sweets plus `rad_x`, `radaway`, `radaway_slow`).
- `Re-Avaritia...`: `ModFoods.class`, `ModItems.class` (`ultimate_stew`, `cosmic_meatballs`).
- `TheOuterEnd...`: `OuterEndItems.class` (eight foods).
- `ThermalExtra...`: `ExtraFoods.class`, `ThermalExtraItems.class` (nine foods).
- `allthemodium...`: `ModFoods.class`, `ModRegistry.class` (`allthemodium_apple`, `allthemodium_carrot`, `ancient_soulberries`).
- `baubley-heart-canisters...`: `BaseItem.class`, `ItemRelicApple.class`, `RegistryHandler.class` (`bhc:relic_apple`).
- `exdeorum...`: `EItems.class` (`cooked_silk_worm`).
- `ifeu...`: `IFEUFoodProperties.class`, `IFEUContents.class` (`ifeu:apple_core`).
- `mob_grinding_utils...`: `ModItems.class` (`solid_xp_baby`).
- `pneumaticcraft...`: `ModFoods.class`, `ModItems.class` (four foods).
- `projectexpansion...`: `ItemInfiniteSteak.class` (returns `Items.COOKED_BEEF` food properties).
- `silents-gems...`: `GemsItems.class`, `GemsFoodItem.class` (seven foods; `iron_potato` excluded).
- `twilight-forest-reviving-ancient-buildings...`: `EnchantedMushroomStew.class`, `GeneratedMod.class`.
- `twilightforest...`: `TFItems.class` (nine foods).
- `thermal_foundation...` nested `thermal_core`: `cofh/thermal/core/init/registries/TCoreItems.class`, `RegistrationHelper.class` (`thermal:syrup_bottle`).
- Pack 0.0.53.3: `overrides/config/jei/blacklist.json`; `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js`; `overrides/kubejs/startup_scripts/kubejs/modify_items.js`; `manifest.json`.

## Flowline

| Source | Link | Supports | Trust |
|---|---|---|---|
| `flowline-0.3.38-1.20.1.jar` (Project Infinity 0.0.53.3 mod jar, local Prism instance) | [CurseForge — Flowline](https://www.curseforge.com/minecraft/mc-mods/flowline) (project 1718165, file 10129425, MIT) | Pipe types and ids, Patchouli guide (`data/flowline/patchouli_books/guide/en_us/entries/tools/upgrades.json`, `basics/pipes.json`, `filters/rules.json`, `filters/chemical_rules.json`, `sides/pacing.json`, `curved/curved_ends.json`), lang strings and tooltips, recipes, decompiled classes `UpgradeType`, `UpgradeItem`, `SideUpgrades`, `PipeType`, `SideConfig`, `Pacing`, `PipeBlockEntity`, `PipeBlock`, `PipeMenu`, `CurvedEnd`, `FilterEntry`, `CompiledFilter`, `FlowlineConfig`, `EnergyTransfer`, `ItemTransfer`, `FluidTransfer`, and game tests (`PipeGameTests`, `DualUpgradeGameTests`) | Primary mod jar, decompiled with CFR on 19 Dec 2026. Flowline has no public source repository; none of this was measured in a running game. |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/defaultconfigs/flowline-server.toml` (pack values: `startInterval 25`, `minInterval 1`, `speedReduction 4`, `accelerationStep 2`, `maxIdleInterval 100`, `idleBackoffFactor 2.0`, `itemAmounts [32,128,512,1024,4096,8192,12800]`, `fluidAmounts [4000,8000,16000,64000,128000,256000,1024000]`, `energyAmounts [32000,64000,256000,1024000,2048000,4096000,16384000]`, `chemicalAmounts [8000,16000,64000,128000,256000,512000,1024000]`, `baseFilterSlots 9`, `filterSlotsPerUpgrade 9`); `overrides/config/flowline-client.toml` | Primary pack files, read directly 19 Dec 2026. |
| ForgeBase — Flowline guide page | <https://forgebase.johnhalls.com/projectinfinity/mods/flowline> | 0.0.53.3 ships Flowline 0.3.38+1.20.1; 10 pack-changed Flowline recipes; pack settings list | Fan project, read from pack files and the published release. Not official. |
| ForgeBase — Flowline recipe changes and item pages | <https://forgebase.johnhalls.com/projectinfinity/tweaks/flowline> (and item pages `items/flowline/{item_pipe,fluid_pipe,energy_pipe,chemical_pipe,universal_pipe,speed_upgrade,stack_upgrade,filter_upgrade,knozy_upgrade,dual_upgrade,filter_card,wrench}`) | 0.0.53.3 final recipes using tag ingredients; Universal Pipe and Guide Book recipes; no project recipe uses Chemical Pipe; Dual Upgrade has no recipe | Same as above; final recipe dump after KubeJS ran. |
| PiglinMine — Flowline guide mirror | <https://piglinmine.com/mod/flowline/book/flowline/guide/tools/upgrades> (and `basics/pipes`, `filters/rules`, `sides/pacing`) | English text of the in-game Patchouli guide (third-party mirror); confirms the Upgrades and Pipe Types pages. The Pacing mirror still carries the mod defaults 30/5, not the pack's 25/1. | Third-party mirror of the mod's guide; cross-checked against the jar's own Patchouli JSON. |

Specific files read for **[[Flowline]]** and its five pipe notes:

- `flowline-0.3.38-1.20.1.jar`: Patchouli `tools/upgrades.json`, `basics/pipes.json`, `filters/rules.json`, `filters/chemical_rules.json`, `sides/pacing.json`, `curved/curved_ends.json`; `assets/flowline/lang/en_us.json`; `data/flowline/recipes/*.json`; decompiled `item/UpgradeType.java`, `item/UpgradeItem.java`, `pipe/SideUpgrades.java`, `pipe/PipeType.java`, `pipe/SideConfig.java`, `pipe/Pacing.java`, `pipe/PipeBlockEntity.java`, `pipe/PipeBlock.java`, `pipe/transfer/EnergyTransfer.java`, `pipe/transfer/ItemTransfer.java`, `pipe/transfer/FluidTransfer.java`, `menu/PipeMenu.java`, `client/PipeScreen.java`, `curved/CurvedEnd.java`, `filter/FilterEntry.java`, `filter/CompiledFilter.java`, `FlowlineConfig.java`, `test/PipeGameTests.java`, `test/DualUpgradeGameTests.java`.
- Pack 0.0.53.3: `overrides/defaultconfigs/flowline-server.toml`; `overrides/config/flowline-client.toml`.
- ForgeBase 0.0.53.3 Flowline mod page, tweaks page and item pages (all 12 Flowline items); PiglinMine guide pages.

## Mob spawners

| Source | Link | Supports | Trust |
|---|---|---|---|
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/config/apotheosis/{apotheosis,spawner}.cfg`, `insaneae2addons-common.toml`, `enderio/machines-common.toml`, `industrialforegoing/machine-agriculture-husbandry.toml`, `brandon3055/DraconicEvolution.cfg`, `hostilenetworks.cfg`, `extrahnn.cfg`; quest chapters `crazy_ae2.snbt`, `mob_grinding.snbt`, `hostile_neural_networks.snbt`, `woot.snbt`, `industrial_foregoing.snbt`, `draconic_evolution.snbt`, `tips_and_tricks.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/server_scripts/mods_recipes/crazyae2addons/add_cradle.js`, `recipe_change/remove_recipes.js`, `mods_recipes/enderio/add.js`, `mods_recipes/mob_grinding_utils/add_kubejs.js`; `kubejs/data/mob_grinding_utils/tags/entity_types/no_dreadful_spawn.json`; FAQ `kubejs/assets/kubejs/guides/kubejs/guide/faq/10.faq_mob_farm_issues.md` | Primary pack files, read directly 20 Dec 2026. |
| Local 0.0.53.3 Prism instance mods folder | Local Prism instance | `Apotheosis-1.20.1-7.4.8.jar`, `insaneae2addons-3.2.5.jar`, `crazyae2addons-3.2.5-all.jar`, `mob_grinding_utils-1.20.1-1.1.0.jar`, `EnderIO-1.20.1-6.2.18-beta-all.jar`, `industrial-foregoing-1.20.1-3.5.28.jar`, `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`, `HostileNeuralNetworks-1.20.1-5.3.3.jar`, `woot-revived-20.1.1.11.jar`, `GatewaysToEternity-1.20.1-4.2.6.jar`: lang files, recipes, guide pages, blockstate/model lists, class bytecode and multiblock pattern strings | Shipped mod jars, read directly 20 Dec 2026. |
| Apotheosis source, branch `1.20` | <https://github.com/Shadows-of-Fire/Apotheosis/tree/1.20> | `spawn/spawner/ApothSpawnerTile.java`, `ApothSpawnerBlock.java`, `ApothSpawnerItem.java`; `spawn/SpawnerModule.java`; `spawn/modifiers/SpawnerStats.java`; `spawn/enchantment/CapturingEnchant.java`; `data/apotheosis/recipes/spawner/*.json`; `assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/spawner/*.json` | Primary mod source (7.4.8 in this pack). |
| Mob Grinding Utils source, branch `MC1.20.1-forge` | <https://github.com/vadis365/Mob-Grinding-Utils/tree/MC1.20.1-forge> | `TileEntitySaw.java`, `ItemSawUpgrade.java`, `ServerConfig.java`, `TileEntityMGUSpawner.java`, `BlockEntitySpawner.java`, `ContainerMGUSpawner.java`, `GuiMGUSpawner.java`, `MessageEntitySpawner.java`, `RestrictedHandlerSlot.java`, `ItemSpawnerUpgrade.java`, `TileEntityXPSolidifier.java`, `BlockDreadfulDirt.java`, `ItemMobSwab.java`, `ChickenFuseEvent.java`; generated recipes `gm_chicken_feed`, `recipe_mob_swab`, `recipe_entity_spawner`, `recipe_spawner_upgrade_*`, `recipe_xpsolidifier_upgrade`, `solidify/jelly_baby` | Primary mod source (1.20.1-1.1.0). |
| Insane AE2 Addons 3.2.5 jar | <https://cdn.modrinth.com/data/e9wrOeG3/versions/7zcYF3QG/insaneae2addons-3.2.5.jar> | In-game guide `assets/insaneae2addons/ae2guide/insaneguide/*.md`; `defs/InsaneMultiblocks.class` (`buildSpawnerExtractor`, `buildMobFarm` pattern strings); mob-storage block/entity classes; `data/insaneae2addons/recipes/*.json` including `research/mob_cell.json` and `fabrication/mob_cell.json` | Primary mod jar; SHA-1 identical to the local instance copy. |
| Draconic Evolution source, branch `1.20` | <https://github.com/Draconic-Inc/Draconic-Evolution/tree/1.20> | `TileStabilizedSpawner.java`, `StabilizedSpawnerLogic.java`, `MobSoul.java`, `DEConfig.java` | Primary mod source (3.1.2.621 in this pack). |
| Minecraft 1.20.1 client jar `client-1.20.1-20230612.114412-srg.jar` | Local Prism library copy | `net.minecraft.world.level.BaseSpawner` constructor defaults (20 / 200 / 800 / 4 / 6 / 16 / 4), read with `javap` | Official Mojang jar. |
| ForgeBase pages | <https://forgebase.johnhalls.com/projectinfinity/mods/apotheosis> and siblings `mob-grinding-utils`, `dark-utilities`, `crazy-ae2-addons`, `insane-ae2-addons`, `enderio`, `industrial-foregoing`, `woot-revived`, `hostile-neural-networks`, `draconic-evolution`; item pages `items/draconicevolution/stabilized_spawner`, `items/enderio/broken_spawner` | Mod versions, pack recipe dump, fan limits, Woot and Industrial Foregoing descriptions, the no-recipe finding for the Stabilized Spawner | Fan project, read from the published release and a running server. Not official. |

Specific files read for **[[Mob spawners]]**:

- Pack 0.0.53.3: `overrides/config/apotheosis/{apotheosis,spawner}.cfg`, `insaneae2addons-common.toml`, `enderio/machines-common.toml`, `industrialforegoing/machine-agriculture-husbandry.toml`, `brandon3055/DraconicEvolution.cfg`, `hostilenetworks.cfg`, `extrahnn.cfg`; quest chapters `crazy_ae2.snbt`, `mob_grinding.snbt`, `hostile_neural_networks.snbt`, `woot.snbt`, `industrial_foregoing.snbt`, `draconic_evolution.snbt`, `tips_and_tricks.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/server_scripts/mods_recipes/crazyae2addons/add_cradle.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/server_scripts/mods_recipes/enderio/add.js`; `kubejs/server_scripts/mods_recipes/mob_grinding_utils/add_kubejs.js`; `kubejs/data/mob_grinding_utils/tags/entity_types/no_dreadful_spawn.json`; `kubejs/assets/kubejs/guides/kubejs/guide/faq/10.faq_mob_farm_issues.md`; `kubejs/server_scripts/mods_recipes/thermal/add.js`; `kubejs/server_scripts/tags.js`.
- Local 0.0.53.3 jars: `Apotheosis-1.20.1-7.4.8.jar`, `insaneae2addons-3.2.5.jar`, `crazyae2addons-3.2.5-all.jar`, `mob_grinding_utils-1.20.1-1.1.0.jar`, `EnderIO-1.20.1-6.2.18-beta-all.jar`, `industrial-foregoing-1.20.1-3.5.28.jar`, `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`, `HostileNeuralNetworks-1.20.1-5.3.3.jar` (`model_tiers/*.json`), `woot-revived-20.1.1.11.jar`, `GatewaysToEternity-1.20.1-4.2.6.jar`, `Cyclic-1.20.1-1.13.7.jar`, `Forge-justdirethings-1.2.1.jar`, `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`, `sophisticatedcore-1.20.1-1.5.47.2523.jar`, `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`, `cofh_core-1.20.1-11.0.2.56.jar` (liquid XP fluids, buckets, `forge:experience` tags, recipes and conversion constants).
- Insane AE2 Addons 3.2.5 jar entries above; the pack removed `insaneae2addons:spawner_extractor_controller` from normal crafting and added it as an `insaneae2addons:cradle` recipe (`add_cradle.js`).
- ForgeBase 0.0.53.3 pages: Apotheosis, Mob Grinding Utils, Dark Utilities, Insane AE2 Addons, Crazy AE2 Addons, Ender IO, Industrial Foregoing, Woot Revived, Hostile Neural Networks, Draconic Evolution, and the Stabilized Mob Spawner / Broken Spawner item pages; also the older Crazy AE2 Addons 0.0.51.4 guide page.

## Spawn eggs

| Source | Link | Supports | Trust |
|---|---|---|---|
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/config/ftbquests/quests/chapters/mob_grinding.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (quest 63); `overrides/kubejs/data/mob_grinding_utils/tags/entity_types/{no_spawn,no_dreadful_spawn}.json` (no `no_swab` override); `kubejs/server_scripts/tags.js`; `kubejs/server_scripts/mods_recipes/thermal/add.js`; `overrides/config/apotheosis/{apotheosis,spawner}.cfg` | Primary pack files, read directly 23 Dec 2026. |
| Local 0.0.53.3 Prism instance mods folder | Local Prism instance | `mob_grinding_utils-1.20.1-1.1.0.jar`: `data/mob_grinding_utils/tags/entity_types/no_swab.json`, `data/mob_grinding_utils/recipes/{gm_chicken_feed,recipe_mob_swab}.json`, `ItemMobSwab`, `ChickenFuseEvent`, `EntityInteractionEvent`, `FluidIngredient`, `TileEntitySinkTank`, `TileEntityTank`, `TileEntityAbsorptionHopper`; `Apotheosis-1.20.1-7.4.8.jar`: `CapturingEnchant`; `twilightforest-1.20.1-4.3.2508-universal.jar`: `TFEntities` (Forge spawn eggs), `CourtyardMain`, `BossSpawnerBlockEntity`, `NagaSpawnerBlockEntity`, `EnforcedHomePoint`, `Naga`; `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar`: `CourtEvents.nagaDefeated`, `CourtProgress`, `NicheBlockEntity`; liquid-XP jars `Cyclic-1.20.1-1.13.7.jar`, `Forge-justdirethings-1.2.1.jar`, `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`, `sophisticatedcore-1.20.1-1.5.47.2523.jar`, `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`, `cofh_core-1.20.1-11.0.2.56.jar`, `EnderIO-1.20.1-6.2.18-beta-all.jar`, `industrial-foregoing-1.20.1-3.5.28.jar` (fluids, buckets, `forge:experience` tags, recipes, conversion constants) | Shipped mod jars, read directly 23 Dec 2026. |
| `allthemodium-1.20.1-47.1.25-2.5.8.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `com/thevortex/allthemodium/registry/ModRegistry.class` (decompiled: `PIGLICH` via `createMonsterEntity("piglich", …)`; `SPAWN_EGGS` is an empty `ArrayList` never added to), `ItemRegistry.class` (four bucket items only), `assets/allthemodium/lang/en_us.json` (no spawn-egg item key; `entity.allthemodium.piglich` only), `data/allthemodium/worldgen/structure/ancient_pyramid.json` (`spawn_overrides.monster` → `allthemodium:piglich`, weight 4500, min/max 1, `bounding_box: "piece"`), `data/allthemodium/tags/worldgen/biome/has_structure/ancient_pyramid_biomes.json` (`allthemodium:soul_sand_valley`), `data/allthemodium/worldgen/structure_set/ancient_pyramid.json` (spacing 15, separation 10) | Primary mod jar, decompiled/read directly 23 Dec 2026. |
| `industrial-foregoing-1.20.1-3.5.28.jar` and `EnderIO-1.20.1-6.2.18-beta-all.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `com/buuz135/industrial/item/MobImprisonmentToolItem.class` (capture rejects Player, dead mobs, filled tool and `mob_imprisonment_tool_blacklist`), `data/industrialforegoing/tags/entity_types/mob_imprisonment_tool_blacklist.json` (empty), `data/industrialforegoing/recipes/mob_imprisonment_tool.json`; `com/enderio/base/common/util/EntityCaptureUtils.class` (`canSerialize`, `SOUL_VIAL_BLACKLIST`, `isBlacklistedBoss` = `forge:bosses`), `com/enderio/base/common/item/tool/SoulVialItem.class` (`catchEntity`), `data/enderio/tags/entity_types/soul_vial_blacklist.json` (`minecraft:warden`); no `forge:bosses` tag file in the 0.0.53.3 jars lists `allthemodium:piglich` (BOMD, Botania, Cataclysm, Twilight Forest only), and `kubejs/data/` adds no blacklist override | Primary mod jars, decompiled/read directly 23 Dec 2026. |
| No-spawn-egg audit — local 0.0.53.3 Prism instance jars + vanilla client jar | Local Prism instance / local Prism libraries (`client-1.20.1-20230612.114412-srg.jar`, `-extra.jar`) | All `mods/*.jar` and vanilla classes parsed for `LivingEntity` ancestry; entity registries and `*_spawn_egg` item models checked per jar; no-egg mobs confirmed in `BOMD-Forge-1.20.1-1.1.2.jar` (`BMDEntities`), `Botania-1.20.1-456-FORGE.jar` (`BotaniaEntities`), `L_Enders_Cataclysm-3.31.jar` (`ModEntities`, 40 egg models), `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar` (`DEContent`), `MutantMonsters-v8.0.8-1.20.1-Forge.jar` (`ModRegistry`), `NuclearCraft-1.20.1-1.2.40.jar` (`Entities`), `twilightforest-1.20.1-4.3.2508-universal.jar` (`TFEntities` egg-colour rule, `TFItems`, 53 egg models), `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar` (`ScholarContent`, `EndCubeContent`), `aether_dragon-1.4.3.jar` (`ModEntities`), `Forge-justdirethings-1.2.1.jar` (`DecoyEntity`), `Mekanism-1.20.1-10.4.16.80.jar` (`EntityRobit`, `ItemRobit`, `MekanismItems.ROBIT`), `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar` (`ModEntityTypes`, drone classes), `EndlessBiomes 1.6.1 - 1.20.1.jar` (`EndlessbiomesModEntities`, `EndlessbiomesModItems`); vanilla `Items.class` spawn-egg strings (no giant/illusioner; wither/ender_dragon present) | Primary jars, scanned 23 Dec 2026. |
| Apotheosis source, branch `1.20` | <https://github.com/Shadows-of-Fire/Apotheosis/tree/1.20> | `spawn/enchantment/CapturingEnchant.java` (`level / 250F`, max 5, `WEAPON` + axes, cost `28 + 15 × (level − 1)`); `assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/spawner/capturing.json` | Primary mod source (7.4.8 in this pack). |
| Mob Grinding Utils source, branch `MC1.20.1-forge` | <https://github.com/vadis365/Mob-Grinding-Utils/tree/MC1.20.1-forge> | `ItemMobSwab.java`, `ChickenFuseEvent.java`, `FluidIngredient.java`, `TileEntitySinkTank.java`, `TileEntityTank.java`, `TileEntityAbsorptionHopper.java`; generated recipes `gm_chicken_feed`, `recipe_mob_swab`, `recipe_tank`, `recipe_tank_sink` | Primary mod source (1.20.1-1.1.0). |
| Forge 47.4.29 | Local Prism libraries: `forge-1.20.1-47.4.29-client.jar`, `forge-1.20.1-47.4.29-universal.jar` | `net.minecraft.world.entity.player.Player.m_36157_` (`interactOn` — spectator, `ForgeHooks.onInteractEntity`, `entity.interact`, then `ItemStack.interactLivingEntity` only on `PASS` and a `LivingEntity` target); `Mob.m_6096_` / `m_6071_`; `net.minecraftforge.common.ForgeSpawnEggItem` (`TYPE_MAP`, `CommonHandler.onCommonSetup`, `fromEntityType` → `SpawnEggItem.byId` fallback); `Villager` / `WanderingTrader` / `Pig` / `Strider` `m_6071_`; `SpawnEggItem` (`BY_ID`, `m_43213_`); `Items` (`f_42601_` = villager spawn egg) | Official Forge jar, read with `javap` 23 Dec 2026. |
| Minecraft 1.20.1 client jar `client-1.20.1-20230612.114412-srg.jar` / `-extra.jar` | Local Prism libraries | `net.minecraft.world.item.SpawnEggItem` (`BY_ID` populated by the constructor, `byId`); `net.minecraft.world.item.Items` (spawn-egg items — none for Giant or Illusioner); `Mob.m_6096_` / `m_6071_`; `net.minecraft.world.entity.npc.{Villager,WanderingTrader}`, `net.minecraft.world.entity.animal.horse.AbstractHorse`, `net.minecraft.world.entity.animal.{Pig,Strider}` `mobInteract`; `assets/minecraft/lang/en_us.json` (`entity.minecraft.giant`, `entity.minecraft.illusioner`) | Official Mojang jars, read 23 Dec 2026. |
| ForgeBase — Apotheosis · Mob Grinding Utils | <https://forgebase.johnhalls.com/projectinfinity/mods/apotheosis> · <https://forgebase.johnhalls.com/projectinfinity/mods/mob-grinding-utils> | Mod versions, recipes and the pack recipe dump | Fan project, not official. |

Specific files read for **[[Spawn eggs]]**:

- Pack 0.0.53.3: `config/ftbquests/quests/chapters/mob_grinding.snbt` (quest 63); `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/data/mob_grinding_utils/tags/entity_types/{no_spawn,no_dreadful_spawn}.json` (no `no_swab.json`); `kubejs/server_scripts/tags.js`; `kubejs/server_scripts/mods_recipes/thermal/add.js` (`thermal:solidified_experience_to_xp`); `config/apotheosis/{apotheosis,spawner}.cfg`.
- Local 0.0.53.3 jars: `mob_grinding_utils-1.20.1-1.1.0.jar` — `data/mob_grinding_utils/tags/entity_types/no_swab.json` (`minecraft:wither`, `minecraft:ender_dragon`), `data/mob_grinding_utils/recipes/{gm_chicken_feed,recipe_mob_swab}.json`, `ItemMobSwab`, `ChickenFuseEvent` (`getSpawnEgg` returns `ItemStack.EMPTY` for a null `ForgeSpawnEggItem.fromEntityType`; the fuse lambda drops only a non-empty stack), `EntityInteractionEvent` (`WanderingTrader` swab case, `mguMobName`, `countDown`, adult-only), `FluidIngredient`, `TileEntitySinkTank`, `TileEntityTank`, `TileEntityAbsorptionHopper`; `Apotheosis-1.20.1-7.4.8.jar` — `CapturingEnchant`; `twilightforest-1.20.1-4.3.2508-universal.jar` — `TFEntities` (Forge spawn eggs), `CourtyardMain`, `BossSpawnerBlockEntity`, `NagaSpawnerBlockEntity`, `EnforcedHomePoint`, `Naga`; `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar` — `CourtEvents.nagaDefeated`, `CourtProgress`, `NicheBlockEntity`.
- Piglich: `allthemodium-1.20.1-47.1.25-2.5.8.jar` — `ModRegistry.class` and `ItemRegistry.class` (decompiled; entity only, empty `SPAWN_EGGS`), `assets/allthemodium/lang/en_us.json`, `data/allthemodium/worldgen/structure/ancient_pyramid.json`, `data/allthemodium/tags/worldgen/biome/has_structure/ancient_pyramid_biomes.json`, `data/allthemodium/worldgen/structure_set/ancient_pyramid.json`; `mob_grinding_utils-1.20.1-1.1.0.jar` — `ChickenFuseEvent.class`; `industrial-foregoing-1.20.1-3.5.28.jar` — `MobImprisonmentToolItem.class`, `data/industrialforegoing/tags/entity_types/mob_imprisonment_tool_blacklist.json`, `data/industrialforegoing/recipes/mob_imprisonment_tool.json`; `EnderIO-1.20.1-6.2.18-beta-all.jar` — `EntityCaptureUtils.class`, `SoulVialItem.class`, `data/enderio/tags/entity_types/soul_vial_blacklist.json`; every 0.0.53.3 jar's `forge:bosses` entity tag checked for `allthemodium:piglich` (none), and `kubejs/data/` checked for blacklist overrides (none).
- No-spawn-egg audit (23 Dec 2026): every class in `mods/*.jar` and vanilla `client-1.20.1-20230612.114412-srg.jar` parsed for `LivingEntity` ancestry; each registered living entity matched to its jar's `*_spawn_egg` item models and `ForgeSpawnEggItem` references; `MobGrindingUtils` `ChickenFuseEvent` re-checked for the empty-stack drop; `data/mob_grinding_utils/tags/entity_types/no_swab.json` checked across all jars (only the MGU file, no additions). Classes/registries read for the no-egg list: BOMD `BMDEntities`, `BaseEntity`; Botania `BotaniaEntities`, `PixieEntity`, `GaiaGuardianEntity`, `PinkWitherEntity`; Cataclysm `ModEntities`, `Drowned_Host_Entity`; Draconic Evolution `DEContent`, `DraconicGuardianEntity`, `GuardianWither`; Mutant Monsters `ModRegistry`, `EndersoulClone`; NuclearCraft `Entities`, `EntityWastelandBoss`, `AnomalyEntity` and six anomaly subclasses; Twilight Forest `TFEntities` (`build` egg condition), `TFEntityNames`, `TFItems`, `LichMinion`, `LoyalZombie`, `RisingZombie`, `UpperGoblinKnight`, `RovingCube`, `PlateauBoss`; Twilight Forest addon `ScholarContent`, `MinotaurScholar`, `EndCubeContent`; Aether Dragon `ModEntities`, `TamedAetherDragonEntity`, `RebornMobEntity`; Just Dire Things `DecoyEntity`; Mekanism `EntityRobit`, `ItemRobit`, `MekanismItems`; PneumaticCraft `ModEntityTypes`, `AbstractDroneEntity`, `DroneEntity` subclasses; Endless Biomes `EndlessbiomesModEntities`, `EndlessbiomesModItems`, `FallingFrisbeeEntity`, `BlockTickerEntity`.
- Forge 47.4.29 (`forge-1.20.1-47.4.29-client.jar`, `-universal.jar` in Prism libraries): `net.minecraft.world.entity.player.Player.m_36157_` (`interactOn`), `net.minecraft.world.entity.Mob` (`m_6096_`, `m_6071_`), `net.minecraft.world.item.SpawnEggItem`, `net.minecraft.world.item.Items` (`f_42601_` = villager spawn egg), `net.minecraft.world.entity.npc.{Villager,WanderingTrader}` `m_6071_`, `net.minecraft.world.entity.animal.horse.AbstractHorse` `m_6071_`, `net.minecraft.world.entity.animal.{Pig,Strider}` `m_6071_`, `net.minecraftforge.common.ForgeSpawnEggItem` (`fromEntityType`, `TYPE_MAP`, `CommonHandler.onCommonSetup`).
- Vanilla `client-1.20.1-20230612.114412-extra.jar` / `-srg.jar`: `assets/minecraft/lang/en_us.json` (`entity.minecraft.giant`, `entity.minecraft.illusioner`); `net.minecraft.world.item.SpawnEggItem` (`BY_ID`, `byId`); `net.minecraft.world.item.Items`; `net.minecraft.world.entity.npc.{Villager,WanderingTrader}`, `net.minecraft.world.entity.animal.horse.AbstractHorse`, `net.minecraft.world.entity.animal.{Pig,Strider}`.
- Liquid-XP files as listed under [[Sources#Mob spawners]] (`TileEntitySinkTank`, `TileEntityTank`, `TileEntityAbsorptionHopper`, `FluidIngredient`; `kubejs/server_scripts/mods_recipes/thermal/add.js`; `kubejs/server_scripts/tags.js`; `forge:experience` tag files).

## Experience farms

| Source | Link | Supports | Trust |
|---|---|---|---|
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/config/mysticalagriculture-common.toml`, `insaneae2addons-common.toml`, `universalenchants-server.toml`, `apotheosis/{enchantments,potion}.cfg`, `cyclic.toml`, `actuallyadditions-common.toml`, `industrialforegoing/machine-agriculture-husbandry.toml`, `industrialforegoing/machine-resource-production.toml`; `overrides/kubejs/server_scripts/mods_recipes/{thermal/add.js,sophisticatedstorage/add.js,mysticalagriculture/add_seeds_crafts.js}`; `extendedcrafting/seed_crafting/tier4/add_crafting_core_recipes.js`; `masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js` and `essenceforge_layout.js`; quest chapters `mob_grinding.snbt`, `botanic.snbt`, `masterful_machinery.snbt`, `tips_and_tricks.snbt`, `ultimate_challenges.snbt`, `crazy_ae2.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` | Primary pack files, read directly 20 Dec 2026. |
| Local 0.0.53.3 Prism instance mods folder | Local Prism instance | `MysticalAgriculture-1.20.1-7.0.24.jar`, `BotanyPots-Forge-1.20.1-13.0.0.jar`, `mob_grinding_utils-1.20.1-1.1.0.jar`, `EnderIO-1.20.1-6.2.18-beta-all.jar`, `Cyclic-1.20.1-1.13.7.jar`, `Forge-justdirethings-1.2.1.jar`, `industrial-foregoing-1.20.1-3.5.28.jar`, `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`, `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`, `insaneae2addons-3.2.5.jar`, `woot-revived-20.1.1.11.jar`, `Apotheosis-1.20.1-7.4.8.jar`, `thermal_expansion-1.20.1-11.0.1.29.jar`, `cofh_core-1.20.1-11.0.2.56.jar`, `sophisticatedbackpacks-1.20.1-3.26.27.2293.jar`, `sophisticatedstorage-1.20.1-1.5.29.2277.jar`, `sophisticatedcore-1.20.1-1.5.47.2523.jar`, `modular-routers-12.1.1+mc1.20.1.jar`, `BloodMagic-1.18-1.20.1-3.3.8-50.jar`, `MasterfulMachinery-3-1.20.1-0.1.36.9.jar`: lang files, guide pages, recipes, `data/forge/tags/fluids/experience.json`, class bytecode and constants | Shipped mod jars, read directly 20 Dec 2026. |
| Apotheosis source, branch `1.20` | <https://github.com/Shadows-of-Fire/Apotheosis/tree/1.20> | `ench/table/EnchantingRecipe.java`, `ApothEnchantmentMenu.java`, `util/ApothMiscUtil.java`, `ench/table/` recipes `xp_bottle*.json`, guide `experience_costs.json` | Primary mod source (7.4.8 in this pack). |
| EnderIO source, branch `1.20.1` | <https://github.com/Team-EnderIO/EnderIO/tree/1.20.1> | `XPVacuumBlockEntity.java`, `XPObeliskBlockEntity.java`, `VacuumMachineBlockEntity.java`, `ExperienceRodItem.java`, `ExperienceUtil.java`, `XPBoostHandler.java` | Primary mod source (6.2.18-beta in this pack). |
| Mystical Agriculture source, branch `1.20` | <https://github.com/BlakeBr0/MysticalAgriculture/tree/1.20> | `ExperienceCapsuleItem.java`, `ExperienceCapsuleHandler.java`, `api/crop/CropType.java`; jar bytecode `ModCrops`, `ModCorePlugin`, `ExperienceCapsuleUtils`, `ExperienceDropletItem`, `CropComponentIngredient` | Primary mod source/jar (7.0.24 in this pack). |
| PneumaticCraft: Repressurized source, branch `1.20.1` | <https://github.com/TeamPneumatic/pnc-repressurized/tree/1.20.1> | `MemoryStickItem.java`, `XPFluidManager.java`, `MiscEventHandler.java` (`registerXPFluid(…, 20)`), `AerialInterfaceBlockEntity.java` | Primary mod source (6.0.23+mc1.20.1 in this pack). |
| Mob Grinding Utils source, branch `MC1.20.1-forge` | <https://github.com/vadis365/Mob-Grinding-Utils/tree/MC1.20.1-forge> | `TileEntitySinkTank.java`, `TileEntityAbsorptionHopper.java`, `TileEntitySaw.java`, `TileEntityXPTap.java`, `TileEntityXPSolidifier.java`, `FillXPBottleEvent.java`, `ModItems.java` | Primary mod source (1.20.1-1.1.0 in this pack). |
| Minecraft Wiki — Experience (revision 3918698), Bottle o' Enchanting (revision 3939842), Zombie (revision 3952214) | <https://minecraft.wiki/w/Experience?oldid=3918698> · <https://minecraft.wiki/w/Bottle_o%27_Enchanting?oldid=3939842> · <https://minecraft.wiki/w/Zombie?oldid=3952214> | Mobs drop XP only for player/tamed-wolf kills within 5 s; Bottle o' Enchanting gives 3–11 XP (average 7.0); adult zombie 5 XP, baby 12 XP | Community wiki, read directly 20 Dec 2026. |
| ForgeBase pages | <https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/xp_solidifier> · `items/actuallyadditions/solidified_experience` · `items/mysticalagriculture/experience_seeds` · `items/mysticalagriculture/experience_essence` · `items/mysticalagriculture/experience_capsule` | 0.0.53.3 recipe dump: no recipe for Experience Solidifier or Solidified Experience; Experience Seeds has the Extended Crafting combination and the Botany Pots crop; the mod's infusion recipe is not listed | Fan project, read from the published release recipe dump. Not official. |

Specific files read for **[[Experience farms]]**:

- Pack 0.0.53.3: `overrides/config/mysticalagriculture-common.toml`, `insaneae2addons-common.toml`, `universalenchants-server.toml`, `apotheosis/{enchantments,potion}.cfg`, `cyclic.toml`, `actuallyadditions-common.toml`, `industrialforegoing/machine-agriculture-husbandry.toml`, `industrialforegoing/machine-resource-production.toml`; `overrides/kubejs/server_scripts/mods_recipes/thermal/add.js`; `mods_recipes/sophisticatedstorage/add.js`; `mods_recipes/mysticalagriculture/add_seeds_crafts.js`; `mods_recipes/extendedcrafting/seed_crafting/tier4/add_crafting_core_recipes.js`; `mods_recipes/masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js`; `mods_recipes/masterfull_machinery/essenceforge/essenceforge_layout.js`; quest chapters `mob_grinding.snbt`, `botanic.snbt`, `masterful_machinery.snbt`, `tips_and_tricks.snbt`, `ultimate_challenges.snbt`, `crazy_ae2.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`.
- Local 0.0.53.3 jars: `MysticalAgriculture-1.20.1-7.0.24.jar` (guide, recipes, `ExperienceCapsuleItem`/`Handler`/`Utils`, `ExperienceDropletItem`, `ModCrops`, `ModCorePlugin`, `CropComponentIngredient`, `CropTier`, `CropType`), `BotanyPots-Forge-1.20.1-13.0.0.jar` (`data/botanypots/recipes/mysticalagriculture/crop/experience.json`), `mob_grinding_utils-1.20.1-1.1.0.jar` (`TileEntitySaw`, `TileEntitySinkTank`, `TileEntityAbsorptionHopper`, `TileEntityXPTap`, `TileEntityXPSolidifier`, `ModItems`, `FillXPBottleEvent`, recipes), `EnderIO-1.20.1-6.2.18-beta-all.jar` (`XPVacuumBlockEntity`, `XPObeliskBlockEntity`, `VacuumMachineBlockEntity`, `ExperienceRodItem`, `ExperienceUtil`, `XPBoostHandler`), `Cyclic-1.20.1-1.13.7.jar` (`TileExpPylon`, `BlockExpPylon`, lang), `Forge-justdirethings-1.2.1.jar` (`ExperienceHolderBE`, `ExperienceHolderFluidTank`, `mach_experienceholder.json`), `industrial-foregoing-1.20.1-3.5.28.jar` (`MobCrusherTile`, `MobDuplicatorTile`, `SewerTile`, `ResourcefulFurnaceTile`, recipes), `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar` (`MemoryStickItem`, `XPFluidManager`, `MiscEventHandler`, `AerialInterfaceBlockEntity`, guide), `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` (`TileEntityXPSolidifier`, `ItemSolidifiedExperience`, `SolidXpLootModifier`, booklet lang), `insaneae2addons-3.2.5.jar` (`mob_farm.md`, `auto_enchanter.md`, `MobFarmControllerBE`, `MobLootSimulator`, XP shard recipes), `woot-revived-20.1.1.11.jar` (`upgrades/xp.md`, `XpItem`, XP upgrade recipes), `Apotheosis-1.20.1-7.4.8.jar` (`xp_bottle*.json`, guide `experience_costs.json`), `thermal_expansion-1.20.1-11.0.1.29.jar` (bottler/centrifuge recipes), `cofh_core-1.20.1-11.0.2.56.jar` (`forge:experience` tag), `sophisticatedbackpacks-1.20.1-3.26.27.2293.jar`, `sophisticatedstorage-1.20.1-1.5.29.2277.jar`, `sophisticatedcore-1.20.1-1.5.47.2523.jar` (XP pump recipe/lang/tank), `modular-routers-12.1.1+mc1.20.1.jar` (`xp_vacuum.json`, `XPCollection`, `CompiledVacuumModule`), `BloodMagic-1.18-1.20.1-3.3.8-50.jar` (`book_experience.json`), `MasterfulMachinery-3-1.20.1-0.1.36.9.jar` (`ConsumeRecipeIngredientEntry`, `ChanceUtils`).
- Mod source: Apotheosis `ApothEnchantmentMenu.java`, `EnchantingRecipe.java`, `ApothMiscUtil.java`; EnderIO `XPVacuumBlockEntity.java`, `XPObeliskBlockEntity.java`, `VacuumMachineBlockEntity.java`, `ExperienceRodItem.java`, `ExperienceUtil.java`, `XPBoostHandler.java`; Mystical Agriculture `ExperienceCapsuleItem.java`, `ExperienceCapsuleHandler.java`, `CropType.java`; PneumaticCraft `MemoryStickItem.java`, `XPFluidManager.java`, `MiscEventHandler.java`, `AerialInterfaceBlockEntity.java`; Mob Grinding Utils `TileEntitySinkTank.java`, `TileEntityAbsorptionHopper.java`.
- ForgeBase item pages listed above; Minecraft Wiki pages listed above.

## Actually Additions

| Source | Link | Supports | Trust |
|---|---|---|---|
| Actually Subtractions 1.2.14.20 jar | [Modrinth file W4qz3vMV](https://modrinth.com/project/p0GIFyBv/version/W4qz3vMV) (`ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`) | All mod data quoted in the new section: recipe JSONs (`laser`, `mininglens`, `crushing`, `empowering`, `pressing`, `fermenting`, `liquid_fuel`, `solid_fuel`, `compress`, `decompress`, machine recipes), worldgen (`ore_black_quartz`), loot tables and loot modifiers, Patchouli booklet files and lang strings | Primary mod jar, read directly 21 Dec 2026; matches Project Infinity 0.0.53.3 |
| Actually Additions source (`MelnCat/ActuallyAdditions`, `port/1.20.1`) | [commit `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) (`gradle.properties` = `1.2.14.20`) | Machine logic, constants and mechanics: atomic reconstructor, lenses, Empowerer, generators, machines, laser relays, phantomfaces, tools, crops/coffee, loot modifiers, config definitions, booklet generator | Primary mod source for the exact jar version |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/config/actuallyadditions-common.toml`; `overrides/config/jamd/mining.json`; `overrides/config/jei/blacklist.json`; `overrides/config/ProjectE/{pregenerated_emc,custom_emc}.json`; quest chapters `masterful_machinery.snbt`, `projecte.snbt` and `ftbquestlocalizer` lang; KubeJS scripts `mods_recipes/actually_subtractions/{add_crushing,add_empowering,add_laser}.js`, `misc.js`, `tags.js`, `recipe_change/remove_recipes.js`, `mods_recipes/{botania,enderio,mekanism,thermal,extendedcrafting,masterfull_machinery}` and `scripts/world_interaction_scripts/fix_mining_common_ore_library.js`; Botany Pots crop files under `kubejs/data/botanypots/recipes/actuallysubtration/crop/` | Primary pack files, read directly 21 Dec 2026 |
| ForgeBase — Actually Subtractions guide | <https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions> | 0.0.53.3 ships 1.2.14.20+mc1.20.1; guide, pack-added routes, quest summaries, config and version history | Fan project read from the pack files and published release; not official |
| ForgeBase — Actually Subtractions recipe changes | <https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions> | 17 rewritten recipes and 1 removed recipe (Lens of Disruption), with recipe ids | Same as above; final recipe dump after KubeJS |
| Patchouli 1.20.1 source | [BookEntry.java](https://github.com/VazkiiMods/Patchouli/blob/1.20.1/Xplat/src/main/java/vazkii/patchouli/client/book/BookEntry.java) and [en_us.json](https://github.com/VazkiiMods/Patchouli/blob/1.20.1/Xplat/src/main/resources/assets/patchouli/lang/en_us.json) | Advancement-locking rule (`advancement != null`), `show_progress`, Entry Index UI label; pack runs Patchouli 1.20.1-85-FORGE | Primary mod source/strings for the Patchouli version in the pack |

Specific files read for the **Actually Additions** section:

- `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`: `data/actuallyadditions/recipes/**` (including `laser/`, `mininglens/`, `crushing/`, `empowering/`, `pressing/`, `fermenting/`, `liquid_fuel/`, `solid_fuel/`, `compress/`, `decompress/`), `data/actuallyadditions/worldgen/**`, `data/actuallyadditions/loot_tables/blocks/**`, `data/actuallyadditions/loot_modifiers/*.json`, `data/actuallyadditions/patchouli_books/booklet/book.json`, `assets/actuallyadditions/patchouli_books/booklet/en_us/**`, `assets/actuallyadditions/lang/en_us.json`.
- Source at `da2c776`: `TileEntityAtomicReconstructor.java`, `TileEntityEmpowerer.java`, `TileEntityDisplayStand.java`, `EmpowererRecipe.java`, `TileEntityCoalGenerator.java`, `TileEntityOilGenerator.java`, `TileEntityBioReactor.java`, `TileEntityLeafGenerator.java`, `TileEntityHeatCollector.java`, `TileEntityCanolaPress.java`, `TileEntityFermentingBarrel.java`, `TileEntityEnergizer.java`, `TileEntityEnervator.java`, `TileEntityBatteryBox.java`, `TileEntityCrusher.java`, `TileEntityCrusherDouble.java`, `TileEntityPoweredFurnace.java`, `TileEntityLavaFactoryController.java`, `TileEntityFarmer.java`, `TileEntityBreaker.java`, `TileEntityPlacer.java`, `TileEntityLongRangeBreaker.java`, `TileEntityRangedCollector.java`, `TileEntityDropper.java`, `TileEntityVerticalDigger.java`, `TileEntityFeeder.java`, `TileEntityFluidCollector.java`, `TileEntityFluidPlacer.java`, `TileEntityFireworkBox.java`, `TileEntityShockSuppressor.java`, `TileEntityPlayerInterface.java`, `TileEntityXPSolidifier.java`, `TileEntityCoffeeMachine.java`, `TileEntityLaserRelay*.java`, `TileEntityItemInterface*.java`, `TileEntityPhantom*.java`, `BlockPhantom.java`, `BlockGreenhouseGlass.java`, `BlockShockSuppressor.java`, `BlockLavaFactoryController.java`, `BlockAtomicReconstructor.java`, `MethodHandler.java`, `Lens*.java`, `DrillItem.java`, `AllInOneTool.java`, `ItemDrillUpgrade.java`, `ItemBattery.java`, `ItemEnergy.java`, `ItemMagnetRing.java`, `ItemGrowthRing.java`, `ItemTeleportStaff.java`, `ItemLeafBlower.java`, `Sack*.java`, `ItemCoffee.java`, `ItemSolidifiedExperience.java`, `ItemWingsOfTheBats.java`, `ItemFilter.java`, `ItemTag.java`, `Filler.java`, `CanolaSeed.java`, `Worm.java`, `EntityWorm.java`, `LootModifier` classes (`GrassLootModifier`, `BatLootModifier`, `DungeonLootModifier`, `SolidXpLootModifier`), `PatchouliGenerator.java`, `ActuallyItems.java`, `ActuallyBlocks.java`.
- Pack: all files listed in the pack-zip row above; in particular `overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/{add_crushing,add_empowering,add_laser}.js`, `overrides/kubejs/server_scripts/mods_recipes/masterfull_machinery/{ports_and_controllers.js,mechanical_empowerer/mechanical_empowerer_recipes_tier1.js,mechanical_empowerer/mechanical_empowerer_recipes_tier2.js}`, quest chapters `masterful_machinery.snbt` and `projecte.snbt`, `overrides/config/actuallyadditions-common.toml`.
- ForgeBase 0.0.53.3 Actually Subtractions guide and recipe-changes page; item pages for Advanced Coil, Coal Generator, Ring of Magnetizing and XP Solidifier.

## Apotheosis — enchanting

| Source | Link | Supports | Trust |
|---|---|---|---|
| Local 0.0.53.3 Prism instance | Local Prism instance | `Apotheosis-1.20.1-7.4.8.jar`: guide pages `assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/enchanting/**`, `data/apotheosis/enchanting_stats/*.json`, recipes `library`, `enchanting/*` and the shelf recipes, tags `infused_shelves`, `basic_skulls`, `deepslate`, `assets/apotheosis/lang/en_us.json`; `config/apotheosis/{apotheosis,ench}.cfg`; `kubejs/server_scripts/recipe_change/replace_items.js`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/assets/kubejs/lang/en_us.json` | Shipped mod jar and pack files, read directly 22 Dec 2026. |
| Apotheosis source, branch `1.20` | <https://github.com/Shadows-of-Fire/Apotheosis/tree/1.20> | `ench/library/{EnchLibraryTile,EnchLibraryContainer,EnchLibraryScreen,EnchLibraryBlock}.java`, `ench/table/{ApothEnchantmentMenu,EnchantingRecipe,EnchantingStatRegistry,RealEnchantmentHelper}.java`, `mixin/CandleBlockMixin.java`; `gradle.properties` version 7.4.8 | Primary mod source (7.4.8 in this pack). |
| ForgeBase — Apotheosis recipe changes and Deepshelf of Arcane Treasures item page | <https://forgebase.johnhalls.com/projectinfinity/tweaks/apotheosis> · <https://forgebase.johnhalls.com/projectinfinity/items/apotheosis/treasure_shelf> | Apotheosis recipes modified by the pack; the 0.0.53.3 recipe dump lists Deepshelf of Arcane Treasures as made from Deepshelf, Infinity 1, an emerald storage block and a gold storage block | Fan project, read from the published 0.0.53.3 recipe dump; not official. |

Specific files read for **[[Apotheosis]]**, **[[Enchanting progression]]** and **[[Enchantment Library]]**:

- Local 0.0.53.3 instance, `Apotheosis-1.20.1-7.4.8.jar`: guide entries `.../enchanting/utility/{library,filtering,treasure,scrapping,tomes}.json`, `.../enchanting/progression/{levels1_30,levels30_60,levels60_80,levels80_100}.json`, `.../enchanting/table/{stats,power,infusion,info,seed}.json`, `.../enchanting/changes/{experience_costs,enchantability,protection,sharpness,shears,tridents}.json`, `.../enchanting/enchantments/types.json`, `.../enchanting/anvil/{splitting,obliteration,unbreaking}.json`; `data/apotheosis/enchanting_stats/*.json`; recipes `data/apotheosis/recipes/{library,dormant_deepshelf,echoing_deepshelf,soul_touched_deepshelf,echoing_sculkshelf,soul_touched_sculkshelf,endshelf,sightshelf,sightshelf_t2,rectifier,rectifier_t2,rectifier_t3,filtering_shelf,treasure_shelf,cobweb}.json` and `data/apotheosis/recipes/enchanting/{infused_hellshelf,infused_seashelf,deepshelf,ender_library,improved_scrap_tome,extraction_tome,infused_breath,trident,carrot,xp_bottle,xp_bottle_2,xp_bottle_3}.json`; `data/apotheosis/tags/items/infused_shelves.json`; `data/apotheosis/tags/blocks/basic_skulls.json`; `data/apotheosis/tags/items/deepslate.json`; `assets/apotheosis/lang/en_us.json`.
- Local 0.0.53.3 instance, pack: `config/apotheosis/{apotheosis,ench}.cfg`; `kubejs/server_scripts/recipe_change/replace_items.js`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/assets/kubejs/lang/en_us.json`.
- Source, branch `1.20` at version 7.4.8: `EnchLibraryTile.java`, `EnchLibraryContainer.java`, `EnchLibraryScreen.java`, `EnchLibraryBlock.java`, `EnchantingRecipe.java`, `EnchantingStatRegistry.java`, `ApothEnchantmentMenu.java`, `RealEnchantmentHelper.java`, `CandleBlockMixin.java`.
- ForgeBase Apotheosis recipe-changes page and Deepshelf of Arcane Treasures item page (0.0.53.3 recipe dump).

## Armor and weapon upgrades

| Source | Link | Supports | Trust |
|---|---|---|---|
| ForgeBase — Project Infinity 0.1 item pages | <https://forgebase.johnhalls.com/projectinfinity/items/> (e.g. `armorplus/ender_dragon_helmet`, `mysticalagriculture/inferium_helmet`, `draconicevolution/wyvern_chestpiece`, `projecte/rm_helmet`, `cataclysm/soul_render`) | Pack-final recipe, recipe type, "no recipe" and Tags data for every set in [[Armor and weapon upgrades]]; read from the 0.0.53.3 recipe dump | Fan project (John Hall), not official |
| ForgeBase — guides and tweak pages | <https://forgebase.johnhalls.com/projectinfinity/mods/just-dire-things> · `tweaks/just-dire-things` · `mods/draconic-evolution` · `mods/advancedae` · `mods/redstone-arsenal` · `mods/armorplus` · `tweaks/armorplus` | JDT upgrade installation and tier-upgrade retention; DE fusion chain and modules; AdvancedAE quantum cards; Redstone Arsenal has no tier ladder; ArmorPlus recipe changes (Infinity 4 on Ender Dragon/Slayer smithing, removed Ardite and Knight Slime) | Same as above |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/config/{mythicbotany.json5,botania-common.toml,apotheosis/apotheosis.cfg}`; `overrides/kubejs/server_scripts/mods_recipes/{justdirethings/add,allthemodium/allthemodium_and_alloys,projecte/add,armorplus/add}.js`; `overrides/kubejs/server_scripts/recipe_change/{remove_recipes,replace_items}.js`; `overrides/kubejs/data/draconicevolution/recipes/tools/*.json`; `overrides/kubejs/data/botanicalextramachinery/recipes/terra_plate/alfsteel_ingot.json` | Primary pack files, read directly 22 Dec 2026 |
| Mod jars and source in the local Prism instance (`Project Infinity 0.1-0.0.52.1` folder) | Local instance `mods/`: ArmorPlus 20.2.3, BloodMagic 3.3.8-50, Botania 1.20.1-456-FORGE, Cataclysm 3.31, Cyclic 1.13.7, Draconic Evolution 3.1.2.621, Draconic Additions 2.4.1.5, Just Dire Things 1.1.7, Mekanism 10.4.16.80, Mystical Agriculture 7.0.24, Mystical Adaptations 1.0.1, MythicBotany 4.0.4, NuclearCraft Neoteric, Outer End 1.0.13, PneumaticCraft 6.0.23, ProjectE, ProjectExtended 1.5.0, Redstone Arsenal 8.0.1.24, Thermal Extra, Twilight Forest 4.3.2508, AdvancedAE 1.3.6 | Recipe JSONs, tags, guide entries, lang strings and class code cited per section; source on GitHub: `Draconic-Inc/Draconic-Evolution` branch `1.20` (`IFusionDataTransfer.java`, `IFusionRecipe.java`, `ModularItemMenu.java`, `KeyBindings.java`), `WayofTime/BloodMagic` `1.20.1`, `VazkiiMods/Botania` tag `release-1.20.1-456`, `noeppi-noeppi/MythicBotany` `master` | Primary mod files and source, read directly 22 Dec 2026 |
| Minecraft Wiki — Smithing | <https://minecraft.wiki/w/Smithing> | Smithing upgrades retain enchantments, trims, name, prior-work penalty and durability points lost | Community wiki, accessed 22 Dec 2026 |
| Vault notes | [[Apotheosis]], [[Enchanting progression]], [[Blood Magic]], [[Rituals]], [[Sentient tools]], [[Tools and Gear]] | Module switches, Infusion Enchanting, Living Armour and Sentient tool mechanics, Actually Additions AIOT and goggles | Internal cross-references |

## Gateways

| Source | Link | Supports | Trust |
|---|---|---|---|
| Project Infinity 0.1 0.0.53.3 pack files (local Prism instance) | Local Prism instance | `kubejs/data/gateways/gateways/*.json` (34 gate files); `kubejs/assets/gateways/lang/en_us.json`; `logs/latest.log` line "Registered 43 gateways." | Primary pack files and client log, read directly 23 Dec 2026. |
| Local 0.0.53.3 Prism instance mods | Local Prism instance | `GatewaysToEternity-1.20.1-4.2.6.jar`: `data/gateways/gateways/*.json` (7), `data/gateways/gear_sets/*.json`, `assets/gateways/lang/en_us.json`, classes `NormalGateway`, `GateRules`, `Wave`, `WaveEntity$StandardWaveEntity`, `WaveModifier$AttributeModifier`, `EndlessGateway`; `gatewaysmg1.20.1-1.1.1.jar` (More Gateways 1.1.1): 6 gate files, lang, `META-INF/mods.toml`; `Placebo-1.20.1-8.6.3.jar`: `DynamicRegistry.class`, `PlaceboCodecs.class`; `mods/` listing for absent mods | Shipped mod jars, read directly 23 Dec 2026. |

Specific files read for **[[Gateways]]**:

- Pack: `kubejs/data/gateways/gateways/*.json` (34 files — all waves, mobs, counts, modifiers, timers, rewards, rules, conditions, top-level `spawn_range`/`completion_xp`); `kubejs/assets/gateways/lang/en_us.json`; `logs/latest.log` (23 Dec 2026 12:55:04 — `Registered 43 gateways.`); `mods/` folder (no `alexsmobs`, `born_in_chaos_v1`, `deeperdarker` or `netherexp`).
- Jars: `GatewaysToEternity-1.20.1-4.2.6.jar` (`data/gateways/gateways/*.json`, `data/gateways/gear_sets/*.json`, `assets/gateways/lang/en_us.json`, bytecode of `NormalGateway`, `GateRules`, `Wave`, `WaveEntity$StandardWaveEntity`, `WaveModifier$AttributeModifier`, `EndlessGateway`); `gatewaysmg1.20.1-1.1.1.jar` (`data/gateways/gateways/*.json`, `assets/gateways/lang/en_us.json`, `META-INF/mods.toml`); `Placebo-1.20.1-8.6.3.jar` (`DynamicRegistry.class`, `PlaceboCodecs.class`).

## Honeycomb

| Source | Link | Supports | Trust |
|---|---|---|---|
| Minecraft Wiki — Beehive | <https://minecraft.wiki/w/Beehive> | 3 honeycomb from shears, honey level 0–5 and reset, dispenser harvest, campfire rule, comparator, beehive crafting | Community wiki, read 23 Dec 2026. |
| Minecraft Wiki — Bee Nest | <https://minecraft.wiki/w/Bee_Nest> | Natural generation and biome chances, sapling post-generation, 3-bee limit, Silk Touch | Community wiki, read 23 Dec 2026. |
| Minecraft Wiki — Bee | <https://minecraft.wiki/w/Bee> | Nectar conversion (~2 min), honey increments (1, 1% chance 2), 22-block range, breeding cooldown and baby growth | Community wiki, read 23 Dec 2026. |
| Minecraft Wiki — Candle | <https://minecraft.wiki/w/Candle> | Vanilla candle recipe (String + Honeycomb), used in the Cyclic wax comparison | Community wiki, read 23 Dec 2026. |
| Vanilla 1.20.1 client jar (`client-1.20.1-20230612.114412-srg.jar`) | Local Prism library | `BeehiveBlock` (shears branch: 3 honeycomb, reset to 0, durability), `BeehiveBlockEntity` (1 / 1% 2 increment, cap 5) | Official Mojang jar, read 23 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local instance | `config/mysticalagriculture-common.toml`; `kubejs/server_scripts/mods_recipes/mysticalagriculture/add_seeds_crafts.js`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js`; `config/ftbquests/quests/chapters/mystical_agriculture.snbt`; `config/ftbquests/quests/reward_tables/Tier2_Seed Bag.snbt`; `config/ProjectE/pregenerated_emc.json`, `config/ProjectE/custom_emc.json` | Primary pack files, read 23 Dec 2026. |
| Local 0.0.53.3 Prism instance: mod jars | Local instance | `MysticalAgriculture-1.20.1-7.0.24.jar`, `Cyclic-1.20.1-1.13.7.jar`, `thermal_expansion-1.20.1-11.0.1.29.jar`, `NuclearCraft-1.20.1-1.2.40.jar`, `BloodMagic-1.18-1.20.1-3.3.8-50.jar`, `BotanyPots-Forge-1.20.1-13.0.0.jar`, `TheOuterEnd-1.0.13.jar` | Shipped mod jars, read directly 23 Dec 2026. |

Specific files read for **[[Honeycomb]]**:

- Pack: `config/mysticalagriculture-common.toml`; `kubejs/server_scripts/mods_recipes/mysticalagriculture/add_seeds_crafts.js`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js`; `config/ftbquests/quests/chapters/mystical_agriculture.snbt`; `config/ftbquests/quests/reward_tables/Tier2_Seed Bag.snbt`; `config/ProjectE/pregenerated_emc.json` and `custom_emc.json`.
- Jars: `MysticalAgriculture-1.20.1-7.0.24.jar` (`ModCrops.class`, `MysticalCropBlock.class`, recipes `essence/minecraft/honeycomb.json`, `essence/minecraft/honey_bottle.json`, `honey_agglomeratio.json`, `seed/reprocessor/honey.json`); `Cyclic-1.20.1-1.13.7.jar` (`melter/wax_comb.json`, `melter/wax.json`, `melter/melt_candle.json`, `solidifier/honeycomb.json`, `solidifier/solidifier_honeyhive.json`, `crusher/redstone_wax.json`, `data/forge/tags/fluids/wax.json`); `thermal_expansion-1.20.1-11.0.1.29.jar` (`centrifuge_honeycomb.json`, `press_honeycomb_packing.json`, `press_honeycomb_unpacking.json`); `NuclearCraft-1.20.1-1.2.40.jar` (`extractor/thermal_honeycomb.json`); `BloodMagic-1.18-1.20.1-3.3.8-50.jar` (`chests/standard_dungeon/decent_alchemy.json`); `BotanyPots-Forge-1.20.1-13.0.0.jar` (`croparia/seed/honeycomb.json`); `TheOuterEnd-1.0.13.jar` (`azure_beehive.json`).
- Vanilla jar: `BeehiveBlock`, `BeehiveBlockEntity`.

## L_Ender's Cataclysm — Ancient Factory

| Source | Link | Supports | Trust |
|---|---|---|---|
| `L_Enders_Cataclysm-3.31.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `data/cataclysm/structures/ancient_factory_{s,a,q,d,e,w}.nbt` (also numbered `ancient_factory1..6.nbt`, which no template pool references); `worldgen/structure/ancient_factory.json`, `worldgen/structure_set/ancient_factory.json`, `tags/worldgen/biome/has_structure/ancient_factory_biomes.json`; `worldgen/template_pool/ancient_factory/*.json`; `advancements/find_ancient_factory.json`; `assets/cataclysm/lang/en_us.json`; `META-INF/mods.toml` (mod id `cataclysm`, version 3.31, author L_Ender) | Primary mod jar, read directly 23 Dec 2026. |
| Minecraft 1.20.1 client jar `minecraft-1.20.1-client.jar` and `client-1.20.1-20230612.114412-srg.jar` | Local Prism libraries | `assets/minecraft/blockstates/rail.json` and `assets/minecraft/models/block/template_rail_raised_{ne,sw}.json` (which end of an `ascending_*` rail is raised); `AbstractMinecart` bytecode (powered-rail launch-from-rest handles only `east_west` and `north_south`; ascending shapes apply a downhill push); `DetectorRailBlock`, `DiodeBlock` and `RedstoneTorchBlock` methods | Official Mojang jars, read 23 Dec 2026. |
| Minecraft Guides Wiki — Ancient Factory | <https://www.minecraft-guides.com/mod/cataclysm/wiki/ancient-factory/> | Hidden-room walkthrough: minecarts beside a bell with a button underneath; pressing the button sends them along the rails to above the dormant boss to trigger the piston door; a cart can jam and be nudged; room to the right of the Harbinger's resting spot; can be mined into beside the glass panes; factory chests/barrels are empty | Third-party fan guide (updated 30 Oct 2026), read 23 Dec 2026. Not official; the walkthrough was not checked in a running game. |
| L_Ender's Cataclysm Wiki — Ancient Factory | <https://lendercataclysm.wiki.gg/wiki/Ancient_Factory> (wikitext via `api.php`) | Overview: rarely generates deep underground in the Overworld in every cave biome; third structure; contains The Harbinger; located with the Eye of Mech | Official mod wiki (community-edited); stub page, read 23 Dec 2026. |

Specific files read for **[[Ancient Factory]]**:

- `L_Enders_Cataclysm-3.31.jar`: `data/cataclysm/structures/ancient_factory_{s,a,q,d,e,w}.nbt` and `ancient_factory{1..6}.nbt` (parsed to palette/block/entity data; the six used pieces assembled by their jigsaw names/orientations into 135,276 blocks), `worldgen/structure/ancient_factory.json`, `worldgen/structure_set/ancient_factory.json`, `worldgen/template_pool/ancient_factory/{start_pool,a,q,d,e,w,mob/*}.json`, `advancements/find_ancient_factory.json`, `META-INF/mods.toml`.
- Vanilla 1.20.1 jars: `assets/minecraft/blockstates/rail.json`; `template_rail_raised_ne.json`; `template_rail_raised_sw.json`; `AbstractMinecart` and `AbstractMinecart$1` bytecode; `DetectorRailBlock`, `DiodeBlock`, `PoweredRailBlock`, `RedstoneTorchBlock`, `RedstoneWallTorchBlock` method lists.
- Web: the Minecraft Guides Wiki Ancient Factory page (body text) and the L_Ender's Cataclysm Wiki Ancient Factory page (wikitext API).

## L_Ender's Cataclysm — Ancient Remnant

| Source | Link | Supports | Trust |
|---|---|---|---|
| `L_Enders_Cataclysm-3.31.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `Ancient_Remnant_Entity` and its inner goal classes (decompiled: attribute supplier, attack states, damage formulas, caps, sleep/necklace, respawner); `ModEntities.ANCIENT_REMNANT` (4.35×5.0, `fireImmune`, tracking 10); `data/cataclysm/loot_tables/entities/ancient_remnant.json`; `data/cataclysm/advancements/{kill_remnant,find_cursed_pyramid}.json`; `data/cataclysm/loot_tables/archaeology/cursed_pyramid{,_necklace}.json`; `data/cataclysm/worldgen/structure/cursed_pyramid.json`, `worldgen/structure_set/cursed_pyramid.json`, `tags/worldgen/biome/has_structure/cursed_pyramid_biomes.json`, `tags/worldgen/structure/eye_of_desert_located.json`; `data/cataclysm/structures/cursed_pyramid_*.nbt` (marker counts); `Cursed_Pyramid_Structure`, `DungeonEyeItem`, `Boss_Respawn_Spawner_Block`, `Boss_Respawn_Spawner_Block_Entity`, `Sandstorm_Entity`, `EarthQuake_Entity`, `Ancient_Desert_Stele_Entity`, `EffectCurse_Of_Desert`, `EffectStun`, `Necklace_Of_The_Desert`, `Remnant_Skull`, `Sandstorm_In_A_Bottle`; `data/cataclysm/recipes/desert_eye.json`; `data/cataclysm/tags/{blocks/remnant_immune,entity_types/ancient_remnant_target,entity_types/team_ancient_remnant}.json`; `data/minecraft/tags/entity_types/fall_damage_immune.json`; `assets/cataclysm/lang/en_us.json` | Primary mod jar, decompiled/read directly 23 Dec 2026. |
| L_Ender's Cataclysm Wiki — Ancient Remnant | <https://lendercataclysm.wiki.gg/wiki/Ancient_Remnant> (wikitext via `api.php`) | Infobox base stats and immunities; found asleep in the Cursed Pyramid and awakened with the necklace; theme "The Dryest Beast" | Official mod wiki (community-edited), stub page, read 23 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `config/cataclysm-common.toml` (`[mobs.ancient_remnant]`: combat multipliers, hp-damage values, caps, nature heal, respawner, ignore_mobgriefing); `config/bloodmagic-common.toml` (`sacrificialValues`, `defaultSacrificeValue`); `config/jei/blacklist.json`; `config/ProjectE/{pregenerated,custom}_emc.json`; `kubejs/data/hostilenetworks/data_models/cataclysm/ancient_remnant.json`; `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js`; `kubejs/server_scripts/mods_recipes/gateway/add.js`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/prediction_chamber/prediction_chamber_recipe.js`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/loot_fabrication_plant/loot_fabrication_plant_recipe.js` and `..._recipe2.js`; `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/ult_boss_prediction.js`; `kubejs/startup_scripts/woot/add_mobs.js`; `kubejs/client_scripts/jei/hide_spawn_eggs.js`; `config/ftbquests/quests/chapters/{mob_grinding,trophies,hostile_neural_networks}.snbt` | Primary pack files, read directly 23 Dec 2026. |

Specific files read for **[[Ancient Remnant]]**:

- Jar: the files listed in the first row (entity and inner classes decompiled with CFR; JSON, NBT, lang and tag files read from the jar).
- Pack: the files listed in the third row.
- Web: the L_Ender's Cataclysm Wiki Ancient Remnant page (wikitext API).

## Bosses — the boss-bar fights of every world

| Source | Link | Supports | Trust |
|---|---|---|---|
| Local 0.0.53.3 Prism instance: mod jars | Local Prism instance | `L_Enders_Cataclysm-3.31.jar`, `BOMD-Forge-1.20.1-1.1.2.jar`, `twilightforest-1.20.1-4.3.2508-universal.jar`, `twilightbossplus-1.20.1-forge-1.3.3.jar`, `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar`, `mob_grinding_utils-1.20.1-1.1.0.jar`, `void_lords-1.1.3.jar`, `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`, `aether_dragon-1.4.3.jar`, `Botania-1.20.1-456-FORGE.jar`, `witherplus-1.20.1-forge-0.2.3.jar`, `wardenplus-1.20.1-forge-0.4.0.jar`, `enderdragonplus-1.20.1-forge-0.3.2.jar`, `ender_dragon_loot-1.20.1.jar` — classes, loot tables, recipes, structures, template pools, advancements and language files | Shipped mod jars, decompiled with CFR and read directly 23 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `config/cataclysm-common.toml`, `config/bosses_of_mass_destruction.json5`, `config/twilightforest-common.toml`, `config/twilightbossplus/*.toml`, `config/void_lords-common.toml`, `config/witherplus-common.toml`, `config/wardenplus-common.toml`, `config/enderdragonplus-common.toml`, `config/aether_dragon-common.toml`; `kubejs/server_scripts/lootjs/{lootjs_add,remove_loot}.js`; `kubejs/server_scripts/scripts/world_interaction_scripts/cataclysm_break_respawners.js`; `kubejs/data/cataclysm/worldgen/structure/{cursed_pyramid,frosted_prison}.json`; `kubejs/client_scripts/jei/hide_spawn_eggs.js`; `kubejs/data/hostilenetworks/data_models/**`; `config/ftbquests/quests/chapters/trophies.snbt` | Primary pack files, read directly 23 Dec 2026. |
| Minecraft 1.20.1 client jars (local Prism libraries) | Local Prism libraries | `client-1.20.1-20230612.114412-extra.jar`: `data/minecraft/loot_tables/entities/{ender_dragon,wither,warden,elder_guardian}.json`; `client-1.20.1-20230612.114412-srg.jar`: `Items`, `Blocks`, `Attributes`, `EntityType`, `EndCrystal`, `EndDragonFight`, `EnderDragon`, `WitherBoss` bytecode, and vanilla block/entity field names resolved by backtracking the string constants before each `putstatic` | Official Mojang jars, read 23 Dec 2026. |
| Botania lexicon entries | Inside `Botania-1.20.1-456-FORGE.jar` | `assets/botania/patchouli_books/lexicon/en_us/entries/alfhomancy/gaia_ritual.json` and `gaia_ritual_hardmode.json`; `assets/botania/lang/en_us.json` (`botania.page.gaiaRitual*`) | Primary mod files. |

Specific files and classes read for **[[Bosses]]**:

- Cataclysm: the 8 boss entity classes (attribute suppliers, `m_6071_`/`AwakenGoal`/`AfterDefeatBoss` methods), `AltarOfFire_Block_Entity`, `AltarOfAbyss_Block_Entity`, `AltarOfVoid_Block_Entity`, `Cursed_tombstone_Entity`, `Cursed_Tombstone_Block`, `Boss_Respawn_Spawner_Block` and `Boss_Respawn_Spawner_Block_Entity`, `DungeonEyeItem`, `ModItems` (eye registrations), `structures/Cursed_Pyramid_Structure`; `data/cataclysm/loot_tables/entities/*.json`, `recipes/*.json`, `archaeology/*.json`, `worldgen/structure/*.json`, `worldgen/structure_set/*.json`, `tags/worldgen/biome/has_structure/*.json`, `tags/worldgen/structure/eye_of_*_located.json`, `worldgen/template_pool/**`; the `*.nbt` templates parsed with a hand-written NBT reader (`the_harbinger`, `scylla`, `monstrosity`, `frosted_prison_bottom_7`, `ruined_citadel5`, `sunken_city_lower`, `burning_arena2`).
- Bosses of Mass Destruction: `GauntletBlackstoneBlock`, `SoulStarItem`, `SoulStarEntity`, `LichKillCounter`, `ObsidilithSummonBlock`, `VoidBlossomSummonBlockEntity`, `VoidBlossomArenaStructureFeature`, `BrimstoneNectarItem`, `ChiseledStoneAltarBlock`, `ServerGauntletDeathHandler`, `ObsidilithUtils`, `GuardianSpawnState`-style helpers; `loot_tables/entities/*.json`, `loot_tables/chests/*.json`, `recipes/*.json`, `worldgen/structure/*.json`, biome tags; `structures/*/*.nbt`.
- Twilight Forest and Twilight Boss Plus: `twilightforest.entity.boss.*` attribute suppliers (`javap`); `data/twilightforest/loot_tables/entities/*.json`, `loot_tables/chests/*.json`, `advancements/*.json`, `assets/twilightforest/lang/en_us.json`; `config/twilightbossplus/*.toml`. Naga spawner and home: `twilightforest.world.components.structures.courtyard.CourtyardMain` (places `TFBlocks.NAGA_BOSS_SPAWNER`), `twilightforest.block.entity.spawner.{BossSpawnerBlockEntity,NagaSpawnerBlockEntity}` (`tick`, `getRange` 50, `spawnMyBoss`), `twilightforest.entity.EnforcedHomePoint`, `twilightforest.entity.boss.Naga` (`isMobWithinHomeArea`, `getHomeRadius`), `twilightforest.init.TFEntities` (Forge spawn eggs), `twilightforest.util.LegacyLandmarkPlacements` in the same jar; Reviving Ancient Buildings `CourtEvents.nagaDefeated`, `CourtProgress`, `NicheBlockEntity` in `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar`; Mob Swab `ItemMobSwab`, `ChickenFuseEvent` and `data/mob_grinding_utils/tags/entity_types/no_swab.json` in `mob_grinding_utils-1.20.1-1.1.0.jar` (see [[Sources#Mob spawners]]).
- Void Lords: `ulthaar/event/ForgeEvents`, `ulthaar/block/AbyssAltarBlock`, `ulthaar/entity/RitualEntity`, `ulthaar/item/DrownedEyeItem`, `gormakh/entity/GorMakhEntity`, `nyx/item/ElementalCrystalItem`, `nyx/event/RitualHandler`, `golem/AncientGolemEntity`, `golem/GolemRegistry`, `cathedral/CathedralManager`, `cathedral/CultMapTrade`, `stranger/StrangerEvents`, `BossScaling`, `world/city/CityEvents`; `data/void_lords/recipes/*.json`, `loot_tables/entities/*.json`, `worldgen/structure/*.json`, `worldgen/structure_set/*.json`, `tags/worldgen/biome/has_structure/cathedral.json`; `config/void_lords-common.toml`.
- Draconic Evolution: `world/ChaosIslandFeature`, `entity/guardian/GuardianSpawnState`, `entity/guardian/GuardianFightManager`, `entity/guardian/DraconicGuardianEntity`, `blocks/tileentity/TileChaosCrystal`, `DEConfig`; `data/draconicevolution/worldgen/{configured_feature,placed_feature}/chaos_island.json`, `forge/biome_modifier/chaoos_island.json`.
- Aether Dragon: `block/SpecialSpawnerBlock`, `RebornGameplayEvents`, `entity/RebornMobEntity`; `data/aether_dragon/worldgen/{structure,structure_set,template_pool}`, `structures/goldcity_overworld.nbt`, `loot_tables/chests/aether_dragon_overworld.json`, `assets/aether_dragon/lang/en_us.json`.
- Wither Plus, Warden Plus, Ender Dragon Plus: the three `config/*-common.toml` files, `data/witherplus/{loot_modifiers,recipes}/special_*`, `data/enderdragonplus/recipes/ending_crystal.json`.
- Vanilla: the four loot tables, `EnderDragon` (12,000 / 500 XP constants), `WitherBoss` (50 XP, Nether Star), `EndCrystal`, `EndDragonFight`, `Items`/`Blocks`/`Attributes`/`EntityType` field resolution.

## Hostile Neural Networks and LP per interval

| Source | Link | Supports | Trust |
|---|---|---|---|
| Hostile Neural Networks source, branch `1.20` | <https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20> | Mod version 5.3.3, data-model schema and defaults, tier thresholds and accuracy, Simulation Chamber and Loot Fabricator tick loops, Model Framework attunement, kill data through a Deep Learner, config defaults, model_tiers and data_models resources | Primary source (mod author's repository). |
| Placebo source, branch `1.20`, `ItemAdapter.java` | <https://github.com/Shadows-of-Fire/Placebo/blob/1.20/src/main/java/dev/shadowsoffire/placebo/json/ItemAdapter.java> | `optional` drops: an item id from an uninstalled mod becomes `Items.AIR` and an empty stack; the HNN codec then removes empty stacks | Primary source (library author's repository). |
| Sanguine Neural Networks source, branch `1.20.1` | <https://github.com/MtcLeo05/Sanguine-Neural-Networks/tree/1.20.1> | Virtual Sacrificer cycle used for the LP-per-interval basis | Primary source (mod author's repository). |
| Local 0.0.53.3 Prism instance: HNN, pack data models and SNN files | Local Prism instance | `mods/HostileNeuralNetworks-1.20.1-5.3.3.jar` (67 data models, 5 model_tiers, lang, recipes), `kubejs/data/hostilenetworks/data_models/**` (40 files), `config/hostilenetworks.cfg`, `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js`, `config/sanguine_networks-common.toml`, `mods/` folder and `logs/latest.log` mod list; `logs/latest.log` 12:55:04 23 Dec 2026 registry lines `[hostilenetworks/]: Registered 65 data_models.` and `Registered 5 model_tiers.` | Primary files, read directly 23 Dec 2026. `logs/latest.log` lists `thermal 11.0.6` as a child of `thermal_foundation` and has no `artifacts`, `reliquary` or `ars_nouveau`. |
| Project Infinity 0.1 0.0.53.3 pack zip | <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> | `overrides/kubejs/data/hostilenetworks/data_models/**` (40 files, identical to the instance), `overrides/config/hostilenetworks.cfg`, `overrides/config/sanguine_networks-common.toml`, `overrides/kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` | Primary pack files, read directly 23 Dec 2026. |

Specific files read for **[[Hostile Neural Networks]]** and **[[LP per interval]]**:

- HNN source: `data/DataModel.java` (codec defaults, `sim_cost` per-tick doc comment, `getPredictionDrop`, `fabDrops.removeIf(ItemStack::isEmpty)`), `data/ModelTier.java` (tier enum defaults and `getByData`), `data/CachedModel.java` (`getAccuracy` continuous interpolation), `data/DataModelRegistry.java` (`getForEntity` uses primary `entity` only), `tile/SimChamberTileEntity.java` (`serverTick` 300-tick loop, input shrink, accuracy roll, outputs, 1 data per cycle, per-tick `sim_cost`), `tile/LootFabTileEntity.java` (`serverTick` 60 ticks × 256 FE/t, 1 Prediction per output), `HostileEvents.java` (Model Framework attunement, Deep Learner kill data), `HostileConfig.java` (config defaults).
- HNN jar: `assets/hostilenetworks/lang/en_us.json`; `data/hostilenetworks/model_tiers/*.json`; `data/hostilenetworks/recipes/{prediction_matrix,sim_chamber,loot_fabricator,deep_learner,framework}.json` and `recipes/living_matter/**`; all 67 jar `data_models/*.json`.
- Pack: `kubejs/data/hostilenetworks/data_models/**` (40 files), including the 10 `twilightforest` overrides carrying an `artifacts` condition; `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` (four tiers, 63 entities); `kubejs/server_scripts/kubejs_materials.js` (Chaos Guardian prediction → `kubejs:chaos_guardian_prediction`); `config/hostilenetworks.cfg`; `config/sanguine_networks-common.toml`.
- 0.0.53.3 instance: `mods/` directory and `logs/latest.log` mod list, plus its 23 Dec 2026 12:55:04 log lines `Registered 65 data_models.` and `Registered 5 model_tiers.` (which confirms the condition-based 65 count); 1.20.1 client `en_us.json` and installed mod jars' `assets/*/lang/en_us.json` for mob and item display names.

## Allthemodium — The Other

| Source | Link | Supports | Trust |
|---|---|---|---|
| `allthemodium-1.20.1-47.1.25-2.5.8.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `META-INF/mods.toml` (mod id `allthemodium`, version 2.5.8); `assets/allthemodium/patchouli_books/allthemodium_book/en_us/entries/dimensions/{otherdim,teleport_pad,miningdim}.json`; `assets/allthemodium/lang/en_us.json` (`teleport.pad`, `how.to.teleport`); `com/thevortex/allthemodium/blocks/TeleportPad.class` and `com/thevortex/allthemodium/reference/TweakProxy.class` (decompiled with `javap`); `data/allthemodium/dimension/the_other.json` and `dimension_type/the_other.json`; `data/allthemodium/recipes/{teleport_pad,allthemodium_nugget_from_ingot}.json`; `data/allthemodium/loot_tables/blocks/{allthemodium_ore,other_vibranium_ore}.json`; `data/allthemodium/forge/biome_modifier/allthemodium/{allthemodium,dim_ores/ore_allthemodium,the_other/{allthemodium,vibranium}}.json`; `data/allthemodium/tags/worldgen/biome/{other_biomes,mining_features/other_features}.json` | Primary mod jar, read directly 23 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `kubejs/server_scripts/recipe_change/remove_recipes.js` (line 241, `removeRecipebyOutput` entry `allthemodium:teleport_pad`); `kubejs/server_scripts/mods_recipes/allthemodium/allthemodium_and_alloys.js` (lines 14–24, KubeJS 3×3 Teleport Pad recipe); `kubejs/server_scripts/functions.js` (`create3x3`); `config/ftbquests/quests/chapters/allthemodium.snbt` (quest `4E22DBF17286B3F4` Teleport Pad task and quest `1C014E4F1DE73C03` rewards); `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.allthemodium.quest25.description1–3`); `mods/` folder (no `allthetweaks` jar) | Primary pack files, read directly 23 Dec 2026. |
| `L_Enders_Cataclysm-3.31.jar` and `Cyclic-1.20.1-1.13.7.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `data/cataclysm/recipes/abyss_eye.json` (Eye of Abyss recipe); `data/cyclic/recipes/netherite_pressure_plate.json` (Netherite Pressure Plate recipe); `assets/cyclic/lang/en_us.json` item names | Primary mod jars, read directly 23 Dec 2026. |

Specific files read for **[[The Other]]**:

- Allthemodium jar: the files listed in the first row; `TeleportPad` and `TweakProxy` bytecode read with `javap -p -c`.
- Pack: the files listed in the second row; `kubejs/data/cataclysm/recipes/` contains only a stonecutting recipe (no `abyss_eye` override).
- Cataclysm and Cyclic jars: the two recipe JSONs listed in the third row.

## Industrial Foregoing — Ether Gas

| Source | Link | Supports | Trust |
|---|---|---|---|
| `industrial-foregoing-1.20.1-3.5.28.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `META-INF/mods.toml` (mod id `industrialforegoing`); `data/industrialforegoing/recipes/laser_drill_fluid/{ether_gas,lava,oil}.json`; `data/industrialforegoing/recipes/dissolution_chamber/laser_lens{0..15}.json`; `data/industrialforegoing/recipes/{stasis_chamber,fluid_laser_base,laser_drill}.json`; `com/buuz135/industrial/block/resourceproduction/tile/FluidLaserBaseTile.class` and `$1` (decompiled with `javap -p -c`); `com/buuz135/industrial/recipe/LaserDrillFluidRecipe.class`; `com/buuz135/industrial/block/resourceproduction/tile/LaserDrillTile.class` and `ILaserBase.class`; `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/resource_production/{ether_gas,fluid_laser_base,laser_drill,ore_laser_base}.json` and `misc/stasis_chamber.json`; `assets/industrialforegoing/lang/en_us.json` | Primary mod jar, read directly 23 Dec 2026. |
| `ifwootaddon-20.1.1.2.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `META-INF/mods.toml` (mod id `ifwootaddon`, version 20.1.1.2, display name "Industrial Foregoing: Woot Addon"); `assets/ifwootaddon/lang/en_us.json`; `assets/woot_revived/guidebook/upgrades/industrial-foregoing.md`; `wootrevived/ifwootaddon/upgrades/LaserDrill.class` and `LaserDrill$Variant.class` (decompiled with `javap -p -c`); `wootrevived/ifwootaddon/mixins/LaserLensItemMixin.class`; `wootrevived/ifwootaddon/registries/IFItemsRegistry.class`; `ifwootaddon.mixins.json`; `data/ifwootaddon/recipes/dissolution_chamber/{laser_drill_upgrade,stygian_laser_lens}.json`; `data/ifwootaddon/recipes/laser_drill_fluid/*.json` (15 mob-tear recipes); `data/ifwootaddon/recipes/laser_drill_ore/stygian_dust.json`; `data/ifwootaddon/recipes/laser_lens_*.json` | Primary mod jar, decompiled/read directly 23 Dec 2026. |
| `woot-revived-20.1.1.11.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `META-INF/mods.toml` (mod id `woot_revived`, version 20.1.1.11); `assets/woot_revived/guidebook/machines-blocks/upgrade-slot.md`; `assets/woot_revived/lang/en_us.json`; `data/woot_revived/recipes/{upgrade_base,factory_upgrade}.json` | Primary mod jar, read directly 23 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `kubejs/server_scripts/mods_recipes/industrialforegoing/add_ether_gas.js` (blue lens + `allthemodium:piglich` → 25 mB ether gas); `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js` (replacement Laser Drill Upgrade recipe); `kubejs/server_scripts/mods_recipes/industrialforegoing/add_laser.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js` (line 431 `ifwootaddon:dissolution_chamber/laser_drill_upgrade`); `config/industrialforegoing/machine-resource-production.toml` (`FluidLaserBaseConfig.maxProgress = 20`); `config/ftbquests/quests/chapters/industrial_foregoing.snbt` (quest `4DE479CF689A5A65`, Ether Gas bucket task) and `woot.snbt` (quest `405320B5E5B9B6AC`, Laser Drill Upgrade task); `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.industrial_foregoing.quest30.description1–2`); `config/jei/blacklist.json` (line 4334 `industrialforegoing:ether_gas_bucket`); `kubejs/server_scripts/mods_recipes/ae2/add_reaction.js` and the Essenceforge / Fire Attuned scripts (ether gas as input) | Primary pack files, read directly 23 Dec 2026. |

Specific files read for **[[Ether Gas]]**:

- Industrial Foregoing jar: the files listed in the first row; `FluidLaserBaseTile`, `LaserDrillTile`, `LaserDrillFluidRecipe` and `ILaserBase` bytecode read with `javap -p -c`.
- Woot addon jar: the files listed in the second row; `LaserDrill` and `LaserDrill$Variant` bytecode read with `javap -p -c`.
- Woot Revived jar and pack: the files listed in the third and fourth rows.

## Industrial Foregoing — Stasis Chamber

| Source | Link | Supports | Trust |
|---|---|---|---|
| `industrial-foregoing-1.20.1-3.5.28.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `META-INF/mods.toml`; `com/buuz135/industrial/block/misc/StasisChamberBlock.class`; `com/buuz135/industrial/block/misc/tile/StasisChamberTile.class`; `com/buuz135/industrial/config/machine/misc/StasisChamberConfig.class`; `com/buuz135/industrial/block/tile/{IndustrialWorkingTile,IndustrialWorkingTile$1,IndustrialWorkingTile$WorkAction,IndustrialAreaWorkingTile,IndustrialMachineTile}.class`; `com/buuz135/industrial/module/ModuleMisc.class` (`LivingTickEvent` handler); `com/buuz135/industrial/item/addon/{Speed,Efficiency,Processing,Range}AddonItem.class`; `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/misc/stasis_chamber.json` and `basics/addons.json`; `data/industrialforegoing/recipes/stasis_chamber.json`; `data/industrialforegoing/recipes/dissolution_chamber/{speed,efficiency,processing}_addon_{1,2}.json`; `assets/industrialforegoing/lang/en_us.json` | Primary mod jar, read with `javap -p -c` 23 Dec 2026. |
| `titanium-1.20.1-3.8.37.jar` (local instance) | Local Prism instance | `com/hrznstudio/titanium/component/progress/{ProgressBarComponent,MultiProgressBarHandler}.class`; `com/hrznstudio/titanium/component/energy/EnergyStorageComponent.class` | Primary library jar, read directly 23 Dec 2026. |
| `ifeu-1.20.1-2.5.000.jar` (local instance) | Local Prism instance | `META-INF/mods.toml` (mod id `ifeu`, version 1.20.1-2.5.000, display name "Industrial Foregoing: Extra Upgrades"); `ifeu.mixins.json`; `net/yxiao233/ifeu/mixin/entity/MixinStasisChamberTile.class`; `net/yxiao233/ifeu/api/item/{HealAddonItem,IFEUAddonItem}.class`; `net/yxiao233/ifeu/common/utils/AugmentInventoryHelper.class`; `assets/ifeu/lang/en_us.json` (`heal_addon_1..6`); `data/ifeu/recipes/dissolution_chamber/heal_addon_{1..6}.json` | Primary mod jar, read directly 23 Dec 2026. |
| `collections_of_optimizations-6.0.19-all.jar` (local instance) | Local Prism instance | `com/misanthropy/collections_of_optimizations/mixin/industrialforegoing/MixinModuleMisc.class` (`coo$skipStasisTagChurn`); `com/misanthropy/collections_of_optimizations/core/PersistentKeys.class` (`lacks`) | Primary mod jar, read directly 23 Dec 2026. |
| Minecraft 1.20.1 client mappings + Forge 47.4.29 / vanilla jars (local Prism libraries) | Local Prism libraries; Mojang 1.20.1 client mappings (`client.txt`) | Name resolution: `m_6072_` = `canChangeDimensions`, `m_6457_` = `startSeenByPlayer`, `m_6452_` = `stopSeenByPlayer`, `f_19597_` = `MOVEMENT_SLOWDOWN`, `m_21557_` = `setNoAi`, `m_5634_` = `heal`; `WitherBoss` and `EnderDragon` override `canChangeDimensions()` to false; `Entity` / `LivingEntity` / `Mob` bytecode | Official mappings and jars, read 23 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `config/industrialforegoing/machine-misc.toml` (`[MachineMiscConfig.StasisChamberConfig]`); `config/ftbquests/quests/chapters/industrial_foregoing.snbt` (quests `5B6EC8BD14EAA0DF`, `4DE479CF689A5A65`, `59A3F536B6B19309`); `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.industrial_foregoing.quest26.description1`, `quest30.description2`, `quest46.description1`); `config/collections_of_optimizations-common.toml` (`industrialforegoing.skipStasisTagChurn`) | Primary pack files, read directly 23 Dec 2026. |

Specific files and classes read for **[[Stasis Chamber]]**:

- Industrial Foregoing jar: the files listed in the first row; `StasisChamberTile`, `StasisChamberBlock`, `StasisChamberConfig`, `IndustrialWorkingTile`, `IndustrialAreaWorkingTile`, `IndustrialMachineTile`, `ModuleMisc`, `SpeedAddonItem`, `EfficiencyAddonItem`, `ProcessingAddonItem`, `RangeAddonItem` bytecode read with `javap -p -c`.
- Titanium jar: `ProgressBarComponent` (`tickBar`) and `MultiProgressBarHandler` (`update`) bytecode; `EnergyStorageComponent` constructor.
- IFEU jar: `MixinStasisChamberTile` bytecode (`work()`, `canAcceptAugment`), `HealAddonItem` / `IFEUAddonItem` / `AugmentInventoryHelper` bytecode, `ifeu.mixins.json`, lang and the six `heal_addon_{1..6}.json` recipes.
- Collections of Optimizations jar: `MixinModuleMisc` bytecode and `PersistentKeys.lacks` bytecode.
- Minecraft / Forge jars: `net.minecraft.world.entity.Entity`, `LivingEntity`, `Mob`; `WitherBoss`, `EnderDragon`; `MobEffects`; names via the Mojang 1.20.1 client mappings and Forge `joined.tsrg`.
- Pack: `config/industrialforegoing/machine-misc.toml`; `config/ftbquests/quests/chapters/industrial_foregoing.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `config/collections_of_optimizations-common.toml`.

## Industrial Foregoing — Big Dissolution Chamber

| Source | Link | Supports | Trust |
|---|---|---|---|
| `ifeu-1.20.1-2.5.000.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `META-INF/mods.toml` (mod id `ifeu`, version 1.20.1-2.5.000, display name "Industrial Foregoing: Extra Upgrades"); `net/yxiao233/ifeu/common/block/BigDissolutionChamberBlock.class`; `net/yxiao233/ifeu/common/state/BigDissolutionChamberStructure.class`; `net/yxiao233/ifeu/common/block/entity/BigDissolutionChamberEntity.class`; `net/yxiao233/ifeu/common/config/machine/BigDissolutionChamberConfig.class`; `net/yxiao233/ifeu/api/block/{EnumPropertyTileBlock,IEnumProperty,RelativeBlockPos}.class`; `net/yxiao233/ifeu/api/block/entity/{EnumPropertyIndustrialProcessingTile,EnumPropertyIndustrialMachineTile,EnumPropertyMachineTile,IFEUAreaWorkingTile}.class`; `net/yxiao233/ifeu/api/item/{ModThreadAddonItem,IFEUAddonItem,IFEUAugmentTypes}.class`; `net/yxiao233/ifeu/common/utils/{AugmentInventoryHelper,InventoryComponentHelper}.class`; `net/yxiao233/ifeu/api/components/IFEULockableInventoryBundle.class`; `net/yxiao233/ifeu/common/recipe/ShapedRecipe.class`; `net/yxiao233/ifeu/common/registry/IFEURecipes.class`; `net/yxiao233/ifeu/common/block/entity/{FluidCraftingTableEntity,SimulatedHydroponicBedEntity,PrecisionCraftingTableEntity}.class`; `net/yxiao233/ifeu/mixin/entity/{MixinHydroponicBedTile,MixinStasisChamberTile}.class`; `assets/ifeu/blockstates/big_dissolution_chamber.json`; `assets/ifeu/models/block/big_dissolution_chamber.json`; `assets/ifeu/lang/en_us.json`; `data/ifeu/recipes/dissolution_chamber/thread_addon_{1..6}.json`; `data/ifeu/recipes/dissolution_chamber/fluid_crafting_table.json`; `data/ifeu/recipes/shaped/big_dissolution_chamber.json`; `data/ifeu/tags/items/machine_frame/ultimate.json` | Primary mod jar, bytecode read with `javap -p -c` 24 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `config/ifeu/machine.toml` (`[MachineConfig.BigDissolutionChamberConfig]`); `config/jei/blacklist.json` line 4316 (`ifeu:big_dissolution_chamber`); `kubejs/server_scripts/recipe_change/remove_recipes.js` line 581 (`ifeu:shaped/big_dissolution_chamber`); `kubejs/changelog.md` line 427 (`removed recipe for ifeu big dissolution chamber`); `kubejs/assets/kubejs/lang/ru_ru.json` lines 248–249 (`tooltip.ifeu.big_dissolution_chamber_warning_1/2`); search of `kubejs/` and `config/ftbquests/` for `big_dissolution` and `thread_addon` | Primary pack files, read directly 24 Dec 2026. |

Specific files and classes read for **[[Big Dissolution Chamber]]**:

- IFEU jar: `META-INF/mods.toml`; `BigDissolutionChamberBlock`, `BigDissolutionChamberStructure`, `BigDissolutionChamberEntity`, `BigDissolutionChamberConfig`; `EnumPropertyTileBlock`, `IEnumProperty`, `RelativeBlockPos`; `EnumPropertyIndustrialProcessingTile`, `EnumPropertyIndustrialMachineTile`, `EnumPropertyMachineTile`, `IFEUAreaWorkingTile`; `ModThreadAddonItem`, `IFEUAddonItem`, `IFEUAugmentTypes`; `AugmentInventoryHelper`, `InventoryComponentHelper`, `IFEULockableInventoryBundle`; `ShapedRecipe`, `IFEURecipes`, `FluidCraftingTableEntity`; `SimulatedHydroponicBedEntity`, `PrecisionCraftingTableEntity`; `MixinHydroponicBedTile`, `MixinStasisChamberTile`; `assets/ifeu/blockstates/big_dissolution_chamber.json`; `assets/ifeu/models/block/big_dissolution_chamber.json`; `assets/ifeu/lang/en_us.json`; `data/ifeu/recipes/dissolution_chamber/thread_addon_{1..6}.json`; `data/ifeu/recipes/dissolution_chamber/fluid_crafting_table.json`; `data/ifeu/recipes/shaped/big_dissolution_chamber.json`; `data/ifeu/tags/items/machine_frame/ultimate.json`.
- Pack: `config/ifeu/machine.toml`; `config/jei/blacklist.json`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/changelog.md`; `kubejs/assets/kubejs/lang/ru_ru.json`; search of `kubejs/` and `config/ftbquests/`.

## Industrial Foregoing — Fluid Laser Base

| Source | Link | Supports | Trust |
|---|---|---|---|
| `industrial-foregoing-1.20.1-3.5.28.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `FluidLaserBaseBlock`; `FluidLaserBaseTile` and `$1` (output tank 32,000 mB, energy storage, progress bar callbacks, `onWork()`, `canAcceptAugment`); `LaserDrillTile` (`work()`, `getWorkingArea()`, `getMaxProgress()`); `IndustrialMachineTile`, `IndustrialWorkingTile` and `$1`, `IndustrialAreaWorkingTile`, `RangeManager`; addon items `AddonItem`, `SpeedAddonItem`, `EfficiencyAddonItem`, `ProcessingAddonItem`, `RangeAddonItem`; `assets/industrialforegoing/lang/en_us.json`; patchouli `resource_production/{fluid_laser_base,laser_drill}.json` | Primary mod jar, bytecode read with `javap -p -c` 24 Dec 2026. |
| `titanium-1.20.1-3.8.37.jar` (local instance) | Local Prism instance | `ProgressBarComponent` (`tickBar`, `setMaxProgress`, `setProgressIncrease`, `setOnStart`); `MultiProgressBarHandler` (`update`: `onStart` at 0, reset/finish at max) | Primary library jar, bytecode read with `javap -p -c` 24 Dec 2026. |
| `ifeu-1.20.1-2.5.000.jar` (local instance) | Local Prism instance | `ModSpeedAddonItem`, `ModEfficiencyAddonItem`, `ModProcessingAddonItem` (extend the standard IF addon items); `IFEUAddonItem`, `IFEUAugmentTypes`; `MixinAugmentWrapper`; `ifeu.mixins.json`; `assets/ifeu/lang/en_us.json` | Primary mod jar, bytecode read with `javap -p -c` 24 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `config/industrialforegoing/machine-resource-production.toml` (`FluidLaserBaseConfig.maxProgress = 20`; `LaserDrillConfig.maxProgress = 50`, `powerPerOperation = 1000`, `maxStoredPower = 10000`); `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js` (tier-6 addon NBT); `kubejs/server_scripts/mods_recipes/industrialforegoing/add_kubejs.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `config/ftbquests/quests/chapters/industrial_foregoing.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (quest "Fluid Laser" naming) | Primary pack files, read directly 24 Dec 2026. |

Specific files and classes read for **[[Fluid Laser Base]]**:

- Industrial Foregoing jar: `FluidLaserBaseBlock`, `FluidLaserBaseTile`, `FluidLaserBaseTile$1`, `LaserDrillTile`, `IndustrialMachineTile`, `IndustrialWorkingTile`, `IndustrialWorkingTile$1`, `IndustrialAreaWorkingTile`, `RangeManager`, `AddonItem`, `SpeedAddonItem`, `EfficiencyAddonItem`, `ProcessingAddonItem`, `RangeAddonItem`, lang and patchouli entries.
- Titanium jar: `ProgressBarComponent`, `MultiProgressBarHandler`.
- IFEU jar: `ModSpeedAddonItem`, `ModEfficiencyAddonItem`, `ModProcessingAddonItem`, `IFEUAddonItem`, `IFEUAugmentTypes`, `MixinAugmentWrapper`, `ifeu.mixins.json`, lang.
- Pack: `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`; `add_kubejs.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`.

## Industrial Foregoing: Extra Upgrades — Liquid Sculk Matter

| Source | Link | Supports | Trust |
|---|---|---|---|
| `ifeu-1.20.1-2.5.000.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `data/ifeu/recipes/laser_drill_fluid/liquid_sculk_matter.json` (Warden, `ifeu:laser_lens_sculk`, 10 mB, depth −64..256, empty biome whitelist/blacklist, weight 8); lens recipes `data/ifeu/recipes/dissolution_chamber/laser_lens_sculk.json`, `data/ifeu/recipes/laser_lens_sculk.json`, `data/ifeu/recipes/laser_lens0_sculk.json`; consumer recipes `data/ifeu/recipes/infuser/{sculk,crying_obsidian}.json`, `data/ifeu/recipes/dissolution_chamber/{ultimate_machine_frame,liquid_dragon_breath}.json`, `data/ifeu/recipes/shaped/{dragon_star_block,enchanted_golden_apple}.json`; `assets/ifeu/lang/en_us.json` | Primary mod jar, JSON read directly 24 Dec 2026. |
| `industrial-foregoing-1.20.1-3.5.28.jar` (local instance) | Local Prism instance | `FluidLaserBaseTile` (`onWork()`, `lambda$onWork$10`, 32,000 mB output tank) and `$1`; `LaserDrillTile` | Primary mod jar, bytecode read with `javap -p -c` 24 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `config/jei/blacklist.json` line 4321 (`ifeu:liquid_sculk_matter_bucket`); `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_{1,2}.js` (1,500 mB Tier 1; 10,000 / 128,000 mB Tier 2); search of `kubejs/` for `liquid_sculk_matter` and `laser_drill_fluid` | Primary pack files, read directly 24 Dec 2026. |

Specific files and classes read for **[[Liquid Sculk Matter]]**:

- IFEU jar: `data/ifeu/recipes/laser_drill_fluid/liquid_sculk_matter.json`; `data/ifeu/recipes/dissolution_chamber/laser_lens_sculk.json`; `data/ifeu/recipes/laser_lens_sculk.json`; `data/ifeu/recipes/laser_lens0_sculk.json`; `data/ifeu/recipes/infuser/{sculk,crying_obsidian}.json`; `data/ifeu/recipes/dissolution_chamber/{ultimate_machine_frame,liquid_dragon_breath}.json`; `data/ifeu/recipes/shaped/{dragon_star_block,enchanted_golden_apple}.json`; `assets/ifeu/lang/en_us.json`.
- Industrial Foregoing jar: `FluidLaserBaseTile`, `FluidLaserBaseTile$1`, `LaserDrillTile`.
- Pack: `config/jei/blacklist.json`; `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_{1,2}.js`; search of `kubejs/`.

## Applied Energistics, Extended Pattern Provider and Potion Brewer

| Source | Link | Supports | Trust |
|---|---|---|---|
| `appliedenergistics2-forge-15.4.12.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `META-INF/mods.toml` (mod id `ae2`, version 15.4.12); in-game guide pages `assets/ae2/ae2guide/ae2-mechanics/{channels,subnetworks,autocrafting}.md`, `items-blocks-machines/{pattern_provider,interface,storage_bus,quartz_fiber,level_emitter}.md`, `example-setups/pipe-subnet.md`; lang strings for Blocking Mode, Lock Crafting, Report Inaccessible Items; `config/ae2/common.json` (`"channels": "default"`) | Primary mod jar and pack config, read 23 Dec 2026. |
| AE2 source, branch `forge/1.20.1` | <https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/forge/1.20.1> | `PatternProviderLogic.java` (`pushPattern` one target accepting all inputs, blocking check, active-side filtering), `PatternProviderTargetCache.java`, `InterfaceLogic.java` (`getInventory`: unconfigured → `networkStorage`), `StorageBusPart.java`, `MEInventoryHandler.java` (`Report Inaccessible Items`, extract filtering), `AEProcessingPattern.java` (`pushInputsToExternalInventory` sparse input order), `ProcessingPatternEncoding.java`, `PatternEncodingTermMenu.java`, `CraftingCpuLogic.java`, `CraftingServiceStorage.java`, `CraftingService.java` (`insertIntoCpus`), `ImportBusPart.java`, `IOBusPart.java`, `TickRates.java` | Primary source (mod author's repository), read 23 Dec 2026; branch `forge/1.20.1` is the 1.20.1 series (installed pack version 15.4.12). |
| `ExtendedAE-1.20-1.4.22-forge.jar` (local instance) | Local Prism instance | `META-INF/mods.toml` (mod id `expatternprovider`, version `1.20-1.4.22-forge`); guide `assets/expatternprovider/ae2guide/epp_intro/{extended_pattern_provider,upgrade_items,epp_intro-index}.md`; recipes `data/expatternprovider/recipes/{epp,epp_part,epp_upgrade}.json`; `TileExPatternProvider` (36 pattern slots), `BlockExPatternProvider` (wrench push direction), lang | Primary mod jar; source `github.com/GlodBlock/ExtendedAE` branch `1.20.1-forge`; read 23 Dec 2026. |
| `industrial-foregoing-1.20.1-3.5.28.jar` and `titanium-1.20.1-3.8.37.jar` (local instance) | Local Prism instance | `PotionBrewerTile` (1,000 mB water tank never drained, 0–100 blaze bar +20 per powder and −1 per brew step, bottle input, 6-slot brewing input applied left to right, 3 output slots limit 1, state machine, `ResourcefulFurnaceConfig.maxStoredPower` energy buffer, 80 FE/t, 100-tick stages), `PotionBrewerBlock`, recipes/patchouli/lang; Titanium `SidedInventoryComponent`, `MultiInventoryComponent`, `SidedFluidTankComponent`, `LockableInventoryBundle`, `FacingUtil`, `FaceMode` | Primary mod jars; source `github.com/InnovativeOnlineIndustries/Industrial-Foregoing` and `github.com/InnovativeOnlineIndustries/Titanium`, branch `1.20`; read 23 Dec 2026. |
| Pack 0.0.53.3 files (local instance) | Local Prism instance | `config/ae2/common.json`; `config/industrialforegoing/machine-resource-production.toml` (`ResourcefulFurnaceConfig.maxStoredPower = 10000`); `config/expatternprovider-common.toml`; `config/ftbquests/quests/chapters/{industrial_foregoing,ae2_addons}.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (Industrial Foregoing quest 23 text; AE2 Addons Mirror Pattern Provider text); `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 563–564 (only `expatternprovider:cobblestone_cell` and `expatternprovider:water_cell`) | Primary pack files, read 23 Dec 2026. |
| Minecraft 1.20.1 `PotionBrewing` / Forge `BrewingRecipeRegistry` | Local vanilla 1.20.1 client jar and Forge jars | Vanilla brewing chains used in the potion pattern examples; `BrewingRecipeRegistry.canBrew` / `brewPotions` called by `PotionBrewerTile` | Primary vanilla/Forge data. |

Specific files and classes read for **[[Applied Energistics]]**, **[[Subnets]]**, **[[Extended Pattern Provider]]** and **[[Potion Brewer]]**:

- AE2 jar: `META-INF/mods.toml`; `assets/ae2/ae2guide/ae2-mechanics/{channels,subnetworks,autocrafting}.md`; `assets/ae2/ae2guide/items-blocks-machines/{pattern_provider,interface,storage_bus,quartz_fiber,level_emitter}.md`; `assets/ae2/ae2guide/example-setups/pipe-subnet.md`; `assets/ae2/lang/en_us.json`; `appeng/helpers/patternprovider/{PatternProviderLogic,PatternProviderTargetCache}.java`; `appeng/helpers/InterfaceLogic.java`; `appeng/parts/storagebus/StorageBusPart.java`; `appeng/me/storage/MEInventoryHandler.java`; `appeng/crafting/pattern/{AEProcessingPattern,ProcessingPatternEncoding}.java`; `appeng/menu/me/items/PatternEncodingTermMenu.java`; `appeng/crafting/execution/CraftingCpuLogic.java`; `appeng/me/service/{CraftingService,CraftingServiceStorage}.java`; `appeng/parts/automation/{ImportBusPart,IOBusPart}.java`; `appeng/core/settings/TickRates.java`.
- ExtendedAE jar: `META-INF/mods.toml`; `assets/expatternprovider/ae2guide/epp_intro/{extended_pattern_provider,upgrade_items,epp_intro-index}.md`; `assets/expatternprovider/lang/en_us.json`; `data/expatternprovider/recipes/{epp,epp_part,epp_upgrade}.json`; `TileExPatternProvider.java`, `BlockExPatternProvider.java`.
- Industrial Foregoing / Titanium jars: `PotionBrewerTile.java`, `PotionBrewerBlock.java`, `IndustrialProcessingTile.java`, `IndustrialMachineTile.java`; `data/industrialforegoing/recipes/potion_brewer.json`; `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/resource_production/potion_brewer.json`; `SidedInventoryComponent.java`, `MultiInventoryComponent.java`, `SidedFluidTankComponent.java`, `LockableInventoryBundle.java`, `FacingUtil.java`, `IFacingComponent.java`.
- Pack: `config/ae2/common.json`; `config/industrialforegoing/machine-resource-production.toml`; `config/expatternprovider-common.toml`; `config/ftbquests/quests/chapters/industrial_foregoing.snbt`; `config/ftbquests/quests/chapters/ae2_addons.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/server_scripts/recipe_change/remove_recipes.js`.

## Draconic Evolution

| Source | Link | Supports | Trust |
|---|---|---|---|
| `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar` (local 0.0.53.3 Prism instance) | Local Prism instance | `META-INF/mods.toml` (mod id `draconicevolution`, version 3.1.2.621, author brandon3055, CoFH "Don't Be a Jerk" License); `assets/draconicevolution/lang/en_us.json`; `data/draconicevolution/recipes/**` (39 `fusion_crafting` recipes: 2 DRACONIUM, 12 WYVERN, 12 DRACONIC, 13 CHAOTIC; components, machines, modules, tools); `data/draconicevolution/worldgen/{configured_feature,placed_feature}/*_draconium_ore.json` and `forge/biome_modifier/*_draconium_ore.json`; `data/draconicevolution/loot_tables/blocks/{overworld,deepslate,nether,end}_draconium_ore.json`; `data/draconicevolution/multiblocks/energy_core_{1..8}.json`; `DEContent.class` (two living entities: `ENTITY_DRACONIC_GUARDIAN`, `ENTITY_GUARDIAN_WITHER`) | Primary mod jar, read directly 23 Dec 2026. |
| `Draconic-Additions-1.20.1-2.4.1.5-universal.jar`, `PackagedDraconic-1.20.1-3.1.2.9.jar`, `draconicfixes-1.20.1-1.3.0.jar` (local instance) | Local Prism instance | `META-INF/mods.toml` (versions, authors, descriptions: Draconic Additions by FoxMcloud5655; PackagedDraconic by TheLMiffy1111; draconicfixes by Knozyy, unofficial fixes + Chaos Altar); `assets/draconicadditions/lang/en_us.json` | Primary mod jars, read directly 23 Dec 2026. |
| [Draconic Evolution README, branch `1.20`](https://raw.githubusercontent.com/Draconic-Inc/Draconic-Evolution/1.20/README.md) | <https://github.com/Draconic-Inc/Draconic-Evolution/tree/1.20> | The mod's own premise paragraph (Draconium ore, Awakened Draconium, tools and armour) | Primary mod repository, read 23 Dec 2026. |
| Local 0.0.53.3 Prism instance: pack files | Local Prism instance | `config/brandon3055/DraconicEvolution.cfg` (fusion range/min distance/times, `coreCapacity`, Chaos Island settings, guardian `-99` markers, `chaosDropCount`, `dragonDustLootModifier` 64, `dragonEggSpawnOverride`, `useToolTierTags`, `dislocator*`, `portalMax*`, `grinderEnergyPerHeart`, `[Stabilized Spawner]`, `[Reactor]`); `config/draconicfixes-common.toml` (`chaosAltar` cost `kubejs:infinity_2` ×4, `guardianDrops.drops`); `config/ftbquests/quests/chapters/draconic_evolution.snbt` (60 quests, `order_index` 9); `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.draconic_evolution.*` descriptions); `kubejs/server_scripts/mods_recipes/draconic_evolution/{add_kubejs,add_fusion_crafting}.js`; `kubejs/server_scripts/misc.js` (Grinder and Draconic Flight module recipes); `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/server_scripts/kubejs_materials.js` (Dragon Heart from the two halves); `kubejs/server_scripts/lootjs/lootjs_add.js` (Ender Dragon: 1 % × 2 Draconium Blocks); `kubejs/data/draconicevolution/recipes/tools/*.json` (26 overrides); `kubejs/data/hostilenetworks/data_models/ender_dragon.json` (dragon heart halves) | Primary pack files, read directly 23 Dec 2026. |
| ForgeBase — Draconic Evolution | <https://forgebase.johnhalls.com/projectinfinity/mods/draconic-evolution> | Fan overview of the mod's systems and the Energy Core GUI (Assemble Core, Activate, Tier Up/Down, Toggle Build Guide) | Fan project (John Hall), not official; read 23 Dec 2026. |

Specific files and classes read for **[[Draconic Evolution]]**:

- Jar: `META-INF/mods.toml`; `assets/draconicevolution/lang/en_us.json`; `data/draconicevolution/recipes/{components,machines,tools,modules,compress,decompress}/*.json` and `awakened_draconium_block.json`; `worldgen/**`; `forge/biome_modifier/*_draconium_ore.json`; `loot_tables/blocks/*_draconium_ore.json`; `multiblocks/energy_core_{1..8}.json`; `com/brandon3055/draconicevolution/init/DEContent.class`.
- Add-on jars: `META-INF/mods.toml` of Draconic Additions 2.4.1.5, PackagedDraconic 3.1.2.9 and draconicfixes 1.20.1-1.3.0; `assets/draconicadditions/lang/en_us.json`.
- Pack/instance: `config/brandon3055/DraconicEvolution.cfg`; `config/draconicfixes-common.toml`; `config/ftbquests/quests/chapters/draconic_evolution.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `kubejs/data/draconicevolution/recipes/tools/*.json` (26 files); `kubejs/server_scripts/mods_recipes/draconic_evolution/{add_kubejs,add_fusion_crafting}.js`; `kubejs/server_scripts/misc.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/server_scripts/kubejs_materials.js`; `kubejs/server_scripts/lootjs/lootjs_add.js`; `kubejs/data/hostilenetworks/data_models/ender_dragon.json`; the instance's `mods/` folder.

## Tools

| Source | Link | Supports | Trust |
|---|---|---|---|
| Local 0.0.53.3 Prism instance `mods/` jars (the `Project Infinity 0.1-0.0.52.1` instance, 373 jars) | Local Prism instance | Tool tier classes, constructor baselines, abilities and lang tooltips for every set in [[Tools]] and its 11 category pages, read with `javap -c` and `unzip -p` on 24 Dec 2026 | Primary mod files, read directly; no in-game measurements |
| Ability and behaviour text added 24 Dec 2026: lang `detailtext`/`description` strings (`justdirethings.*.detailtext`, `description.mekanism.*`, `info.exdeorum.*`, `tooltip.avaritia.*`, `item.cataclysm.*.desc`), Patchouli/lexicon entries (Just Dire Things `entries/{tool_*,upgrade_*}.json`, Botania lexicon `entries/tools/{terra_pick,terra_sword,terra_axe,glass_pick,mana_gear,elf_gear}.json`, PneumaticCraft `tools/jackhammer.json`, Industrial Foregoing `tools/infinity_*.json`, Mystical Agriculture `book.mysticalagriculture.entry.*`), Ex Deorum `data/exdeorum/recipes/hammer/*.json`; mod source read for ProjectE (`ToolHelper.java`, `PESword.java`, `PEKatar.java`, `RedMatterSword.java`, branch `mc1.20.x`, sinkillerj/ProjectE) | Local Prism instance; [ProjectE source](https://github.com/sinkillerj/ProjectE/tree/mc1.20.x) | What each exotic tool does: the Terra Shatterer's rank table and toggle, Elementium tool abilities, Sentient will levels, Just Dire Things ability behaviour, the Terra Truncator's tree felling, PneumaticCraft dig modes, ProjectE charge and modes, Ex Deorum hammer recipes, Flux Quelled/Empowered modes and the Re-Avaritia mode labels quoted on the Tools pages | Primary mod files and source; not measured in game |
| `net.minecraft.world.item.{Tiers,Items,SwordItem,PickaxeItem,ShovelItem,AxeItem,HoeItem,DiggerItem}` (`client-1.20.1-20230612.114412-srg.jar`) | Local Prism libraries | Vanilla tier values and attack/speed baselines | Primary decompiled game classes |
| Pack config files read for the Tools pages: `config/advancednetherite-common.toml`, `config/cyclic.toml`, `config/brandon3055/DraconicEvolution.cfg`, `config/Mekanism/gear.toml`, `config/Mekanism/tools.toml`, `config/pneumaticcraft-common.toml`, `config/jei/blacklist.json` | Local Prism instance | Perks and config values quoted on the Tools pages | Primary pack files |
| [[Sentient tools]], [[Mana spending tools]], [[Tools and Gear]], [[Armor and weapon upgrades]] | Vault notes | Blood Magic, Botania, Actually Additions and upgrade-chain details | Internal cross-references |

Specific tier classes read for **[[Tools]]**: `ModToolTiers` (Advanced Netherite, Re-Avaritia), `ToolTiers` (Allthemodium), `APToolProperties` / `APToolType` (ArmorPlus), `ThermalExtraTiers` / `ExtraTier`, `ModItemTier` (Mystical Agriculture, Mystical Adaptations, Mystical Agradditions), `BaseMekanismMaterial` and the material default classes, `GooTier`, `BotaniaAPIImpl$ItemTier`, `QuartzToolType$1` / `FluixToolType$1`, `DragonPicaxeItem$1`, `IFEUTiers`, `NEToolTier`, `ItemTierCoFH` / `ModItems` (Redstone Arsenal), `EnumMatterType`, `TwilightItemTier`, `Tooltier` (Cataclysm), `Tiers` (NuclearCraft), `ArmoryItems.DARK_STEEL_TIER`, `AetherTier`, `MaterialRegistry$ToolMats` (Cyclic), `EquipCfg` (Draconic Evolution), `BMItemTier`.

## Not yet checked

- Potion Brewer + AE2 subnet build in a running world — the Potion Brewer state machine, timing, face filters, blocking-mode behaviour, output Import Bus filter rule and pattern order come from the installed jars, the mods' source and the AE2/ExtendedAE in-game guides; no Potion Brewer or subnet build was placed or run in a world.
- The no-spawn-egg list in [[Spawn eggs]] in a running world — built by a static scan of every jar's `LivingEntity` classes, entity registries and spawn-egg item models; no swab, feed or Capturing kill was run in game.
- Stasis Chamber in a running world — the 3×3×3 box, 1,000 FE per operation, the 25 % / 50 % heal rolls, Slowness at amplifier 135, the boss-bar hiding and the 50-tick AI release come from decompiled Industrial Foregoing, Titanium, ifeu and Collections of Optimizations bytecode plus the pack config; no Stasis Chamber was placed in game.
- Piglich capture in a running world — the Mob Imprisonment Tool and Soul Vial acceptance of `allthemodium:piglich`, and the Ancient Pyramid spawn override, come from decompiled mod jars and structure JSONs; not tested in game.
- Ether Gas in a running world — the Fluid Laser Base lens/mob/depth rules, the 5-damage drain and the Woot Laser Drill Upgrade's fluid-drop behaviour come from decompiled Industrial Foregoing / Woot addon bytecode and recipe JSONs; none of it was run in game.
- The Other in a running world — the Teleport Pad destination switch, the auto-placed arrival pad and the 20-tick cooldown come from decompiled Allthemodium bytecode, and the pad recipe from KubeJS files; no pad was crafted or used in game.
- The CurseForge project page itself (blocked by Cloudflare during this session).
- Anything read from a running copy of the pack — none of these figures were verified in game yet.
- The Mechanical Apothecary in a running world — tank, GUI, timing and the AE2 water note come from code and pack files, not measurements.
- The NuclearCraft pump's real cycle — its tooltip says 2 s per operation, while `base_time 200 × timeModifier 0.1` implies 20 ticks (1 s). The ranking (base too slow, compact enough) holds either way, but the exact rate was not measured.
- The Mekanism Electric Pump's rates — 1,000 mB per 19-tick operation and 256 mB/t output come from the code and the pack config; neither was measured in game.
- The Blood Rune effects in a running world — the formulas, slot counts and tier rule come from the code and the guide, not measurements.
- The LP-generation rates in a running world — the knife, Dagger, Well of Suffering, Feathered Knife, Sanguine and Blood Generator figures come from code/config, not measurements.
- Mutant Monsters in a running world — the egg timer, hatching, drop rolls and tracker GUI come from the mod source and ForgeBase; none were measured in game.
- Spark Augments in a running world — the transfer lists, 1,000/tick links, 12-block range and the one-item-per-tick Dispersive behaviour come from the Botania source and pack files, not measurements; the guide-vs-code Mana Pools discrepancy is read from source, not tested in game.
- Spark Varieties in a running world — the seven tier rates, the 12-block range, the Extra machinery transfer caveat, the Base Spark recipe flag and the per-link/Augment behaviour come from the mod source, jar and pack files, not from a running game; the pack config's missing `SparkTier` section falling back to mod defaults is inferred from LibX config behaviour.
- Warp Lens + Bore Lens + Force Relay in a running world — the order rule, the bound-block skip and the drop point come from the Botania source and its game tests, not from a running game.
- Light producing blocks in a running world — the light levels, state changes and recipes come from the mod source/jars, the ForgeBase 0.0.53.3 recipe dump and pack files; none were measured in game.
- Crafting Core in a running world — the pedestal scan, FE/progress loop, GUI readings, automation behaviour and the 39/900M/1B recipe timing arithmetic come from the mod source, pack files and ForgeBase; none were measured in a running game.
- Blocks by colour in a running world — the block list, display names and ids come from the 0.0.53.3 jars' language files and blockstates, and the JEI exclusions from the pack's hide script and `config/jei/blacklist.json`, not from placing every block in game; station classification, colour-word matching and the group mapping are inference. The Lighter / Darker split is a texture-average inference (CIELAB L* of the model textures, cut at each colour's median), not read from screenshots or a running game.
- Porcelain Crucible in a running world — the heat-source list, timings and capacities come from the pack's KubeJS script and Ex Deorum 1.53 source, not from in-game measurements; the times are arithmetic on the tick loop.
- Enderman in a running world — vanilla behaviour and numbers come from the Minecraft Wiki (community wiki, 12 July 2023 revision and current page), not from decompiled vanilla source or in-game tests; Vinculotus mechanics and the pack's model, tier and config values come from the Botania source and pack files, not from a running world.
- Flower planting in a running world — Botania's allowed floors, the Rechiseled top-face exclusion (farmland, mud, Uberous Soil, bottom slabs and stairs) and Mystical Agriculture's `FarmBlock`-only list come from the 0.0.53.3 jars, mod source and mixins, and vanilla class files/shape tests, not from placing flowers in game.
- Pressure Chamber in a running world — the build rules, volumes, pressure/danger values, interface transfer costs, recipe matching and recipes come from the PneumaticCraft 6.0.23 source, Patchouli data, ForgeBase and the 0.0.53.3 pack files, not from in-game measurements; shell counts, air-per-bar figures and the 64,000 mL pressure-drop examples are arithmetic on those constants.
- Foods in a running world — hunger values come from decompiling the 0.0.53.3 mod jars and the 1.20.1 vanilla client classes, not from eating each item in game; the excluded items come from the pack's JEI blacklist and recipe-removal scripts, and item names from language files.
- Pollidisiac in a running world — the feeding rules, mana costs, range, item delay, mode toggle and recipe-chain values come from the Botania source, the 0.0.53.3 pack files and ForgeBase; none were measured or crafted in game.
- Sentient tools in a running world — the bracket values, aspect bonuses, attunement quirk, anvil repair amounts and wear rates come from the 3.3.8-50 jar/source, vanilla 1.20.1 source and pack files; none were measured in game.
- Flowline in a running world — the slot counts, acceptance rules, effect lists, Dual Upgrade state and Energy Pipe Filter quirk come from the 0.3.38 jar (decompiled) and the 0.0.53.3 pack's `defaultconfigs/flowline-server.toml`, not from in-game measurements; the pack's 25/1 pacing and item list are world defaults and may differ in a world created before the update.
- Mob spawners in a running world — the Apotheosis spawner stats and modifier arithmetic, the Insane AE2 Addons multiblock patterns and throughput pairing, the Mob Grinding Utils spawner rates, and the Ender IO / Industrial Foregoing / Woot / HNN comparisons come from the mod source, jars and 0.0.53.3 pack files, not from in-game measurements; the 5×5×8 Mob Farm pattern is inferred from the jar's declared layer strings and confirmed by its counts matching the quest's item tasks.
- Liquid XP in a running world — the 20 mB-per-XP conversions, tank sizes, recipes and `forge:experience` membership come from the Mob Grinding Utils source, the other mods' jars and the 0.0.53.3 pack files, not from in-game measurements.
- Experience farms in a running world — the 20 mB-per-XP conversions, the item XP values, the Mob Masher Looting/XP arithmetic, the Cyclic pylon rates, the Essenceforge Tier 4 seed-catalyst behaviour and the droplet averages come from the mod sources, jars and 0.0.53.3 pack files, not from in-game measurements; the 1,024-essence-per-craft XP figure and the Actually Additions Looting-10 drop inference are arithmetic on those constants.
- Actually Additions in a running world — the machine rates, energy totals, recipe shapes, book entries, loot rolls and pack changes come from the 1.2.14.20 jar/source and the 0.0.53.3 pack files, not from in-game measurements; per-item, per-bucket and total-energy figures are arithmetic on those constants.
- Apotheosis enchanting in a running world — the stats, shelf caps, infusion requirements and Library point values come from the 7.4.8 jar/source and the 0.0.53.3 pack files, not from in-game measurements; the per-tier shelf counts (15 Hellshelves → 45, 5 extra Deepshelves on top → 70, and so on) are arithmetic on those constants.
- Armor and weapon upgrades in a running world — the set list, recipe paths, smithing/NBT behaviour, scaling systems and "no upgrade" calls come from the 0.0.53.3 ForgeBase recipe dump, the mod jars/source and pack files, not from in-game testing.
- Mana spending tools in a running world — the per-use costs, cooldowns, discount and proficiency effects, and the quest-65 Flugel Tiara discrepancy come from the Botania 1.20.1-456 source and the 0.0.53.3 pack files, not from in-game measurements; per-second figures are arithmetic on the tick constants.
- Gateways in a running world — the 43 registrations, wave spawns, modifiers, timers, rewards and rules come from the gate JSONs, the Gateways to Eternity 4.2.6 and Placebo 8.6.3 jar bytecode and the client log's "Registered 43 gateways." line, not from opening a gate in game; the × multipliers for MULTIPLY_TOTAL values are arithmetic on the JSON deltas.
- Honeycomb in a running world — the bee nest generation, honey-level timings, sapling rule and recipes come from the Minecraft Wiki, the vanilla jar's bytecode and the pack/mod jars, not from playing; the Cyclic round-trip's in/out totals and RF figures are arithmetic on the recipe values; no bee farm, shearing harvest or Honey crop was run in game.
- Ancient Factory in a running world — the six room pieces, block states, rail layout, detector wiring and hidden-room contents come from parsing the Cataclysm 3.31 structure NBT and vanilla jar bytecode; the bell-button walkthrough and the cart-jam advice come from the Minecraft Guides Wiki fan page. None of the puzzle was run in game.
- Ancient Remnant in a running world — the stats, attack timings, damage formulas, cap arithmetic, structure markers and pack recipes come from the decompiled Cataclysm 3.31 jar, the 0.0.53.3 pack files and configs; the mod wiki page is a stub used only for the infobox. Nothing was tested in a running game.
- Bosses in a running world — the spawn triggers, health/attack multipliers, loot tables, the Void Lords weapon gate and the Warden of the Void's missing cathedral come from the 0.0.53.3 jars, config, KubeJS files and CFR decompiles; none of the 30 fights was played, and the multiplied health and attack figures are arithmetic on the base attributes and the config multipliers.
- Hostile Neural Networks and LP per interval in a running world — the 65 loaded data models, entity conditions, prediction and fabricator drops, and the LP-per-interval ranking come from the 0.0.53.3 jars and pack files, the mod source and bytecode; no model was trained, no simulation or fabrication run and no Virtual Sacrificer cycle measured in game.
- Draconic Evolution in a running world — Draconium worldgen, loot, recipes, config values, Fusion Crafting tiers, Energy Core tiers, the Chaos Altar and the pack's recipe changes come from the Draconic Evolution 3.1.2.621 jar, the add-on jars, the 0.0.53.3 pack files and the quest chapter; no Fusion Crafting craft, Energy Core tier, reactor run or Chaos Guardian fight was performed in game.
- Tools in a running world — every tier, constructor baseline, ability list and tooltip on [[Tools]] and its 11 category pages comes from the 0.0.53.3 mod jars, lang files and pack configs, read with `javap -c` / `unzip`; no tool was swung, mined with or fired in game, so attack figures, attacks/s and range values are code readings, and the per-slot arithmetic is labelled My inference.
