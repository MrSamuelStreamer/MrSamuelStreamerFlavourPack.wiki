# Buildings, Plants and Animals

The mod adds five structures, seven trees that grow resources, a fungus crop called mushris, and two animals: the frogge and the raven. This page gives the research, cost and behaviour of each one.

The information on this page is for RimWorld 1.7.

---

## Quick reference

| Name | Type | Build menu or source | Needs |
|---|---|---|---|
| [Peeler](#peeler) | Building | **Misc** | Machining research |
| [Sun tower](#sun-tower) | Building | **Production** | Microelectronics research |
| [Firefoam mortar](#firefoam-mortar) | Building | **Security** | Mortars and Firefoam research |
| [Cracked wall](#cracked-wall) | Wall | **Structure** | Nothing |
| [Green screen and blue screen](#green-screen-and-blue-screen-floors) | Floor | **Floors** | Vanilla Expanded Framework Architect, god mode |
| [Enchanted material trees](#enchanted-material-trees) | Trees | Growing zone | **Enchanted Material Trees** research |
| [Mushris](#mushris) | Crop | Growing zone, or wild | **Enchanted Material Trees** research to sow |
| [Frogge](#frogge) | Animal | Exotic animal traders | Nothing |
| [Raven](#raven) | Animal | Wild, traders | Nothing |

---

## Buildings

### Peeler

The Peeler is a machine that skins a living prisoner. The prisoner survives, but the injury is permanent.

**Needs:** Machining research. Biotech for the hemogen output.

| Property | Value |
|---|---|
| Cost | 200 steel, 40 plasteel, 3 components |
| Size | 3x3 |
| Power | 200 W |
| Construction skill | 5 |
| Hit points | 400 |

#### Put a prisoner in the Peeler

1. Build the Peeler and connect it to power.
2. Select a colonist. Right-click a prisoner of your colony.
3. Select **Assign <name> to processing**. The colonist carries the prisoner to the nearest Peeler that is powered and empty.

If no Peeler can take the prisoner, the menu option shows the reason. The Peeler accepts only a living, humanlike prisoner of your colony who is not already skinned.

#### What happens

- Processing takes 7,500 ticks (3 in-game hours). The inspect panel shows **Occupant** and **Processing time remaining**.
- If the power goes off, processing stops. The panel shows **Paused: unpowered**. It continues when the power comes back.
- At the end, the machine destroys the prisoner's clothing. It then ejects the prisoner at the front of the machine with a lot of blood.
- The machine also drops 35 human leather, 20 cloth and, with Biotech, 8 hemogen packs.
- The prisoner gets **skinned alive**. This condition is permanent and you cannot tend it. It gives +75% pain, which is just below the normal pain shock level. The pawn's skin and body look different.
- A pawn with **skinned alive** cannot go in the Peeler again.
- If the Peeler is destroyed or removed, the prisoner inside comes out.

### Sun tower

The sun tower is a large light pylon. While it is on, it lights the whole outdoor map like daylight, so plants keep growing.

**Needs:** Microelectronics research.

| Property | Value |
|---|---|
| Cost | 400 steel, 100 plasteel, 8 components, 2 advanced components |
| Size | 3x6 |
| Power | 24,000 W |
| Heat | 10 heat per second |
| Construction skill | 8 |
| Hit points | 500 |
| Beauty | -30 |

- You cannot build it under a roof. If you put a roof over it later, it stops giving light but still uses power.
- It runs from 25% to 80% of the day (06:00 to about 19:12). It is off at night so that plants can rest.
- While it is on, the map light stays at 85% or more. The **sun tower active** condition shows in the conditions list.
- It works during an eclipse. It does not work during the Anomaly darkness events.
- Rain does not make it short-circuit. It can break down, and you can switch it off.

### Firefoam mortar

The firefoam mortar is an automatic mortar that puts out fires. It fires firefoam shells at fires and at things that are on fire. It does not need a pawn to use it, and it does not use shells from storage.

**Needs:** Mortars and Firefoam research.

| Property | Value |
|---|---|
| Cost (standard) | 50 metallic material, 6 components, 1 reinforced barrel |
| Cost (with the **Classic mortars** difficulty option) | 95 metallic material, 200 steel, 3 components |
| Size | 2x2, cannot be under a roof |
| Power | 250 W |
| Construction skill | 6 |
| Minimum range | 18.9 cells |
| Warm-up | 16 seconds |
| Shell | 190 damage, blast radius 6 |

- It targets only fires and burning things. It does not fire at enemies that are not on fire. It ignores fires nearer than 18.9 cells.
- The blast puts out fires, stuns pawns and gives them small injuries. It leaves firefoam on the ground.
- **Caution:** The blast does a lot of damage to buildings and can remove roofs in the blast area. Do not fire it into your own base without a reason.

### Cracked wall

The cracked wall is a wall that looks run down. It holds a roof like a normal wall.

| Property | Value |
|---|---|
| Cost | 5 metallic or stone material |
| Hit points | 300 (changed by the material) |
| Weakness | Takes double damage from explosions (bomb and thump damage) |
| Meditation | Minimal focus |

### Green screen and blue screen floors

**Needs:** Vanilla Expanded Framework Architect (`vanillaexpanded.vfearchitect`).

Two flat colour floors, **green screen** and **blue screen**, in the **Floors** menu. You can place them only in god mode.

---

## Plants

### Enchanted material trees

The **Enchanted Material Trees** research unlocks trees that give metals and other resources when you cut them down. It also unlocks the mushris crop.

| Research property | Value |
|---|---|
| Cost | 1,500 |
| Tech level | Neolithic |
| Prerequisite | Tree sowing |

| Tree | Plant skill to sow | Grow days | Yield |
|---|---|---|---|
| **Steel Tree** | 8 | 15 | 15 steel |
| **Jade Bamboo** | 10 | 10 | 10 jade |
| **Uranium Tree** | 10 | 25 | 25 uranium |
| **Plasteel Tree** | 12 | 20 | 10 plasteel |
| **Silver Tree** | 14 | 20 | 25 silver |
| **Gold Tree** | 15 | 25 | 15 gold |
| **Arcanium Tree** | 10 | 30 | 2 eltex (needs Vanilla Psycasts Expanded) |

### Mushris

Mushris is a fungus crop. You can eat it raw, and you can use it as a fabric.

| Property | Value |
|---|---|
| Plant skill to sow | 10 |
| Grow days | 8 |
| Yield | 6 mushris |
| Minimum soil fertility | 50% |
| Blight | Never |
| Pollution | Grows on any pollution level |

The **Mushris** item:

- Is a tasty raw food with 0.15 nutrition. It cannot cause food poisoning.
- Gives the mood thought **i ate mushris** (+1 for 1 day).
- Is a fabric for clothing, in the **Textiles** category.
- Rots after 14 days.

Mushris also grows wild. See [Wild spawns](#wild-spawns).

---

## Animals

### Frogge

The frogge is a large, tame and exotic pet. Pawns near a frogge feel better.

| Property | Value |
|---|---|
| Body size | 2 |
| Move speed | 4.5 |
| Training | Advanced |
| Wildness | 0% |
| Pack animal | Yes |
| Diet | Plants and trees |
| Armour | 40% sharp, 80% blunt, 40% heat |
| Life expectancy | 120 years |
| Market value | 2,400 |

- **Mood:** a pawn within 15 cells of a frogge gets the **frogge** thought (+2 mood). The effect changes with the pawn's psychic sensitivity.
- **Breeding:** a female lays 4 to 12 **frogge spawn** every 60 days. Fertilised spawn hatches after 24 days.
- **Where to get one:** frogges do not spawn wild. Traders that sell exotic animals can have them. Some [viewer structures](Viewer-Structures) also contain frogges.

### Raven

The raven is a small, clever bird.

| Property | Value |
|---|---|
| Body size | 0.2 |
| Move speed | 3.4 |
| Training | Advanced |
| Wildness | 25% |
| Herd animal | Yes |
| Life expectancy | 20 years |
| Leather | None |

- **Breeding:** a female lays 1 or 2 eggs every 3 days. Fertilised eggs hatch after 4 days.
- **Where to get one:** ravens spawn wild in groups of 2 to 4 (see [Wild spawns](#wild-spawns)). Traders that sell common animals or pets can have them.

#### The raven visitor and its aura

With Big and Small - Framework, a sapient raven can join your colony as a colonist. See [Raven visitor](Events#raven-visitor) for the event and [Mod Settings](Mod-Settings#memes) for its settings.

This raven has the **uncanny presence** condition. Every 250 ticks (about 4 seconds), it gives **watched by the raven** to pawns within 6 cells:

| Effect | Change |
|---|---|
| Research speed | +30% |
| Global learning | +50% |
| Social impact | +20% |

The effect ends 500 ticks (about 8 seconds) after a pawn gets it. The raven gives it again while the pawn stays near.

---

## Wild spawns

The mod adds these wild spawns to vanilla biomes. A higher number means more common.

| Biome | Mushris | Raven |
|---|---|---|
| Temperate forest | 0.05 | 0.18 |
| Temperate swamp | 0.05 | 0.10 |
| Boreal forest | 0.05 | 0.15 |
| Tropical rainforest | 0.05 | |
| Tropical swamp | 0.05 | |
| Cold bog | 0.05 | 0.06 |
| Tundra | | 0.06 |
| Arid shrubland | | 0.08 |

---

## Known limits

- None of these buildings, plants or animals have settings. Only the raven visitor event has settings.
- Wild ravens and traded ravens do not have the aura. Only the raven from the visitor event has it.
- The firefoam mortar has a shells tab, but it does not use shells.
- IED traps are on the [Raids and Factions](Raids-and-Factions) page.
