# Getting Started

<!-- Generated from docs/guide/en_us/getting_started/ by tools/assetgen/guide.py --wiki (Pipster 1.5.1): edit the guide source, not this page. -->

This page moves items from one chest to another. The same steps work for fluids (fluid pipes
between tanks or cauldrons), gas and energy.

## This guide (new in 1.5.0)

This guide is part of Pipster. Open it in one of these ways:

- Press the **guide key** (default **Z**, in the controls under "Pipster"; on some keyboard layouts the key has another
  name). While you look at a Pipster block, it opens that block's page.
- Right-click with the **Pipster Guide** item. On a Pipster block it opens that block's page.
- The **?** button in the screens of ports, tesseracts and the pulse amplifier opens the matching page.

Every player gets the guide item once, the first time they join a world (servers can switch this off with
`giveGuideOnFirstJoin`). You can also craft it: a book and a Copper Item Pipe.

*Recipe: see JEI, REI or EMI.* ([Pipster Guide](Recipes))

### Reading
- The side bar lists the areas; click an area to open or close it.
- **Ctrl+F** searches all pages. Case and accents do not matter.
- The star next to a page title keeps it in your **favourites** at the end of the side bar.
- The arrows (or Backspace and the side buttons of the mouse) go back and forward.
- Numbers such as throughput and server defaults come from the mod itself, so they fit your version.

Resource packs can replace the pages (`assets/pipster/guide/<language>/`).

## 1. Craft the basics

You need copper, iron, glass, redstone and a chest. See [Recipes](Recipes) for the patterns.

* **Copper Sleeve** (8 from 6 copper ingots)
* **Copper Item Pipe** (8 from 6 copper sleeves, 2 glass and a chest)
* **Conduit Wrench** (2 iron ingots, redstone, stick)

## 2. Place the pipes

Place two chests and connect them with a line of Copper Item Pipes.

* Pipes of the same kind connect to each other, whatever their tier.
* Different kinds (item, fluid, gas, energy) never connect.
* A pipe connects to a machine or container only if that block offers the right interface on
  that side. Where the pipe meets the block, it ends in a flange with four bolts: that is the
  **port**. Between two pipes you see a slim coupling instead.
* The tube shows the kind (square copper tube = item pipe), the colour of the node in the middle shows
  the tier (copper = T1). See [Pipes and Tiers](Pipes-and-Tiers#how-to-recognise-a-pipe-new-look-in-130).

## 3. Set one port to Extract

Every new port starts as **Insert**: the network delivers into the block. Nothing is pulled out
yet, so nothing moves.

Right-click the port at the source chest with the **Conduit Wrench**. Each right-click switches
to the next mode: Insert → Extract → Both → Off. One right-click sets it to **Extract**; the action
bar shows the new mode (for example "West: Extract"). Items now flow from that chest into the
network and from there into every port set to Insert.

To change more settings (filters, priority, redstone ...), **sneak + right-click** the port to open
the port screen. With classic controls (Pipster 1.3.0 and older, or 1.4.1 on servers with the option
`wrenchClassicControls`), a plain right-click opens the screen instead; there, click the mode button until it says
**Extract**. All classic controls are listed in
[Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#the-conduit-wrench).

The screen always describes directions as seen from the network:

* **Insert**: network → block
* **Extract**: block → network
* **Both**: both directions
* **Off**: port disabled

## 4. What to try next

* Put a **Basic Filter Card** into the port to let only certain items through, see
  [Filter and Rule Cards](Filter-and-Rule-Cards).
* Use **priority** to fill one chest first, see
  [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench).
* Upgrade the line with a **Reinforcement Upgrade Bolt**: right-click a Copper pipe with it, see
  [Pipes and Tiers](Pipes-and-Tiers).
* Send items somewhere far away with a [Tesseract](Tesseracts).
* Ready-made builds with every setting explained: [Examples](Examples).

## Things that are good to know

* Throughput is limited **per pipe segment**. One slow segment limits the whole path.
* Pipes only take out of a block what the other end accepts. A port can still hold a small buffer:
  when a machine pushes into it on its own (a hopper, a machine with auto-output) and the targets
  are full. If you break a pipe with content in it, the dropped pipe item keeps the content
  (tooltip: "Contains buffered resources"). Place it again to release it. Such pipes cannot be
  used in upgrade recipes, so nothing is lost by crafting.
* Pipes only work in loaded chunks. Pipster never loads chunks on its own.
