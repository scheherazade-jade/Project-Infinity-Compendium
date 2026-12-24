---
type: reference
title: Routing nodes
summary: "Blood Magic item network: Input, Output and Master nodes, Node Router links, filters and the 16-block limit."
keywords:
  - routing node
  - node router
  - item transport
  - filter
  - input
  - output
  - master
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - routing
  - automation
---

# Routing nodes

> [!abstract] In one line
> Blood Magic item network: Input, Output and Master nodes, Node Router links, filters and the 16-block limit.

Blood Magic's **Routing Nodes** are its item-transport network — the mod's answer to pipes. They move **items**, not LP or Life Essence. They are also **not attached to an inventory with the Node Router**: a node is a **block placed next to** the inventory, and the Node Router only links **node to node**.

## On this page

- [[#The pieces]]
- [[#The rules]]
- [[#Attaching one to a Blood Altar]]
- [[#It does not move blood]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## The pieces

| Piece | Id | What it does |
|---|---|---|
| **Master Routing Node** | `bloodmagic:masterroutingnode` | The network's brain; exactly **one** per network |
| **Input Routing Node** | `bloodmagic:inputroutingnode` | Withdraws items **from** an adjacent inventory into the network |
| **Output Routing Node** | `bloodmagic:outputroutingnode` | Inserts items **into** an adjacent inventory |
| **Routing Node** | `bloodmagic:itemroutingnode` | No inventory role; extends the network's reach |
| **Node Router** | `bloodmagic:noderouter` | The linking item: sneak + use on a node, then on another within **16 blocks** |

A node is a small block with a 4×4×4 core. Place it **in the block space next to** the altar (or chest, furnace, etc.); when placed it automatically connects to **all adjacent inventories**. The little connection arms are cosmetic — the item handler lookup is what matters.

> [!info] Sourced
> Block and item ids: [`BloodMagicItems.java` L247-L264](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L247-L264) and [`BloodMagicBlocks.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BloodMagicBlocks.java). The network rules and Node Router behaviour are the mod's [Routing Nodes](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/item_routing/routing_nodes.json) and [Node Router](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/item_routing/node_router.json) guide entries.

## The rules

- **Exactly one Master per network.** A network with no Master does nothing; a second Master is a separate network.
- **Every other node must trace a route back to the Master** — directly, or through other nodes. Nodes do not have to link to the Master itself, only to any node on the same network.
- **Node Router range is 16 blocks** per link. The router stores one node; right-click a second node within 16 blocks to link them. Use it on a non-node block to clear the stored node. It reports *"Linked nodes together"* / *"Linked node to master!"*, and refuses the same node or a link over 16 blocks.
- **A node needs a filter.** Open its GUI: the six side buttons (Down, Up, North, South, West, East) select a side; put a filter in that side's slot. **No filter on a side = nothing moves through that side.** Priority is per side; higher wins.
- **No LP, FE or Demon Will cost.** The Master's transfer is 16 items per operation at base, raised by a router upgrade; the guide's Demon Will talk is flavour, and the 3.3.8 code ignores the will value.

> [!info] Sourced
> Node GUI (side buttons, one filter per side, priority), automatic adjacent-inventory connection and the no-filter rule: the [Routing Nodes guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/item_routing/routing_nodes.json). Link range and messages: [`ItemNodeRouter.useOn`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/routing/ItemNodeRouter.java). Transfer cap: [`TileMasterRoutingNode.getMaxTransferForDemonWill`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/routing/TileMasterRoutingNode.java#L244-L254).

## Attaching one to a Blood Altar

The Blood Altar has **one item slot**. When a recipe is running that slot holds the input; when the craft finishes the output **replaces** the input in the same slot. An orb in that slot means the altar is **filling the orb**, not crafting. The routing network can feed ingredients and pull the result, but it cannot feed ingredients while an orb occupies the slot.

1. **Place the nodes next to the altar.** An **Output Routing Node** on one side (it will insert into the altar); an **Input Routing Node** on another side (it will pull the finished item out). The altar's item handler is side-agnostic, so any adjacent side works.
2. **Place the Master** anywhere convenient; place plain **Routing Nodes** if you need to bridge more than 16 blocks.
3. **Link the network.** With the **Node Router**, sneak + right-click the first node, then each other node within 16 blocks. Link the Master to at least one node; link the rest to any node on the network.
4. **Set the filters.** Open each node's GUI.
   - On the **Output Node**, select the side facing the altar and put the **ingredient** filter in that side's slot (for example a Standard Item Filter set to the diamond or slate the recipe needs).
   - On the **Input Node**, select the altar side and put the **crafted output** in that side's slot.
   - On the source/destination chests, set the opposite filters on the sides facing those inventories.
5. **Priorities.** If both nodes can see the same item, set the intended direction higher. A node with no filter on the altar side is inert.

The result: the Output Node inserts the ingredient; the altar crafts; the Input Node pulls the product. Because the output sits in the same slot as the input, the Input Node's filter must match the **result**, not the ingredient, or it will pull the input straight back out.

> [!info] Sourced
> The altar's single slot and output replacement: [`BloodAltar.java` L380-L398](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L380-L398) and [`TileAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAltar.java) (`TileInventory(type, 1, ...)`). Input/Output node behaviour: [`TileInputRoutingNode.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/routing/TileInputRoutingNode.java) and `TileOutputRoutingNode.java`.

## It does not move blood

Routing nodes are **item-only**. They will not fill the altar with LP, empty its tank or move Life Essence. For LP:

- Use a **fluid pipe/tank** on the altar's fluid handler (the altar accepts Life Essence).
- Or put a **Blood Orb** in the altar and let it fill; the orb is the item the altar holds while filling, so it blocks crafting.
- The [[Well of Suffering]] fills an altar directly; the [[Generating blood]] page covers the fluid and machine routes.

## Pitfalls

- **The Node Router is not an attachment tool.** It links nodes; it does nothing useful on the altar itself.
- **No Master = no network.** One Master per network, and every node must trace to it.
- **A node with no filter on the relevant side does nothing.** The side matters; the GUI's buttons follow your facing.
- **A filter on the wrong side is a common silent failure.** Select the side with the altar's picture on it.
- **Do not filter the Input Node for the ingredient.** The altar's output replaces the input in the same slot; an ingredient filter pulls it back out.
- **An orb in the altar blocks crafting.** Remove it before feeding ingredients; the network cannot insert into an occupied slot.
- **Nodes drop their filters when broken**; the block's `destroy` calls `dropItems()`.
- **They move items, not LP.** Use a fluid pipe or a Blood Orb for the blood itself.

## Sources

| Source | Supports |
|---|---|
| [Routing Nodes guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/item_routing/routing_nodes.json) · [Node Router guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/item_routing/node_router.json) | The four node types, the one-Master rule, the 16-block link, the GUI and filters |
| [`ItemNodeRouter.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/routing/ItemNodeRouter.java) | Link range, same-node refusal, master linking, the messages |
| [`TileMasterRoutingNode.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/routing/TileMasterRoutingNode.java) · [`TileInputRoutingNode.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/routing/TileInputRoutingNode.java) | Transfer cap, input/output direction, filter requirement |
| [`BloodAltar.java` L380-L398](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L380-L398) · [`TileAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAltar.java) | The altar's one slot and the output replacing the input |
| [Filter entries](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/item_routing) | Standard, Mod, Tag, Composite and Enchantment filters |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` carries the guide entries `demon_will/item_routing/{routing_nodes,node_router,upgrades,standard_item_filter,composite_item_filter,tag_item_filter,mod_item_filter,enchantments_item_filter,copying_filters,filter_parts}.json` that this note cites.

## Related

- [[Blood Magic]] — the altar and its systems
- [[Generating blood]] — filling the altar with LP, which routing nodes cannot do
- [[Well of Suffering]] — the ritual that fills an altar
- [[Home]]

Back to [[Blood Magic]] · [[Home]].
