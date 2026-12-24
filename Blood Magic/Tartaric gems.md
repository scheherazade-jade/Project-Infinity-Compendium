---
type: reference
title: Tartaric gems
summary: "Tartaric Gems: four sizes, one aspect each, portable will storage for sentient tools and the Demon Crucible."
keywords:
  - tartaric gem
  - demon will
  - petty
  - lesser
  - common
  - greater
  - sentient
  - crucible
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - demon-will
---

# Tartaric gems

> [!abstract] In one line
> Tartaric Gems: four sizes, one aspect each, portable will storage for sentient tools and the Demon Crucible.

**Tartaric Gems** are the storage item for Demon Will. There are four sizes, and each gem holds **one aspect at a time** — Raw, Steadfast, Corrosive, Destructive or Vengeful. A gem is a portable battery: it powers **Sentient tools and weapons** carried with it, and it feeds a **Demon Crucible** to put its aspect into a ritual's chunk aura.

Crystals are the other form of Demon Will; making and harvesting them is on [[Demon Will crystals]]. What each aspect does to a ritual is on [[Ritual will upgrades]]. The five will-powered tools have their own page, [[Sentient tools]].

| Gem | Item id | Capacity |
|---|---|---|
| **Petty Tartaric Gem** | `bloodmagic:soulgempetty` | **64** will |
| **Lesser Tartaric Gem** | `bloodmagic:soulgemlesser` | **256** will |
| **Common Tartaric Gem** | `bloodmagic:soulgemcommon` | **1,024** will |
| **Greater Tartaric Gem** | `bloodmagic:soulgemgreater` | **4,096** will |

> [!info] Sourced
> Registered in [`BloodMagicItems.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L222-L226) as `soulgempetty` (64), `soulgemlesser` (256), `soulgemcommon` (1,024), `soulgemgreater` (4,096). The pack adds a recipe that merges Base Monster Souls into a gem of the same type, capped by that gem's limit ([[Blood Magic]]).

## On this page

- [[#One aspect per gem]]
- [[#Sentient tools and weapons]]
- [[#Fuelling a Demon Crucible and rituals]]
- [[#Hellfire Forge recipes]]
- [[#Related]]

## One aspect per gem

A gem stores a single will aspect. Its NBT `demonWillType` decides which type it counts as, and `souls` holds the amount; a fresh gem has no tag and reads as **Raw** (`DEFAULT`). Once it holds will:

- It reports **0 stored will for every other type**, and **0 capacity** for another aspect ([`getWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L132-L143), [`getMaxWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L175-L184)).
- Filling it with a different aspect is refused while it holds any will ([`fillWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L221-L238)).
- Draining to zero does not clear the aspect tag. A gem tagged to Corrosive, Destructive, Vengeful or Steadfast is **locked to that aspect**: at 0 will it still refuses every other aspect, so emptying it is not a way to change its element. See the correction below and [[#Changing a gem's aspect]].

> [!warning] Correction — 2026-12-20
> This section previously said "An empty gem is the one case where another aspect can be put in — `fillWill` only refuses a mismatched type while the current store is above zero," and named the NBT key `will_type`. Both were wrong. The key is `demonWillType` and the amount is `souls` ([`Constants.java` L99, L108](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/Constants.java#L99-L108)). And although `fillWill` only returns 0 for a mismatched type while the gem's stored will is above zero, it then sizes the fill with `getMaxWill(newType, gem)`, which returns **0** whenever the gem's current type is one of the four aspects and not `newType` ([`ItemSoulGem.java` L175-L184](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L175-L184), [L221-L239](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L221-L239)). The fill comes out 0 and the gem keeps its aspect. The owner hit this in game on 2026-12-20: a gem drained to 0 will would not take another aspect.

### Changing a gem's aspect

A gem can be attuned to a chosen aspect only while it reads **Raw** (no `demonWillType` tag) and holds **0** will. Raw is the unattuned state: a fresh gem, or one that has only held Raw — Raw stores leave no tag ([`setCurrentType`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L201-L218)).

**The charging route** is the mod guide's: put the Raw, empty gem in the **Gem Slot** (slot 4) of a **Hellfire Forge** in a chunk whose aura holds the wanted aspect — burn **Will Crystals of that aspect** in a Demon Crucible in the same chunk — and the forge draws 1 will per tick from the aura into the gem ([`TileSoulForge.tick` L108-L131](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileSoulForge.java#L108-L131), [`fillDemonWill` L400-L421](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileSoulForge.java#L400-L421); guide: [`aspected_will.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/will_manipulation/aspected_will.json)).

- The forge checks the aura types in enum order — **Raw → Corrosive → Destructive → Vengeful → Steadfast** — and fills from the **first** one present in the chunk. A fresh gem in a chunk with any Raw aura becomes Raw, and once it holds will it refuses every other aspect. Use a chunk whose aura carries only the wanted aspect.
- A Raw gem that still holds Raw will refuses any other aspect too; drain it to 0 first (unpowered Demon Crucible, the hand transfer, or a Sentient tool's drain).

**Getting back to a Raw gem.** In Project Infinity, the pack's own script `kubejs/server_scripts/mods_recipes/blood_magic/tartaric_gems_souls.js` (unchanged between 0.0.53.2 and 0.0.53.3) adds a shapeless recipe — **one Tartaric Gem + one Base Monster Soul** (`bloodmagic:basemonstersoul`) — whose result rebuilds the gem with only `{souls: min(gem + soul, capacity)}`. That drops `demonWillType`, so the gem comes back **Raw**, with any will it held turned into Raw. If the soul carried will, drain the Raw will to 0 before charging. With a 0-will soul and a 0-will gem the output is a plain untagged gem.

Other ways to a fresh, untagged gem:

- **Craft a new Petty Tartaric Gem** — redstone dust, gold ingot, glass and lapis lazuli in the Hellfire Forge (minimum 1 will, 1 drained; a charged gem in the gem slot can pay).
- **Upgrade the drained gem one size** (Petty → Lesser → Common → Greater): the forge carries an input gem's will into the new gem only when it is above 0 ([`moveRemainingWillInConsumedInv`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileSoulForge.java#L303-L331)), so a 0-will input yields an untagged gem. The recipe's minimum (60 / 240 / 1,000 will) has to come from a charged gem in the gem slot, which pays the drain and keeps the rest ([`craftItem`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileSoulForge.java#L214-L239)). This route is **My inference** from the code — not tested in game.

> [!note] My inference — the hand-transfer quirk
> `fillWill` calls `setWill` on a `doFill = true` call even when it filled 0, so the hand transfer ([`use`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L44-L54) → `addDemonWill` → `fillWill`) retunes an empty gem of another aspect to the **held** gem's aspect at 0 will: hold a charged gem of the wanted aspect, right-click with it while the drained gem is elsewhere in your inventory, then charge the retuned gem in the Hellfire Forge. Read from the code; not tested in game. The Hellfire Forge's own fill never hits this, because it probes with `doFill = false` first.

### Using a gem from the hand

**Right-click with a Tartaric Gem in hand** moves will out of it and into your **other** Tartaric Gems in your inventory:

- The amount is `min(will in the held gem, 10% of that gem's maximum)` of its current aspect — up to **6.4** for a petty gem, **25.6** lesser, **102.4** common, **409.6** greater per right-click.
- The held gem is excluded from the receiving search, so with only one gem nothing happens.
- Receiving gems must be empty or already of the same aspect, and only take will up to their own capacity.
- It is pure redistribution between gems — it does not feed the world, a ritual or a crucible. The click also returns `PASS`, so it does not consume the interaction.

> [!info] Sourced
> [`ItemSoulGem.use`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L44-L54) computes `min(stored, maxWill / 10)` and calls [`PlayerDemonWillHandler.addDemonWill(type, player, drain, stack)`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java#L189-L212), which skips the held stack and fills other `IDemonWillGem` stacks in the player's inventories ([`fillWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSoulGem.java#L221-L238) does the matching and cap). The inventories searched are vanilla main, armor and off-hand plus Curios ([`BloodMagicCorePlugin.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicCorePlugin.java#L104-L106), [`CuriosCompat.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/compat/CuriosCompat.java#L22-L23)).

## Sentient tools and weapons

The **Sentient Sword, Pickaxe, Axe, Shovel and Scythe** and the **Iron Throwing Dagger** read the Will held in your gems. Every bracket, per-aspect bonus, wear rate and repair rule is on [[Sentient tools]]; this section is the summary.

- The tool **attunes to one aspect across your inventory** by the code's `getLargestWillType` rule: the **last** aspect in enum order (Corrosive → Destructive → Vengeful → Steadfast) whose total is strictly greater than your Raw total, or Raw if none is ([`PlayerDemonWillHandler.java` L47-L62](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java#L47-L62)). It is **not** simply the largest total — see the correction below and [[Sentient tools]].
- The total for that aspect sets a **tier** at **16 / 60 / 200 / 400 / 1,000 / 2,000 / 4,000** will — seven brackets, 1st starting at 16 ([`ItemSentientSword.java` L49](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L49-L55)). Your gems and any monster souls in inventory both add to the total ([`getTotalDemonWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java#L27-L44)).
- Each swing or use **drains will** from your inventory, from 0.05 at the 16 bracket up to 1.25 at the 4,000 bracket ([`soulDrainPerSwing`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L54), [`consumeDemonWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java#L104-L130)).
- **Right-click while holding the tool** recalculates its stats (after gaining will or switching aspect) ([`ItemSentientSword.use`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L262-L268)).
- Kills with the sword drop **Monster Souls of the sword's current aspect**, not raw ([`getRandomDemonWillDrop`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L347-L375)).

> [!info] Sourced
> Sentient tools attune with `PlayerDemonWillHandler.getLargestWillType(player)` and `getTotalDemonWill(type, player)`: [`ItemSentientSword.java` L83-L107](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L83-L107), [`ItemSentientPickaxe.java` L100-L118](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java#L100-L118), [`ItemSentientAxe.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientAxe.java), [`ItemSentientShovel.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientShovel.java), [`ItemSentientScythe.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java). The mod's guide calls this being "powered by the Wills you carry" and tells you to right-click the sword to update its stats ([`sentient_sword.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_sword.json)).

> [!warning] Correction — 2026-12-19
> This section previously said a tool "attunes to whichever aspect has the largest total will" and that "only the largest counts". The code does not do that: `getLargestWillType` sets its running maximum to the **Raw** total once and never updates it, then picks the last aspect in enum order whose total is greater than Raw. Example: 0 Raw + 100 Corrosive + 1 Steadfast attunes to **Steadfast**. The full rule and its examples are on [[Sentient tools#How a tool attunes to your will|Sentient tools]].

### What each aspect does on the sword

| Aspect | Bonus damage | Attack speed | On hit / other |
|---|---|---|---|
| **Raw** | +1 to +4 | base −2.4 | — |
| **Corrosive** | +1 to +4 (same as Raw) | base −2.4 | **Wither** on hit (1.25–7.5 s; level II from the 400 bracket) |
| **Steadfast** | +0 to +2.5 | base −2.4 | A **kill** grants **absorption** (5% of the target's max health, cap 10 absorption points; effect lasts 10–40 s) |
| **Destructive** | +1.5 to +6 (highest) | **−2.6 to −3.0 (slower)** | — |
| **Vengeful** | +0 to +2.5 | **−2.1 to −1.5 (faster)** | **+0.05 to +0.4 movement speed** |

> [!info] Sourced
> Arrays and switches in [`ItemSentientSword.java` L50-L69](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L50-L69), [`getExtraDamage`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L125-L146), [`getAttackSpeed`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L148-L159), [`getMovementSpeed`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L172-L180), [`applyEffectToEntity`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L183-L205). The tooltip carries the live numbers in red/green/purple/gold by aspect ([`SentientTooltipHelper.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/SentientTooltipHelper.java)).

Other Sentient tools follow the same attunement and brackets:

- **Pickaxe, Axe, Shovel** gain their main bonus from will amount; the pickaxe's dig-speed bonus is **+1 to +6** ([`defaultDigSpeedAdded`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java#L55), [`getDigSpeed`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java#L178-L186)).
- **Scythe** hits every enemy in its swing arc; **Destructive** gives it the biggest damage bonus, **Vengeful** the most movement speed and attack speed ([`ItemSentientScythe.java` L57-L75](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L57-L75)).
- **Iron Throwing Dagger** sets the will it drops to your largest aspect and scales the drop with the bracket (1 / 60 / 200 / 400 / 1,000 / 2,000 / 4,000) ([`ItemIronThrowingDagger.java` L14-L39](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemIronThrowingDagger.java#L14-L39)).
- All Sentient tools repair with **Crystallized Will** (a Demon Will crystal) in an anvil ([[Demon Will crystals]]); **Imbued Slate** also works. Repair amounts and wear rates are on [[Sentient tools]].

> [!note] My inference
> A gem's capacity caps the tool tier you can reach from it alone: a petty gem (max 64) stops at the 60 bracket, lesser (256) at 200, common (1,024) at 1,000, and only a greater gem (4,096) — or several same-aspect gems whose totals add up — reaches the 4,000 bracket.

## Fuelling a Demon Crucible and rituals

Rituals do **not** read your gems directly — they read the **chunk aura** around the Master Ritual Stone. An aspected gem is the portable way to deliver its aspect to that aura:

- Put the gem in a **Demon Crucible**; with no redstone signal it drains up to **10 will per tick** of the gem's aspect into the chunk, capped at **100 per type**.
- A powered (redstone-signalled) crucible has a reverse branch that would fill a gem in its slot from the crucible's own `willMap` at up to 10 per tick — but nothing in 3.3.8-50 ever puts will into that map, so it cannot charge a gem (see the correction below).
- Once the aspect is in the aura, the Ritual Tinkerer's **Set Will Consumed** mode (right-click with Demon Will Crystals in hotbar slots 0–8) picks which aspects a ritual may spend — see [[Building and activating rituals]]. Each aspect's effect per ritual is in [[Ritual will upgrades]].

> [!info] Sourced
> [`TileDemonCrucible.java` L21-L22](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrucible.java#L21-L22) (`maxWill = 100`, `gemDrainRate = 10`), [L43-L66](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrucible.java#L43-L66) (powered branch: the `willMap` fill — see correction), [L74-L93](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrucible.java#L74-L93) (unpowered: drains the gem into the aura). The Set Will Consumed mode is from the Tinkerer's right-click behaviour ([[Building and activating rituals]]).

> [!warning] Correction — 2026-12-20
> The powered-crucible bullet used to say a signalled crucible "does the reverse" and fills a gem. The branch exists ([`TileDemonCrucible.java` L43-L71](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrucible.java#L43-L71)), but its only input is the crucible's `willMap`, and no code in Blood Magic 3.3.8-50 writes to `willMap`: the conduit method that would ([`fillDemonWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrucible.java#L155-L199)) has no caller anywhere in the mod, the crucible's tick never adds to it, and it is only touched by NBT load and save. In practice a Demon Crucible only ever drains a gem into the aura; to charge a gem with an aspect, use the Hellfire Forge Gem Slot (see [[#Changing a gem's aspect]] above).

## Hellfire Forge recipes

The **Hellfire Forge** (the Soul Forge block, `TileSoulForge`) reads monster souls and Tartaric Gems in its input slots 0–4: it sums the will of each aspect, uses the **most plentiful aspect** there, checks it against the recipe's **minimum souls**, and drains the recipe's **soul drain** from that inventory when crafting ([`TileSoulForge.java` L143-L171](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileSoulForge.java#L143-L171), [`getWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileSoulForge.java#L277-L296), [`consumeSouls`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileSoulForge.java#L333)).

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `kubejs/server_scripts/mods_recipes/blood_magic/tartaric_gems_souls.js` is present and holds the four gems with caps 64 / 256 / 1024 / 4096; its `modifyResult` rebuilds the gem with `withNBT({ souls: newSoul })` only, dropping `demonWillType`.

## Related

- [[Demon Will crystals]] — crystals, clusters, and the aura loop
- [[Sentient tools]] — the five Sentient tools: attunement, per-aspect stats, wear and repairs
- [[Ritual will upgrades]] — what each aspect changes in every ritual
- [[Building and activating rituals]] — the Ritual Tinkerer and Set Will Consumed
- [[Blood Magic]] — the mod overview

Back to [[Blood Magic]] · [[Home]].
