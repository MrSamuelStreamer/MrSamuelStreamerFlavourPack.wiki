# Pondering Orb

The Pondering Orb is a research bench that runs an AI persona. The persona appears as a holographic colonist, talks to your colony, and can help a gravship jump.

The information on this page is for RimWorld 1.7.

**Needs:** nothing for the orb and the hologram. The gravship help and the jump events need Odyssey. Most hologram xenotypes need Biotech.

---

## Build the orb

### Research

| Item | Value |
|---|---|
| Research project | **pondering orb** |
| Cost | 4000 research points |
| Tech level | Spacer |
| Prerequisites | **Microelectronics** and **Multi-analyzer** |
| Bench | Hi-tech research bench |

### Building

**The Pondering Orb** is in the **Production** menu of the Architect.

| Item | Value |
|---|---|
| Size | 2x2 |
| Cost | 150 metallic material, 100 steel, 10 components, 1 AI persona core |
| Construction skill | 6 |
| Work to build | 8000 |
| Power | 400 W |
| Hit points | 5000 |
| Research speed factor | 1.4 |
| Linked facility | Multi-analyzer |

The orb is a research bench. Colonists do research at it like at a normal bench. Put a multi-analyzer next to it to link them.

### Procedure

1. Research **pondering orb**.
2. Place **The Pondering Orb** from the **Production** menu.
3. Connect the orb to power.

When the orb gets power, it installs an AI persona and projects the hologram. A message shows "AI core online" and the persona name.

---

## Personas

The orb selects one persona at random when it is built. You cannot change the persona in normal play.

| Persona | Hologram xenotype | Hologram gender |
|---|---|---|
| grep.ai | Hussar | Male |
| ChaffGDP | Not set | Not set |
| Planty Mush | Highmate | Male |
| Copylot | Neanderthal | Male |
| Deepsink | Pigskin | Not set |
| The EMS | Baseliner | Male |
| Geminon | Genie | Female |
| Hollee | Baseliner | Male |
| Sarah Brex | Cerebrex Persona | Female |
| Mechanoid Hivemind | Cerebrex Persona | Female |

Each persona has its own voice, its own colour, and a different set of conditions that its hologram can get. For example, Hollee's hologram can get dementia, and Copylot's hologram can get a bad back. Cerebrex Persona is a xenotype from this mod. See [Genes and Xenotypes](Genes-and-Xenotypes).

The xenotype and gender apply only when the orb makes the hologram for the first time.

### What the persona does

- **Chatter:** the persona says short lines in speech bubbles over the orb or the hologram.
- **Addresses:** the hologram sometimes speaks to a colonist who is near it.
- **Social lines:** the hologram has chitchat, deep talk, slight, insult and kind words interactions. The social log line for these often uses the persona's own text. The mood and opinion effects do not change.
- **Letters:** a chatter line rarely becomes a letter. The orb sends at most one letter each day. It sends no letters when the map is in danger.

The inspect pane of the orb shows **Active personality** and the hologram **State**: Projecting, Stored, Inactive, or Inactive (no power).

---

## The hologram

The hologram is a player colonist with the **holographic** condition and the **AI personality** trait. It takes the short name of the persona.

### What the hologram can do

- It does research, art, social and skilled work.
- It does not eat or sleep. It has no outdoors need.
- It can wear apparel. The apparel on the hologram is a projected copy.
- It can take drugs. It gets only drug effects, addictions and the conditions that its persona allows.

### What the hologram cannot do

- It cannot do Hauling, Cleaning, hunting or violent work.
- It cannot be drafted, use weapons, or start social fights.
- It cannot leave the map in a caravan.
- It cannot have lovin', become pregnant, or get surgery.
- It cannot be arrested, imprisoned, enslaved, sold, stripped or carried.
- The AI personality trait limits its Artistic skill to 4.

The storyteller does not count the hologram as a colonist when it calculates raid size or population.

### Damage and collapse

The hologram takes no damage. A hit that is equal to half of its health or more makes the projection collapse. You get a **Holo projection collapsed** letter, and the orb stores the hologram.

To bring the hologram back, switch the orb off and then on again.

### Power

| Event | Result |
|---|---|
| The orb loses power | The orb recalls the hologram. A message shows "AI core lost power — projection recalled." |
| The orb gets power again | The orb projects the hologram again. A message shows "AI core powered — projection restored." |

The stored hologram is the same pawn. It keeps its skills and conditions.

### Defrag

The **Defrag** button removes drug effects, addictions and injuries from the hologram.

1. Select the orb while the hologram is projected.
2. Click **Defrag**.
3. Wait 2 in-game days. During this time the hologram is offline and the orb uses double power.

You get a **Defrag started** letter and a **Defrag complete** letter. The inspect pane shows the time that remains.

---

## Move the persona to a new orb

If you deconstruct the orb, or if it is destroyed, it drops a **loaded AI persona core**. This item holds the persona and the hologram. The original AI persona core is not returned.

The loaded AI persona core takes no damage and does not burn. It shows **Stored persona** and **Stored avatar** in the inspect pane.

1. Select the loaded AI persona core.
2. Click **Deploy Pondering Orb**, then place the blueprint.
3. Let colonists build it. They bring the metallic material, 100 steel, 10 components and the loaded core.

The new building is **The Pondering Orb (redeployed)**. It does not need the research. When it gets power, the same hologram comes back with the same persona.

---

## Gravship help

**Needs:** Odyssey.

The orb helps a gravship when all of these are true:

- The orb is on the substructure of the gravship.
- The orb has power and a persona.

| Effect | Value |
|---|---|
| Gravship range | +5 tiles |
| Engine cooldown after a jump | 70% of the normal time |

The range stat explanation shows the bonus as "Pondering Orb astrogation". A message tells you when the orb shortens the cooldown.

### Jump events

When a gravship with a helping orb lands, the orb can cause a jump event. The chance is 5% for each landing by default. The orb selects one event at random.

| Event | Type | Effect |
|---|---|---|
| **Gravship miscalculation** | Bad | Damages each ship building by 30% to 65% of its current hit points. About half of the colonists on board get small bruises. No building is destroyed. |
| **Astrogation core crashed** | Bad | The orb gives no gravship help for 2 to 5 days. |
| Debris field | Bad | Damages 2 to 5 ship buildings a little. Drops 2 to 4 steel slag chunks and 20 to 60 steel near the engine. |
| **Jump nausea** | Bad | Colonists on board get **jump nausea**. It causes vomiting and fades on its own. |
| Ghost in the machine | Neutral | Can start a poltergeist event on one colonist. See [Haunts](Haunts). |
| Gravity hiccup | Neutral | Stuns the colonists on board for 2 to 5 seconds. |
| **Existential broadcast** | Neutral | Colonists on board get "the AI's dread": -4 mood for 0.75 days. |
| **Impossible shortcut** | Good | Ends the engine cooldown at once. |
| **Flash of insight** | Good | Adds up to 15% of the current research project. With no project, each colonist on board gets Intellectual experience. |
| Flawless burn | Good | Refuels each fuel tank by 25% of its capacity. Colonists on board get "flawless jump": +4 mood for 0.75 days. |

Impossible shortcut and Flawless burn are each 1.5 times as likely as any other event. Events with a bold name send a letter. The other events show a message.

### Settings

The **Main** tab has a **Gravship** section with **Enable Pondering Orb jump-events** and **Orb jump-event chance**. See [Mod Settings](Mod-Settings#main) for the defaults.

---

## For developers

Personas are `MSSFP.Defs.AIPersonalityDef` defs in `1.7/Defs/AICore/`. Each persona uses rule packs with the rule heads `r_chatter`, `r_address`, `r_title`, `r_desc` and `r_social`. The game does not check the rule pack names at start-up. A wrong name gives no error and no text. The full contract is in [`1.7/Defs/AICore/README.md`](https://github.com/MrSamuelStreamer/MrSamuelStreamerFlavourPack/blob/main/1.7/Defs/AICore/README.md). See also the [Developer Guide](Developer-Guide).

In god mode, the orb shows **Switch personality**, **DEV: force chatter**, **DEV: Project test holo**, **DEV: Recall holo** and **DEV: Skip defrag**.

---

## Known limits

- You cannot select the persona. The orb has a persona selection window, but the window does not open on 1.7.
- The **Create AI art** button is not available on the orb.
- The extra jump events for Vanilla Gravship Expanded do not load on 1.7.
- Without Biotech, the hologram cannot use the xenotypes in the persona table.
