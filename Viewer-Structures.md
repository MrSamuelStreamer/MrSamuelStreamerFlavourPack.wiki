# Viewer Structures

Viewers build bases in their own games and send them in. The mod then places these buildings in your world. You find them at quest sites and at **points of interest** on the world map.

The information on this page is for RimWorld 1.7.

**Needs:** Vanilla Expanded Framework (`OskarPotocki.VanillaFactionsExpanded.Core`). Without it, nothing on this page appears.

---

## Where viewer structures appear

| Place | What you get | Chance |
|---|---|---|
| Quest sites | One smaller viewer building, added to the normal quest map. The quest objects stay in place. | 8% for each site at x1 frequency. |
| Points of interest | A new world site where one large viewer structure fills the whole map. | A world event. See [Points of interest](#points-of-interest). |

The chance for a quest site is fixed for that site. If you leave and come back, the result does not change.

The mod only uses a structure when it can work in your game:

- All the mods that the structure needs are active.
- The structure fits on the map, with space at the edges.
- If the structure is for one biome only, the map has that biome.

The mod ships more than 40 viewer structures from many viewers. About half fill a whole map. The other half are smaller buildings for quest sites.

### Who built it

When a map has a viewer structure, a credit line shows in the bottom-left corner of the screen. It shows the structure name and the viewer, for example `GDFP_CuckRoom from keyz`. The credit stays with the map in your save.

---

## Points of interest

The **Point of interest discovered** event puts a new site on the world map. The letter says: "Explorers have located a point of interest. Its contents are unknown until someone investigates."

### Event rules

| Rule | Value |
|---|---|
| Distance from your colony | 10 to 30 world tiles |
| Time between events | At least 15 days |
| Biome | Only a tile where at least one whole-map structure can generate |

### Visit a point of interest

1. Send a caravan to the **point of interest** on the world map.
2. Enter the map. One whole-map viewer structure is on it.
3. Look for the occupants and the loot.

### What is inside

| Content | Rule |
|---|---|
| Occupants | The pawns that the viewer saved in the structure. If the structure has none, the mod adds 2 to 5 pawns. There is a 50% chance that they are hostile ancient soldiers. If not, they are friendly drifters. |
| Loot | Most structures have loot: items worth 300 to 3,000 silver in total. There is a 25% chance of 1 or 2 more items worth 5,000 to 15,000 silver. |
| Ancient ruins | Vanilla ancient ruins, debris, turrets and mechs do not generate. The map shows only the viewer structure. |
| Exit timer | The site does not start a timer that forces you to leave. |

Pawns in the structure do not join your colony. Sleepers in cryptosleep caskets belong to the ancients.

---

## Settings

All three settings are on the **Main** tab, in the **Spawning** section. For defaults and ranges, see [Mod Settings](Mod-Settings#spawning).

| Setting | Effect |
|---|---|
| **Generate viewer-submitted structures in settlements and quest sites (disable if they cause issues)** | Turns the feature on or off. When off, no viewer structures and no points of interest appear. |
| **Viewer structure spawn frequency [xN]** | Multiplies the 8% quest-site chance. 0 stops structures at quest sites. |
| **Point of interest frequency [xN]** | Multiplies the chance of the point of interest event. 0 stops the event. |

The two sliders show only when the first setting is on.

---

## For the streamer

You can save an area of a map as a new viewer structure. The tool is only in Development mode.

### Export a structure

1. Turn on Development mode. Load the game that has the structure.
2. Open **Architect > Orders** and select **Export POI**.
3. Drag a rectangle over the area. The **Export point of interest** window opens.
4. Type a **defName** and an **Author**. The defName must start with a letter. Use only letters, digits and `_`.
5. Set the options. See the table below.
6. Click **Export to Desktop**. A message shows the number of pawns, corpses and the file path.

The file goes to your Desktop. If there is no Desktop folder, it goes to your home folder. The window shows a warning if a structure with the same defName already exists.

### Export options

| Option | Default | Effect |
|---|---|---|
| **Standalone (whole-map structure)** | On | On: used for points of interest. Off: used at quest sites. |
| **Scatter loot** | On | Adds loot when the structure is a point of interest. |
| **Occupants hostile** | Off | Makes the saved pawns hostile. |
| **Exclude from random generation** | Off | The mod never picks the structure. |
| **Only generate in \<biome\>** | Off | Limits the structure to the biome of the current map. |
| **Export colonists and other humanlike pawns** | On | Saves humanlike pawns in the area. |
| **Export humanlike corpses** | On | Saves humanlike corpses in the area. |
| **Snapshot pawns (gear, hediffs, inventory)** | On | Saves the full pawn. See [Pawn Export](Pawn-Export#file-format). |
| **Export natural terrain** | Off | Saves natural floors. |
| **Export filth** | Off | Saves filth. |
| **Export plants** | Off | Saves plants. |
| **Force-generate roof** | Off | Adds a roof when the structure generates. |
| **Spawn conduits** | Off | Adds power conduits when the structure generates. |

Animals and mechanoids always export. The file lists each mod that the structure needs. The mod skips the structure in games without those mods.

To add the structure to the mod, see the [Developer Guide](Developer-Guide).

---

## Related pages

- [Pawn Export](Pawn-Export) explains the pawn files that this exporter uses.
- [Mod Compatibility](Mod-Compatibility) lists the other mod integrations.

## Known limits

- The setting label says "settlements", but viewer structures do not replace faction settlements. They appear only at quest sites and points of interest.
- The frequency tooltip says "encounter maps". Caravan ambushes and other encounter maps that are not quest sites do not get viewer structures.
- The **Export POI** window is in English only.
