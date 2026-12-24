---
type: reference
title: Sentient tools
summary: "Sentient Sword, Pickaxe, Axe, Shovel and Scythe: will levels 1 to 7, Hellfire Forge recipes and stats."
keywords:
  - sentient
  - sword
  - pickaxe
  - axe
  - shovel
  - scythe
  - will
  - hellfire forge
  - living armour
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-19
tags:
  - mod/blood-magic
  - demon-will
---

# Sentient tools

> [!abstract] In one line
> Sentient Sword, Pickaxe, Axe, Shovel and Scythe: will levels 1 to 7, Hellfire Forge recipes and stats.

**Sentient tools** are Blood Magic's five will-powered upgrades of iron gear: the **Sentient Sword**, **Pickaxe**, **Axe**, **Shovel** and **Scythe**. Each is made in the **Hellfire Forge** (the Soul Forge) from a **Petty Tartaric Gem** and the matching **iron** tool.

A Sentient tool holds no will of its own. Whenever it recalculates, it totals the Demon Will you carry across your inventories, picks one aspect, turns that aspect's total into a **level** from 1 to 7, and writes the resulting stats into its own NBT. The item's attributes, mining speed, will drain and soul drops all read those cached values until the next recalculation. Repair is in an anvil with **Demon Will crystals** (the guide's *Crystallized Will*) or **Imbued Slate**.

Where the will comes from and how the gems store it is on [[Tartaric gems]]; how to make the crystals is on [[Demon Will crystals]].

## On this page

- [[#The five tools]]
- [[#How a tool attunes to your will]]
- [[#What the aspect and level change]]
- [[#The tools one by one]]
- [[#Maintaining a Sentient tool]]
- [[#Pack notes (Project Infinity 0.1, 0.0.53.3)]]
- [[#Sources]]
- [[#Related]]

## The five tools

| Tool | Item ID | Soul Forge inputs | Attack damage modifier | Attack speed modifier, no will | Durability |
|---|---|---|---|---|---|
| **Sentient Sword** | `bloodmagic:soulsword` | Petty Tartaric Gem + Iron Sword | `5 + bonus` | −2.4 | 520 |
| **Sentient Pickaxe** | `bloodmagic:soulpickaxe` | Petty Tartaric Gem + Iron Pickaxe | `3 + bonus` | −2.8 | 520 |
| **Sentient Axe** | `bloodmagic:soulaxe` | Petty Tartaric Gem + Iron Axe | `8 + bonus` | −3.0 | 520 |
| **Sentient Shovel** | `bloodmagic:soulshovel` | Petty Tartaric Gem + Iron Shovel | `3 + bonus` | −2.8 | 520 |
| **Sentient Scythe** | `bloodmagic:soulscythe` | Petty Tartaric Gem + Iron Hoe | `4 + bonus` | −3.0 | 520 |

- **Recipes.** All five are `bloodmagic:soulforge` recipes with **0 minimum drain** and **0 drain**. The output carries `{Damage:0}` and no stat tags: a freshly crafted tool has **no cached stats** until its first recalculation (right-click or first hit).
- **Shared tier.** All five use the `SENTIENT` tier: harvest level **4**, efficiency **6.0**, attack-damage bonus **2.0**, enchantability **50**, and repair ingredient **Imbued Slate** (`bloodmagic:infusedslate`).
- **Durability.** Each item's constructor passes `.durability(520)`; the tier's own `maxUses` field is 512. Vanilla's `defaultDurability` only fills in a durability when none was set, so **520** is the effective maximum.
- **Attack damage** in the table is the `ATTACK_DAMAGE` modifier the tool writes into NBT; the player's base attack damage of 1 is added on top, so the character screen shows one more (sword 6 + bonus, axe 9 + bonus, pickaxe/shovel 4 + bonus, scythe 5 + bonus). **My inference (vanilla arithmetic).**
- **No Sentient bow or armour in 1.20.1.** The jar ships old bow and armour textures, but 3.3.8-50 registers only these five tools (plus the Iron Throwing Dagger, which reads your will for its soul drops).

> [!info] Sourced
> Registrations: [`BloodMagicItems.java` L235-L239](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L235-L239); display names in the [generated lang file](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/assets/bloodmagic/lang/en_us.json#L482-L491). Recipes: [`sentientsword.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/soulforge/sentientsword.json), [`sentientpickaxe.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/soulforge/sentientpickaxe.json), [`sentientaxe.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/soulforge/sentientaxe.json), [`sentientshovel.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/soulforge/sentientshovel.json), [`sentientscythe.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/soulforge/sentientscythe.json). Tier: [`BMItemTier.java` L11-L13](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BMItemTier.java#L11-L13), Imbued Slate id at [`BloodMagicItems.java` L154](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L154). Constructors: [`ItemSentientSword.java` L71-L75](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L71-L75), [`ItemSentientPickaxe.java` L76-L79](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java#L76-L79), [`ItemSentientAxe.java` L76-L80](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientAxe.java#L76-L80), [`ItemSentientShovel.java` L76-L79](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientShovel.java#L76-L79), [`ItemSentientScythe.java` L84-L88](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L84-L88). Vanilla durability default: [`Item.java` L393-L401](https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/blob/1.20.1/minecraft/src/net/minecraft/world/item/Item.java#L393-L401) (decompiled mirror). The guide calls the tools *"powered by the Wills you carry"* and *"highly enchantable"*: [`sentient_sword.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_sword.json), [`sentient_tools.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_tools.json).

## How a tool attunes to your will

1. **Total what you carry.** `PlayerDemonWillHandler.getTotalDemonWill(type, player)` sums every **Monster Soul** of that type and every **Tartaric Gem**'s stored will of that type across the player's inventories — main and hotbar, armour, off-hand, plus the Curios slots the mod registers. A gem does not need to be held; it only needs to be carried.
2. **Pick one aspect.** The code's rule is **not** "whichever aspect has the largest total" — see the callout below.
3. **Turn the chosen aspect's total into a level.**

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Will of the attuned aspect | **16** | **60** | **200** | **400** | **1,000** | **2,000** | **4,000** |

A level is the highest threshold **met or exceeded** (`>=`). Below 16 is level −1: the tool is **inactive** — base damage only, no aspect rider, no will drain, no mining bonus, no movement-speed bonus. At 0 will the cached aspect is Raw; between 1 and 15 the chosen aspect is recorded but the level stays −1.

> [!warning] Sourced quirk — the code picks the last aspect above Raw, not the largest
> [`PlayerDemonWillHandler.getLargestWillType`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java#L47-L62) sets `max` to the **Raw** total once and never updates it. It then walks the enum in order **Raw → Corrosive → Destructive → Vengeful → Steadfast** and replaces the chosen type whenever that aspect's total is **strictly greater than the Raw total**. The chosen aspect is therefore the **last** aspect in that order whose total exceeds Raw — Raw itself if none does. Confirmed in the installed 3.3.8-50 jar's bytecode.
>
> **My inference (arithmetic on that loop):** 0 Raw + 100 Corrosive + 1 Steadfast → **Steadfast**; 30 Raw + 100 Corrosive + 50 Steadfast → **Steadfast**; 60 Raw + 100 Corrosive + 50 Steadfast → **Corrosive**; 500 Vengeful alone → **Vengeful**. Only the chosen aspect's total sets the level.

The chosen type and the stats it produces are written to the item's NBT under `demonWillType`, `soulSwordDamage`, `soulSwordActiveDrain`, `soulSwordDrop`, `soulSwordStaticDrop`, `soulSwordHealth`, `soulSwordAttackSpeed`, `soulSwordSpeed` and `soulSwordDigSpeed` ([`Constants.java` L100-L108](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/Constants.java#L100-L108)).

### When a tool recalculates

| Trigger | What happens |
|---|---|
| **Right-click (use) with the tool** | Recalculates and rewrites every cached stat. The guide calls this "updating the sword's stats". For the scythe this is also a hoe's use, so right-click air to refresh without tilling. |
| **Left-clicking an entity** | All five call `onLeftClickEntity` before the hit: recalculate, then drain will. |
| **Hitting a mob** | Sword, pickaxe, axe and shovel recalculate in `hurtEnemy`; the scythe recalculates when it starts a swing and when its `hurtEnemy` runs. |
| **Breaking blocks, gaining will, changing gems, opening the inventory** | **No recalculation.** The tool keeps the stats it last cached. |

`hurtEnemy` and the left-click hook also mean a fresh, uncached tool fixes itself on its first attack; a right-click does the same on demand.

**Tooltips are a live preview, not the cache.** The hover tooltip reads the cached attuned type from NBT but computes the level and pool from your *current* will on the client, so it can show a higher level than the item is actually using until you recalculate. Hold **Shift** for the numbers: attunement, `Level N (X will)`, bonus damage, mining speed, and the aspect's rider line.

> [!warning] Quirk — a Raw-attuned tool's tooltip says "Inactive"
> [`SentientTooltipHelper.appendSentientTooltip`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/SentientTooltipHelper.java#L68-L76) prints the level line only when `type != Raw`. A tool attuned to Raw with 1,000 Raw will therefore still displays *"Inactive (gather more will)"* and none of its bonus lines, while its cached stats do have the Raw level's bonus. The tooltip colours are grey/green/gold/red/violet/dark-aqua by type ([`SentientTooltipHelper.java` L21-L39](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/SentientTooltipHelper.java#L21-L39)).

> [!info] Sourced
> Recalculation and NBT writes: [`ItemSentientSword.java` L83-L107](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L83-L107), and the same `recalculatePowers` in the other four classes. Inventory totals and the largest-type loop: [`PlayerDemonWillHandler.java` L27-L62](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java#L27-L62); inventories: [`InventoryHelper.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/helper/InventoryHelper.java) and [`BloodMagicCorePlugin.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicCorePlugin.java). Enum order: [`EnumDemonWillType.java` L9-L15](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/api/compat/EnumDemonWillType.java#L9-L15). Sword right-click and guide text: [`ItemSentientSword.java` L263-L268](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L263-L268), [`sentient_sword.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_sword.json). Tooltip: [`SentientTooltipHelper.java` L41-L112](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/SentientTooltipHelper.java#L41-L112).

The **Sentient Sword** also stores an `activated` NBT flag set when will > 16; in this build it only drives the sword's `active` model property (the lit texture), not any stat ([`ItemSentientSword.java` L98](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L98), [`ClientEvents.java` L232-L239](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/client/ClientEvents.java#L232-L239)).

## What the aspect and level change

### Bonus damage

The `bonus` in each tool's attack-damage formula comes from the level and aspect. The **Sword** uses one set of numbers; the other four tools share a larger set.

**Sentient Sword — bonus damage:**

| Aspect | L1 (16) | L2 (60) | L3 (200) | L4 (400) | L5 (1,000) | L6 (2,000) | L7 (4,000) |
|---|---|---|---|---|---|---|---|
| Raw, Corrosive | +1 | +1.5 | +2 | +2.5 | +3 | +3.5 | +4 |
| Destructive | +1.5 | +2.25 | +3 | +3.75 | +4.5 | +5.25 | +6 |
| Vengeful, Steadfast | +0 | +0.5 | +1 | +1.5 | +2 | +2.25 | +2.5 |

**Pickaxe, Axe, Shovel, Scythe — bonus damage:**

| Aspect | L1 (16) | L2 (60) | L3 (200) | L4 (400) | L5 (1,000) | L6 (2,000) | L7 (4,000) |
|---|---|---|---|---|---|---|---|
| Raw, Corrosive | +1 | +2 | +3 | +3.5 | +4 | +4.5 | +5 |
| Destructive | +2 | +3 | +4 | +5 | +6 | +7 | +8 |
| Vengeful, Steadfast | +0 | +0.5 | +1 | +1.5 | +2 | +2.5 | +3 |

The stored `ATTACK_DAMAGE` modifier is the tool's base **5 / 3 / 8 / 3 / 4** (sword / pickaxe / axe / shovel / scythe) plus this bonus. With the player's base 1, the hit deals:

| Tool | Base hit at inactive / no bonus | Maximum bonus (Destructive, L7) | Maximum hit before enchantments |
|---|---|---|---|
| Sentient Sword | 6 | +6 | 12 |
| Sentient Axe | 9 | +8 | 17 |
| Sentient Scythe | 5 | +8 | 13 |
| Sentient Pickaxe / Shovel | 4 | +8 | 12 |

**My inference (arithmetic on the source constants).**

> [!info] Sourced
> Arrays and base constants: [`ItemSentientSword.java` L49-L56](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L49-L56), [`ItemSentientPickaxe.java` L50-L74](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java#L50-L74), [`ItemSentientAxe.java` L50-L74](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientAxe.java#L50-L74), [`ItemSentientShovel.java` L50-L74](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientShovel.java#L50-L74), [`ItemSentientScythe.java` L56-L80](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L56-L80). Attribute override: [`ItemSentientSword.java` L385-L398](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L385-L398).

### Attack speed

Attack speed is an attribute **modifier** added to Minecraft's base 4.0; actual attacks per second = 4.0 + modifier (e.g. −2.4 = 1.6/s, −3.0 = 1.0/s, −3.3 ≈ 0.7/s). **My inference (vanilla arithmetic).**

**Sentient Sword — attack speed modifier:**

| Aspect | Inactive | L1 | L2 | L3 | L4 | L5 | L6 | L7 |
|---|---|---|---|---|---|---|---|---|
| Raw, Corrosive, Steadfast | −2.4 | −2.4 | −2.4 | −2.4 | −2.4 | −2.4 | −2.4 | −2.4 |
| Vengeful | −2.4 | −2.1 | −2.0 | −1.8 | −1.7 | −1.6 | −1.6 | −1.5 |
| Destructive | −2.4 | −2.6 | −2.7 | −2.8 | −2.9 | −3.0 | −3.0 | −3.0 |

**Pickaxe, Axe, Shovel, Scythe — attack speed modifier:**

| Aspect | Inactive | L1 | L2 | L3 | L4 | L5 | L6 | L7 |
|---|---|---|---|---|---|---|---|---|
| Raw, Corrosive, Steadfast | pickaxe/shovel −2.8; axe/scythe −3.0 | −2.9 | −2.9 | −2.9 | −2.9 | −2.9 | −2.9 | −2.9 |
| Vengeful | same inactive | −3.0 | −2.8 | −2.7 | −2.6 | −2.5 | −2.4 | −2.3 |
| Destructive | same inactive | −3.1 | −3.1 | −3.2 | −3.3 | −3.3 | −3.3 | −3.3 |

Two details from the code: the four non-sword tools get their −2.9 default from `getAttackSpeed` when active, so a Pickaxe/Shovel is slightly *slower* at Raw/Corrosive/Steadfast L1 than when inactive (−2.9 vs −2.8); and the sword's constructor's −2.6 is never used because `getAttributeModifiers` is overridden.

### Aspect effects

| Aspect | Damage | Attack speed | On hit / on kill / while held |
|---|---|---|---|
| **Raw** | Mid (sword +1…+4; others +1…+5) | neutral | Nothing extra. |
| **Corrosive** | Same as Raw | neutral | **Wither on hit**: 1.25 s at L1, 2.5 s L2, 3 s L3, 4 s L4, 5 s L5, 6 s L6, 7.5 s L7; **Wither I** at L1–L3, **Wither II** at L4–L7. |
| **Destructive** | Highest (sword +1.5…+6; others +2…+8) | Slowest | Nothing extra. |
| **Vengeful** | Lowest (ties Steadfast) | Fastest | **+movement speed** while held in the main hand: +0.05 at L1 rising by 0.05 to +0.4 at L7. |
| **Steadfast** | Same as Vengeful | neutral | **On kill**: grants Absorption for 10 s at L1 rising by 5 s to 40 s at L7, and adds **5% of the victim's max health** to your absorption amount, capped at **10 absorption points** (5 hearts). |

- The movement-speed bonus is an `ADDITION` modifier on `MOVEMENT_SPEED` attached only when the tool is in the **main hand**; the off hand gives nothing.
- The code carries a `MAX_HEALTH` modifier and a `healthBonus` array, but the array is all zeros: **Steadfast never adds max health** in this build.
- The Wither arrays are named `poisonTime`/`poisonLevel` in the code, but the effect is `MobEffects.WITHER`.
- The Steadfast absorption uses `attacker.setAbsorptionAmount(min(current + 5% max health, 10))`; the Absorption effect itself is only the timer (amplifier 127).

> [!info] Sourced
> Arrays, switches and the effect method: [`ItemSentientSword.java` L58-L69](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L58-L69), [L125-L205](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L125-L205). The same arrays and `applyEffectToEntity` appear in [`ItemSentientPickaxe.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java), [`ItemSentientAxe.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientAxe.java), [`ItemSentientShovel.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientShovel.java) and [`ItemSentientScythe.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java). Tooltip rider strings: [`en_us.json` L874-L882](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/assets/bloodmagic/lang/en_us.json#L874-L882).

### Will drained per entity hit

Every left-click on an entity drains will from your inventory for the tool's cached aspect:

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Will drained per hit | **0.05** | **0.1** | **0.2** | **0.4** | **0.75** | **1** | **1.25** |

- Inactive (level −1): **0** drain.
- Breaking blocks, tilling and misses drain **nothing** — the drain lives only in `onLeftClickEntity`.
- The drain comes out of your Monster Souls and Tartaric Gems of that aspect; a Monster Soul drained to zero is removed.
- If the drain would exceed the total of the cached aspect, the code skips the drain and returns `false` from the hook (the attack still goes ahead). At an active bracket the total is at least 16 and the drain at most 1.25, so in practice an active tool can always pay. **My inference.**

> [!info] Sourced
> `soulDrainPerSwing` arrays in all five classes; the drain block: [`ItemSentientSword.java` L315-L336](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L315-L336); spending: [`PlayerDemonWillHandler.consumeDemonWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java#L96-L120).

### Mining speed

The **Pickaxe, Axe, Shovel and Scythe** add a cached bonus to their destroy speed:

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Added mining speed | **+1** | **+1.5** | **+2** | **+3** | **+4** | **+5** | **+6** |

- The bonus is the same for **every aspect** — `getDigSpeed` falls through to the default array.
- It is added only when the superclass destroy speed is above 1, i.e. on blocks the tool is effective against: pickaxe → `mineable/pickaxe` blocks, axe → `mineable/axe`, shovel → `mineable/shovel`, scythe → `mineable/hoe`.
- Base tier efficiency is 6.0, so an effective block is broken at **7.0…12.0** depending on level (vs netherite's 9.0). Inactive adds 0. **My inference on the 6 + bonus arithmetic.**
- The bonus is cached NBT; it only updates on recalculation. Mining itself never recalculates, so right-click once after your will changes.
- The Sword has no mining-speed bonus and never writes `soulSwordDigSpeed`.

> [!info] Sourced
> [`ItemSentientPickaxe.java` L87-L98](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java#L87-L98) and [L178-L187](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java#L178-L187), repeated in the Axe, Shovel and Scythe classes. `getDestroySpeed` override in each; `Scythe` extends `HoeItem`, which in 1.20.1 extends `DiggerItem` with `BlockTags.MINEABLE_WITH_HOE` ([`HoeItem.java`](https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/blob/1.20.1/minecraft/src/net/minecraft/world/item/HoeItem.java)).

### Soul drops from kills

Any of the five tools, held in the main hand when a mob dies, generates Monster Souls of the tool's cached aspect. This is not sword-only: all five implement `IDemonWillWeapon`.

- **Which victims:** hostile mobs (`Enemy`) — or any mob when the difficulty is Peaceful; slimes get a **×0.67** modifier.
- **Will per soul:**
  `willModifier × (soulDrop[level] × rand(0..1) + staticDrop[level]) × victim max health / 20`

| Level | inactive | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| `soulDrop` (random part) | 0 | 2 | 4 | 7 | 10 | 13 | 15 | 18 |
| `staticDrop` (fixed part) | 1 | 1 | 1 | 2 | 3 | 3 | 4 | 4 |

- **How many souls:** one stack is always rolled; then each level of Looting rolls one more with a **40%** chance.
- **Where they go:** the drop handler feeds each soul straight into a Tartaric Gem in your inventory (`PlayerDemonWillHandler.addDemonWill(player, willStack)`); only what does not fit drops as a Monster Soul item entity on the ground.
- An inactive tool still drops the base `1 × maxHealth / 20` per kill.

> [!info] Sourced
> Drop method: [`ItemSentientSword.java` L338-L382](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L338-L382), repeated in the other four. Handler: [`WillHandler.java` L85-L130](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/handler/event/WillHandler.java#L85-L130). Gem filling: [`PlayerDemonWillHandler.java` L130-L148](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java#L130-L148).

## The tools one by one

### Sentient Sword

- Attack-damage modifier **5 + bonus** (total 6 + bonus); attack speed **−2.4** for Raw/Corrosive/Steadfast, Vengeful up to **−1.5**, Destructive down to **−3.0**.
- The guide's flagship will collector: kills drop Monster Souls of the attuned aspect; the guide says it is far better than Soul Snares at it.
- **Activated texture:** recalculation sets `activated = will > 16`; this only selects the `bloodmagic:active` model variant. At exactly 16 will the level is 1 but the flag stays false.
- **Wear:** 1 durability per entity hit (vanilla `SwordItem.hurtEnemy`); 2 per block broken when the block has non-zero hardness (vanilla `SwordItem.mineBlock`).
- **Use:** right-click in air recalculates; the guide: *"you can update the sword's stats by pressing [use] when you have it equipped"*.

### Sentient Pickaxe

- Attack-damage modifier **3 + bonus**; attack speed −2.8 inactive, −2.9 active default.
- Inherits `PickaxeItem`/`DiggerItem`: harvest level **4** (netherite-tier) regardless of will, efficiency 6.0 + cached **+1…+6** mining bonus on pickaxe blocks.
- The guide: with no will it is only slightly better than an iron pickaxe; with a full enough Tartaric Gem it is foreseen to surpass netherite.
- **Wear:** 2 durability per entity hit (vanilla `DiggerItem.hurtEnemy`); 1 per block broken (`DiggerItem.mineBlock`).

### Sentient Axe

- Attack-damage modifier **8 + bonus** — the highest base attack of the five (total 9 + bonus); attack speed −3.0 inactive, −2.9 active default, Destructive down to −3.3.
- Its `hurtEnemy` is its own method: it always calls `hurtAndBreak(1)` and returns true, rather than calling the superclass; so an axe costs **1 durability per entity hit** (not DiggerItem's 2) and still recalcs and applies the aspect rider.
- Mining bonus on axe-mineable blocks; 1 durability per block broken.

### Sentient Shovel

- Attack-damage modifier **3 + bonus**; attack speed −2.8 inactive, −2.9 active default.
- Mining bonus on shovel-mineable blocks; harvest level 4; efficiency 6.0 + bonus.
- **Wear:** 2 durability per entity hit (`DiggerItem.hurtEnemy`); 1 per block broken.

### Sentient Scythe

The Scythe is a hybrid hoe and crowd-control weapon.

- **As a hoe:** extends `HoeItem` (a `DiggerItem` bound to `mineable/hoe`). Right-click tills soil like a hoe and costs 1 durability; it breaks hoe-mineable blocks at tier speed plus the cached mining bonus.
- **Base weapon:** attack-damage modifier **4 + bonus**; attack speed −3.0 inactive, −2.9 active default, Vengeful up to −2.3, Destructive down to −3.3.
- **Sweep on every swing.** `onEntitySwing` recalculates, then damages every attackable entity in a **4×4×4 box centred 2 blocks ahead of the player's eyes** (`eye position + look × 2`, ±2 on each axis), excluding the player. There is no team, pet or ally filter.
  - Damage uses the vanilla attack formula with the swing's attack-strength scale `s`: `attackDamage × (0.2 + 0.8 × s²) × s`, plus the enchantment damage bonus × `s`, with critical, fire-aspect and knockback handling copied from vanilla. It resets the attack-strength ticker, does sweep particles/sound, and applies the aspect rider to every living target hit.
  - If the box contains at least one target, the swing costs **2 durability** (`durabilityFromMob = 2`). The direct-hit path in `hurtEnemy` also costs 2 and triggers a secondary sweep around the struck entity when the player is not already inside a sweep (guarded by `hitMap`).
  - The tooltip shows **`AoE radius: 2`**.
- **Enchant Sharpness:** `canApplyAtEnchantingTable` explicitly allows `Sharpness` on top of the hoe's own enchantment category. The pack's Universal Enchants config also lists `bloodmagic:soulscythe` under Sharpness.
- The guide: slow and not as powerful per hit as the other weapons, but its great swings deal full damage to all enemies in range — an excellent crowd-control choice; *"it still functions as a hoe"*.

> [!info] Sourced
> [`ItemSentientScythe.java` L54-L100](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L54-L100), [L222-L252](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L222-L252) (swing), [L254-L513](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L254-L513) (area attack and damage formula), [L539-L579](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L539-L579) (`hurtEnemy`), [L633-L656](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L633-L656) (tooltip). Guide: [`sentient_tools.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_tools.json).

## Maintaining a Sentient tool

### Repairing in an anvil

The guide says every Sentient tool can be repaired with **Crystallized Will** — a Demon Will crystal — in an Anvil. The code accepts two materials:

| Repair item | Item ID / tag | Notes |
|---|---|---|
| **Any Demon Will crystal** | `#bloodmagic:crystals/demon` — `bloodmagic:defaultcrystal`, `corrosivecrystal`, `destructivecrystal`, `vengefulcrystal`, `steadfastcrystal` | All five aspects qualify equally; the crystal is consumed as a material. Crystal **clusters/blocks** are not in the tag. |
| **Imbued Slate** | `bloodmagic:infusedslate` | Accepted through `super.isValidRepairItem` because it is the `SENTIENT` tier's repair ingredient; the guide does not mention it. |

- **Vanilla material repair:** each material restores **25% of max durability** (`min(damage, maxDurability / 4)`), consuming at most as many materials as needed. On a 520-durability tool that is **130 durability per crystal or slate**, and **4 crystals/slates** to repair from 0 to full. **My inference (520 × 25%).**
- **Cost:** the anvil's usual material-repair cost — one level per material used plus the item's accumulated prior-work penalty (which doubles and adds 1 after each anvil use: 0 → 1 → 3 → 7 …), and the result is refused at 40 levels in survival. **My inference from vanilla `AnvilMenu`; the number of crystals used is the only mod-specific part.**
- **Combining two worn copies** of the same tool in the anvil works by the vanilla rule: remaining durability of both plus **12% of max durability** (and merged enchantments), at a cost of 2 levels on top of the prior-work penalties.
- **Tartaric Gems do not repair Sentient tools.** `isValidRepairItem` checks only the crystal tag and the tier's Imbued Slate; a gem in the anvil's second slot is rejected even though it holds will.

> [!info] Sourced
> Repair hooks: [`ItemSentientSword.java` L77-L81](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java#L77-L81) (identical in the other four). Crystal tag: [`crystals/demon.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/tags/items/crystals/demon.json). Tier repair ingredient: [`BMItemTier.java` L11-L13](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BMItemTier.java#L11-L13). Guide: [`sentient_sword.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_sword.json) and [`sentient_tools.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_tools.json). Vanilla 25% material repair and combine rule: [`AnvilMenu.java` L129-L166](https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/blob/1.20.1/minecraft/src/net/minecraft/world/inventory/AnvilMenu.java#L129-L166); repair-cost growth: [L278-L280](https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/blob/1.20.1/minecraft/src/net/minecraft/world/inventory/AnvilMenu.java#L278-L280).

### Wear rates

| Tool | Per entity hit / sweep | Per block broken |
|---|---|---|
| **Sentient Sword** | 1 (vanilla `SwordItem.hurtEnemy`) | 2 (vanilla `SwordItem.mineBlock`, if hardness ≠ 0) |
| **Sentient Pickaxe** | 2 (vanilla `DiggerItem.hurtEnemy`) | 1 (vanilla `DiggerItem.mineBlock`) |
| **Sentient Axe** | 1 (own `hurtEnemy`: `hurtAndBreak(1)`) | 1 (vanilla `DiggerItem.mineBlock`) |
| **Sentient Shovel** | 2 (vanilla `DiggerItem.hurtEnemy`) | 1 |
| **Sentient Scythe** | 2 per direct hit (`durabilityFromMob = 2`); 2 per swing that finds a target in its sweep box | 1 as a `DiggerItem`; 1 per tilled block (`HoeItem.useOn`) |

> [!info] Sourced
> Vanilla costs: [`SwordItem.java` L53-L65](https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/blob/1.20.1/minecraft/src/net/minecraft/world/item/SwordItem.java#L53-L65), [`DiggerItem.java` L44-L56](https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/blob/1.20.1/minecraft/src/net/minecraft/world/item/DiggerItem.java#L44-L56), [`HoeItem.java` L45-L64](https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/blob/1.20.1/minecraft/src/net/minecraft/world/item/HoeItem.java#L45-L64). Axe: [`ItemSentientAxe.java` L214-L243](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientAxe.java#L214-L243). Scythe: [`ItemSentientScythe.java` L81](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L81), [L240-L246](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L240-L246), [L567-L569](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L567-L569).

### Keeping the powers current

- **Right-click in air** after any change to your will, or after switching gems/aspect. This is the only way to refresh the cached damage, attack speed, mining speed and drain without hitting something.
- **Hits refresh automatically**: every left-click on an entity recalculates before the hit; `hurtEnemy` recalculates after it.
- **Mining does not refresh**: a pickaxe/axe/shovel/scythe keeps its cached mining bonus while you break blocks. Re-right-click after picking up souls or after draining will below a bracket.
- **Keep the gem in any inventory slot** — main, hotbar, armour, off-hand, or Curios. The tool scans all of them; it does not have to be the held item.
- **Refuelling:** kills with any of the five tools put new Monster Souls straight into your gems (up to their capacity), and overflow drops on the ground. How much a kill gives and which aspect is in the tables above.
- **Dropping below a bracket:** after recalculation the tool drops to the lower level; below 16 will it is inactive. It still works as a plain tool (tier 4, efficiency 6.0, 520 durability, base damage) and will pick its level back up after you refill and recalculate.

### Enchanting

- All five have **enchantability 50** from the `SENTIENT` tier — the guide calls them *"highly enchantable"*.
- Nothing in the five classes blocks the standard damageable-item enchantments, so **Unbreaking** and **Mending** apply as usual on top of their normal tool enchants. **My inference (standard vanilla enchantment categories; the classes carry no override except the Scythe's Sharpness line).**
- The **Sentient Scythe** explicitly permits **Sharpness** at an enchanting table (`canApplyAtEnchantingTable` returns true for `SHARPNESS` or the hoe's own category). In this pack `config/universalenchants/minecraft/sharpness.json` also lists `bloodmagic:soulscythe` in the Sharpness item list, so the pack's Universal Enchants system allows Sharpness on it as well.
- The Scythe's sweep uses `EnchantmentHelper.getDamageBonus` (so Sharpness applies to the swept targets), fire aspect and knockback in its damage loop; Unbreaking/Mending apply to its durability like any item.

> [!info] Sourced
> Tier enchantability and repair: [`BMItemTier.java` L11-L13](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BMItemTier.java#L11-L13). Scythe override: [`ItemSentientScythe.java` L96-L100](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java#L96-L100). Pack file: `config/universalenchants/minecraft/sharpness.json` in the 0.0.53.3 instance. Guide: [`sentient_tools.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_tools.json).

### Pitfalls

- **The attunement rule is not "largest".** A sliver of Steadfast above Raw steals attunement from a much larger Corrosive store (see the attunement callout).
- **A Raw-attuned tool's tooltip says "Inactive"** even when Raw will is above a bracket and the Raw bonus is active in the item's stats.
- **The tooltip and the real stats can disagree** until you right-click: the tooltip is live, the item reads cached NBT.
- **A fresh tool has no cached attack damage until its first hit or right-click.** Its attribute modifier starts at 0.
- **Do not use a scythe right-click on dirt to refresh** — it will hoe the dirt. Right-click air.
- **The scythe's sweep hits every attackable entity in its 4×4×4 box** except you; it has no team or pet filter.
- **Pickaxe and shovel are slower at Raw/Corrosive/Steadfast L1 active (−2.9) than inactive (−2.8).** This is the code's default branch, not a typo in the table.
- **Steadfast's `healthBonus` array is all zeros.** No max-health bonus exists in 3.3.8-50 despite the `MAX_HEALTH` attribute modifier path.
- **Crystals are consumed on repair; they do not recharge the tool.** Will only ever comes from your inventory totals at recalculation.
- **Imbued Slate repairs too**, so a crystal shortage is not a dead end; Tartaric Gems are not repair items.

## Pack notes (Project Infinity 0.1, 0.0.53.3)

- **The mod jar in the pack is Blood Magic 3.3.8-50** (`BloodMagic-1.18-1.20.1-3.3.8-50.jar`), the same build as the 1.20.1 branch source. Its recipes, crystal tag, lang entries and guide entries match the source links above.
- **No pack override touches the Sentient tools.** The five Soul Forge recipes are the mod's own, unchanged by KubeJS, and `config/bloodmagic-common.toml` has no Sentient-tool settings. (The pack's 43 Blood Magic recipe changes are elsewhere — see [[Blood Magic]].)
- **Endgame uses.** The pack's Extended Crafting **Infinity Sword, Pickaxe, Axe and Shovel** recipes each take the matching Sentient tool as one of their ingredients (`kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/infinity_{sword,pickaxe,axe,shovel}.js`), so the Sentient tool is consumed by those crafts. The Scythe is not an ingredient in them.
- **Sharpness on the Scythe.** `config/universalenchants/minecraft/sharpness.json` lists `bloodmagic:soulscythe`, alongside the mod's own enchanting-table allowance.
- **Quest.** The Blood Magic quest chapter has a task for a Sentient Sword (`config/ftbquests/quests/chapters/blood_magic.snbt`).

> [!info] Sourced
> Local PrismLauncher instance **Project Infinity 0.1-0.0.53.3** (folder name `Project Infinity 0.1-0.0.52.1`), checked 19 Dec 2026: `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` (recipes, `data/bloodmagic/tags/items/crystals/demon.json`, lang, guide pages and class bytecode extracted), `config/bloodmagic-common.toml`, `config/universalenchants/minecraft/sharpness.json`, `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/infinity_{sword,pickaxe,axe,shovel}.js`, `config/ftbquests/quests/chapters/blood_magic.snbt`. No KubeJS file in the instance mentions `soulsword`, `soulpickaxe`, `soulaxe`, `soulshovel` or `soulscythe` except those endgame recipes.

## Sources

| Source | Supports |
|---|---|
| [Guide: Sentient Sword](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_sword.json) | Powered by carried will, right-click to update, repair with Crystallized Will, soul collection |
| [Guide: Sentient Tools](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/demonic_items/sentient_tools.json) | Tool descriptions, repair with Crystallized Will, highly enchantable, Scythe's swing and hoe |
| [Guide: Crystallized Will](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/will_manipulation/crystallized_will.json) | What Crystallized Will is (links to crystals) |
| [`ItemSentientSword.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientSword.java) | Sword arrays, recalc, drain, drops, repair hook, activated flag |
| [`ItemSentientPickaxe.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientPickaxe.java) · [`ItemSentientAxe.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientAxe.java) · [`ItemSentientShovel.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientShovel.java) · [`ItemSentientScythe.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/ItemSentientScythe.java) | Non-sword arrays, dig speed, Scythe's sweep and Sharpness, wear methods |
| [`PlayerDemonWillHandler.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/will/PlayerDemonWillHandler.java) | Inventory totals, the `getLargestWillType` loop, consume and add |
| [`WillHandler.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/handler/event/WillHandler.java) | Soul drops on kill, auto-filling gems |
| [`SentientTooltipHelper.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/soul/SentientTooltipHelper.java) | Tooltip lines, colours, Raw "Inactive" quirk |
| [`BMItemTier.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BMItemTier.java) | SENTIENT tier stats, Imbued Slate repair ingredient |
| [`BloodMagicItems.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java) | Item registrations and ids |
| [`crystals/demon.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/tags/items/crystals/demon.json) · [`en_us.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/assets/bloodmagic/lang/en_us.json) | Repair tag; display names and tooltip strings |
| Soul Forge recipes: [`sentientsword.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/soulforge/sentientsword.json) and four siblings | Inputs, 0 drain, output NBT |
| [Minecraft 1.20.1 decompiled source (Mojang mappings), external mirror](https://github.com/MCFireworkDev/MinecraftDeobfuscated-Mojang/tree/1.20.1) | Vanilla anvil repair (25% per item, combine +12%), `defaultDurability`, `SwordItem`/`DiggerItem`/`HoeItem` durability costs |
| Pack instance 0.0.53.3 (local) | Jar 3.3.8-50 confirms the source; no Sentient overrides; Universal Enchants Sharpness; endgame recipes; quest |

## Related

- [[Tartaric gems]] — storing Demon Will, the four gem sizes, one aspect per gem, and the attunement section this page expands
- [[Demon Will crystals]] — making the crystals that repair these tools
- [[Blood Magic]] — the mod's systems
- [[Ritual will upgrades]] — what each aspect does to rituals
- [[Home]]

Back to [[Blood Magic]] · [[Home]].
