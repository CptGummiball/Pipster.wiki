# FAQ

### My pipe is connected, but nothing moves.

New ports start in **Insert** mode (network → block). At least one port must be set to
**Extract** or **Both** so resources can enter the network. Open the port with the Conduit
Wrench; the status line tells you what is missing ("Source empty", "No targets", "Filter
blocks", ...).

### My generator on Fabric does not fill the cable.

Set the cable's port at the generator to **Extract** or **Both**. Since 1.1.0 such a port also pulls energy
actively (config `fabricEnergyPull`), so even generators that push to the wrong side or not at all work. New ports
next to a block that only gives start in Extract on their own.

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

### Does Pipster work with mod X?

If mod X offers the standard item, fluid or energy interfaces of your loader, very likely yes.
Jade, CC: Tweaked, Open Parties and Claims, FTB Chunks, FTB Teams and permission mods have extra
support built in. Please report problems with other mods.

### How do I tell the pipes and tiers apart?

Since 1.3.0 the tube shows the kind: square copper tube = items, round iron-grey tube = fluids,
round petrol (dark teal) tube = gas, narrow anthracite cable with rings = energy. The colour of the
node in the middle and of the flange shows the tier: copper, gold, emerald, lapis, amethyst and (energy
only) redstone red. See [Pipes and Tiers](Pipes-and-Tiers#how-to-recognise-a-pipe-new-look-in-130).

### Is there a single jar for all versions?

No, on purpose. Since 1.3.0 there is one file per Minecraft version and loader, for 1.21.1, 1.21.11,
26.1.2, 26.2 and 26.3. See [Supported Versions](Supported-Versions).

### My Minecraft version has no 1.3.0 file.

Use Pipster 1.2.0; it stays available for 1.21.1 to 26.3 and keeps working. Builds for further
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
