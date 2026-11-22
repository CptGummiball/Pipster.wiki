# FAQ

### My pipe is connected, but nothing moves.

New ports start in **Insert** mode (network → block). At least one port must be set to
**Extract** or **Both** so resources can enter the network: right-click the port with the Conduit
Wrench to switch the mode. Sneak + right-click opens the port screen; its status line tells you what
is missing ("Source empty", "No targets", "Filter blocks", ...). Since 1.5.0 a click on that status line starts a
**test run**: the port plays its next transfer through without moving anything and says exactly where it stops. The
[Troubleshooting](Troubleshooting) page goes through every cause step by step. With classic controls (Pipster 1.3.0
and older, or the server option `wrenchClassicControls`) a plain right-click opens the port screen; set the mode
there.

### My generator on Fabric does not fill the cable.

Set the cable's port at the generator to **Extract** or **Both**. Since 1.1.0 such a port also pulls energy
actively (config `fabricEnergyPull`), so even generators that push to the wrong side or not at all work. New ports
next to a block that only gives start in Extract on their own.

### Where is the bottleneck in my network?

Hold the **Network Analyzer** (1.5.0; Conduit Wrench + comparator + glass pane). Every pipe of the network you look
at shows a dot: grey (idle), green, yellow, red (full). A red Copper pipe in a Quantum line is your bottleneck.
Right-click for a report; sneak + right-click to get a chat warning when a pipe of that network stays full. See
[Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#network-analyzer-new-in-150).

### Can pipes load and unload minecarts?

Yes, since 1.5.0 with the **Cargo Loader**: put it under the rail (or under water for chest boats) and connect pipes
to it like to a chest. It serves the chest minecart, hopper minecart or chest boat right above it. See
[Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#cargo-loader-new-in-150).

### Why is my Quantum line so slow?

Throughput is limited per pipe segment. One lower-tier segment somewhere in the path limits the
whole path. Upgrade it with a bolt.

### Can I put different pipe kinds in one block?

No. One block holds one pipe kind. Place pipes of different kinds next to each other; they do
not connect to each other.

### I broke a pipe and my items are gone!

They are inside the dropped pipe item. The tooltip says "Contains buffered resources". Place
the pipe again to release them. (Pipes only hold items when a machine pushed them in and the
targets were full; normally nothing waits inside a pipe.)

### Why can't I craft my pipes into the next tier?

Pipes that still hold buffered content are rejected by the upgrade recipes, so crafting never
deletes resources. Place them to empty them first, or upgrade placed pipes with a bolt.

### My tesseract says "offline".

Either the chunk of another member is not loaded, you lost access to the channel (for example
you left the team of its owner), or the channel was deleted. Tesseracts never load chunks on
their own.

### Can I send items to another dimension?

Yes, with Quantum Tesseracts on both ends. Resonant Tesseracts only work within one dimension.

### My cauldron does not empty into the pipe.

A cauldron only gives out whole levels. Copper and Reinforced fluid pipes move less than that per
tick, so nothing moves and the port says "Source only gives larger portions". Use Precision fluid
pipes or better. Tanks of other mods work with every tier.

### The port says "Protected by a claim".

The block next to the pipe is in a claim (Open Parties and Claims or FTB Chunks) that protects it
against you. Ask the owner to add you to their party or team, or place the pipe inside their
claim with their permission.

### My friend and I want to share our tesseract channels.

Join the same FTB Teams team or Open Parties and Claims party. Teammates share channels,
tesseracts and pipes, also the ones placed earlier. Without a team mod, invite each other on the
channel ("Invited players").

### Can a computer control my pipes?

With CC: Tweaked, yes. Computers can always read a pipe; to let them switch a port, set its
redstone button to "Comp.". See [Resources and Compatibility](Resources-and-Compatibility#cc-tweaked).

### Do Mekanism gases work in gas pipes?

Yes, since 1.1.0 on NeoForge 1.21.1 with Mekanism 10.7 (the only version with a Mekanism release). See
[Resources and Compatibility](Resources-and-Compatibility#mekanism).

### My machine pushes items out, but the pipe next to it shows no port

The machine has no storage of its own on that side (AE2 Export Bus, Create funnel, Oritech pipes). Right-click the
pipe side with the Conduit Wrench and set it to **Accept**, see
[Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#accept-port-new-in-110).

### Right-click with the wrench no longer opens the port screen.

Since 1.4.1 a right-click on a port switches its mode. **Sneak + right-click** opens the port screen,
**left-click** disconnects an arm. A server can bring back the controls of 1.3.0 with
`wrenchClassicControls=true`, see [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#classic-controls-pipster-130-and-older-or-server-option).

### My left-click with the wrench does not break the pipe.

On purpose since 1.4.1: left-click disconnects or reconnects an arm; with classic controls it does nothing. To
remove a pipe, sneak + right-click its centre with the wrench, or break it without the wrench. (In 1.3.0 and older a
left-click with the wrench broke the pipe like any item.)

### My brewing stand does not take the ingredient from the pipe.

A brewing stand takes ingredients only from the top. Open the port screen and set the "Face" button to
"Face: top" (since 1.4.1), see
[Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#face-of-the-target-block-new-in-140).

### My pipe does not take the ingredients out of my crafter.

Since 1.4.1 that is on purpose: Pipster never empties a crafter's crafting grid. The crafter has no output slot; it
pushes the result out of its front when it crafts. Put a port in Extract or Both at the crafter's **front** to
collect the result. See [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#crafters-new-in-141). A
datapack can change this (block tag `#pipster:no_extract`).

### Can a port put one thing in and take another thing out?

Yes, since 1.4.1: set the port to **Both** and switch the filter button to "Filter: in" / "Filter: out", see
[Filter and Rule Cards](Filter-and-Rule-Cards#separate-filters-for-insert-and-extract).

### My oxygen (or steam) from another mod moves in gas pipes now, not in fluid pipes.

Since 1.4.1 gaseous fluids of Ad Astra, Modern Industrialization and Tech Reborn are in `#pipster:gaseous`. Use
gas pipes for them. A datapack can replace the tag with an empty list to restore the old behaviour, see
[Resources and Compatibility](Resources-and-Compatibility#gaseous-fluids-of-other-mods-140).

### Does Pipster work with mod X?

If mod X offers the standard item, fluid or energy interfaces of your loader, very likely yes.
Jade, WTHIT, JEI, REI, CC: Tweaked, Open Parties and Claims, FTB Chunks, Flan, FTB Teams and permission mods have
extra support built in. Please report problems with other mods.

### How do I tell the pipes and tiers apart?

Since 1.3.0 the tube shows the kind: square copper tube = items, round iron-grey tube = fluids,
round petrol (dark teal) tube = gas, narrow anthracite cable with rings = energy. The colour of the
node in the middle and of the flange shows the tier: copper, gold, emerald, lapis, amethyst and (energy
only) redstone red. See [Pipes and Tiers](Pipes-and-Tiers#how-to-recognise-a-pipe-new-look-in-130).

### Is there a single jar for all versions?

No, on purpose. Since 1.3.0 there is one file per Minecraft version and loader, for 1.21.1, 1.21.11, 26.2 and
26.3. The only exception (since 1.5.0) is one file per loader for 26.1, 26.1.1 and 26.1.2: these three versions are
the same for Pipster, and the file was tested unchanged on each of them. See [Supported Versions](Supported-Versions).

### My Minecraft version has no 1.5.0 file.

Use Pipster 1.2.0 (Minecraft 1.21.2 to 1.21.10); it stays available for 1.21.1 to 26.3 and keeps working. Builds for further
versions only come back if enough players ask for them in the
[issue tracker](https://github.com/CptGummiball/Pipster/issues).

### The port screen still says "offline" although the chunk is loaded.

Fixed in 1.3.0: the status line now updates while the screen is open. In 1.2.0 and older, close and
open the screen again.

### Can I use Pipster in my modpack?

Yes. Anyone may use Pipster in a modpack, public or private, free or paid, and ship the Pipster
jar with it, as long as the jar files stay exactly as published. Pipster is not open source:
modifying, decompiling or re-uploading it outside a modpack is not allowed. See
[License and Permissions](License-and-Permissions).

### Can I make videos or streams with Pipster?

Yes, no need to ask.

### Can I translate Pipster or make a resource pack for it?

Translations and changed textures need permission. Please open a
[permission request](https://github.com/CptGummiball/Pipster/issues/new?template=permission_request.yml).

### Can I make an add-on for Pipster?

Yes, if your mod uses the [API](For-Mod-Developers) and does not contain Pipster files. Players
install Pipster separately. For anything beyond that, open a
[permission request](https://github.com/CptGummiball/Pipster/issues/new?template=permission_request.yml).

### Where do I download Pipster?

Only on Modrinth and CurseForge. Files from other sources are not official.
