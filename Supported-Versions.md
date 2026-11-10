# Supported Versions

Pipster 1.3.0 supports **Minecraft 1.21.1, 1.21.11, 26.1.2, 26.2 and 26.3** on **Fabric** and
**NeoForge**. There is one file per Minecraft version and loader. No file covers several Minecraft
versions, and there is no file that claims an open range.

## Which file do I need?

| Minecraft | Fabric | NeoForge |
|---|---|---|
| 1.21.1 | `pipster-1.3.0+mc1.21.1-fabric.jar` | `pipster-1.3.0+mc1.21.1-neoforge.jar` |
| 1.21.11 | `pipster-1.3.0+mc1.21.11-fabric.jar` | `pipster-1.3.0+mc1.21.11-neoforge.jar` |
| 26.1.2 | `pipster-1.3.0+mc26.1.2-fabric.jar` | `pipster-1.3.0+mc26.1.2-neoforge.jar` |
| 26.2 | `pipster-1.3.0+mc26.2-fabric.jar` | `pipster-1.3.0+mc26.2-neoforge.jar` |
| 26.3 | `pipster-1.3.0+mc26.3-fabric.jar` | `pipster-1.3.0+mc26.3-neoforge.jar` |

### Other Minecraft versions

**Pipster 1.2.0** stays available for every Minecraft version from 1.21.1 to 26.3 (including 1.21.2 – 1.21.10,
26.1 and 26.1.1) and keeps working. Its files are listed on Modrinth and CurseForge under version 1.2.0. Builds of newer Pipster versions for further Minecraft versions only come back if
enough players ask for them; please say so in the [issue tracker](https://github.com/CptGummiball/Pipster/issues).

## What "tested" means

A file is released only after this check, made with exactly the file from the table on its Minecraft version:

1. started as a client and as a dedicated server,
2. run through all automated game tests. They cover item, fluid, energy and gas transport,
   throughput limits, filters, tesseracts, claim protection and team sharing, breaking and placing
   pipes with buffered content, save/load, unloading and reloading, recipe and loot loading, the
   integration API and network packet checks,
3. started again together with each supported other mod that exists for that version (see
   [Integrations](#integrations)).

All ten 1.3.0 files passed this release check on 2026-11-08: 188 runs passed, none failed; 12 runs could not take place for reasons outside Pipster (Open Parties and Claims cannot start on a game-test server and is checked on the dedicated server instead; CC: Tweaked 1.120.3 does not start on NeoForge 26.3).

"Tested" does **not** mean that every other mod works with Pipster. See
[Resources and Compatibility](Resources-and-Compatibility).

## Exact versions used in testing

| Minecraft | Fabric Loader | Fabric API | Team Reborn Energy | NeoForge |
|---|---|---|---|---|
| 1.21.1 | 0.19.5 | 0.116.17+1.21.1 | 4.1.0 | 21.1.252 |
| 1.21.11 | 0.19.5 | 0.141.6+1.21.11 | 4.2.0 | 21.11.45 |
| 26.1.2 | 0.19.5 | 0.155.3+26.1.2 | 5.0.0 | 26.1.2.122 ¹ |
| 26.2 | 0.19.5 | 0.161.0+26.2 | 5.0.0 | 26.2.0.93 ¹ |
| 26.3 | 0.19.5 | 0.161.0+26.3 | 5.0.0 | 26.3.0.97 ¹ |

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
installed. The list is the same as in 1.2.0.

| Mod | Fabric | NeoForge |
|---|---|---|
| Jade | all versions | all versions |
| CC: Tweaked | 1.21.1, 1.21.11, 26.1.2, 26.2, 26.3 | 1.21.1, 1.21.11, 26.1.2, 26.2 ² |
| Open Parties and Claims | all versions | all versions |
| FTB Chunks, FTB Teams | 1.21.1, 1.21.11, 26.1.2 | 1.21.1, 1.21.11, 26.1.2 |
| Permission nodes | all versions (with fabric-permissions-api, e.g. through LuckPerms) | all versions (NeoForge's built-in permission system) |

² On NeoForge 26.3, the current CC: Tweaked build (1.120.3) does not start on NeoForge 26.3.0.97 (an error in
CC: Tweaked itself). Pipster's support for it is included and will work once CC: Tweaked is updated, but it could
not be tested yet. Open Parties and Claims works there since its build 0.33.0 (tested with Pipster 1.2.0).

What each integration does is described in
[Resources and Compatibility](Resources-and-Compatibility#built-in-integrations).

## Partner mods tested with real jars

Since 1.1.0 the automated tests also run together with Storage Drawers, Energized Power, Sophisticated Storage,
Oritech, Powah!, Mekanism, Create, Applied Energistics 2 and Immersive Machinery wherever those exist; see
[Resources and Compatibility](Resources-and-Compatibility#tested) for the versions and blocks.

## Moving worlds between versions

* **Updating Pipster from 1.2.0 to 1.3.0** keeps everything; no conversion is needed. The save format and the
  block state names did not change; 1.3.0 only changes how pipes look. Pipe sides at machines get their new flange
  on the first refresh. This was tested with a world written by 1.2.0 on all five Minecraft versions, both loaders.
* **Updating Pipster from 1.1.0 to 1.2.0** and **from 1.0.0 to 1.1.0** keeps everything as well (each tested with
  a world written by the older version).
* If your Minecraft version has no 1.3.0 file, stay on Pipster 1.2.0.

* Updating Minecraft (and using the matching Pipster file) keeps pipes, settings, buffers and
  channels. The save format is the same in all versions.
* Going back to an older Minecraft version is not supported by Minecraft itself.
* Moving a world between Fabric and NeoForge uses the same ids and data.
* Always back up your world before updating.
