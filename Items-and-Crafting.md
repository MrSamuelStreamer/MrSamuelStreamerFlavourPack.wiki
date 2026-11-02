# Items and Crafting

The mod adds weapons, tools, apparel, drugs and bills that your colonists can make. It also changes the two vanilla mech serums and adds two improved serums. No mod setting controls the items on this page.

The information on this page is for RimWorld 1.7.

**Needs:** no DLC. Some items need Biotech or Anomaly. Their rows and sections say so.

| Section | Items |
|---|---|
| [Weapons](#weapons) | Gacha gun, tranquilizer blowgun, poisoned knife |
| [Tools and apparel](#tools-and-apparel) | Siege ladder, balloon extractor, powdered wigs |
| [Suspicious lavish meals](#suspicious-lavish-meals) | Three poisoned meals |
| [Mech serums](#mech-serums) | Changed vanilla serums, programmable healer, enhanced resurrector |
| [Utility bills](#utility-bills) | Smelter, crematorium, tailoring, blood donation, neutroamine |

---

## Weapons

### Gacha gun

An "ancient weapon, powered by silver" that fires a random projectile with each shot.

| Property | Value |
|---|---|
| Cost | 30 steel, 2 components |
| Made at | Machining table |
| Research | Gunsmithing |
| Skill | Crafting 3 |
| Work | 4,000 |
| Range | 25.9 |
| Warmup / cooldown | 0.3 s / 1.6 s |
| Ammunition | Silver. 50 "coins" maximum, 1 silver for each coin. |

Each shot picks one projectile at random from every projectile in the game. This includes projectiles from other mods. The gun also has five projectiles of its own:

| Projectile | Effect |
|---|---|
| **ratshot** | Makes 1 to 10 rats. If the shot hits a pawn, the rats go manhunter against that pawn. |
| **hareshot** | Makes 1 to 10 hares. If the shot hits a pawn, the hares go manhunter against that pawn. |
| **healer** | Cures the worst health condition of the pawn that it hits. |
| **roof collapse** | If the target cell has no roof, the shot builds a roof in a radius of 4 cells and drops it at once. Under a roof, it does nothing. |
| **banana peel** | Places a banana peel trap where it lands. |

The rats and hares belong to the faction of the shooter.

> **Caution:** A random shot can be any projectile, for example a mortar shell. Do not fire the gacha gun near your own colonists.

### Banana peel trap

You can also build the banana peel. It is in the **Security** tab.

| Property | Value |
|---|---|
| Cost | 1 wood |
| Work | 3,200 |
| Skill | Construction 3 |
| Damage | 100 sharp |
| Spring chance | 100% |
| Effect | Stuns the pawn for 600 ticks (10 seconds). The trap is destroyed when it springs. |

### Tranquilizer blowgun

A non-lethal ranged weapon. Each dart does a small stab wound and staggers the target.

| Property | Value |
|---|---|
| Cost | 15 wood, 5 steel |
| Made at | Machining table |
| Research | Gunsmithing and Smithing |
| Skill | Crafting 3 |
| Work | 8,000 |
| Range | 18 |
| Warmup / cooldown | 1.2 s / 1.8 s |
| Dart damage | 3 stab |

When a dart makes a bleeding wound on a flesh creature, the target gets the **tranquilized** condition. The first dart gives 10% to 30% severity. Each new dart adds 10% to 20%. Darts do not tranquilize mechanoids.

| Stage | From | Effect |
|---|---|---|
| drowsy | 5% | Moving −10% |
| mild sedation | 25% | Moving −30%, Manipulation −10% |
| moderate sedation | 40% | Moving −50%, Manipulation −20%, Talking −15% |
| heavy sedation | 60% | Moving −70%, Manipulation −35%, Talking −30% |
| deep sedation | 80% | Moving ×0.1, Manipulation ×0.2, Talking ×0.15, Consciousness ×0.4 |

The severity falls by about 7.5% each in-game hour. You cannot tend the condition, and no item cures it.

### Poisoned knife

A medieval melee weapon.

| Property | Value |
|---|---|
| Cost | 30 metallic material, 5 psychoid leaves |
| Made at | Smithy |
| Research | Smithing |
| Skill | Crafting 4 |
| Work | 6,000 |
| Blade | 8 cut or stab damage, 0.3 armour penetration, 2.6 s cooldown |

The description says that wounds often become infected. The knife has no special infection effect. It does normal damage.

---

## Tools and apparel

### Siege ladder

A single-use tool. It lets your pawns climb over one wall.

| Property | Value |
|---|---|
| Cost | 35 wood |
| Made at | Crafting spot or smithy |
| Research | None |
| Skill | Crafting 3 |
| Worn on | Belt layer |

To use the ladder:

1. Put the ladder on a pawn. Draft the pawn.
2. Move the pawn next to the wall. Click **deploy siege ladder**, then click the wall.
3. Wait 3 seconds. The wall becomes climbable for 3,600 ticks (about 1.4 in-game hours). Then it is a normal wall again.

The ladder is used up after one deployment. You cannot place it when:

- The cell on the far side of the wall has a roof ("Cannot climb wall - far side is roofed.").
- There is a second wall behind the first wall.
- The wall already has a ladder ("A siege ladder is already placed here.").

### Balloon extractor

The **Rimton Surface to Air Recovery Device** is a balloon that lifts a downed pawn off the map. For how to use it, see [Colonist Actions](Colonist-Actions).

| Property | Value |
|---|---|
| Cost | 200 fabric or leather, 20 steel, 1 component |
| Made at | Hand or electric tailoring bench |
| Research | Complex clothing |
| Skill | Crafting 7 |
| Work | 1,500 |
| Stack | 5 |

### Powdered wigs

Two hats for the upper head. Generated pawns never wear them.

| Wig | Cost | Work |
|---|---|---|
| **Poorly-Fitting Powdered Wig** | 40 fabric | 3,000 |
| **Elegant Powdered Wig** | 80 fabric | 4,500 |

You can make both wigs at a crafting spot or a tailoring bench. They need no research.

---

## Suspicious lavish meals

These meals look like lavish meals, but they contain a harmful substance. You cook them at an electric or fuelled stove. Each bill needs Cooking 8, plus meat, plant food and one "mystery" ingredient. You cannot trade the meals.

| Bill | Mystery ingredient | Effect when eaten |
|---|---|---|
| **cook lavish meal (Heart attack)** | 2 wake-up | Heart attack at 97% severity |
| **cook lavish meal (Food poisoning)** | 2 insect jelly | Food poisoning at 79% severity |
| **cook lavish meal (Toxicity)** | 3 wastepacks | Toxic buildup at 100%, which is fatal. Needs: Biotech. |

> **Caution:** Your own colonists can eat these meals. Use food restrictions to stop them.

---

## Mech serums

### Changes to the vanilla serums

The mod renames the two vanilla serums and gives them downsides. It also lowers their market value and makes them rarer as quest rewards.

| Vanilla serum | New name | Change |
|---|---|---|
| Healer mech serum | **prototype healer mech serum** | After it cures a condition, the pawn gets one downside. |
| Resurrector mech serum | **experimental resurrector mech serum** | The revived pawn gets one downside. With Anomaly, the pawn also gets **void insanity**. |

The downside is one of these, picked at random:

- One passion drops by one level (major to minor, or minor to none).
- The pawn gains a negative trait, for example pyromaniac, lazy, nervous, wimp, abrasive, greedy, jealous or bloodlust.
- If neither is possible, the pawn gets the **mechanite sickness** mood memory (−10 mood for 1 day).

A letter tells you which downside the pawn got. The healer serum gives no downside if it cures nothing.

**Void insanity** (needs: Anomaly) has the stages whispered, affected, falling and broken. Its severity depends on how long the pawn was dead. A fresh corpse gets almost none. A corpse dead for 120 days gets the maximum.

### Improved mech serums research

| Property | Value |
|---|---|
| Cost | 6,000 |
| Tech level | Spacer |
| Needs | Fabrication |

Both recipes need this research and a fabrication bench.

### Programmable healer mech serum

| Property | Value |
|---|---|
| Cost | 3 healer mech serums, 1 AI persona core |
| Skill | Crafting 8 |
| Work | 16,000 |

This serum has no downsides. You choose the effect. To use it:

1. Select a colonist. Right-click the serum and choose **Use programmable healer mech serum**. Click the pawn to treat.
2. The colonist carries the serum to the pawn and works on the pawn for 600 ticks (10 seconds).
3. A window opens. Pick one tab: **Remove ailment**, **Remove trait** or **Add passion**. Pick one option, then click **Confirm**.

| Tab | What you can pick |
|---|---|
| **Remove ailment** | A visible bad condition that items can cure. A missing limb grows back with all its child parts. |
| **Remove trait** | A trait that does not come from a gene, the scenario, a backstory or a haunt. |
| **Add passion** | A skill with no passion or a minor passion. The passion goes up by one level. |

Click **Cancel** to keep the serum. The colonist drops it on the floor.

> **Caution:** The **Remove trait** tab does not check your ideoligion. If you remove a trait that a role needs, the pawn can lose the role benefits.

### Enhanced resurrector mech serum

| Property | Value |
|---|---|
| Cost | 2 resurrector mech serums, 1 programmable healer mech serum |
| Skill | Crafting 10 |
| Work | 22,000 |

Use it on a fresh flesh corpse. It does not give a guaranteed downside. With Anomaly, the revived pawn still gets **void insanity**, the same as the experimental resurrector.

---

## Utility bills

| Bill | Where | Work | What it does |
|---|---|---|---|
| **smelt or destroy tainted apparel** | Electric smelter | 400 | Smelts tainted apparel, or destroys it if it cannot be smelted. |
| **smelt or destroy biocoded thing** | Electric smelter | 400 | The same for biocoded weapons and apparel. |
| **cremate rotten corpse** | Crematorium | 180 | Burns corpses that are not fresh. By default it takes strangers and slaves, not colonists. |
| **cremate non-colonist corpse** | Crematorium | 180 | Burns stranger and slave corpses. |
| **Recycle apparel** | Hand or electric tailoring bench | 1,600 | Turns apparel back into raw material. Needs a recycling mod (package ID `sneaks.recycle`). |
| **donate blood (colonist)** | Medical bill on a colonist | 500 | Makes 1 hemogen pack and gives the colonist 30% blood loss. Needs: Biotech. |
| **make neutroamine x8** | Drug lab | 12,000 | Makes 8 neutroamine from 8 psychoid leaves and 4 herbal medicine. Needs Intellectual 10. |

Notes:

- **donate blood (colonist)** is not a violation and needs no anaesthetic. It shows only for a free colonist who is not downed and has less than 20% blood loss.
- **make neutroamine x8** needs the **Neutroamine** research: cost 3,000, Spacer, needs Medicine production and a hi-tech research bench.

With Implant Salvage, the machining table and fabrication bench get a **recycle biocoded bionic** bill. See [Mod Compatibility](Mod-Compatibility#implant-salvage).

---

## Known limits

- The gacha gun shows a coin count, but firing does not use coins.
- The experimental resurrector description lists brain damage, blindness and psychosis. These vanilla side effects do not happen. The mod gives void insanity and a downside instead.
- The message "Cannot place ladder - there are multiple walls in a row." is in English only.
- The **Programmable Healer** window is in English only.
