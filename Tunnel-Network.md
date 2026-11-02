# Tunnel Network

The tunnel network is an optional system of underground routes on the world map. Your colonists ride minecarts through the tunnels between your colony and tunnel access points. On the way, the caravan can stop for events in the dark.

The information on this page is for RimWorld 1.7.

**Needs:** no DLC. Some event content changes with Biotech, Ideology or Royalty (see [Events in the tunnels](#events-in-the-tunnels)).

This page has these parts:

1. [Turn on tunnels](#turn-on-tunnels)
2. [The network on the world map](#the-network-on-the-world-map)
3. [Travel through the tunnels](#travel-through-the-tunnels)
4. [Events in the tunnels](#events-in-the-tunnels)
5. [Settings](#settings)
6. [For the streamer: an old save](#for-the-streamer-an-old-save)
7. [Known limits](#known-limits)

---

## Turn on tunnels

Tunnels are off by default. When the game makes the world, it decides if the save has tunnels. You cannot turn tunnels on or off for that save later.

You can turn tunnels on in one of two ways.

### All new worlds

1. Open **Options > Mod Settings > MSS Tweaks and Fun**, then select the **Tunnels** tab.
2. Turn on **Enable tunnels on new worlds**.
3. Start a new game.

### One playthrough only

1. In the scenario editor, add the rule **Enable tunnel system**.
2. Start a new game with that scenario.

The scenario summary shows "Enable tunnel network on world generation."

### Check a save

Load the save and open the **Tunnels** tab. The tab shows one of these lines:

| Line | Meaning |
|---|---|
| Current save: enabled (locked at world-gen) | This save has tunnels. |
| Current save: disabled (locked at world-gen) | This save has no tunnels. |
| No world loaded | You are on the main menu. |

---

## The network on the world map

### Tunnel access points

When the game makes the world, it places **tunnel access** sites on the surface. The number is 8 to 24 for each 100,000 world tiles, scaled by the world population setting. Each site has its own name. With Odyssey, each site also gets a chasm, cavern, hollow or valley landmark.

The game then links the sites with tunnels. It also adds some hidden junction points to make the network more complex.

### Show the tunnels

The tunnel overlay is hidden by default.

1. Open the world map.
2. In the button row at the bottom right, click the tunnel icon (**Show/Hide tunnels**).

The tunnels show as brown lines. The overlay is hidden again each time you start the game.

### Connect your colony

Your colony joins the network when you build a **tunnel network entrance** on the home map.

| Property | Value |
|---|---|
| Architect menu | **Structure** |
| Cost | 200 wood |
| Work to build | 3000 |
| Size | 2×2 |
| Terrain | Heavy |
| Hit points | 1000, not flammable |
| Research | None |

When the entrance is built, the game rebuilds the network to include your colony.

---

## Travel through the tunnels

### Send a tunnel caravan

1. Select the **tunnel network entrance**. Click **Enter tunnel network entrance...**.
2. Select a destination from the list. Each entry shows the name and the distance in tiles.
3. In the window, select people, animals and items. There is no weight limit. Click **Accept**.
4. Wait while your colonists load the items and go into the entrance.

The caravan leaves when all selected pawns are inside and nothing is left to load.

You can also select pawns, then right-click the entrance. The menu shows the same destinations. The pawns you selected are already ticked in the window.

To stop the load, click **Cancel entering**. Everything inside comes back out. The **Travel** tab on the entrance shows what is loaded and what is left to load.

### Speed

| Condition | Speed |
|---|---|
| Default | 3 tiles per hour |
| After the research **minecart control mastery** | 12 tiles per hour |

The research costs 5500 research points. It is a Neolithic project. Travel time uses the straight-line distance between the two ends, not the length of the tunnel route. You can change both speeds on the **Tunnels** tab.

### During the trip

A **tunnel caravan** shows on the world map as a minecart. It moves along the tunnel route.

- The caravan does not stop at night to rest.
- The caravan does not stop when pawns are downed or have a mental break.
- The **Settle** and **Rest** buttons are not available.
- The inspect panel shows "{time} until {pawn} arrives".
- On the world map, a list on the right side shows each tunnel caravan in transit. Click a line to jump to that caravan.
- The game does not end while your only pawns are in a tunnel.

### Arrival

The caravan arrives at the end of its travel time. The game opens the destination map and puts the pawns and items at the entrance there.

- A tunnel access site has a cave map with a **tunnel network entrance**. From there, you can travel on, or form a normal caravan and leave on foot.
- At your colony, pawns arrive at your entrance. If there is no entrance, they arrive near the centre of the map.

---

## Events in the tunnels

Each time the caravan moves to a new tile, the game checks for an event. At the default setting, the chance for each tile is:

| Category | Chance for each tile |
|---|---|
| Big threat | 1 in 200 |
| Small threat | 1 in 80 |
| Other | 1 in 40 |

If a check passes, the game picks one event from that category by weight. **Incident weight multiplier** changes how often checks pass. A higher value gives more events. Big threats do not happen if your difficulty settings turn them off.

### What happens at an event

Most events stop the caravan and open a cave map. When the event is over, click **Reform caravan**. The caravan becomes a tunnel caravan again and continues to the same destination.

> **Note:** The arrival time does not change. Time you spend at the event counts toward the trip.

### Event list

| Event | Letter | Category | Weight | Days between | What happens |
|---|---|---|---|---|---|
| Brenda Kills Barbas | Tunnel delay | Big threat | 100 | 60 | A hostile woman kills her dog, then attacks the caravan. She is a sanguophage with Biotech. One time per save. |
| Insect attack | Insect attack! | Big threat | 6 | 10 | Megaspiders, spelopedes and megascarabs attack. Needs at least 300 threat points. |
| Faction ambush | Tunnel ambush! | Big threat | 4 | 15 | A hostile faction attacks. Needs at least 300 threat points. |
| Ancient defences | Tunnel delay | Small threat | 2 | 30 | Dormant mechanoids wake up and attack (300 to 600 points). |
| Trading caravan | Tunnel delay | Other | 6 | 15 | A friendly trader rests in a chamber. You can trade with them. |
| Abandoned cache | Tunnel delay | Other | 4 | 25 | Loot: silver, steel, survival meals and herbal medicine. Sometimes components, gold or medicine. |
| Forgotten ossuary | Tunnel delay | Other | 2 | 30 | An old shrine with 5 to 8 skeletons. Some skeletons carry loot. One time per save. |
| Cave-in | Tunnel collapse | Other | 2 | 30 | Rock seals the passage. You must mine through the rock before you can leave. |
| Voice in the dark | Tunnel delay | Other | 2 | 30 | A pawn hears a voice in the rock. No map effect. |
| Toll collector | Tunnel delay | Other | 1.6 | 40 | An armed figure asks for 150 silver. Pay, and they leave. Refuse, and they fight. |
| Underground shrine | Tunnel delay | Other | 1.2 | 90 | An altar with 3 to 5 offerings. You can pray or leave. One time per save. |

Brenda Kills Barbas has a much higher weight than the other big threats. It is usually the first big threat in a save.

### Cave-in

Your pawns start in a closed section of tunnel. A band of rock is on each side. If you click **Reform caravan** too early, the message is "The passage is still blocked. Mine through the fallen rock first." When all pawns that can walk have a path to the map edge, the "Path cleared" letter arrives. Then you can reform the caravan.

### Toll collector

The window gives two choices:

- **Pay 150 silver.** The caravan must carry at least 150 silver. If not, the option shows how much silver you have.
- **Refuse. Prepare to fight.** The toll collector attacks.

### Underground shrine

The window gives two choices:

- **Approach and pray.** The result is random.
- **Leave it undisturbed.** Nothing happens.

| Result after prayer | Chance | Effect |
|---|---|---|
| Blessed | 40% | All colonists on the map get "felt a deep peace" (+7 mood, 3 days). |
| Nothing | 40% | No effect. |
| Cursed | 20% | All colonists on the map get "something felt wrong" (−7 mood, 3 days). One colonist takes 3 to 8 blunt damage. |

With Ideology, the shrine is a reliquary. Without Ideology, it is a large nature shrine.

### Ruby veins

Event maps have a 0.5% chance to get 2 to 4 small ruby veins in the tunnel wall. The message is "You notice a glint of ruby in the tunnel wall." Ruby veins appear only if another mod adds the mineable ruby rock `DankPyon_MineableRuby`.

---

## Settings

All tunnel settings are on the **Tunnels** tab. For defaults and ranges, see [Mod Settings](Mod-Settings#tunnels).

| Setting | Effect |
|---|---|
| **Enable tunnels on new worlds** | New worlds get tunnels. Existing saves do not change. |
| **Default tiles/hour** | Travel speed before the research. |
| **Researched tiles/hour** | Travel speed after **minecart control mastery**. |
| **Ruby vein spawn chance** | Chance of ruby veins on event maps. |
| **Disable tunnel incidents entirely** | No tunnel events. When ticked, the next two settings are hidden. |
| **Incident weight multiplier** | Makes tunnel events more or less frequent (x0.05 to x2). |
| **Allow combat tunnel incidents (insects, factions)** | When off, insect attacks and faction ambushes do not happen. Other threats, for example Ancient defences, still happen. |

The **Quest sites** section on the same tab does not need tunnels. See [Mod Settings](Mod-Settings#quest-sites).

---

## For the streamer: an old save

A save made before you turned on tunnels has no network. You can add one with a developer action. This is a recovery tool, not a normal way to play.

1. Turn on **Development mode** in **Options**.
2. Load the save and open the world map.
3. Open the debug actions menu. In the category **MSSFP - Tunnels**, click **Retro-enable tunnels for this save**.
4. Build a **tunnel network entrance** in your colony to connect it.

Other developer actions, in the **Spawning** category:

- **Spawn Tunnel Entrance**: click a world tile to add a tunnel access site.
- **Regenerate Tunnels**: rebuild the tunnel links.

In development mode, the entrance also has a **DEV: Regenerate Tunnels** button.

---

## Known limits

- You cannot turn tunnels off in a save that has them.
- The **tunnel network entrance** shows in the Architect menu in saves without tunnels. In those saves, it has no destinations.
- The tunnel overlay is hidden each time you start the game.
- The **Tunnels** tab name is in English only.
