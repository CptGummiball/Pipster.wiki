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

## Measured numbers

### 1.4.1 compared with 1.3.0

1.4.1 adds port settings and integrations; the transport code only gained the face choice, the separate out filter
and the crafter rule. To check that, 1.3.0 and the development build of 1.4.1 **without the crafter rule** ran in
alternating order on 2026-11-14 on the machine described below,
scene "50,000 pipes, 500 active ports" (8 rounds each on 1.21.1, 4 rounds each on 26.3; each run 1 minute warm-up
and 5 minutes of measurement). Medians of Pipster's own time per tick:

| Minecraft / loader | Mean, 1.3.0 → 1.4.1 | p95, 1.3.0 → 1.4.1 |
|---|---|---|
| 1.21.1 Fabric | 2.73 → 2.75 ms | 4.27 → 4.32 ms |
| 1.21.1 NeoForge | 2.60 → 2.50 ms | 4.20 → 4.10 ms |
| 26.3 Fabric | 2.70 → 2.66 ms | 4.28 → 4.27 ms |
| 26.3 NeoForge | 2.72 → 2.98 ms | 4.69 → 4.89 ms |

* **No measurable difference** on any of the four. On every one of them each version was faster in some rounds and
  slower in others; the +10 % on 26.3 NeoForge comes from a single round.
* On 1.21.1, from the fifth round on, **both** versions were about 0.8 ms slower than in the first four rounds (cause
  not found). The alternating order spreads this evenly over both versions, but it is why absolute numbers from
  different evenings, like the 1.2.0 numbers below, should not be compared directly.
* The crafter rule (`#pipster:no_extract`) was added after this measurement: one block tag check when a port looks
  up its target block. It was not measured separately.
* 1.3.0 was not measured on its own: it only changed models, textures and the refresh of the port screen.

### 1.2.0 compared with 1.1.0

Pipster 1.2.0 does the same work with fewer steps and much less memory per tick: the budgets of a route are built
once per route, the budgets of one transfer are booked in one call, and pipe buffers tell their neighbours about
changes once per tick instead of after every single change. Throughput, limits and results are the same as in 1.1.0.

Measured on 2026-10-31 on the machine described below, scene "50,000 pipes, 500 active ports". 1.1.0 and 1.2.0 ran
in alternating order through the night (8 rounds each on 1.21.1, 4 rounds each on 26.3; each run 1 minute warm-up
and 5 minutes of measurement). Medians of Pipster's own time per tick:

| Minecraft / loader | Mean, 1.1.0 → 1.2.0 | p95, 1.1.0 → 1.2.0 |
|---|---|---|
| 1.21.1 Fabric | 3.38 → 2.99 ms (−11 %) | 4.95 → 4.40 ms (−11 %) |
| 1.21.1 NeoForge | 3.03 → 2.73 ms (−10 %) | 4.52 → 4.17 ms (−8 %) |
| 26.3 Fabric | −11 % | −10 % |
| 26.3 NeoForge | no measurable change | no measurable change |

* On 1.21.1, 1.2.0 was faster in every one of the 8 rounds on both loaders. On 26.3 Fabric the result points the same
  way, but 4 rounds are only an indication.
* Memory allocated per tick in the same scene, 1.21.1 Fabric: 564 KB with 1.1.0, 236 KB with 1.2.0.
* The 26.3 servers were slower that night for **both** versions than in the 1.1.0 measurement below (cause not
  found), so only the relative change is given for 26.3.

### 1.1.0 measurement

Measured for Pipster 1.1.0 on 2026-10-26 on one machine: Intel Core i7-13700H (20 threads), 32 GB RAM,
Windows 11 (power mode "best performance", nothing else running), dedicated server without other mods,
Minecraft 1.21.1 (Java 21) and 26.3 (Java 25). Each scene ran 3 times: 1 minute warm-up, then 5 minutes (6000
ticks) of measurement. "p95" is the time per tick that 95 % of ticks stayed under. The ranges cover the 3 runs.

| Scene | 1.21.1 Fabric | 1.21.1 NeoForge | 26.3 Fabric | 26.3 NeoForge |
|---|---|---|---|---|
| 10,000 idle pipes | 0.006 – 0.010 ms | 0.007 – 0.013 ms | 0.005 – 0.009 ms | 0.005 – 0.010 ms |
| 10,000 pipes, 100 active ports | 0.91 – 1.19 ms | 1.06 – 1.08 ms | 0.81 – 0.98 ms | 1.14 – 1.19 ms |
| 50,000 pipes, 500 active ports | 4.95 – 5.01 ms | 4.41 – 4.47 ms | 3.42 – 3.53 ms | 3.84 – 3.88 ms |
| a 6,400-pipe network split in two | 0.008 – 0.015 ms | 0.007 – 0.013 ms | 0.006 – 0.011 ms | 0.006 – 0.011 ms |
| splitting and merging every second | 0.041 – 0.064 ms | 0.028 – 0.064 ms | 0.024 – 0.032 ms | 0.022 – 0.032 ms |

All values are Pipster's own time per tick (p95). A Minecraft tick has a budget of 50 ms. The whole server tick of
26.3 is 2 to 3 times higher than that of 1.21.1 even without Pipster; that is vanilla's own load.

Compared with 1.0.0 (same machine, same mode): with 100 active ports Pipster 1.1.0 is faster on Fabric and slightly
slower on NeoForge (it does more checks for blocks of other mods); with 50,000 pipes it is clearly faster on 26.3 Fabric and about the same elsewhere. 1.21.1 Fabric
with 50,000 pipes sits right at 5 ms in both versions.

**These numbers apply only to this machine and these scenes.** Other hardware, other mods, slow machines at the
ends of pipes and very large bases change them. They are not a promise of 20 TPS.

How it was measured: each scene was set up on a fresh dedicated server without other mods. After one minute of
warm-up, the time Pipster needs per tick and the time of the whole server tick were recorded. Single slow ticks (for
example garbage collection) appear in the maximum, not in p95. With a claim mod installed, each port adds one claim
check every 30 seconds; that was not measured separately.

## Tips for large bases

* Prefer a few busy ports over many ports that rarely have work.
* Use higher tiers instead of many parallel low-tier lines.
* Filters are cheap, but hundreds of rules on every port add up.
* If a network shows "Network too large", split it with the wrench (left-click an arm; with classic controls
  sneak + right-click an arm).
