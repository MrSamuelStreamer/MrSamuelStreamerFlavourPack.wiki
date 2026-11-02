# Mod Compatibility

MSS Tweaks and Fun changes some other mods when they are active. This page lists each mod, what changes, and the settings for it. You do not need any of these mods. If a mod is not active, its changes do not load.

The information on this page is for RimWorld 1.7.

---

## Summary

| Mod (packageId) | What changes |
|---|---|
| Graffiti Mod (`Mlie.GraffitiMod`) | Option to make graffiti permanent. Right-click option to clean one piece of graffiti. |
| Implant Salvage (`luke.implantsalvage`) | Implants taken from corpses can come out biocoded. |
| Alpha Genes (`sarg.alphagenes`) | You set the time between asexual fissions. |
| Hand to Hand (`rh2.handtohand`) | Nine combat abilities get a 5-day cooldown. |
| ReBuild: Doors and Corners (`rebuild.cotr.doorsandcorners`) | The fireplace almost never needs fuel. The overwall armour gets a new name. |
| Vanilla Factions Expanded - Pirates (`oskarpotocki.vfe.pirates`) | The Junkers faction can use the Buckoneers culture. |
| Vanilla Brewing Expanded (`VanillaExpanded.VBrewE`) | Hot coffee is renamed "black coffee". |
| Vanilla Ideology Expanded - Memes and Structures (`VanillaExpanded.VMemesE`) | Non-lethal Blood Court duels. One structure meme gets a new name. |
| Alpha Memes (`sarg.alphamemes`) | Three structure memes get new names. |
| Character Editor (`void.charactereditor`) | Four extra body size genes. |
| UFLI (`kindseal.ufli`) | New pictures for the holographic advertisements. |
| Vanilla Events Expanded (`vanillaexpanded.vee`) | Nuclear Fallout event. Extra gene mutators. |
| Big and Small - Framework (`redmattis.betterprerequisites`) | Changes to the Incorporate gene. Raven savant for sapient ravens. |
| Vanilla Expanded Framework (`OskarPotocki.VanillaFactionsExpanded.Core`) | Viewer structures and points of interest. See [Viewer Structures](Viewer-Structures). |

---

## Graffiti Mod

**Needs:** Graffiti Mod.

The **Graffiti** settings tab appears when the mod is active. It has one setting, **Graffiti is permanent**.

- When it is on, colonists do not take jobs to clean graffiti.
- A cleaning job that has already started still finishes.
- Deconstructing the graffiti still removes it. Building or smoothing over the surface also removes it.

You can always order a pawn to clean one piece of graffiti:

1. Select a pawn that is not drafted.
2. Right-click the graffiti.
3. Select **Clean graffiti**.

This option works when **Graffiti is permanent** is on. It also works outside the home area. See [Mod Settings](Mod-Settings#graffiti) for the default.

---

## Implant Salvage

**Needs:** Implant Salvage.

When a pawn takes an implant from a corpse, the implant can come out biocoded to its dead owner. This is in addition to the Implant Salvage chance to destroy the implant.

- A biocoded implant becomes one **biocoded remains** item. You cannot install it.
- The game shows a message when this happens.
- The result is fixed for each corpse and implant. Loading a save does not change it.

Set the chance on the **Implant Salvage** settings tab with **Chance a surviving implant is biocoded**. See [Mod Settings](Mod-Settings#implant-salvage) for the default.

| Item | Value |
|---|---|
| Biocoded remains: market value | 15 silver |
| Biocoded remains: stack limit | 75 |
| Recipe | **recycle biocoded bionic** |
| Where | Machining table or fabrication bench |
| Input | 1 biocoded remains |
| Output | 10 plasteel and 2 components |

---

## Alpha Genes

**Needs:** Alpha Genes.

The Asexual Fission gene from Alpha Genes uses a fixed time between fissions. You set this time with **Days between fissions** on the **Memes** settings tab. See [Mod Settings](Mod-Settings#memes) for the default.

Pawns that already had the gene in an old save change to the new timer by themselves. Their fission progress is kept.

---

## Hand to Hand

**Needs:** Hand to Hand.

These abilities get a cooldown of 300,000 ticks (5 days):

| Abilities | | |
|---|---|---|
| Discombobulate | Glory Kill | Phantom Punch |
| Knee Strike | Roundhouse | CQC Throw |
| CQC Pummel | RKO | Leg Sweep |

---

## ReBuild: Doors and Corners

**Needs:** ReBuild: Doors and Corners.

- **Fireplace:** holds 120 wood, starts full, and burns 0.01 fuel per day. In practice, you do not need to refuel it.
- **Overwall armour:** the label changes to "worr armour".

---

## Vanilla Factions Expanded - Pirates

**Needs:** Vanilla Factions Expanded - Pirates.

The Junkers faction can use the Buckoneers culture in place of the Khanate culture. For the Buckoneers culture, see [Ideology, Traits and Cultures](Ideology-Traits-and-Cultures#cultures).

---

## Vanilla Brewing Expanded

**Needs:** Vanilla Brewing Expanded.

Hot coffee is renamed "black coffee" and gets a new description. The change applies only if the hot coffee item exists in the loaded version of the mod.

---

## Vanilla Ideology Expanded - Memes and Structures

**Needs:** Ideology and Vanilla Ideology Expanded - Memes and Structures.

### Non-lethal Blood Court duels

Blood Court leadership duels can end on knockdown. See [Non-lethal leadership duels](Ideology-Traits-and-Cultures#non-lethal-leadership-duels).

### Meme names

| Meme | New label |
|---|---|
| Shintaoism structure | **Serica Origin** |

The meme also gets a new description and new name words. For the same change to Ideology memes, see [Ideology, Traits and Cultures](Ideology-Traits-and-Cultures#religion-structure-names).

---

## Alpha Memes

**Needs:** Ideology and Alpha Memes.

| Meme | New label |
|---|---|
| Jewish structure | **Ioudaioi Origin** |
| Jainism structure | **Gymnosophist Origin** |
| Sikhism structure | **Math?t?s Origin** |

Each meme also gets a new description and new name words.

---

## Character Editor

**Needs:** Biotech and Character Editor.

The mod adds four body size genes:

| Gene | Body size |
|---|---|
| **Bodysize 04** | 40% |
| **Bodysize 03** | 30% |
| **Bodysize 02** | 20% |
| **Bodysize 01** | 10% |

---

## UFLI

**Needs:** UFLI.

The mod replaces the seven holographic advertisement pictures (A to G) with its own pictures.

---

## Vanilla Events Expanded

**Needs:** Vanilla Events Expanded.

### Nuclear Fallout

Nuclear Fallout is a world event. A purple letter tells you that it has started.

| Item | Value |
|---|---|
| Earliest day | 240 |
| Minimum days between events | 80 |
| Duration | 0.25 to 5 days |
| Base chance | 5 |

While it is active:

- The weather is rain. At 0 °C or colder, it is hard snow.
- The sky turns green.
- Pawns cannot enjoy recreation outdoors.

If the Nuclear Dawn mod (`Aoba.Fortress.Industrial.NuclearDawn`) is active, the event also starts its Nuclear Winter condition.

### Gene mutators

**Needs:** Biotech.

Global Warming, Psychic Rain and Nuclear Fallout can give genes to babies born during them. Psychic Rain and Nuclear Fallout can also give genes to pawns outdoors. See [Gene mutators](Genes-and-Xenotypes#gene-mutators).

---

## Big and Small

**Needs:** Biotech and Big and Small - Framework (`redmattis.betterprerequisites`).

Three Big and Small mods are involved:

- Big and Small - Framework (`redmattis.betterprerequisites`) loads this compatibility content.
- Big and Small - Genes & More (`redmattis.bigsmall.core`) is needed for the Incorporate changes and The Ascendant xenotype.
- Big and Small - Sapient Animals (`RedMattis.SapientAnimals`) is needed for the raven savant.

### Incorporate gene

Changes to the Big and Small - Genes & More Incorporate gene. See [Big and Small options](Genes-and-Xenotypes#big-and-small-options).

### Raven savant

**Needs:** Big and Small - Sapient Animals (`RedMattis.SapientAnimals`).

When the mod's raven becomes sapient, it becomes a **raven savant**. It gets these skill aptitudes:

| Skill | Aptitude |
|---|---|
| Intellectual | +20 |
| Social | +10 |
| Crafting | +4 |
| Medicine | +4 |

With Anomaly, it also gets the Too Smart trait. For the raven, see [Buildings, Plants and Animals](Buildings-Plants-and-Animals).

### Xenotypes

The Ascendant xenotype needs Big and Small - Genes & More. See [Genes and Xenotypes](Genes-and-Xenotypes).

---

## Other mods

### Vending machine

The vending machine loads only when the mod with package ID `keyz182.superpack` is **not** active.

### Optional genes and traits

Many gene, trait and xenotype lists in this mod include entries from other mods. Each entry loads only when its mod is active. Nothing breaks when the mod is missing.

### Crash guards

The mod fixes known errors in some other mods. Each fix turns on at start-up only when that mod is active.

| Mod | What the fix does |
|---|---|
| Humanoid Alien Races with No Vanilla Apparel | Stops pawn generation errors caused by removed vanilla apparel. |
| Xenomorphtype | Stops repeated log errors from social thoughts on sapient animals, for example the sapient raven. |
| Intimacy - Socio Butterfly | Stops repeated log errors on humanlike pawns that are not the vanilla human race. |
| Expanded Incidents (Continued) | Stops a repeated error on pawns with a broken clique entry. This error can crash the game. |
| RimHUD | Makes the docked inspect pane taller when the UI font has taller lines. See [Interface and Controls](Interface-and-Controls). |

---

## Known limits

These mods have compatibility folders, but the folders do not load on RimWorld 1.7. Their settings tabs (**Resource Generator**, **Generator Mod**, **Pawn Lifting**) do not appear on 1.7.

- Vanilla Factions Expanded - Tribals (`OskarPotocki.VFE.Tribals`)
- Resource Generator (`Mlie.ResourceGenerator`)
- Vanilla Quests Expanded - The Generator (`vanillaquestsexpanded.generator`)
- `cp.uncle.boris.brainwash.chair`
- `RER.GravshipLoanScenario`
- Vanilla Gravship Expanded (`vanillaexpanded.gravship`)
- Rimbody (`Maux36.Rimbody`)

Other limits:

- The Sikhism structure label shows as **Math?t?s Origin**. The question marks are in the mod's text file.
- The **Implant Salvage** settings tab text says that biocoded parts sell for a quarter of the normal price. The biocoded remains item is worth 15 silver.
