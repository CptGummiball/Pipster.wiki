# Performance

## How Pipster keeps servers fast

* **No work per pipe.** Pipes do not tick. The server keeps one transport graph per dimension
  and resource type and only works on ports that have something to do.
* **Bounded work per tick.** Network rebuilds, route searches and machine accesses all have a
  per-tick limit (see [Configuration](Configuration)). Big changes are spread over several
  ticks instead of freezing the server.
* **Idle ports back off.** A port that finds nothing to move waits longer and longer before it
  tries again (up to about 3 seconds), with a little randomness so ports do not all wake up in
  the same tick.
* **No chunk loading.** Pipster never loads chunks and never scans the world.
* **Nothing is simulated on the client.** Clients only render pipe shapes.

## Measured numbers (Pipster 1.5.0)

Measured on 2026-11-22 with the 1.5.0 release jars on one machine: laptop with Intel Core i7-13700H (14 cores,
20 threads), 32 GB RAM, Windows 11 Home, power mode "best performance" on mains power. Dedicated server without other
mods, 8 GB heap; Minecraft 1.21.1 with Java 21, Minecraft 26.3 with Java 25. Every scene ran 3 times; the tables show
the range over the 3 runs.

Pipster 1.5.1 was not measured again: it only fixes the server freeze of 1.5.0 and changes nothing else in the
transport (decision cptgummiball 2026-11-25). The numbers below are those of 1.5.0.

**These numbers apply only to this machine and these scenes.** Other hardware, other mods, slow machines at the
ends of pipes and very large bases change them. They are not a promise of 20 TPS.

### In short

* **Idle pipes cost practically nothing:** 10,000 pipes without work need about 0.01 ms per tick.
* **Busy networks stay small against the 50 ms of a tick:** 500 active ports on 50,000 pipes need 3 – 5 ms on average
  (p95 at most 7.4 ms); the mixed scene with items, fluids, gas, energy, quantity rules, tesseracts and crafters
  needs about 2 ms (p95 at most 6 ms).
* **Building and changing networks is cheap:** splitting a 6,400-pipe network costs about 0.01 ms per tick, splitting
  and merging it every second about 0.03 ms.
* On NeoForge Pipster allocates about three times as much memory per tick in the item scenes as on Fabric (for
  example 164 KB instead of 57 KB with 100 active ports). The time per tick differs much less (on 26.3 up to about a
  quarter more on NeoForge, on 1.21.1 no clear difference).

### The scenes

| Scene | What it does |
|---|---|
| 10,000 idle pipes | 125 straight rows of 80 item pipes with nothing attached; nothing to move. |
| 10,000 pipes, 100 active ports | 50 Reinforced item pipe lines of 78 pipes, each with an Extract port on a full chest and an Insert port on an empty chest (2 active ports per line); the source chests are refilled every 10 seconds outside the measured time. Idle rows fill up to 10,000 pipes. |
| 50,000 pipes, 500 active ports | The same with 250 lines; idle rows fill up to 50,000 pipes. |
| mixed: 20,000 pipes, 460 active ports | 80 item lines in two colours (refill, minimum and allowlist rules, some without card), 40 fluid lines, 40 gas lines, 40 energy lines, 20 crafters with complete sets, 10 pairs of Resonant Tesseracts on private channels, and coloured idle pipes up to 20,000 pipes. Sources are refilled outside the measured time. |
| a 6,400-pipe network split in two | One pipe in the spine of a comb-shaped network of about 6,400 pipes is broken once; the network falls into two halves and Pipster rebuilds it in bounded steps. |
| splitting and merging every second | The same pipe is broken and placed again every 20 ticks (once per second) during the whole measurement. |

Since 1.5.0 the active scenes run Extract → Insert with an endless source. Before, two "Both" ports passed items
back and forth; since 1.5.0 two "Both" ports of the same priority no longer do that, so the old scenes stood still.
The earlier measurements (1.1.0, 1.2.0 compared with 1.1.0, 1.4.1 compared with 1.3.0) were removed because they
cannot be compared with these.

### Results

**Pipster's own time per tick, mean** (range over the 3 runs):

| Scene | 1.21.1 Fabric | 1.21.1 NeoForge | 26.3 Fabric | 26.3 NeoForge |
|---|---|---|---|---|
| 10,000 idle pipes | 0.005 – 0.012 ms | 0.006 – 0.010 ms | 0.006 – 0.009 ms ¹ | 0.007 – 0.011 ms ¹ |
| 10,000 pipes, 100 active ports | 0.71 – 1.25 ms | 0.88 – 0.90 ms | 0.78 – 0.90 ms ¹ | 1.00 – 1.04 ms ¹ |
| 50,000 pipes, 500 active ports | 2.85 – 4.54 ms | 4.24 – 4.30 ms | 3.82 – 4.13 ms ¹ | 4.81 – 5.02 ms ¹ |
| mixed: 20,000 pipes, 460 active ports | 1.99 – 2.99 ms | 1.82 – 2.14 ms ¹ | 1.99 – 2.22 ms ¹ | 1.73 – 2.28 ms ¹ |
| a 6,400-pipe network split in two | 0.006 – 0.009 ms | 0.006 – 0.012 ms | 0.009 – 0.016 ms ¹ | 0.007 – 0.011 ms ¹ |
| splitting and merging every second | 0.021 – 0.028 ms | 0.024 – 0.027 ms ¹ | 0.029 – 0.038 ms ¹ | 0.022 – 0.026 ms ¹ |

**Pipster's own time per tick, p95:**

| Scene | 1.21.1 Fabric | 1.21.1 NeoForge | 26.3 Fabric | 26.3 NeoForge |
|---|---|---|---|---|
| 10,000 idle pipes | 0.007 – 0.021 ms | 0.008 – 0.014 ms | 0.008 – 0.014 ms ¹ | 0.012 – 0.018 ms ¹ |
| 10,000 pipes, 100 active ports | 1.57 – 1.79 ms | 1.22 – 1.25 ms | 1.40 – 1.69 ms ¹ | 1.72 – 1.78 ms ¹ |
| 50,000 pipes, 500 active ports | 4.53 – 6.47 ms | 5.10 – 5.32 ms | 5.92 – 6.01 ms ¹ | 7.32 – 7.37 ms ¹ |
| mixed: 20,000 pipes, 460 active ports | 2.86 – 6.03 ms | 2.85 – 2.95 ms ¹ | 3.24 – 3.62 ms ¹ | 3.59 – 3.94 ms ¹ |
| a 6,400-pipe network split in two | 0.009 – 0.014 ms | 0.010 – 0.019 ms | 0.014 – 0.025 ms ¹ | 0.010 – 0.019 ms ¹ |
| splitting and merging every second | 0.042 – 0.061 ms | 0.048 – 0.053 ms ¹ | 0.043 – 0.057 ms ¹ | 0.030 – 0.045 ms ¹ |

**Pipster's own time per tick, p99:**

| Scene | 1.21.1 Fabric | 1.21.1 NeoForge | 26.3 Fabric | 26.3 NeoForge |
|---|---|---|---|---|
| 10,000 idle pipes | 0.010 – 0.034 ms | 0.012 – 0.044 ms | 0.015 – 0.027 ms ¹ | 0.016 – 0.029 ms ¹ |
| 10,000 pipes, 100 active ports | 1.88 – 2.04 ms | 1.42 – 1.52 ms | 1.71 – 1.98 ms ¹ | 2.03 – 2.08 ms ¹ |
| 50,000 pipes, 500 active ports | 5.73 – 6.91 ms | 5.77 – 6.15 ms | 6.41 – 6.43 ms ¹ | 8.02 – 8.12 ms ¹ |
| mixed: 20,000 pipes, 460 active ports | 3.26 – 9.73 ms | 3.16 – 3.35 ms ¹ | 3.77 – 4.35 ms ¹ | 4.17 – 4.51 ms ¹ |
| a 6,400-pipe network split in two | 0.015 – 0.025 ms | 0.016 – 0.038 ms | 0.018 – 0.046 ms ¹ | 0.016 – 0.038 ms ¹ |
| splitting and merging every second | 0.43 – 0.80 ms | 0.50 – 0.94 ms ¹ | 0.85 – 1.02 ms ¹ | 0.51 – 0.57 ms ¹ |

**Whole server tick, p95** (Minecraft and Pipster together; the world holds nothing but the scene):

| Scene | 1.21.1 Fabric | 1.21.1 NeoForge | 26.3 Fabric | 26.3 NeoForge |
|---|---|---|---|---|
| 10,000 idle pipes | 0.22 – 0.46 ms | 0.36 – 0.40 ms | 0.89 – 1.31 ms ¹ | 1.30 – 1.34 ms ¹ |
| 10,000 pipes, 100 active ports | 1.99 – 2.24 ms | 1.51 – 1.62 ms | 2.54 – 2.97 ms ¹ | 2.64 – 3.15 ms ¹ |
| 50,000 pipes, 500 active ports | 4.96 – 6.96 ms | 5.56 – 5.95 ms | 7.14 – 7.33 ms ¹ | 8.34 – 8.45 ms ¹ |
| mixed: 20,000 pipes, 460 active ports | 3.14 – 7.21 ms | 3.16 – 3.24 ms ¹ | 4.35 – 5.01 ms ¹ | 4.91 – 5.16 ms ¹ |
| a 6,400-pipe network split in two | 0.26 – 0.30 ms | 0.36 – 0.60 ms | 1.40 – 1.52 ms ¹ | 1.04 – 1.36 ms ¹ |
| splitting and merging every second | 0.32 – 0.50 ms | 0.33 – 0.36 ms ¹ | 1.12 – 1.51 ms ¹ | 1.10 – 1.25 ms ¹ |

**Memory allocated by Pipster per tick:**

| Scene | 1.21.1 Fabric | 1.21.1 NeoForge | 26.3 Fabric | 26.3 NeoForge |
|---|---|---|---|---|
| 10,000 idle pipes | 0.10 – 0.20 KB | 0.10 – 0.20 KB | 0.10 – 0.20 KB ¹ | 0.10 – 0.20 KB ¹ |
| 10,000 pipes, 100 active ports | 56.8 – 56.9 KB | 164.6 KB | 53.0 – 53.1 KB ¹ | 150.2 KB ¹ |
| 50,000 pipes, 500 active ports | 282.5 KB | 819.6 KB | 258.0 – 258.1 KB ¹ | 755.2 KB ¹ |
| mixed: 20,000 pipes, 460 active ports | 253.1 – 253.2 KB | 447.9 – 448.1 KB ¹ | 260.3 – 260.4 KB ¹ | 428.6 – 428.8 KB ¹ |
| a 6,400-pipe network split in two | 0.10 – 0.20 KB | 0.10 – 0.20 KB | 0.10 – 0.20 KB ¹ | 0.10 – 0.20 KB ¹ |
| splitting and merging every second | 2.00 KB | 2.00 KB ¹ | 2.00 KB ¹ | 2.00 KB ¹ |

**Work done per tick** (median over the measured ticks):

| Scene | Ports serviced | Transfers | Networks |
|---|---|---|---|
| 10,000 pipes, 100 active ports | 50 | 50 | 127 item networks |
| 50,000 pipes, 500 active ports | 250 | 250 | 632 item networks |
| mixed: 20,000 pipes, 460 active ports | 148 | items 61.4, fluids 1, gas 40, energy 40 (26.3: energy 80) | 275: 155 item, 40 fluid, 40 gas, 40 energy |

On 26.3 the counter shows 80 energy transfers per tick for the same 40 cable lines; this was not examined further.

¹ **Measured while another project was being built on the same computer.** From 18:18 on (local time) builds of
another mod ran on this machine during the night run; compile work was visible at least during "10,000 pipes,
100 active ports" and "mixed" on 26.3 Fabric and during "mixed" on 26.3 NeoForge. cptgummiball decided to keep these
numbers with this note instead of measuring again. The three runs of these scenes agree with each other about as
well as the runs of the other scenes, but an influence cannot be ruled out; for the same reason, compare 1.21.1 and
26.3 with care.

**Notes**

* Runs of the same scene differ even on a quiet machine: on 1.21.1 Fabric the second run of "mixed" was slower (p99
  9.7 ms instead of 3 – 4 ms) and the third run of "50,000 pipes, 500 active ports" faster than the first two. Both
  happened before the other work started.
* Single slow ticks (for example garbage collection) appear in the maximum, not in p95: Pipster's slowest single tick
  was 35 ms (1.21.1 Fabric, mixed, second run), the slowest whole server tick 108 ms (1.21.1 Fabric, 100 active ports,
  third run).
* The whole server tick on 26.3 is about 0.5 – 1 ms slower than on 1.21.1 even with idle pipes, while Pipster's own
  time is the same there; the difference lies outside Pipster (all 26.3 scenes carry note ¹).

How it is measured: each scene is set up on a fresh dedicated server. After one minute of warm-up, the time Pipster
needs per tick and the time of the whole server tick are recorded for five minutes (6,000 ticks). "p95" is the time
per tick that 95 % of ticks stayed under, "p99" the same for 99 %. A Minecraft tick has a budget of 50 ms.

## Tips for large bases

* Prefer a few busy ports over many ports that rarely have work.
* Use higher tiers instead of many parallel low-tier lines.
* Filters are cheap, but hundreds of rules on every port add up.
* If a network shows "Network too large", split it with the wrench (left-click an arm; with classic controls
  sneak + right-click an arm).
