---
type: block
title: Enchantment Library
summary: "Enchantment Library and Library of Alexandria: block stats, points per enchantment and recipes."
keywords:
  - enchantment library
  - library of alexandria
  - enchanted books
  - points
  - block
mod: Apotheosis
mod_version: 1.20.1-7.4.8
block_id: apotheosis:library
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-22
tags:
  - mod/apotheosis
  - enchanting
  - storage
---

# Enchantment Library

> [!abstract] In one line
> Enchantment Library and Library of Alexandria: block stats, points per enchantment and recipes.

The **Enchantment Library** (`apotheosis:library`) is Apotheosis's enchantment bank. Insert enchanted books and every enchantment on them is stored as **points** in a separate pool per enchantment — not as books. Click a stored enchantment to pull levels back out onto the book in the output slot. Its later upgrade is the **Library of Alexandria** (`apotheosis:ender_library`).

| Fact | Value |
|---|---|
| Block id / item | `apotheosis:library` — Enchantment Library |
| Block entity | `EnchLibraryTile.BasicLibraryTile` |
| Level capacity | **16 (XVI)** |
| Point cap per enchantment | **32,768** (`2^15`, the cost of level XVI) |
| Upgrade | [[#Library of Alexandria]] — Capacity **31 (XXXI)**, point cap **1,073,741,824** (`2^30`) |
| GUI slots | deposit slot (enchanted books only, consumed on insert), output slot (enchanted books only), top-right item filter (any item, display only) |
| Automation | A hopper (or any item handler) can **insert** enchanted books, one book per insert; nothing can be extracted automatically |
| Storage | Points and recorded max levels live in the block entity (`Points` / `Levels` NBT). Breaking it drops the block with those points intact (`BlockEntityTag`), and the item tooltip shows its Level Capacity and how many enchantments it holds |
| Recipe | `apotheosis:library` — unchanged in this pack |

> [!info] Sourced — block behaviour
> [`EnchLibraryBlock.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/library/EnchLibraryBlock.java): right-click opens the menu (`use`); `getDrops` and `getCloneItemStack` copy the block entity's `saveWithoutMetadata()` into `BlockEntityTag`, and `setPlacedBy` loads it back; the tooltip shows `tooltip.enchlib.capacity` and `tooltip.enchlib.item` ("Storing %d enchantments.").

## On this page

- [[#Points: how storage works]]
- [[#Using the block]]
- [[#Recipe — Enchantment Library]]
- [[#Library of Alexandria]]

## Points: how storage works

Each enchantment has its own pool, so pools never mix. A level costs **`2^(level − 1)` points**:

| Enchantment level | I | II | III | IV | V | VI | X | XVI (library cap) | XXXI (Alexandria cap) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Points (`2^(level − 1)`) | 1 | 2 | 4 | 8 | 16 | 32 | 512 | 32,768 | 1,073,741,824 |

- **Depositing** a book adds `2^(level − 1)` points for each enchantment on it. One Sharpness V book adds **16 Sharpness points**; two add 32, and so on, up to the cap for that enchantment.
- **Extracting** a level costs the same amount. Pulling a Sharpness V book out costs 16 Sharpness points; building a book up level by level costs the difference, so going I → II costs 1 more point.
- **Recorded max level.** The library remembers the highest level ever inserted for each enchantment and never lets you extract above it, even if you have the points. At XVI or above the recorded max is clamped to the library's **level capacity** (16 for the plain library, 31 for the Alexandria).
- **Over-capacity books.** Points for one enchantment stop at the cap, and the recorded level stops at the level capacity (see the source note below), so anything above the cap is lost.

> [!info] Sourced — points, caps and the GUI
> Apotheosis 7.4.8 source, branch `1.20` ([`EnchLibraryTile.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/library/EnchLibraryTile.java), [`EnchLibraryContainer.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/library/EnchLibraryContainer.java), [`EnchLibraryScreen.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/library/EnchLibraryScreen.java)): `levelToPoints(level) = 2^(level − 1)`; `maxLevel` = 16 (BasicLibraryTile) / 31 (EnderLibraryTile); `maxPoints = levelToPoints(maxLevel)`; `depositBook` adds points and clamps `maxLevels` to `maxLevel`; `canExtract` needs both the recorded max level and the points; `EnchLibItemHandler` accepts only enchanted books and cannot extract. The jar's guide entry `assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/enchanting/utility/library.json` says the same in player terms ("Excess enchantments are voided"; level capacity 16 for the library, 31 for the Library of Alexandria). Tooltip strings: `assets/apotheosis/lang/en_us.json` (`tooltip.enchlib.*`).

## Using the block

1. **Open it** with a right-click. The panel on the left lists every enchantment with more than 0 points; the slots are on the right.
2. **Deposit books** in the **deposit slot**. Each enchanted book is consumed at once and its enchantments become points. Only `minecraft:enchanted_book` is accepted — not plain books and not enchanted gear. A hopper feeding the block can do the same, one book at a time.
3. **Filter the list.** Type into the name filter to search (right-click the box to clear it). Put an item in the **top-right item-filter slot** to restrict the list to the enchantments that can go on that item.
4. **Hover a row** to read: Max Level Available, Points Stored / cap, and the next level with its Point Cost (gold if you can afford it, red if not), or a red "Next Level Unavailable" when the recorded max level is reached.
5. **Extract onto a book.** Leave the output slot empty or put an enchanted book in it, then:
   - **Click** a stored enchantment: adds **one level** of it to the book in the output slot (creating a book if the slot was empty). The level is the book's current level + 1.
   - **Shift-click** a stored enchantment: jumps straight to the **highest level** that both the recorded max level and the stored points allow.
   Points for the levels gained are deducted. Take the finished book out of the output slot.

> [!info] Sourced — GUI behaviour
> `EnchLibraryContainer.java`: the deposit slot (slot 0) accepts enchanted books, calls `depositBook` and clears itself; the output slot (slot 1) accepts enchanted books; slot 2 accepts anything and the screen filters the list by `enchantment.canEnchant(item)` (`isAllowedByItem`); name filter matches the English enchantment name. `onButtonClick`: normal click targets `currentLevel + 1`, shift-click targets `min(recordedMax, 1 + floor(log2(points + 2^(currentLevel − 1))))`; an empty output slot becomes a new enchanted book. The jar's guide entry `.../enchanting/utility/library.json` puts it as "Clicking on a stored enchantment will extract one level of that enchantment. Shift-clicking a stored enchantment will extract as many levels as possible. Books are generated in the output slot as necessary." The guide also mentions placing a book in the output slot to add enchantments to it; in the container code that slot accepts only `minecraft:enchanted_book`.

## Recipe — Enchantment Library

```text
C S C
S T S
C S C
```

C = Ender Chest ×4 · S = **any infused shelf** ×4 · T = Enchanting Table ×1 → **1 Enchantment Library**

Recipe id `apotheosis:library`. The tag `apotheosis:infused_shelves` holds **Infused Hellshelf**, **Infused Seashelf** and **Deepshelf** — the level-45+ shelves from [[Enchanting progression]], so this block sits after Infusion Enchanting rather than at the start of the tree. No KubeJS script in the 0.0.53.3 instance removes or replaces the recipe.

> [!info] Sourced — recipe and tag
> `data/apotheosis/recipes/library.json` and `data/apotheosis/tags/items/infused_shelves.json` in `Apotheosis-1.20.1-7.4.8.jar`. The pack's quest text in `nether_2` describes the reward as "one hell of a QOL block allowing you to store enchanted books up to level 16" (`kubejs/assets/ftbquestlocalizer/lang/en_us.json` in the local 0.0.53.3 instance).

## Library of Alexandria

The **Library of Alexandria** (`apotheosis:ender_library`) is the Enchantment Library's bigger sibling. It raises the **level capacity from 16 to 31 (XXXI)** and the point cap per enchantment from **32,768 to 1,073,741,824** (`2^30`).

It cannot be crafted on a crafting table. It is made with **Infusion Enchanting** (see [[Enchanting progression]]):

- Put an **Enchantment Library** in the enchanting table.
- Required stats: **Eterna exactly 50** (minimum 50, maximum 50), **Quanta 45–50**, **Arcana exactly 100**.
- The recipe type is `apotheosis:keep_nbt_enchanting`, so the stored points carry over to the new block.

Eterna 50 is a **level 100** table (1 Eterna = 2 levels), and Arcana 100 needs an Arcana-focused setup, so the Library of Alexandria is an endgame upgrade, not an early one.

> [!info] Sourced — Library of Alexandria
> `data/apotheosis/recipes/enchanting/ender_library.json` in `Apotheosis-1.20.1-7.4.8.jar` (input `apotheosis:library`; `requirements` eterna 50, quanta 45, arcana 100; `max_requirements` eterna 50, quanta 50, arcana 100) and [`EnchantingRecipe.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/EnchantingRecipe.java) (`matches`: stats must be ≥ `requirements` and ≤ `max_requirements`, where `-1` means no maximum). The guide entry `.../enchanting/utility/library.json`: "Level Capacity of thirty-one (XXXI) … cannot be crafted directly, and must be created using Infusion Enchanting."
