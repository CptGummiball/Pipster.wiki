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

**Still pending.** Pipster 1.5.0 was released before its measurement; the numbers follow here. The earlier
measurements (1.1.0, 1.2.0 compared with 1.1.0, 1.4.1 compared with 1.3.0) were removed: since 1.5.0 the scenes with
active ports run Extract → Insert with an endless source (two "Both" ports of the same priority no longer pass items
back and forth), and the new scene `mixed` combines items, fluids, gas, energy, quantity rules, tesseracts, colours
and crafter sets. Old and new numbers can therefore not be compared.

**These numbers apply only to this machine and these scenes.** Other hardware, other mods, slow machines at the
ends of pipes and very large bases change them. They are not a promise of 20 TPS.

How it is measured: each scene is set up on a fresh dedicated server without other mods. After one minute of
warm-up, the time Pipster needs per tick and the time of the whole server tick are recorded for five minutes (6,000
ticks). "p95" is the time per tick that 95 % of ticks stayed under; single slow ticks (for example garbage collection)
appear in the maximum, not in p95. A Minecraft tick has a budget of 50 ms.

## Tips for large bases

* Prefer a few busy ports over many ports that rarely have work.
* Use higher tiers instead of many parallel low-tier lines.
* Filters are cheap, but hundreds of rules on every port add up.
* If a network shows "Network too large", split it with the wrench (left-click an arm; with classic controls
  sneak + right-click an arm).
