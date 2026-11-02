# Raids and Factions

The mod adds a raid that drops IED traps instead of raiders. It also lets faction leaders join raids and reuses known world pawns more often. It adds the Wealthy Settlers faction and can hide a golden cube inside a raider.

The information on this page is for RimWorld 1.7.

This page has these parts:

1. [IED pod scatter raid](#ied-pod-scatter-raid)
2. [Faction leaders and familiar faces](#faction-leaders-and-familiar-faces)
3. [Wealthy Settlers faction](#wealthy-settlers-faction)
4. [Golden Cube Implant](#golden-cube-implant) (needs Anomaly)

Each section names its settings and tabs. For defaults and ranges, see [Mod Settings](Mod-Settings).

---

## IED pod scatter raid

**Needs:** nothing. Cleansweeper support needs Biotech.

### What happens

Hostile drop pods land at random spots on your home map. The pods contain no raiders. Each pod scatters armed IED traps around the cell where it lands. The letter **IED pod scatter** tells you which faction sent them.

| Item | Value |
|---|---|
| Earliest day | 14 |
| Minimum threat points | 250 |
| Minimum days between raids | 30 |
| Number of pods | 1 per 100 threat points, minimum 5 |
| Traps per pod | 4 to 8 |
| Scatter radius | 8 cells, plus 1 cell per 800 threat points, maximum 13 |
| Maximum traps per raid | 300 |
| Trap types | **IED trap** (high explosive, 70%), **IED incendiary trap** (30%) |
| Blast radius | 3.9 cells |

A trap explodes when a pawn steps on it. A hit from a bullet or an arrow also sets it off. You can shoot a trap from a safe distance to clear it.

### Disarm a trap

You cannot claim a hostile IED. A colonist must disarm it.

1. Select the trap. Click **Disarm IED**.
2. A colonist with **Minesweeping** work on and Intellectual 4 or higher walks next to the trap and works on it.
3. To give the order directly, select a colonist and right-click the trap. The menu shows the success chance and the time.

The colonist needs Manipulation and Sight. A colonist who cannot do Intellectual work cannot disarm. The colonist can be shot while working.

| Intellectual skill | Success chance | Time |
|---|---|---|
| 4 | 36% | 6000 ticks (about 100 seconds) |
| 12 | 68% | 3600 ticks (about 60 seconds) |
| 20 | 100% | 1200 ticks (about 20 seconds) |

Success chance is 20% plus 4% for each skill level. The colonist gets Intellectual experience from each attempt.

### Results

- **Success:** the trap goes away. There is a 15% chance that the trap drops as an item. If you install that item, it is your trap and acts like a vanilla IED.
- **Failure:** there is a 50% chance that the trap explodes at once. Otherwise a short fuse starts (about 3 seconds). The game pauses and you get the letter **IED fuse started!**. Move your colonists out of the blast radius.

### Minesweeping work type

**Minesweeping** is a new column in the Work tab. It uses the Intellectual skill. It is on for new colonists. When you load an older save, the mod turns it on at priority 3 for existing colonists one time.

With Biotech, the Cleansweeper mech can also do Minesweeping. A mech has fixed values: 90% success and 1500 ticks (about 25 seconds). If a mech fails, the fuse always starts, with no letter and no pause.

### Trap decay

A hostile trap that nobody disarms does not stay forever. The inspect panel shows **Decays in:** and the time left.

- The default lifespan is 45 days, plus up to 1 extra random day for each trap.
- One day before the first trap of a raid decays, you get the letter **IEDs destabilizing**. You get one letter for each raid.
- At the end of its lifespan, a trap fizzles out or explodes where it is. The default chance to explode is 30%.
- Your own traps never decay.
- Decay continues even if you turn the raid off later.

Settings: **Enable IED pod scatter raids**, **IED lifespan before decay** (0 = never) and **Chance a decaying IED detonates instead of fizzling**, all on the **Memes** tab. See [Mod Settings](Mod-Settings#memes).

---

## Faction leaders and familiar faces

**Needs:** nothing.

### Faction leaders join raids

When a hostile faction raids you, there is a chance that its real leader joins the raid. The default chance is 40%. The leader arrives in the same way as the other raiders and fights with them.

- If the leader lives, the leader goes back to the world after the raid.
- If the leader dies, the faction gets a new leader.
- A leader who is on a map, or who is needed by a quest, does not join.

The first time a faction leader is on a map, you get the letter **Faction leader present**. A hostile leader gives a threat letter. A friendly leader gives a neutral letter.

The same setting also stops the game from replacing a living, free leader with a new pawn. Vanilla replaces a leader who is a prisoner or a slave of your colony. To keep those leaders too, turn on **Only replace faction leaders if they die**. Then only a dead leader is replaced.

Settings: **Allow faction leaders to spawn on maps.** and **Faction leader raid chance** on the **Main** tab. **Only replace faction leaders if they die** is in the **Factions** section of the **Main** tab. See [Mod Settings](Mod-Settings#main).

### Familiar faces

The game can use an existing world pawn when it makes a new pawn for a raid, a caravan or a settlement. The mod makes this much more likely: at least 80%, or 20 times the vanilla chance if that is higher. Because of this, you meet the same people again. Faction leaders are not affected.

Setting: **Boosts the chance for worldpawns to be part of raids, settlements, etc.** on the **Main** tab. It is on by default. See [Mod Settings](Mod-Settings#main).

---

## Wealthy Settlers faction

**Needs:** nothing. Ideology adds memes to the faction.

**Wealthy Settlers** is a new Industrial faction. One is in every new world.

| Item | Value |
|---|---|
| Pawn name | Patron (plural Patrons) |
| Leader title | executive producer |
| Tech level | Industrial |
| Culture | Benefactor |
| Backstories | Outlander 95%, Offworld 5% |
| Traders | Outlander caravans, visitors and bases |
| Can siege and stage attacks | Yes |

Fighters are villagers, town guards, grenadiers, mercenaries and town councilmen. With Ideology, the faction cannot have the Animist, Nudism or Blindsight memes.

For the Benefactor culture, see [Ideology, Traits and Cultures](Ideology-Traits-and-Cultures).

---

## Golden Cube Implant

**Needs:** Anomaly.

Each humanlike raider in a hostile raid has a 0.5% chance to carry a golden cube inside the body. The health tab shows it as **transrectal aurogeometric cubic inclusion syndrome**.

- While the carrier is on your map, your colonists and slaves can get cube interest, the same as from a vanilla golden cube.
- When you kill the carrier, there is a 50% chance that the cube moves into the killer. The killer must be a living colonist or slave of your colony. The only sign is the message "Ouch!" over the killer.
- If the cube does not move, it stays in the body.

### Remove the cube

1. Capture the carrier, or select the colonist who has the cube.
2. Add the surgery **extract golden cube** in the health tab.
3. When the surgery is done, a real golden cube drops next to the patient.

Settings: **Enable Golden Cube Implant on raiders**, **Implant chance per raider** and **Transfer-on-kill chance** on the **Golden Cube** tab. Without Anomaly, the tab shows only a message. See [Mod Settings](Mod-Settings#golden-cube).

---

## Related pages

- Skylantern raids and other events: [Events](Events).
- Submitted pawns in raids: [Pawn Export](Pawn-Export).

## Known limits

- The **Disarm IED** button tooltip says that the colonist needs Research work. This is old text. The colonist needs **Minesweeping** work.
- Traps from raids made before this feature was added are vanilla IEDs. You claim and deconstruct them as normal. They do not decay.
