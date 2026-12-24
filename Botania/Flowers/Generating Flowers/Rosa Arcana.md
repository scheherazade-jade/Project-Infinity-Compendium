---
type: block
subtype: generating-flower
title: Rosa Arcana
summary: "Rosa Arcana: 50 mana per XP point, 1,000/s from a player, XP orbs and disenchanting."
keywords:
  - rosa arcana
  - experience
  - xp
  - mana
  - orb
  - disenchant
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
block_id: botania:rosa_arcana
block_ids:
  - botania:rosa_arcana
  - botania:floating_rosa_arcana
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - generating-flower
  - mana
---

# Rosa Arcana

> [!abstract] In one line
> Rosa Arcana: 50 mana per XP point, 1,000/s from a player, XP orbs and disenchanting.

The **Rosa Arcana** turns **experience** into mana at **50 per XP point**, from three sources in a fixed order: a player standing on it, an XP orb in range, or an enchanted item it can disenchant. A player gives it **1 point per tick** — **1,000 mana/s** — which makes it the strongest simple generator in the mod, paid for with your levels.

## On this page

- [[#At a glance]]
- [[#The three intakes, in order]]
- [[#Rates]]
- [[#Making one]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block / item id | `botania:rosa_arcana` · floating: `botania:floating_rosa_arcana` |
| Kind | Generating flower — mana buffer, needs a spreader |
| Mana buffer | **6,000** |
| Payout | **50 mana per XP point** |
| Player intake | **1 XP point per tick** (2 on Enchanted Soil) → **1,000/s** |
| Orb intake | `orb value × 50`, **one orb per tick** |
| Item intake | Enchanted items are disenchanted into orbs, **one item per tick** |
| Range | **1 block** — a 3×3×3 box |
| Full buffer | **Stops** — it does not drain XP it cannot store |

## The three intakes, in order

Each tick the flower tries these in turn and acts on the **first** one that matches:

1. **A player.** Any player in the box who is **on the ground** and has XP (`experienceLevel > 0 || experienceProgress > 0`) loses **1 point**, and the flower gains **50 mana**. No sound, no particles — just your bar going down.
2. **An XP orb.** The first orb in the box is consumed: `value × 50` mana, then the orb's internal count is reduced (merged orbs drain over several ticks). A vanilla 17-point orb is **850 mana** in one tick.
3. **An enchanted item or book.** The first enchanted stack in the box is **disenchanted**: the non-curse enchantments are stripped (the grindstone's XP value), the item is returned **without them** — curses stay — and orbs worth that XP spawn at the flower. The orbs are then eaten on later ticks.

If none matches, nothing happens. If the buffer is full (`getMana() >= getMaxMana()`), the flower returns immediately and takes nothing — **it never wastes XP**.

> [!info] Sourced
> [`RosaArcanaBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/RosaArcanaBlockEntity.java): `MANA_PER_XP = 50`, `RANGE = 1`, `getMaxMana() = 6000`, the `level > 0 || progress > 0` and `onGround()` checks, `giveExperiencePoints(-1)`, the orb `value × MANA_PER_XP` with the count decrement, and the grindstone-copy `getEnchantmentXpValue` / `removeNonCurses`. The Lexica's `botania.page.arcanerose0` states the three sources.

## Rates

| Source | Mana | Notes |
|---|---|---|
| Player standing on it | **1,000/s** | 1 point/tick × 50; fills the 6,000 buffer in **6 s** (120 XP points) |
| Player on Enchanted Soil | **2,000/s** | Two flower ticks per game tick |
| A 17-point orb | **850** | One orb per tick |
| A bottle o' enchanting | ~150–550 | Its 3–11 points become orbs first |
| A dropped enchanted item | 50 × its grindstone XP | One item per tick, enchantments lost |

The player route is the fastest, and it is **finite**: 6,000 mana costs 120 XP points, so a full bar is a real price. The orb route is what a mob farm pays; the item route is what dungeon loot pays, at the cost of the enchantments.

**Enchanted Soil doubles both clocks** — the player drain and the orb/item intake run twice per game tick.

## Making one

**Petal Apothecary** (any seed reagent in the bowl):

| Ingredient | Count |
|---|---|
| Any **pink** petal | 2 |
| Any **purple** petal | 2 |
| Any **lime** petal | 1 |
| **Rune of Mana** | 1 |

No Alfheim materials. The Floating Rosa Arcana is the usual shapeless craft, and the pack adds the reverse (floating → normal) for every flower.

> [!info] Sourced
> Recipe: [`petal_apothecary/rosa_arcana.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/rosa_arcana.json). In-pack: ForgeBase's [Rosa Arcana page](https://forgebase.johnhalls.com/projectinfinity/items/botania/rosa_arcana) reports the petal recipe as the mod's own at 0.0.53.2; the floating reversal is pack-added. ProjectE gives it **EMC 16**, and no quest asks for it.

## Pitfalls

- **It drinks your levels.** Standing on the flower is the fastest way to feed it and the fastest way to lose 120 XP points. Do not build it where you craft.
- **It disenchants anything left near it.** A dropped enchanted sword loses its enchantments (curses excepted) and comes back plain; a stack is processed one item per tick.
- **It competes with Mending.** Orbs in range go to the flower, not to your gear.
- **It eats orbs before items.** If both are lying there, the orb goes first.
- **A full buffer stops it**, which is the one mercy: it will not drain XP it cannot store. A spreader on it keeps the drain going.
- **Curses stay.** An item with only curses yields no XP and is not touched.
- **The Greenhouse pays the same 50 per point**, so it is not a better rate — only a way to feed XP as an item; see [[Mana generation]].

## Sources

| Source | Supports |
|---|---|
| Lexica: [Rosa Arcana](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/generating_flowers/arcanerose.json) | Players, orbs and enchanted items as sources |
| [`RosaArcanaBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/RosaArcanaBlockEntity.java) | 50/point, 6,000 buffer, the intake order, the grindstone logic |
| [`petal_apothecary/rosa_arcana.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/rosa_arcana.json) | The recipe |
| [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) | The Enchanted Soil double tick |
| Project Infinity 0.0.53.2 pack zip | No recipe rewrite; EMC 16; no quest |
| [Greenhouse config](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged) | The 50-per-point machine comparison |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/Botania-1.20.1-456-FORGE.jar` has `petal_apothecary/rosa_arcana.json`; `config/ProjectE/pregenerated_emc.json` gives `botania:rosa_arcana` 16; `config/botanicalextramachinery/server.json5` sets `Flowers.rosaArcana = 50`; no quest in `config/ftbquests/quests/chapters/` names `rosa_arcana`.

## Related

- [[Mana generation]] — where 1,000/s sits, and the drain maths
- [[Generating Flowers]] — the whole family
- [[Narslimmus]] — the other generator that needs a farm behind it
- [[Gourmaryllis]] — the other "your resources are the fuel" flower
- [[Flowers]] — how flowers are made and filed
- [[Home]]

Back to [[Home]].
