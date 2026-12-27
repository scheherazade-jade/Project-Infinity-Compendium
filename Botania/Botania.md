---
type: mod
title: Botania
summary: "Botania 1.20.1-456-FORGE overview: the Lexica, Wand of the Forest, Mana flow, Petal Apothecary, Runic Altar, Terrasteel, Brewery, Gaia ritual, sparks, Corporea and the pack's changes."
keywords:
  - botania
  - lexica botania
  - wand of the forest
  - mana
  - mana pool
  - mana spreader
  - petal apothecary
  - runic altar
  - runes
  - terrasteel
  - terrestrial agglomeration plate
  - botanical brewery
  - brews
  - gaia guardian
  - gaia pylon
  - spark
  - spark augment
  - corporea
  - elven gateway
  - alfheim
  - generating flower
  - functional flower
  - producing flower
  - vazkii
mod: Botania
mod_version: 1.20.1-456-FORGE
mod_id: botania
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/botania
  - guide
---

# Botania

> [!abstract] In one line
> Botania 1.20.1-456-FORGE overview: the Lexica, Wand of the Forest, Mana flow, Petal Apothecary, Runic Altar, Terrasteel, Brewery, Gaia ritual, sparks, Corporea and the pack's changes.

**Botania** (`botania`, **1.20.1-456-FORGE**, by Vazkii and contributors — *"a mod that adds nature magic to Minecraft"*) is the pack's mana-and-flowers mod. **Mana** is its power: **generating flowers** make it, **Mana Spreaders** move it, **Mana Pools** store it and **functional flowers** spend it; Mana also drives the **Runic Altar**, the **Botanical Brewery**, the **Mana Enchanter**, the **Terrestrial Agglomeration Plate** and the **Gaia ritual**. This is the folder's overview of the tools and blocks you operate by hand and how they fit together; the deep notes are [[Flowers]], [[Generating Flowers]], [[Producing Flowers]], [[Mana generation]], [[Mana spending tools]], [[Elven Gateway Core]], [[Spark Augments]], [[Spark Varieties]], [[Floating flowers]] and [[Pasture Seeds]]. The Botania addon **Botanical Machinery** has its own mod page: [[Botanical Machinery]].

## On this page

- [[#At a glance]]
- [[#The two tools you always hold]]
- [[#How Mana moves]]
- [[#Petal Apothecary and flowers]]
- [[#Runic Altar]]
- [[#Terrasteel and the Terrestrial Agglomeration Plate]]
- [[#Botanical Brewery and the Mana Enchanter]]
- [[#Sparks and Corporea]]
- [[#The Gaia ritual]]
- [[#Mana tools and gear]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | Botania **1.20.1-456-FORGE** (`botania`), by Vazkii and contributors; jar `Botania-1.20.1-456-FORGE.jar` |
| In-game guide | **Lexica Botania** (`botania:lexicon`) — the authoritative Botania reference; its entries are the source for the control text quoted here |
| Hand tools | **Wand of the Forest** (`botania:twig_wand`) / **Wand of the Elven Forest** (`botania:dreamwood_wand`), **Lexica Botania**, **Mana Tablet** |
| Mana blocks | **Mana Pool** (`botania:mana_pool`) and **Diluted Mana Pool** (`botania:diluted_pool`); **Mana Spreader** (`botania:mana_spreader`), **Elven Mana Spreader** (`botania:elven_spreader`), **Gaia Mana Spreader** (`botania:gaia_spreader`), **Pulse Mana Spreader** (`botania:redstone_spreader`) |
| Crafting blocks | **Petal Apothecary** (`botania:apothecary_default` and the stone variants), **Runic Altar** (`botania:runic_altar`), **Terrestrial Agglomeration Plate** (`botania:terra_plate`), **Botanical Brewery** (`botania:brewery`), **Mana Enchanter** (`botania:enchanter`) |
| Sparks | **Spark** (`botania:spark`) placed on Mana Pools; **Spark Augments** (Dispersive, Dominant, Recessive, Isolated); **Corporea Sparks** for item networks |
| Boss ritual | **Ritual of Gaia** — Active Beacon + **Gaia Pylons** + a Terrasteel Ingot sacrifice; see [[Bosses#Gaia Guardian (Botania)]] |
| Quest chapter | **Botania** in the Production group (`botania.snbt`, `order_index: 2`) |
| Addon in this folder | **Botanical Machinery** (`BotanicalMachinery-1.20.1-3.0.10.jar`) — [[Botanical Machinery]] |

> [!info] Sourced — identity and contents
> `Botania-1.20.1-456-FORGE.jar`: `META-INF/MANIFEST.MF` (`Implementation-Version: 1.20.1-456-FORGE`, `Specification-Vendor: vazkii`); `META-INF/mods.toml` (`modId="botania"`, `displayName="Botania"`, `authors="Vazkii, wiiv, williewillus, dylan4ever, Hubry, Alwinfy, artemisSystem, Falkory220, Wormbo"`, description *"Botania is a mod that adds nature magic to Minecraft."*); `assets/botania/lang/en_us.json` (block, item and `botania.page.*` Lexica text). Quest chapter: local 0.0.53.3 instance `config/ftbquests/quests/chapters/botania.snbt` (`filename: "botania"`, `order_index: 2`). Vault notes in this folder: [[Flowers]], [[Generating Flowers]], [[Producing Flowers]], [[Mana generation]], [[Mana spending tools]], [[Elven Gateway Core]], [[Spark Augments]], [[Spark Varieties]], [[Floating flowers]], [[Pasture Seeds]], [[Botanical Machinery]].

## The two tools you always hold

- **Lexica Botania** (`botania:lexicon`) — the mod's in-game guide. The Lexica page says: *"All well-known botanical knowledge is stored within these pages. For convenience, if a block happens to have an entry in here, it can be sneak-right clicked on with the Lexica Botania to open said entry."* You can rename it in an anvil to change its cover and title; entries in italics are the basic entries to read first.
- **Wand of the Forest** (`botania:twig_wand`; **Wand of the Elven Forest**, `botania:dreamwood_wand`, is its elven version) — the wrench and config tool of Botania. It has **two modes**, **Bind Mode** and **Function Mode**, switched by **sneak + right-click in the air**:
  - **Bind Mode:** *"sneak-right click it on a compatible block to select it, then sneak-right click elsewhere to bind the two blocks."* This binds a generating flower to a Mana Spreader and points a Mana Spreader at its target.
  - **Function Mode:** *"sneak-right clicking a block in Function Mode rotates the block around the axis of the side it was clicked on"* — chests and other orientable blocks rotate; it also leaves sneak-right-click free for the block's own function.
  - **Reading Mana:** hovering over a **Mana Spreader** or a **Mana Pool** with the wand shows its stored Mana; holding the wand makes nearby spreaders display their aiming beams, and hovering over a spreader highlights its target and where Mana Loss begins.
  - **Sparks:** *"To remove a Spark, simply sneak-right click it with a Wand of the Forest."*

> [!info] Sourced — Lexica and wand
> `assets/botania/lang/en_us.json`: `botania.page.lexicon0` (sneak-right click a block to open its entry), `lexicon1`–`3`; `botania.page.wand0`–`3` (Bind Mode / Function Mode, sneak-right click in air to switch, bind sequence, function-mode rotation, wand colours from petals); `botania.page.spreader2`–`3` (wand shows buffer, aiming beams and targets); `botania.page.pool2` (wand reads Mana levels in a pool); `botania.page.sparks1` (sneak-right click a Spark with the wand to remove it).

## How Mana moves

- **Generating flowers** create Mana; **Mana Spreaders** move it; **Mana Pools** store it; **functional (producing) flowers** spend Mana from a nearby Mana Pool. The full routes and rates are on [[Mana generation]].
- **Mana Spreader** (`botania:mana_spreader`, `elven_spreader`, `gaia_spreader`): *"This block shoots Mana from point A to point B. It faces a cardinal direction when placed, but sneak-right clicking it with a Wand of the Forest on a face points it elsewhere. It can be aimed at other blocks with a wand in Bind Mode."* It has a small internal buffer which **generating flowers bound to it fill** — *"Flowers, when placed, auto-bind to the nearest spreader."* It fires another burst only when the last one hits its target, and bursts thin out when they start suffering Mana Loss. A redstone signal **pauses** firing; a **Pulse Mana Spreader** (`botania:redstone_spreader`) fires on a redstone signal instead. Right-click with **Wool** to sleeve it (muffles the sound); right-click with **Scaffolding** to frame it so redstone components can sit on it (sneak + right-click removes it).
- **Mana Pool** (`botania:mana_pool`): accepts Mana from spreaders; **adjacent pools fill from it automatically**; **functional flora draw from a nearby pool**. **Tossing items into a pool infuses them** (Manasteel Ingot, Mana Pearl, Mana Diamond, Mana Powder and more — the pool's recipe list is in the Lexica). **Right-click with a Mystical Petal** to colour the pool, wash the colour off with a **Clay Ball**; a **Comparator** reads how full the pool is. The **Diluted Mana Pool** (`botania:diluted_pool`) stores a tiny amount for small systems, while a normal pool stores a hundred times more.
- **Mana on rails:** a **Minecart with Mana Pool** (`botania:pool_minecart`) stores and transports Mana on rails; a **Mana Pump** moves Mana between a pool and the cart (blue side out, arrow direction; redstone turns it off; a comparator measures the cart).

> [!info] Sourced — Mana movement
> `assets/botania/lang/en_us.json`: `botania.page.mIntro0`–`1`, `pool0`–`16` (pool storage, infusion, colouring, comparator, diluted vs normal), `spreader0`–`12` (aiming, buffer, auto-bind, loss, wool, redstone, scaffolding, pulse spreader), `poolCart0`–`4`; block ids from `block.botania.{mana_pool,diluted_pool,mana_spreader,elven_spreader,gaia_spreader,redstone_spreader}` and `item.botania.pool_minecart`. Route rates: [[Mana generation]].

## Petal Apothecary and flowers

**Petal Apothecary** (`botania:apothecary_default`; the stone variants are `apothecary_deepslate`, `apothecary_desert`, `apothecary_forest`, `apothecary_fungal`, `apothecary_livingrock`, `apothecary_mesa`, `apothecary_mossy`, `apothecary_mountain`, `apothecary_plains`, `apothecary_swamp` and `apothecary_taiga`):

1. **Fill it with water** — right-click it with water or **throw a Water Bucket** into it.
2. **Throw in the Mystical Petals** of the flower you want — the apothecary absorbs them.
3. **Throw in any Seeds** — that finalises the craft and produces the **flower**.

Right-clicking the apothecary with an empty hand removes the last item thrown in. With **Lava** in it instead of water, the apothecary is a brazier/incinerator and destroys items. After a craft, refill the water and **right-click with an empty hand within about 20 seconds** to pull another set of the same ingredients from your inventory for bulk crafting. A comparator detects how full it is; dispensers can refill it.

All **functional and generating flowers** are made here. The flower families and per-flower notes are on [[Flowers]]; how they are planted and what ground works is on [[Flowers#Where Botania flowers can be planted]]; floating forms are on [[Floating flowers]]; pasture seeds are on [[Pasture Seeds]].

> [!info] Sourced — Petal Apothecary
> `assets/botania/lang/en_us.json`: `botania.page.apothecary0`–`7` (water, petals thrown in, seeds finalise, empty hand removes the last item, lava brazier/incinerator, 20-second bulk refill, comparator); block names `block.botania.apothecary_*`. Flowers: [[Flowers]] and its child notes.

## Runic Altar

**Runic Altar** (`botania:runic_altar`) creates the 16 **Runes** — four elements (Water, Earth, Air, Fire), four seasons (Spring, Summer, Autumn, Winter), seven sins (Lust, Gluttony, Greed, Sloth, Wrath, Envy, Pride) and the Rune of Mana.

1. **Place the rune's components** on the altar — *"via either a right-click or a simple toss"*.
2. **Point a Mana Spreader** with Mana at the altar and let the Mana flow; **your wand shows the transfer progress**, and it is apparent when the altar has enough Mana.
3. **Drop or right-click a piece of Livingrock** onto the altar once the Mana is in.
4. **Use the wand on it** to collect the rune.

- Runes used inside a runic recipe act as **catalysts** and are returned on completion.
- Right-clicking the altar with an empty hand while it is **not** accepting Mana pulls out the last item input; after a completed recipe, an empty-hand right-click pulls another set of the ingredients from your inventory.
- A comparator emits signal strength **1** while the altar is accepting Mana and **2** when it is ready to craft.

> [!info] Sourced — Runic Altar
> `assets/botania/lang/en_us.json`: `botania.page.runeAltar0`–`22` (placing items, Mana flow and wand progress, Livingrock trigger, wand collection, catalysts returned, empty-hand item pull and bulk refill, comparator strengths); block `block.botania.runic_altar`.

## Terrasteel and the Terrestrial Agglomeration Plate

**Terrasteel** is made on the **Terrestrial Agglomeration Plate** (`botania:terra_plate`):

1. Place the **Terrestrial Agglomeration Plate** over a **checkerboard pattern of Lapis Lazuli Blocks and Livingrock** (or Shimmerrock).
2. Supply the plate with **Mana** — *"Sparks being the most efficient mode of transfer."*
3. **Toss one Manasteel Ingot, one Mana Diamond and one Mana Pearl** onto the plate to begin the infusion.
4. Picking up any of the items **halts the infusion** and causes severe Mana Loss (all Mana transferred to the plate is lost). The infusion uses about half a Mana Pool's worth of Mana for one Terrasteel; multiple Sparks passing Mana accelerate it.

The plate's output is a **Terrasteel Ingot**; the Terrasteel armour set (`terrasteel_helmet`, `chestplate`, `leggings`, `boots`) heals from Mana in your inventory and is comparable to Netherite armour.

> [!info] Sourced — Terrasteel
> `assets/botania/lang/en_us.json`: `botania.page.terrasteel0`–`4` (checkerboard, Mana input, tossing the three items, pickup cancels and loses Mana, about half a pool per ingot), `botania.page.terrasteelArmor0`–`4`; block `block.botania.terra_plate`, item `item.botania.terrasteel_ingot`.

## Botanical Brewery and the Mana Enchanter

- **Botanical Brewery** (`botania:brewery`) makes **Brews** — drinkable variants on potions with fixed multi-reagent recipes and multiple doses per vial. **Right-click or drop a Vial** into the brewery, add **all required ingredients** the same way, give it a moment to accept **Mana** (draw it from **Mana Bursts** — pointing a Mana Spreader at the Brewery works), and the finished Brew drops into your inventory. Partially empty Vials can be topped up with others of the same Brew in a crafting grid.
- **Mana Enchanter** (`botania:enchanter`) is Botania's mana-powered enchanting block (“Enchanting with Mana” in the Lexica); the detailed enchanting setup is covered there.

> [!info] Sourced — Brewery and Enchanter
> `assets/botania/lang/en_us.json`: `botania.page.brewery0`–`4` (Vials, ingredients, Mana from bursts, automatic drop, topping up vials), `botania.page.brewery5a`–`17b` (the individual brews); block `block.botania.brewery`; `botania.entry.manaEnchanting` (the Mana Enchanter entry), block `block.botania.enchanter`.

## Sparks and Corporea

- **Sparks** (`botania:spark`) are placed on Mana Pools (and a few other Mana-containing blocks). Placing one on a Pool and another on a block that can accept Mana lets the latter **access the Pool's reserves on demand**. **Right-clicking** a Spark shows which other Sparks it can transfer to; **sneak-right-clicking with the Wand of the Forest** removes it. Sparks can be **dyed** (different colours never interact) and made translucent with **Phantom Ink**. **One Spark carries one Spark Augment**: Dispersive, Dominant, Recessive or Isolated — the effects and recipes are on [[Spark Augments]]. The **Spark Tinkerer** is a block that stores and swaps augments between adjacent sparks by redstone signal (right-click it with an augment to insert it; right-click again to remove it). The tiered seven sparks from Botanical Extra Machinery Reforged are on [[Spark Varieties]].
- **Corporea** is Botania's item-transport network: **Corporea Sparks** go on **inventories** (chests, dispensers), not Mana blocks. Each **Corporea Network** needs one **Master Corporea Spark**; every spark can communicate with any other spark in its network. The set includes the **Corporea Index**, **Corporea Funnel**, **Corporea Interceptor**, **Corporea Retainer** and **Corporea Crystal Cube**.

> [!info] Sourced — Sparks and Corporea
> `assets/botania/lang/en_us.json`: `botania.page.sparks0`–`3`, `sparkUpgrades0`–`5`, `sparkChanger0`–`2`, `corporea0`–`1`; items `item.botania.{spark,corporea_spark,corporea_spark_master,corporea_spark_creative}`; Spark details: [[Spark Augments]] and [[Spark Varieties]].

## The Gaia ritual

**Ritual of Gaia:** a **Beacon** surrounded by **Gaia Pylons** (`botania:gaia_pylon`) acts as the altar, with **one Terrasteel Ingot** as the sacrifice. To start it, **sneak + right-click the Beacon with the Terrasteel Ingot** and step back. The Guardian of Gaia is a major boss fight (its Beacon effect is nullified during the battle); on its defeat it drops **Gaia Spirits**. The harder **Ritual of Gaia II** is summoned by sacrificing a **Gaia Spirit Ingot** instead. The full fight, loot and arena notes are on [[Bosses#Gaia Guardian (Botania)]]. The **Elven Gateway Core** opens the **Alfheim portal** (a 5×5 Livingwood frame with Elven Gateway Pylons, fed Mana) — see [[Elven Gateway Core]].

> [!info] Sourced — Gaia ritual
> `assets/botania/lang/en_us.json`: `botania.page.gaiaRitual0`–`5` (Active Beacon, Gaia Pylons, one Terrasteel Ingot, sneak-right-click to start, Beacon nullified, Gaia Spirits), `gaiaRitualHardmode0`–`2` (Gaia Spirit Ingot for the harder ritual); block `block.botania.gaia_pylon`; fight details on [[Bosses#Gaia Guardian (Botania)]]; Alfheim portal on [[Elven Gateway Core]].

## Mana tools and gear

Botania's gear consumes Mana from your inventory or from carriers: **Mana Tablet** (`botania:mana_tablet`), **Mana Mirror**, **Band of Mana** and similar carriers; **Manasteel** and **Terrasteel** equipment; the **Mana Blaster** with **Mana Lenses** (`botania:lens_*` — the jar registers around 25 lens types); rods; baubles and relics. Costs, discounts and pack notes are collected on [[Mana spending tools]]. The relic items (`infinite_fruit`, `king_key`, etc.) are made in this pack from `botania:dice` through a pack recipe in `kubejs/server_scripts/mods_recipes/botania/add.js`.

> [!info] Sourced — gear
> `assets/botania/lang/en_us.json` (`item.botania.{mana_tablet,mana_mirror,lens_*,...}`); `botania.entry.{manaTablet,manaMirror,manaRing,manaBlaster,manaGear,terrasteelArmor}`; costs and rules: [[Mana spending tools]]; pack `kubejs/server_scripts/mods_recipes/botania/add.js`.

## Project Infinity notes

- **Pack quest chapter:** **Botania** in the Production group (`botania.snbt`, `order_index: 2`); the **Botanical Machinery + Extra** chapter is `botanic.snbt`.
- **Recipes removed:** `kubejs/server_scripts/recipe_change/remove_recipes.js` removes `botania:elven_trade/iron_return`, `botania:petal_apothecary/vazkii_head`, `botania:petal_apothecary/hydroangeas`, `botania:petal_apothecary/pure_daisy` and `botania:red_string_alt` (and `avaritia:botania_creative_pool`).
- **Pack recipes added** in `kubejs/server_scripts/mods_recipes/botania/`: `add.js` (relics from `botania:dice`), `add_manapool_craft.js` (elven-trade / mana-pool recipes), `add_pedestal_craft.js` (the **Wither Aconite** Petal Apothecary recipe using the pack's `kubejs:wither_token`), `add_rune_ritual_craft.js` (a `mythicbotany:rune_ritual` for the Solar Ultimate Panel), `add_runic_altar_tier_3_seeds.js` (runic-altar seed recipes), `reverse_floating.js` (52 Botania flowers and 6 MythicBotany flowers get their floating forms), and `wither_token_craft.js` (Hostile Neural Networks Wither data model → `kubejs:wither_token`).
- **Changed recipes:** [[Sources]] records that ForgeBase marks the **Rune of Earth**, **Mana Diamond** and **Manasteel Ingot** recipes as changed by the pack; the Petal Apothecary recipe is the mod's own. The pack also rewrites **Hydroangeas**, **Pure Daisy** and MythicBotany's **Wither Aconite** — see [[Flowers]].
- **Config:** `config/botania-common.toml` and `config/botania-client.toml` are present in the 0.0.53.3 instance (`chargeAnimation`, `flowerBindingForceCheck`, `enderPickpocket`, `manaEnchanter`, `relics`, spreader `traceTime`, lens harvest levels, Garden of Glass options, Rannuncarpus blacklists).

> [!info] Sourced — pack
> Local 0.0.53.3 Prism instance: `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/server_scripts/mods_recipes/botania/{add,add_manapool_craft,add_pedestal_craft,add_rune_ritual_craft,add_runic_altar_tier_3_seeds,reverse_floating,wither_token_craft}.js`; `config/botania-common.toml`; `config/ftbquests/quests/chapters/{botania,botanic}.snbt`. Changed/removed Botania recipes noted in [[Sources]] (ForgeBase — Botania tweaks) and [[Flowers]].

## Sources

| Source | Supports |
|---|---|
| `Botania-1.20.1-456-FORGE.jar` (local 0.0.53.3 Prism instance) | `META-INF/MANIFEST.MF`, `META-INF/mods.toml`; `assets/botania/lang/en_us.json` (block/item names and all `botania.page.*` Lexica text quoted above) |
| `config/botania-common.toml`; `config/botania-client.toml` | Config values listed above |
| `kubejs/server_scripts/mods_recipes/botania/*.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `config/ftbquests/quests/chapters/{botania,botanic}.snbt` | Pack recipes, removals and quest chapters |
| [[Flowers]] · [[Generating Flowers]] · [[Producing Flowers]] · [[Mana generation]] · [[Mana spending tools]] · [[Elven Gateway Core]] · [[Spark Augments]] · [[Spark Varieties]] · [[Floating flowers]] · [[Pasture Seeds]] · [[Botanical Machinery]] | The folder's detailed notes |
| [[Bosses#Gaia Guardian (Botania)]] · [[Sources]] | The Gaia fight and the pack's Botania source record |

> [!info] Sourced
> Everything here comes from the local 0.0.53.3 Prism instance's `Botania-1.20.1-456-FORGE.jar` (manifest, `mods.toml`, lang keys and the Lexica page text inside `en_us.json`) and the pack's `kubejs` and `config` files, read 27 Dec 2026. Nothing here was measured in a running world.

## Related

- [[Flowers]] — the flower families index; [[Generating Flowers]], [[Producing Flowers]] and the per-flower notes
- [[Mana generation]] — spreader and flower ceilings, farm designs
- [[Mana spending tools]] — carriers, lenses, rods, gear and relics
- [[Elven Gateway Core]] — the Alfheim portal
- [[Spark Augments]] · [[Spark Varieties]] — the spark systems
- [[Floating flowers]] · [[Pasture Seeds]] — decorations and ground-making
- [[Botanical Machinery]] — the Botania automation addon
- [[Bosses#Gaia Guardian (Botania)]] — the Gaia ritual fight
- [[Home]] — the vault index
- [[Vault map]] — folder map and progress

Back to [[Home]].
