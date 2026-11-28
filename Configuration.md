# Configuration

Server settings live in `config/pipster-server.properties` in the server directory. On a
singleplayer world, the integrated server uses the game directory's `config` folder. The file is
created with the defaults on the first start. Clients never receive this file.

Since 1.5.0 the settings can also be edited **in the game**: on Fabric through Mod Menu (optional), on NeoForge
through the mod list ("Config"). In the main menu the screen edits the file of the game folder. In single player
(not opened to LAN), saving applies most settings at once; settings marked with * (network limits and the pulse
amplifier) apply from the next world start. Opened to LAN the screen only shows the values; connected to a server it is
locked. Operators with the permission `pipster.admin` reload the file of a running server with
`/pipster config reload`: the settings that apply at once take effect, the command says how many others wait for the
next start.

The defaults are starting values. They are safe for most servers, but they are not performance
promises. Measure before and after you change them.

| Key | Default | Range | What it does |
|---|---:|---|---|
| `rebuildVisitsPerTick` | 4096 | 16 – 1,048,576 | How many pipe nodes a network rebuild may visit per tick. Large networks rebuild over several ticks. |
| `maxNetworkSize` | 65536 | 16 – 16,777,216 | Networks larger than this stop working and show "Network too large". |
| `syncMergeLimit` | 4096 | 0 – 1,048,576 | Up to this size, joining two networks is done immediately instead of spread over ticks. |
| `routeCacheEntries` | 1024 | 16 – 65,536 | Cached routes per network. |
| `routeVisitsPerTick` | 65536 | 64 – 16,777,216 | Work limit for finding new routes per tick. |
| `endpointAttemptsPerDimension` | 2048 | 16 – 1,048,576 | How many machine accesses one dimension may make per tick. |
| `slotVisitsPerDimension` | 32768 | 64 – 16,777,216 | How many inventory slots one dimension may look at per tick. |
| `endpointAttemptsServer` | 8192 | 16 – 4,194,304 | The same limit for the whole server. |
| `slotVisitsServer` | 131072 | 64 – 67,108,864 | The same limit for the whole server. |
| `portRefreshesPerTick` | 256 | 1 – 65,536 | How many ports may re-check their neighbour block per tick after changes. |
| `quarantineTicks` | 1200 | 20 – 72,000 | How long a misbehaving foreign block is paused (1200 ticks = 1 minute). |
| `acceptForeignPush` | true | true/false | Whether Extract/Both ports accept items, fluids and gas that other blocks push in (e.g. machines with auto-output). Energy pushes are always accepted. |
| `fabricEnergyPull` | true | true/false | Fabric only (1.1.0): Extract/Both energy ports actively pull energy. `false` = only accept pushes, as in 1.0.0. |
| `wrenchClassicControls` | false | true/false | 1.4.1: `true` restores the wrench controls of 1.3.0 (right-click opens the port screen, sneak + right-click disconnects an arm, left-click does nothing). `false` = right-click switches the port mode, sneak + right-click opens the port screen, left-click disconnects or reconnects an arm, sneak + left-click pastes the copy profile. See [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#classic-controls-pipster-130-and-older-or-server-option). |
| `dyeNetworkLimit` | 1024 | 1 – 65,536 | 1.5.0: sneak + right-click with a dye recolours a whole run of pipes up to this many; larger runs stay as they are. See [Pipes and Tiers](Pipes-and-Tiers#coloured-pipes-new-in-150). |
| `giveGuideOnFirstJoin` | true | true/false | 1.5.0: every player gets the Pipster Guide item once, the first time they join the world (stored per world). |
| `networkWarnings` | 1 | 0 – 2 | 1.5.0: chat warnings for networks watched with the Network Analyzer (sneak + right-click a pipe). 0 = off, 1 = the owners of the watched pipes, 2 = owners and operators. See [Troubleshooting](Troubleshooting). |
| `networkWarningSeconds` | 60 | 10 – 3,600 | 1.5.0: a watched network warns when one of its pipes stays at 95 % or more for this many seconds. |
| `networkWarningCooldown` | 600 | 10 – 86,400 | 1.5.0: at most one warning per network in this many seconds. |
| `lateHandlerRecheckTicks` | 100 | 0 – 72,000 | Fabric: how often a pipe side without a port next to a block re-checks whether the block now offers storage (0 = never). NeoForge is told by the loader. |
| `handlerRefreshTicks` | 200 | 0 – 72,000 | NeoForge: ports look up their neighbour's handler again after this many ticks, for blocks that never report changes (0 = never). |

### Pulse amplifier

See [Overcharge: Pulse Amplifier](Overcharge-Pulse-Amplifier). 1 E = 1 FE = 1 Team Reborn Energy unit. Invalid
combinations fall back to the defaults with a warning in the log.

| Key | Default | Range | What it does |
|---|---:|---|---|
| `amplifierBaseCapacity` | 1000000 | 1 – 2^40 | store of the amplifier alone (E) |
| `amplifierCapacityPerBank` | 1000000 | 0 – 2^40 | store added by each counted Capacitor Bank |
| `amplifierMaxBanks` | 8 | 0 – 64 | banks that count at most |
| `amplifierEfficiencyPercent` | 90 | 1 – 100 | share of the input that reaches the store |
| `amplifierMaxInput` | 16000 | 1 – 2^40 | input per tick (E/t) |
| `amplifierBasePulse` | 32000 | 1 – 2^40 | pulse limit without banks (E/t) |
| `amplifierPulsePerBank` | 4000 | 0 – 2^40 | pulse limit added by each counted bank (E/t) |

Keys that are missing in an older file are added with their defaults on the next start.

When a work limit is reached, ports show "Deferred (server work limit)" and continue the next
tick. Nothing is lost.

## Datapack options

* Fluid tag `#pipster:gaseous`: fluids in this tag travel in gas pipes, see
  [Resources and Compatibility](Resources-and-Compatibility#gaseous-fluids-of-other-mods-141). Default content
  since 1.4.1: optional entries for gaseous fluids of Ad Astra, Modern Industrialization and Tech Reborn (they load
  without these mods). A datapack with `"replace": true` and an empty list restores the empty tag of 1.3.0.
* Block tag `#pipster:energy_no_insert` (1.1.0): ports never push energy into these blocks. Default content: the
  reactor parts of Powah! (they would send the energy back into the reactor).
* Block tag `#pipster:no_extract` (1.4.1): Pipster never takes anything out of these blocks; ports and tesseract
  sides still put things in and take what the block pushes out. Default content: the crafter (its slots are the
  crafting grid; it pushes the result out of its front). A datapack with `"replace": true` and an empty list
  restores the behaviour of 1.3.0.
* Block tag `#pipster:insert_one_by_one` (1.4.1): items go into these blocks one at a time, so a block that decides
  per item which slot it fills sees every single item, like from a hopper. Default content: the crafter (it fills
  its grid evenly only item by item).
* Block tag `#pipster:complete_sets` (1.5.0): ports at these blocks can switch to "complete sets only" (items are
  collected and put in only as a whole set, one per slot). Default content: the crafter. See
  [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#port-settings).
* Block tag `#pipster:extract_warning` (1.1.0): Extract ports at these blocks show a warning that they may pull
  storage media out. Default content: AE2 ME Drive, ME Chest, IO Port, Mekanism QIO Drive Array.
* All recipes can be replaced with a datapack. Colouring pipes in the crafting grid uses the special recipe type
  `pipster:pipe_dyeing` (1.5.0); remove `data/pipster/recipe/pipe_dyeing.json` to switch it off. Upgrade recipes use the recipe type
  `pipster:empty_contents_shaped`, which works like a normal shaped recipe but refuses pipes that
  still carry content.
