---
type: reference
title: Divination sigil
summary: "Divination Sigil readout: costs no LP, no durability; what it prints aimed at air, a Blood Altar or Incense Altar."
keywords:
  - divination sigil
  - readout
  - seer's sigil
  - soul network
  - lp
  - altar
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - sigils
---

# Divination sigil

> [!abstract] In one line
> Divination Sigil readout: costs no LP, no durability; what it prints aimed at air, a Blood Altar or Incense Altar.

The **Divination Sigil** is Blood Magic's readout tool: point it at nothing and it tells you the LP in your **Soul Network**; point it at a **Blood Altar** or **Incense Altar** and it reads that block instead. It costs **no LP**, has **no durability**, and is never consumed by use.

```
right-click with it
        │
        ├─ aiming at air / a plain block ──▶ Current Essence: N LP      (the Soul Network)
        ├─ aiming at a Blood Altar ────────▶ tier + the ALTAR's LP + capacity
        └─ aiming at an Incense Altar ─────▶ tranquility + sacrifice bonus
```

## On this page

- [[#Making one]]
- [[#What it reads]]
- [[#If nothing appears]]
- [[#The HUD panel]]
- [[#The Seer's Sigil]]
- [[#Other things it does]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## Making one

An **Alchemy Array** with **Redstone Dust** as the base and a **Blank Slate** as the catalyst — see [[Alchemy arrays]]. The array takes 10 seconds, drops the sigil, and is used up.

**Bind it first.** The first right-click with it in the air both binds it to you and performs the read — the binding event runs before the sigil's own use. From then on it is your sigil, and any player holding it reads *your* network.

> [!info] Sourced
> Recipe: [`array/divinationsigil.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/array/divinationsigil.json). The item is `ItemSigilDivination` with `lpUsed = 0` — the class never syphons LP. Binding is the same `RightClickItem` event as every other bindable.

## What it reads

| Aim at | Chat output |
|---|---|
| **Air, or any block that is not an altar** | `Current Essence: N LP.` — the **Soul Network** of the sigil's owner |
| **Blood Altar** | `Current Tier: <roman>.`, `Current Essence: N LP.`, `Current Capacity: N LP.` — here "Essence" is the **altar's** stored LP, not the network |
| **Incense Altar** | `Current Tranquility: N.`, `Current Bonus: +N%.` |

If the sigil is bound to **another player**, the network readout starts with `Peering into the soul of <name>.` — you are reading their network, not yours.

**The main gotcha:** aiming at a Blood Altar reads the altar's **Life Essence reserve**, not your **LP network**. For the network figure, aim at the sky, the ground, or any plain block. The two stores are compared on [[Blood Magic#The LP network and the Life Essence reserve]].

## If nothing appears

| Check | Fix |
|---|---|
| **Are you sneaking?** | Let go of sneak. Sneak + right-click deliberately opens the HUD editor and suppresses the readout |
| **Is the sigil bound?** | Hover it: the tooltip should say `Current owner: <you>.` If there is no owner line, right-click air again — the first click may only bind it |
| **Is it in your main hand?** | A sigil parked in a hotbar slot or a Curios slot is not used by a right-click. Offhand can be skipped if the main-hand item takes the click |
| **Are you aiming at the sky?** | Aiming at a Blood Altar gives altar stats; aiming at an interactive block can do nothing at all. Look at empty air |
| **Are you holding a Sigil of Holding?** | Its active slot must contain the Divination Sigil, or it has nothing to read with |
| **Are you watching chat?** | The readout is a **chat** line, not the action bar and not the HUD panel |
| **Still nothing?** | Test in single-player. A server-side mod or plugin that cancels the right-click also cancels the binding |

The HUD panel has its own rule: the sigil must be in the main hand, off hand or a Curios slot, **and** you must be looking at a Blood Altar. It never shows the network balance.

## The HUD panel

While you **hold** the sigil (main hand, off hand, or a Curios slot if one is installed) and look at a Blood Altar, a small panel appears at the top left:

| Sigil | Panel |
|---|---|
| **Divination Sigil** | 2 lines: altar tier, stored / capacity |
| **Seer's Sigil** | 5 lines: tier, stored / capacity, crafting progress, LP per tick, Charging Rune storage |
| Either, looking at an **Incense Altar** | 2 lines: tranquility and sacrifice bonus |

Carrying both sigils shows **only the Seer's 5-line panel** — the simple one is suppressed. The panel is client-side and requires the sigil in an *active* slot: a sigil sitting in a hotbar slot you are not holding does not count.

**Sneak + right-click** with a sigil opens the HUD editor. Drag the elements, save, or press "Default" to reset. The Divination Sigil's panel is the lavender element in that editor; the Seer's is the purple one.

> [!info] Sourced
> Chat lines: [`ItemSigilDivination.use`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilDivination.java) (air → network; altar → altar fields; incense altar → tranquility). HUD: [`Elements.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/client/hud/Elements.java) defines the 2-line `blood_altar` panel and the 5-line `blood_altar_adv` panel; `ElementDivinedInformation.shouldRender` decides which shows. The active slots are `InventoryHelper.getActiveInventories` — Curios plus the two hands, not the whole hotbar.

## The Seer's Sigil

The **Seer's Sigil** is the upgraded version. It has the same network readout and the same zero LP cost; the difference is the 5-line HUD panel above. Its chat output when aimed at an altar is the **same three lines** as the Divination Sigil — the extra detail is on the HUD only.

To make it:

1. **Sight Reagent** in the Alchemy Table: glowstone dust + 2 glass + **1 Divination Sigil**, 500 LP, 200 ticks, Weak Blood Orb. This **consumes the Divination Sigil**.
2. **Alchemy Array**: **Sight Reagent** as the base, **Reinforced Slate** as the catalyst.

Make two Divination Sigils if you want to keep one while upgrading.

> [!info] Sourced
> [`alchemytable/reagent_sight.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/reagent_sight.json) and [`array/seersigil.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/array/seersigil.json).

## Other things it does

- **Works from a Sigil of Holding.** If the held item is a Holding sigil and the Divination Sigil is in its active slot, the readout works; the HUD also finds it there.
- **Reads the owner's network, not the user's.** A borrowed sigil reads (and later spends) the owner's network.
- **No LP, no durability.** It is a permanent tool; the only cost is the array that makes it.

## Pitfalls

- **The altar readout is not the network.** "Current Essence" on an altar is the altar's LP.
- **You must hold it for the HUD panel.** Hotbar storage is not enough; main hand, off hand or a Curio slot are.
- **The Seer's extra detail is HUD-only.** Its chat is identical to the Divination Sigil's.
- **The Sight Reagent eats your Divination Sigil.** Make a spare first.
- **A borrowed sigil reads its owner's network**, not the holder's. The chat says whose.

## Sources

| Source | Supports |
|---|---|
| [Guide: Divination Sigil](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_array/sigil/divination.json) | Uses, HUD, editor |
| [Guide: Seer's Sigil](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_array/sigil/seer.json) | The 5-line panel, upgrade recipe |
| [`ItemSigilDivination.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilDivination.java) | Chat readouts, altar branches, HUD editor |
| [`Elements.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/client/hud/Elements.java) · [`ElementDivinedInformation.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/client/hud/element/ElementDivinedInformation.java) | Which panel shows, and in which slots |
| [`InventoryHelper.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/helper/InventoryHelper.java) | Active slots = Curios + both hands |
| [`array/divinationsigil.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/array/divinationsigil.json) · [`alchemytable/reagent_sight.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/reagent_sight.json) · [`array/seersigil.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/array/seersigil.json) | Recipes |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` holds `data/bloodmagic/recipes/array/divinationsigil.json`, `ItemSigilDivination.class` and the guide entries `alchemy_array/sigil/{divination,seer}.json`; no `kubejs` file in the instance mentions `divinationsigil` or `seersigil`.

## Related

- [[Soul network]] — the pool it reads
- [[Alchemy arrays]] — how the sigil is made
- [[Blood Magic]] — the mod's systems

Back to [[Blood Magic]] · [[Home]].
