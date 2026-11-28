# Supported Versions

Pipster 1.5.1 supports **Minecraft 1.21.1, 1.21.11, 26.1 to 26.1.2, 26.2 and 26.3** on **Fabric** and
**NeoForge**. There is one file per Minecraft version and loader, except that one file per loader covers 26.1,
26.1.1 and 26.1.2 (new in 1.5.0). That file declares exactly this closed range and was tested unchanged on each of
the three versions; no file claims an open range.

## Which file do I need?

| Minecraft | Fabric | NeoForge |
|---|---|---|
| 1.21.1 | `pipster-1.5.1+mc1.21.1-fabric.jar` | `pipster-1.5.1+mc1.21.1-neoforge.jar` |
| 1.21.11 | `pipster-1.5.1+mc1.21.11-fabric.jar` | `pipster-1.5.1+mc1.21.11-neoforge.jar` |
| 26.1, 26.1.1, 26.1.2 | `pipster-1.5.1+mc26.1-26.1.2-fabric.jar` | `pipster-1.5.1+mc26.1-26.1.2-neoforge.jar` |
| 26.2 | `pipster-1.5.1+mc26.2-fabric.jar` | `pipster-1.5.1+mc26.2-neoforge.jar` |
| 26.3 | `pipster-1.5.1+mc26.3-fabric.jar` | `pipster-1.5.1+mc26.3-neoforge.jar` |

### Other Minecraft versions

**Pipster 1.2.0** stays available for every Minecraft version from 1.21.1 to 26.3 (including 1.21.2 – 1.21.10)
and keeps working. Its files are listed on Modrinth and CurseForge under version 1.2.0. Builds of newer Pipster versions for further Minecraft versions only come back if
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

Release check of the ten 1.5.1 files: passed on 2026-11-25: each of the ten files on every Minecraft version it covers (dedicated server, client, all game tests) and with the partner mods of that version. 468 runs passed, none failed; 12 runs could not take place because Open Parties and Claims cannot start on a game-test server (it is checked on the dedicated server instead).

Since 1.5.0 the partner runs also call the integrations: CC: Tweaked's peripheral methods, the Jade, WTHIT and
The One Probe providers on a real pipe, Mod Menu's settings button, and the energy intake of Industrial Foregoing and
Draconic Evolution machines. Client runs end at the title screen. Things that need a player in a world (the wrench
clicks, the recipe viewer drag, the look of tooltips) are part of the manual test.

**Partner runs after 1.5.0:** every x.y.0 release runs all partner groups. A patch release (x.y.z) runs only the
groups its changes can affect (an integration, its partner version, the build) and otherwise names the version whose
partner runs still apply. Every file still gets the client, dedicated server and game-test check.

"Tested" does **not** mean that every other mod works with Pipster. See
[Resources and Compatibility](Resources-and-Compatibility).

## Exact versions used in testing

| Minecraft | Fabric Loader | Fabric API | Team Reborn Energy | NeoForge |
|---|---|---|---|---|
| 1.21.1 | 0.19.5 | 0.116.17+1.21.1 | 4.1.0 | 21.1.252 |
| 1.21.11 | 0.19.5 | 0.141.6+1.21.11 | 4.2.0 | 21.11.45 |
| 26.1 ⁴ | 0.19.5 | 0.145.1+26.1 | 5.0.0 | 26.1.0.19-beta |
| 26.1.1 ⁴ | 0.19.5 | 0.145.4+26.1.1 | 5.0.0 | 26.1.1.15-beta |
| 26.1.2 ⁴ | 0.19.5 | 0.155.3+26.1.2 | 5.0.0 | 26.1.2.122 ¹ |
| 26.2 | 0.19.5 | 0.161.0+26.2 | 5.0.0 | 26.2.0.93 ¹ |
| 26.3 | 0.19.5 | 0.165.2+26.3 ² | 5.0.0 | 26.3.0.100 ¹ ² |

¹ Raised in 1.1.0 (1.0.0: 26.1.2.112, 26.2.0.88, 26.3.0.37-beta), because current partner mods need these
builds.
² Raised in 1.4.1 (1.3.0: Fabric API 0.161.0+26.3, NeoForge 26.3.0.97): WTHIT needs Fabric API 0.165.2 or newer,
and GuideMe (needed by Powah!) needs NeoForge 26.3.0.100 or newer.
⁴ One file covers 26.1 to 26.1.2. It needs at least Fabric API 0.145.1+26.1 or NeoForge 26.1.0.19-beta; NeoForge
has only beta builds for 26.1 and 26.1.1. The partner runs on 26.1.2 use NeoForge 26.1.2.122, because current
partner mods need it.

Each Pipster file needs **at least** the Fabric Loader, Fabric API and NeoForge versions in this table; newer builds
for the same Minecraft version are allowed.

On Fabric, Team Reborn Energy is included in the Pipster file, so you do not need to install it
separately. Fabric API is required. Pipster needs the same Java version as your Minecraft version
(Java 21 for 1.21.x, Java 25 for 26.x); the official launcher sets this up on its own.

## Integrations

Pipster includes optional support for the mods below. They are never required. An integration is
included for a Minecraft version only if the other mod has a release for it. "Tested" means: the
Pipster file started together with that mod (client and dedicated server) and the integration
reported itself as active; for most of them the automated game tests also ran with the mod
installed. New in 1.5.0: The One Probe, EMI and Mod Menu (1.4.1: JEI, REI, WTHIT and Flan).

| Mod | Fabric | NeoForge |
|---|---|---|
| Jade | all versions | all versions |
| WTHIT (1.4.1) | all versions | all versions |
| JEI, REI (1.4.1) | all versions | all versions |
| EMI (1.5.0) | 1.21.1 | 1.21.1 |
| The One Probe (1.5.0) | 1.21.1, 26.1.2, 26.2, 26.3 (needs Forge Config API Port) | all versions ⁵ |
| Mod Menu (1.5.0, settings screen) | all versions | – (NeoForge has its own config button) |
| Flan (1.4.1) | all versions | all versions |
| CC: Tweaked | all versions | all versions ³ |
| Open Parties and Claims | all versions | all versions |
| FTB Chunks, FTB Teams | 1.21.1, 1.21.11, 26.1.2 ⁵ | 1.21.1, 1.21.11, 26.1.2 ⁵ |
| Permission nodes | all versions (with fabric-permissions-api, e.g. through LuckPerms) | all versions (NeoForge's built-in permission system) |

³ On 26.3 the partner runs use CC: Tweaked 1.121.0 (a beta), on both loaders. With Pipster 1.3.0, CC: Tweaked
1.120.3 did not start on NeoForge 26.3; 1.121.0 does. Open Parties and Claims works on NeoForge 26.3 since its
build 0.33.0 (tested with Pipster 1.2.0).
⁵ The 26.1 to 26.1.2 files carry every integration that exists for one of their versions. Fewer mods have builds for
26.1 and 26.1.1: there the partner runs cover Jade, REI, Open Parties and Claims, Mod Menu and the permission API on
Fabric, and Jade on NeoForge; everything else in the 26.1 to 26.1.2 files was tested on 26.1.2.

What each integration does is described in
[Resources and Compatibility](Resources-and-Compatibility#built-in-integrations).

## Partner mods tested with real jars

Since 1.1.0 the automated tests also run together with Storage Drawers, Energized Power, Sophisticated Storage,
Oritech, Powah!, Mekanism, Create, Applied Energistics 2 and Immersive Machinery wherever those exist. New in 1.5.0:
The One Probe (Fabric with Forge Config API Port) wherever it exists, EMI alone and with JEI (1.21.1), Mod Menu (Fabric,
all versions), Item Collectors (all versions except NeoForge 26.1, where it does not start), and on NeoForge 1.21.1
Industrial Foregoing, Draconic Evolution and Modern Industrialization. New in 1.4.1:
Tech Reborn (Fabric 1.21.1, 26.1.2, 26.2, 26.3), Carry On and Tom's Simple Storage (all five versions), and Powah!
also on NeoForge 26.2 and 26.3. See [Resources and Compatibility](Resources-and-Compatibility#tested) for the
versions and blocks.

## Moving worlds between versions

* **Updating Pipster from 1.5.0 to 1.5.1** needs no conversion; the save format is unchanged (upgrade test 1.5.0 → 1.5.1 passed on all seven Minecraft versions, Fabric and NeoForge, 14 of 14 runs, 2026-11-25).
* **Updating Pipster from 1.4.1 to 1.5.0** needs no conversion. The save format only gains optional keys (complete
  sets switch, items collected for a set, pipe colour, quantity rules, watched networks; the Cargo Loader saves
  nothing); pipes and ports without them behave as in 1.4.1 (upgrade test 1.4.1 → 1.5.0 passed on all ten files, both loaders; on Minecraft 26.1 and 26.1.1, which had no 1.3.0 or 1.4.1 file, 1.2.0 → 1.5.0 passed).
  One change: ports set to Both no longer pass items back to another Both block of the same or a lower priority, so
  existing Both setups fill by priority and then keep still.
* **Updating Pipster from 1.3.0 to 1.4.1** needs no conversion. The save format only gains optional keys (chosen
  face, separate out filter, card needs of a copy profile); ports without them behave as in 1.3.0 (upgrade test
  1.3.0 → 1.4.1 passed on all ten files). One change: fluids that are now in `#pipster:gaseous` (gases of Ad Astra, Modern
  Industrialization and Tech Reborn) become locked entries if they sit in the buffer of a fluid pipe. They are kept,
  never lost; see [Resources and Compatibility](Resources-and-Compatibility#gaseous-fluids-of-other-mods-141).
* **Updating Pipster from 1.2.0 to 1.3.0** keeps everything; no conversion is needed. The save format and the
  block state names did not change; 1.3.0 only changes how pipes look. Pipe sides at machines get their new flange
  on the first refresh. This was tested with a world written by 1.2.0 on all five Minecraft versions, both loaders.
* **Updating Pipster from 1.1.0 to 1.2.0** and **from 1.0.0 to 1.1.0** keeps everything as well (each tested with
  a world written by the older version).
* If your Minecraft version has no 1.5.1 file, stay on Pipster 1.2.0.

* Updating Minecraft (and using the matching Pipster file) keeps pipes, settings, buffers and
  channels. The save format is the same in all versions.
* Going back to an older Minecraft version is not supported by Minecraft itself.
* Moving a world between Fabric and NeoForge uses the same ids and data.
* Always back up your world before updating.
