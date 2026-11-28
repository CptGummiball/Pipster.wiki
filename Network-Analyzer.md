# Network Analyzer

<!-- Generated from docs/guide/en_us/ports/network_analyzer.md by tools/assetgen/guide.py --wiki (Pipster 1.5.1): edit the guide source, not this page. -->

Stop guessing, find your bottlenecks. When a machine gets nothing, the analyzer shows which pipe limits the network, which port is blocked and why, instead of you checking the whole build.

![The analyzer in hand: the red Copper segment at 100 % limits the whole Resonant line](https://raw.githubusercontent.com/CptGummiball/Pipster/main/images/showcase/network-analyzer.jpg)

The **Network Analyzer** shows what a whole network is doing, not just one port.

*Recipe: see JEI, REI or EMI.* ([Network Analyzer](Recipes))

**In the hand:** look at a pipe. Every pipe of that network within 24 blocks shows a small coloured dot:

- **grey**: nothing went through in the last 5 seconds,
- **green**: below half of what this pipe can carry,
- **yellow**: busy,
- **red**: full (95 % or more): this pipe is a bottleneck.

The line above the hotbar explains the pipe you look at, for example "T2 segment at 100 %: limits the T5 network", and
names a port of that pipe that is not moving and why.

**Right-click** opens the report (on a pipe it also picks that pipe's network):

- **Overview:** what the network delivered per second, the busiest segment with its position, how many ports are moving,
  waiting or blocked, and the five most loaded segments.
- **Problems:** every port that is blocked (with the same reason as in the port screen) or set up in a way that cannot
  work: an allowlist without an active rule, rules the card does not unlock, a quantity rule that does nothing in that
  mode, rule card settings without a rule card, a minimum amount on a port that never takes anything out.
- **Failed checks:** how often ports could not deliver in the last 5 seconds, by cause.

The server only measures a network while someone holds the analyzer and looks at it, so it costs nothing otherwise. You
only see networks at pipes where you may build. Values are measured, not promised: they show the last 5 seconds.

**Network warnings:** sneak + right-click a pipe with the analyzer to watch its network (again to stop). The owner of the
pipe then gets a chat message when a pipe of that network stays full (95 % or more) for a minute, a port is quarantined,
or the network is larger than the server allows; at most one message per network every 10 minutes. Only watched
networks are measured for this. Servers can change who is told and the times (`networkWarnings`,
`networkWarningSeconds`, `networkWarningCooldown`).

![The report: throughput, busiest segment and the most loaded segments](https://raw.githubusercontent.com/CptGummiball/Pipster/main/images/showcase/analyzer-report.jpg)

## See also

* [The status line and the test run](Ports-and-the-Conduit-Wrench#the-status-line): why a single port moves nothing
* [Comparator signal](Ports-and-the-Conduit-Wrench#comparator-signal-new-in-150): a redstone signal when a pipe cannot deliver
* [Troubleshooting](Troubleshooting): every reason, step by step
* [Configuration](Configuration): `networkWarnings`, `networkWarningSeconds`, `networkWarningCooldown`
* [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench): all other port settings
