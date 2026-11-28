# Pipster Wiki

**Pipster — Smart Pipes. Smarter Automation.** Pipster adds smart pipes for **items, fluids, gas and energy** to
Minecraft, with five tiers (plus a sixth for energy cables), filters right at the port, channel-based tesseracts,
the Energy Pulse Amplifier and a Network Analyzer that shows where a network is stuck. It runs on **Fabric** and
**NeoForge**. Pipster is part of the QuantaNetwork (Pipster and QNet) and needs none of the other mods.

> Current version: **1.5.1** (bugfix for 1.5.0) for Minecraft 1.21.1, 1.21.11, 26.1 to 26.1.2, 26.2 and 26.3 (new: an in-game guide on
> key Z, the [Network Analyzer](Network-Analyzer) with network warnings, a
> test run for ports ([Troubleshooting](Troubleshooting)), quantity rules ([Filter and Rule Cards](Filter-and-Rule-Cards)),
> the [Cargo Loader](Cargo-Loader) for minecarts and chest boats,
> [coloured pipes](Pipes-and-Tiers#coloured-pipes-new-in-150), crafters filled only with complete sets, a comparator
> signal, a [settings screen](Configuration), new 3D models, Portuguese (Brazil) and Spanish; ports on "Both" no
> longer pass items back and forth). For Minecraft 1.21.2 to 1.21.10, Pipster 1.2.0 stays available (see
> [Supported Versions](Supported-Versions)). Optional support
> for Jade, WTHIT, The One Probe, JEI, REI, EMI, Mod Menu, CC: Tweaked, claim mods (including Flan), team mods and permission mods is built in,
> see [Resources and Compatibility](Resources-and-Compatibility#built-in-integrations).

## Start here

* [Getting Started](Getting-Started): your first item pipe in five minutes
* [Pipes and Tiers](Pipes-and-Tiers): the four pipe kinds, how to recognise them, tiers, throughput and upgrades
* [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench): wrench controls, modes, face, redstone, priority, distribution, profiles
* [Network Analyzer](Network-Analyzer): see the load of every pipe, find bottlenecks and blocked ports, get warnings
* [Cargo Loader](Cargo-Loader): fill and empty chest minecarts, hopper minecarts and chest boats with pipes
* [Filter and Rule Cards](Filter-and-Rule-Cards): what each card can do
* [Tesseracts](Tesseracts): channels, access control, dimensions
* [Overcharge: Pulse Amplifier](Overcharge-Pulse-Amplifier): store energy, release it in pulses
* [Examples](Examples): automatic storage, brewing stand, crafter chain, energy backup, tesseract network
* [Troubleshooting](Troubleshooting): why a pipe moves nothing, step by step
* [Recipes](Recipes): all crafting recipes

## Reference

* [Resources and Compatibility](Resources-and-Compatibility): interfaces, gas, Mekanism, Jade, WTHIT, JEI, REI, CC: Tweaked, claims, teams, permissions
* [Supported Versions](Supported-Versions): which file for which Minecraft version, tested versions, integrations
* [Configuration](Configuration): server settings
* [Performance](Performance): how Pipster keeps servers fast, and measured numbers
* [For Mod Developers](For-Mod-Developers): gas API, endpoint providers, CC: Tweaked methods
* [FAQ](FAQ)
* [License and Permissions](License-and-Permissions): what you may do with Pipster, modpacks, permission requests

## The short version

1. Craft a few **Copper Item Pipes** and a **Conduit Wrench**.
2. Connect two chests with the pipes. Pipes connect to each other and to anything with an
   inventory on their own.
3. Right-click the pipe end at the source chest with the wrench once: the port switches from **Insert** to
   **Extract** (the action bar shows it). With classic controls (Pipster 1.3.0 and older, or the server option
   `wrenchClassicControls`) the right-click opens the port screen instead; set the mode to **Extract** there.
4. Items now move from the source chest to the other chest.
