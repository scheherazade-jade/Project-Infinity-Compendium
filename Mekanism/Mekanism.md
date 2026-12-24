---
type: mod
title: Mekanism
summary: "Mekanism overview: the Electric Pump and the pack's infinite-water setup."
keywords:
  - mekanism
  - electric pump
  - water
  - infinite water
  - fe
mod: Mekanism
mod_version: 10.4.16
mod_id: mekanism
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/mekanism
---

# Mekanism

> [!abstract] In one line
> Mekanism overview: the Electric Pump and the pack's infinite-water setup.

Mekanism is the pack's large tech mod: ore processing, energy, gases and machines. This page starts with the one machine the rest of the vault needs — the **Electric Pump** — and grows as other systems are written up.

## Electric Pump

The **Electric Pump** (`mekanism:electric_pump`) pulls fluid source blocks into its internal tank and pushes the fluid out of its **top** face. In this pack it is also the simplest infinite-water source for the [[Mechanical Apothecary]].

| Fact | Value |
|---|---|
| Block id | `mekanism:electric_pump` |
| Internal tank | **10,000 mB**, output on the **top** face |
| Energy | **100 FE/t** at base; **40,000 FE** buffer |
| Range | **80 blocks** (`maxPumpRange`) |
| Pump rate | **1,000 mB per 19 ticks** at base (≈1,050 mB/s), faster with Speed Upgrades |
| Output rate | **256 mB/t** upward, multiplied by Speed Upgrades |
| Filter Upgrade | 10 mB Heavy Water per water block instead of water |
| Water here | **The source block is not removed** — one block is infinite |

### Water in this pack

`config/Mekanism/general.toml` sets `pumpWaterSources = false`. The comment is explicit: *"If enabled makes Water and Heavy Water blocks be removed from the world on pump."* False therefore means the pump **leaves the source block in place** while still adding a bucket of water to its tank per operation.

The code path is the same: when the source is water and the flag is false, `suck(...)` skips the block pickup but still calls `suck(fluidStack, pos, addRecurring)`, which inserts **1,000 mB** into `fluidTank`. The tank then emits upward.

> [!warning] Correction — 2026-12-12
> A claim that the Electric Pump "requires air and has no water storage" does not match this build. `TileEntityElectricPump` has a **10,000 mB** tank — `BasicFluidTank.output(10_000, listener)` — and no air check anywhere in the class; it needs a fluid source block and FE. The 10,000 mB tank is enough for ten apothecary crafts, and the pump refills it continuously. If a tooltip or guide says otherwise, it is describing a different block or version.

### Using it for water

1. Put a **water source block** below or near the pump — it checks the block below first, then works outward within 80 blocks.
2. Give it **100 FE/t**. Any Mekanism cable or other FE source works; the internal buffer is 40,000 FE.
3. Take the water from the **top** face: put the [[Mechanical Apothecary]] directly above the pump, or place a pipe or tank above it. It does not output from its sides.
4. Speed Upgrades raise both the pump rate and the 256 mB/t output. The apothecary's draw is 1,000 mB/s; one base pump just about meets it.

### What it is not

- **Not air-powered.** There is no air requirement in the code; it needs a fluid source and energy. The **top face** must be open or connected to a fluid handler — a solid block above just makes the pump hold the water in its tank.
- **Not input storage.** The 10,000 mB tank is **output-only**: the pump fills it from the world and pipes can pull from it, but they cannot push water in. It is a buffer, not a tank you fill.
- **Not a water consumer.** With `pumpWaterSources = false` the source block survives, so a pool will not drain.

## Sources

| Source | Supports |
|---|---|
| [`TileEntityElectricPump.java`](https://github.com/mekanism/Mekanism/blob/1.20.x/src/main/java/mekanism/common/tile/machine/TileEntityElectricPump.java) | 10,000 mB tank, `BASE_TICKS_REQUIRED = 19`, 1,000 mB per operation, 256 mB/t upward emission, the water branch that skips block pickup when `pumpWaterSources` is false |
| [`MekanismBlockTypes.java`](https://github.com/mekanism/Mekanism/blob/1.20.x/src/main/java/mekanism/common/registries/MekanismBlockTypes.java) | The pump's energy config (`MekanismConfig.usage.electricPump` / `storage.electricPump`) |
| [ForgeBase — Mekanism guide](https://forgebase.johnhalls.com/projectinfinity/mods/mekanism) | Pack ships 10.4.16; 80-block range; *"Water and Heavy Water source blocks are not removed when pumped"*; 10 mB Heavy Water per block with a Filter Upgrade |
| [0.0.53.2 pack zip](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | `config/Mekanism/general.toml` (`pumpWaterSources = false`, `maxPumpRange = 80`, `pumpHeavyWaterAmount = 10`), `machine-usage.toml` (100 FE/t), `machine-storage.toml` (40,000 FE) |
| Local 0.0.53.3 game instance (checked 2026-12-23) | `config/Mekanism/general.toml` lines 149/151/154 (same three values), `machine-usage.toml` (`electricPump = "100"`), `machine-storage.toml` (`electricPump = "40000"`); `mods/Mekanism-1.20.1-10.4.16.80.jar` `TileEntityElectricPump` (`BASE_TICKS_REQUIRED = 19`) |

## Related

- [[Mechanical Apothecary]] — the machine this water is for
- [[Tips]] — the short version
- [[Home]]
