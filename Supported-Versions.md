# Supported Versions

Pipster 1.2.0 supports **Minecraft 1.21.1 to 26.3** on **Fabric** and **NeoForge**. Some files
cover several Minecraft versions. Such a file is offered only where it was started and tested
**unchanged on every version it lists**. There is no file that claims an open range.

## Which file do I need?

| Minecraft | Fabric | NeoForge |
|---|---|---|
| 1.21.1 | `pipster-1.2.0+mc1.21.1-fabric.jar` | `pipster-1.2.0+mc1.21.1-neoforge.jar` |
| 1.21.2, 1.21.3, 1.21.4 | `pipster-1.2.0+mc1.21.2-1.21.4-fabric.jar` | `pipster-1.2.0+mc1.21.2-1.21.4-neoforge.jar` |
| 1.21.5 | `pipster-1.2.0+mc1.21.5-fabric.jar` | `pipster-1.2.0+mc1.21.5-neoforge.jar` |
| 1.21.6, 1.21.7, 1.21.8 | `pipster-1.2.0+mc1.21.6-1.21.8-fabric.jar` | `pipster-1.2.0+mc1.21.6-1.21.8-neoforge.jar` |
| 1.21.9 | `pipster-1.2.0+mc1.21.9-1.21.10-fabric.jar` | `pipster-1.2.0+mc1.21.9-neoforge.jar` |
| 1.21.10 | `pipster-1.2.0+mc1.21.9-1.21.10-fabric.jar` | `pipster-1.2.0+mc1.21.10-neoforge.jar` |
| 1.21.11 | `pipster-1.2.0+mc1.21.11-fabric.jar` | `pipster-1.2.0+mc1.21.11-neoforge.jar` |
| 26.1, 26.1.1 | `pipster-1.2.0+mc26.1-26.1.2-fabric.jar` | `pipster-1.2.0+mc26.1-26.1.1-neoforge.jar` |
| 26.1.2 | `pipster-1.2.0+mc26.1-26.1.2-fabric.jar` | `pipster-1.2.0+mc26.1.2-neoforge.jar` |
| 26.2 | `pipster-1.2.0+mc26.2-fabric.jar` | `pipster-1.2.0+mc26.2-neoforge.jar` |
| 26.3 | `pipster-1.2.0+mc26.3-fabric.jar` | `pipster-1.2.0+mc26.3-neoforge.jar` |

## What "tested" means

For every Minecraft version above, the exact file from the table was:

1. started as a client and as a dedicated server,
2. run through all automated game tests. They cover item, fluid, energy and gas transport,
   throughput limits, filters, tesseracts, claim protection and team sharing, breaking and placing
   pipes with buffered content, save/load, unloading and reloading, recipe and loot loading, the
   integration API and network packet checks,
3. started again together with each supported other mod that exists for that version (see
   [Integrations](#integrations)),
4. played by hand before the release (port screen, wrench, pipes, tesseracts with two players,
   world and server, integrations).

"Tested" does **not** mean that every other mod works with Pipster. See
[Resources and Compatibility](Resources-and-Compatibility).

## Exact versions used in testing

| Minecraft | Fabric Loader | Fabric API | Team Reborn Energy | NeoForge |
|---|---|---|---|---|
| 1.21.1 | 0.19.5 | 0.116.17+1.21.1 | 4.1.0 | 21.1.252 |
| 1.21.2 | 0.19.5 | 0.106.1+1.21.2 | 4.1.0 | 21.2.1-beta |
| 1.21.3 | 0.19.5 | 0.114.1+1.21.3 | 4.1.0 | 21.3.97 |
| 1.21.4 | 0.19.5 | 0.119.4+1.21.4 | 4.1.0 | 21.4.158 |
| 1.21.5 | 0.19.5 | 0.128.2+1.21.5 | 4.2.0 | 21.5.98 |
| 1.21.6 | 0.19.5 | 0.128.2+1.21.6 | 4.2.0 | 21.6.20-beta |
| 1.21.7 | 0.19.5 | 0.129.0+1.21.7 | 4.2.0 | 21.7.25-beta |
| 1.21.8 | 0.19.5 | 0.136.1+1.21.8 | 4.2.0 | 21.8.54 |
| 1.21.9 | 0.19.5 | 0.134.1+1.21.9 | 4.2.0 | 21.9.16-beta |
| 1.21.10 | 0.19.5 | 0.138.4+1.21.10 | 4.2.0 | 21.10.64 |
| 1.21.11 | 0.19.5 | 0.141.6+1.21.11 | 4.2.0 | 21.11.45 |
| 26.1 | 0.19.5 | 0.145.1+26.1 | 5.0.0 | 26.1.0.19-beta |
| 26.1.1 | 0.19.5 | 0.145.4+26.1.1 | 5.0.0 | 26.1.1.15-beta |
| 26.1.2 | 0.19.5 | 0.155.3+26.1.2 | 5.0.0 | 26.1.2.122 ¹ |
| 26.2 | 0.19.5 | 0.161.0+26.2 | 5.0.0 | 26.2.0.93 ¹ |
| 26.3 | 0.19.5 | 0.161.0+26.3 | 5.0.0 | 26.3.0.97 ¹ |

NeoForge versions ending in `-beta` mean that NeoForge had no stable build for that Minecraft
version on the test date. The Pipster file was tested with that beta.

¹ Raised in 1.1.0 (1.0.0: 26.1.2.112, 26.2.0.88, 26.3.0.37-beta), because current partner mods need these
builds. The Pipster file needs **at least** the NeoForge version in this table.

On Fabric, Team Reborn Energy is included in the Pipster file, so you do not need to install it
separately. Fabric API is required. Pipster needs the same Java version as your Minecraft version
(Java 21 for 1.21.x, Java 25 for 26.x); the official launcher sets this up on its own.

## Integrations

Pipster includes optional support for the mods below. They are never required. An integration is
included for a Minecraft version only if the other mod has a release for it. "Tested" means: the
Pipster file started together with that mod (client and dedicated server) and the integration
reported itself as active; for most of them the automated game tests also ran with the mod
installed.

| Mod | Fabric | NeoForge |
|---|---|---|
| Jade | all versions ² | all versions ² |
| CC: Tweaked | 1.21.1, 1.21.7, 1.21.8, 1.21.11, 26.1.2, 26.2, 26.3 | 1.21.1, 1.21.7, 1.21.8, 1.21.11, 26.1.2, 26.2 ³ |
| Open Parties and Claims | 1.21.1, 1.21.3 – 26.3 | 1.21.1, 1.21.3 – 1.21.11 ⁴, 26.1.2, 26.2 ³ |
| FTB Chunks, FTB Teams | 1.21.1, 1.21.11, 26.1.2 | 1.21.1, 1.21.11, 26.1.2 |
| Permission nodes | all versions (with fabric-permissions-api, e.g. through LuckPerms) | all versions (NeoForge's built-in permission system) |

² On 1.21.2, Jade itself crashes dedicated servers (a bug in Jade 16.0.x, independent of
Pipster). In singleplayer it works with Pipster.
³ On NeoForge 26.3, the current CC: Tweaked and Open Parties and Claims builds do not start on
NeoForge 26.3.0.37-beta (an error in those mods). Pipster's support for them is included and will
work once they are updated, but it could not be tested yet.
⁴ On NeoForge 1.21.6 and 1.21.7 the only Open Parties and Claims build (0.24.4) crashes dedicated
servers on its own; only singleplayer could be tested there.

What each integration does is described in
[Resources and Compatibility](Resources-and-Compatibility#built-in-integrations).

## Partner mods tested with real jars

Since 1.1.0 the automated tests also run together with Storage Drawers, Energized Power, Sophisticated Storage,
Oritech, Powah!, Mekanism, Create, Applied Energistics 2 and Immersive Machinery wherever those exist; see
[Resources and Compatibility](Resources-and-Compatibility#tested) for the versions and blocks.

## Moving worlds between versions

* **Updating Pipster from 1.1.0 to 1.2.0** keeps everything; no conversion is needed. The save format did not
  change; 1.2.0 only adds new blocks and items. This was tested with a world written by 1.1.0 on 1.21.1 and 26.3
  (both loaders).
* **Updating Pipster from 1.0.0 to 1.1.0** keeps everything as well (tested the same way).

* Updating Minecraft (and using the matching Pipster file) keeps pipes, settings, buffers and
  channels. The save format is the same in all versions.
* Going back to an older Minecraft version is not supported by Minecraft itself.
* Moving a world between Fabric and NeoForge uses the same ids and data.
* Always back up your world before updating.
