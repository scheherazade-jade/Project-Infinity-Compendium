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
