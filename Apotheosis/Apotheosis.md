---
type: mod
title: Apotheosis
summary: "Apotheosis 1.20.1-7.4.8 overview: the enchanting overhaul, level 100 table, Infusion Enchanting, Library and modules kept on."
keywords:
  - apotheosis
  - enchanting
  - infusion
  - spawner
  - library
  - charms
mod: Apotheosis
mod_version: 1.20.1-7.4.8
mod_id: apotheosis
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-22
tags:
  - mod/apotheosis
  - enchanting
---

# Apotheosis

> [!abstract] In one line
> Apotheosis 1.20.1-7.4.8 overview: the enchanting overhaul, level 100 table, Infusion Enchanting, Library and modules kept on.

**Apotheosis** (`apotheosis`, **1.20.1-7.4.8** in Project Infinity 0.1, by Shadows_of_Fire) is the pack's enchanting overhaul. It replaces the vanilla Enchanting Table's bookshelf-count model with five block-provided stats, raises the table's ceiling from level 30 to **level 100**, and adds **Infusion Enchanting**, the **Enchantment Library** and — in the modules this pack keeps on — editable spawners and potion charms.

## Notes on Apotheosis

| Note | Covers |
|---|---|
| [[Enchanting progression]] | The five table stats, the shelf ladder from level 30 to 100, Infusion Enchanting, and the utility blocks (filtering, treasure, tomes, anvils) |
| [[Enchantment Library]] | `apotheosis:library` and its upgrade, the Library of Alexandria: storing enchantments as points |
| [[Enchantments]] | Every loaded enchantment in the pack — what each one does, its max level, loot cap, rarity and flags |
| [[Mob spawners]] | The spawner module: spawner stats, modifier items and the pack's other mob farms |

## Controls and operation

| Block | How you use it | Operation |
|---|---|---|
| **Enchanting Table** | Right-click to open it; put the item in the item slot and **lapis lazuli** in the lapis slot, then pick one of the three offers | The table reads the five stats — **Eterna, Quanta, Arcana, Rectification and Clues** — from shelves placed in the **vanilla bookshelf positions** (2 blocks away on one horizontal axis, at most 2 on the other, at table height or one block above, with an `#enchantment_power_transmitter` block such as air at shelf height between shelf and table). Its **info screen** previews the result and stats, showing one more enchantment per Clue. The three slots cost **1, 2 and 3 lapis** (`slot + 1`): the third slot offers the full `Eterna × 2` level, the other two a fraction of it. |
| **Infusion Enchanting** | Same screen — the **third slot** | When the table's stats meet an infusion recipe's requirements, the third slot offers that infusion instead of a random enchantment. Every infusion costs **3 lapis**; the lapis slot accepts the `forge:enchanting_fuels` tag and is not consumed in creative. Used for the infused and upgraded shelves, **Infused Dragon's Breath** and the **Library of Alexandria**. |
| **Enchantment Library** (`apotheosis:library`) | Right-click to open it; put **enchanted books** in the deposit slot; **click** a stored enchantment to add one level to the book in the output slot, **shift-click** to take the highest level you can afford | Stores each enchantment as **points** (`2^(level − 1)` per level) in its own pool, up to **level XVI** and **32,768 points** per enchantment — the **Library of Alexandria** raises these to **XXXI** and `2^30`. Only `minecraft:enchanted_book` is accepted in the deposit and output slots; a hopper can insert books but nothing can be pulled out automatically. Breaking the library drops it with its points intact. |
| **Shelves and utility blocks** | Place shelves in the bookshelf positions; right-click utility blocks to use them | The shelf ladder (**Hellshelf** → **Draconic Endshelf**) and the utility shelves and items (filtering, treasure, tomes, anvils) are on [[Enchanting progression#The shelf ladder]] and [[Enchanting progression#Utility shelves and items]]. |
| **Spawner** (Spawner module, on in this pack) | Right-click a spawner with the modifier item you want to apply | Editable spawners and spawner modifier items; the mechanics and the pack's other mob farms are on [[Mob spawners]]. |

> [!info] Sourced — controls and operation
> [[Enchanting progression]] (stats, lapis cost, shelf ladder, Infusion Enchanting, info screen, utility blocks) and [[Enchantment Library]] (deposit/output slots, click and shift-click, points, caps, hopper behaviour) — both cite `Apotheosis-1.20.1-7.4.8.jar` guide entries and source classes. Module switches: `config/apotheosis/apotheosis.cfg` (`Enable Enchantment Module = true`, `Enable Spawner Module = true`, `Enable Potion Module = true`); guide book `apoth_chronicle` (**Chronicle of Shadows**). Spawner module: [[Mob spawners]].

## Modules on in this pack

The pack's `config/apotheosis/apotheosis.cfg` turns individual modules on or off:

| Module | Pack value | What it means |
|---|---|---|
| Enchantment | **On** | Enchanting table stats, shelves, the library, Infusion Enchanting, anvils, tomes |
| Spawner | **On** | Editable spawners and spawner modifiers (see [[Mob spawners]]) |
| Potion | **On** | Potion charms and the new potion effects |
| Adventure | **Off** | No affix loot, gems, bosses or rogue spawners |
| Garden | **Off** | No bamboo, cactus, sugar cane or Ender Lead garden tweaks |
| Village | **Off** | No village-module trades |
| Give Book on First Join | **Off** | The guide book, the **Chronicle of Shadows**, is not handed out automatically |

> [!info] Sourced — module switches and guide book
> `config/apotheosis/apotheosis.cfg` in the local 0.0.53.3 Prism instance: `Enable Enchantment Module = true`, `Enable Spawner Module = true`, `Enable Potion Module = true`, `Enable Adventure Module = false`, `Enable Garden Module = false`, `Enable Village Module = false`, `Give Book on First Join = false`. The mod jar is `Apotheosis-1.20.1-7.4.8.jar`; its Patchouli book is `apoth_chronicle`, item name **Chronicle of Shadows** (`book.apotheosis.name` in `assets/apotheosis/lang/en_us.json`). Its landing page says disabled modules are hidden, so the Adventure, Garden and Village chapters will not appear in this pack.

The pack's own quest book introduces Apotheosis in its beginner chapter: enchanting is overhauled by Apotheosis, the normal 15-bookshelf setup still only reaches level 30, and three main values matter — Eterna ("this value multiplied by 2 is your max enchant level"), Quanta ("either way better enchants or way worse enchantements", softened by Rectification) and Arcana ("better chance to get more and better enchantement"). A follow-up quest adds that extra shelves of a different type will not raise Eterna once another shelf type already sets that threshold — the per-type **Max Eterna** caps on [[Enchanting progression]].

> [!info] Sourced — pack quest text
> `kubejs/assets/ftbquestlocalizer/lang/en_us.json` in the local 0.0.53.3 Prism instance: `ftbquests.chapter.welcome.quest55`–`quest58` (titles "Apotheosis", "Information", "Stat modulation", "Caveats").
