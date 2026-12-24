---
type: mod
title: Applied Energistics
summary: "Applied Energistics 2 in Project Infinity: networks, channels, subnets, pattern providers and the Extended Pattern Provider, with links to the guides."
keywords:
  - applied energistics
  - applied energistics 2
  - ae2
  - me network
  - channels
  - subnet
  - subnetwork
  - pattern provider
  - extended pattern provider
  - extendedae
  - quartz fiber
  - storage bus
  - interface
  - autocrafting
mod: Applied Energistics 2
mod_version: 15.4.12
mod_id: ae2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/ae2
  - automation
  - guide
---

# Applied Energistics

> [!abstract] In one line
> Applied Energistics 2 in Project Infinity: networks, channels, subnets, pattern providers and the Extended Pattern Provider, with links to the guides.

Project Infinity 0.1 ships **Applied Energistics 2 (AE2) 15.4.12** (mod id `ae2`). This page is the hub for the AE2 notes in the vault: the network rules that matter when building automation, the [[Subnets|subnet guide]], the [[Extended Pattern Provider]] guide, and the [[Potion Brewer]] build that uses both.

## On this page

- [[#At a glance]]
- [[#How an ME network fits together]]
- [[#Channels]]
- [[#Subnets]]
- [[#Pattern providers and the Extended Pattern Provider]]
- [[#A programmable potion brewer]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | Applied Energistics 2 **15.4.12**, mod id `ae2` (`appliedenergistics2-forge-15.4.12.jar`) |
| Pack channel mode | **`default`** — `config/ae2/common.json` sets `"channels": "default"` (standard capacities below) |
| Cable channels | **8** per normal cable (glass, covered, smart); **32** per dense cable; an ME P2P Tunnel and a Quantum Network Bridge also carry 32 |
| Ad-hoc network (no controller) | up to **8** channel-using devices; above that the channel-using devices shut down until a controller is added or devices are removed |
| Cable colour | stops cables connecting to each other; **not** a subnet and nothing to do with channels |
| Power | the ME network needs AE power; a subnet can be powered over a quartz fiber without joining the two networks |
| Extended pattern provider | from **ExtendedAE 1.20-1.4.22-forge** (mod id `expatternprovider`), not from AE2 itself — see [[Extended Pattern Provider]] |

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar` → `META-INF/mods.toml` (mod id `ae2`, version 15.4.12); in-game guide pages `assets/ae2/ae2guide/ae2-mechanics/{channels,subnetworks}.md`, `items-blocks-machines/{pattern_provider,interface,storage_bus,quartz_fiber}.md`, `example-setups/pipe-subnet.md`; `config/ae2/common.json` (`"channels": "default"`). `ExtendedAE-1.20-1.4.22-forge.jar` → `META-INF/mods.toml` (mod id `expatternprovider`, version `1.20-1.4.22-forge`). The channel numbers and the ad-hoc limit are from AE2's own Channels guide page in the jar.

## How an ME network fits together

- **Cables carry channels and network connections, not items.** A pattern provider cannot push into a cable because a cable has no inventory; it has to face a real inventory (a machine, barrel, or an interface on a subnet).
- **Devices** are the blocks and cable parts that use network storage or other network services (terminals, drives, interfaces, storage buses, import/export buses, pattern providers, and so on). Devices consume channels and need the network to be powered.
- **A controller is optional.** Without one the network is **ad-hoc**: every channel-using device takes one channel network-wide and the network supports **8** of them. A controller lets you route more channels through dense cables and regular cables, following the shortest path rules in the Channels guide (build networks tree-like: dense from the controller, regular out to clusters of 8 or fewer devices).
- **Power.** The network needs power, supplied by energy acceptors or a controller. A **quartz fiber** passes power between two separate networks without connecting them; it is how a subnet is normally powered.
- **Channel modes.** AE2 supports `default`, `x2`, `x3`, `x4` and `infinite` channel modes (`/ae2 channelmode <mode>` or the config). Project Infinity keeps `default`.

> [!info] Sourced
> AE2 in-game guide: `ae2-mechanics/channels.md` (channel capacity, ad-hoc networks, routing, design, channel modes), `items-blocks-machines/pattern_provider.md` ("cables are not item pipes… providers will not push into them"), `items-blocks-machines/quartz_fiber.md`. Pack mode: `config/ae2/common.json` (`"channels": "default"`).

## Channels

The short version (full detail in AE2's Channels guide, inside the jar):

| Setup | Channel capacity |
|---|---|
| Normal cable (glass, covered, smart) | **8** |
| Dense cable (dense, dense smart) | **32** |
| ME P2P Tunnel, Quantum Network Bridge | **32** |
| Ad-hoc network (no controller) | **8** channel-using devices total |
| Dense cable is the only regular cable that carries 32 | — |

- Channels route by shortest path: through adjacent machines to the nearest normal cable, then to the nearest dense cable, then to the controller. Ambiguous paths and loops can starve devices even when total cable capacity looks sufficient — keep networks tree-like and use coloured cables, cable anchors and tunnels to steer routes.
- **Smart cables** show channel paths and usage; on an ad-hoc network they show the number of channels used network-wide instead of only through that cable.
- **Level emitters** do not need a channel (see the Storage Bus / Level Emitter pages in the AE2 guide).

> [!info] Sourced
> `assets/ae2/ae2guide/ae2-mechanics/channels.md` (capacities, routing, ad-hoc limit, smart cable behaviour, level emitters in `items-blocks-machines/level_emitter.md`).

## Subnets

A **subnet** is a second ME network that supports the main network or does one small job. Typical uses are to limit which devices can see which storage (an item/fluid "pipe" subnet) or to save channels on the main network by letting one pattern provider feed several machines through one channel. Subnets are usually ad-hoc (8 devices or fewer) and are powered through a quartz fiber.

The full guide — what counts as a subnet, the devices that keep two networks apart, the two special interface interactions, how to build one step by step, and the common ways people accidentally join the networks — is on **[[Subnets]]**.

## Pattern providers and the Extended Pattern Provider

A **pattern provider** is how an autocrafting system reaches the world: it holds encoded patterns and when the matching craft runs it pushes the pattern's ingredients to an adjacent inventory. It never holds the ingredients itself — they come straight from the crafting CPU — so you cannot pipe items out of it; you push to another inventory first.

AE2's own **Extended Pattern Provider** (from ExtendedAE, mod id `expatternprovider`) is the same device with **36 pattern slots** instead of 9. It uses the same pattern-provider logic (blocking mode, lock crafting, priority, directional/flat variants). Its guide page, settings and the way it behaves with a subnet interface are on **[[Extended Pattern Provider]]**.

## A programmable potion brewer

The worked example that uses all of the above is Industrial Foregoing's **Potion Brewer** automated with an Extended Pattern Provider on a subnet:

- the brewer's six brewing slots are applied strictly left to right, so the ingredient order in the pattern matters;
- one Extended Pattern Provider holds all the potion patterns on the main network;
- it pushes each pattern into an unconfigured **Interface** on a small subnet, and two filtered **Storage Buses** on the subnet route the ingredients to the brewer's brewing-input face and bottle-input face;
- an **Import Bus** on the main network watches the brewer's output face and pulls finished potions into the ME system (which is what tells the crafting CPU the craft is done).

Step-by-step build, pattern recipes, the exact filters and the pitfalls are on **[[Potion Brewer]]**.

## Sources

| Source | Supports |
|---|---|
| `appliedenergistics2-forge-15.4.12.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml`; in-game guide `assets/ae2/ae2guide/ae2-mechanics/{channels,subnetworks,autocrafting}.md`, `items-blocks-machines/{pattern_provider,interface,storage_bus,quartz_fiber,level_emitter}.md`, `example-setups/pipe-subnet.md` |
| `config/ae2/common.json` (local instance) | `"channels": "default"` |
| `ExtendedAE-1.20-1.4.22-forge.jar` (local instance) | `META-INF/mods.toml`, mod id `expatternprovider`, version `1.20-1.4.22-forge` |
| AE2 source, branch `forge/1.20.1` (`github.com/AppliedEnergistics/Applied-Energistics-2`) | `PatternProviderLogic`, `PatternProviderTargetCache`, `AEProcessingPattern`, `InterfaceLogic`, `StorageBusPart`, `MEInventoryHandler`, `CraftingCpuLogic`, `CraftingServiceStorage` — read to check push order, interface storage exposure, blocking and crafting-output handling |

## Related

- [[Subnets]] — how to build and power an AE2 subnet
- [[Extended Pattern Provider]] — how to use the 36-slot Extended Pattern Provider
- [[Potion Brewer]] — Industrial Foregoing's Potion Brewer and the subnet + Extended Pattern Provider build
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
