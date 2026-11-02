# Genes and Xenotypes

The mod adds new genes and xenotypes. It also adds ways for pawns to get genes during play: at growth moments, at birth, and from some weather events. Some content works only with other mods.

The information on this page is for RimWorld 1.7.

**Needs:** Biotech for all content on this page.

This page has these parts:

1. [Genes](#genes)
2. [Void's Embrace](#voids-embrace)
3. [Xenotypes](#xenotypes)
4. [Genes from growth moments](#genes-from-growth-moments)
5. [Gene mutators](#gene-mutators)
6. [Big and Small options](#big-and-small-options)
7. [Known limits](#known-limits)

The haunt genes (**haunt sensitive**, **haunt resistant** and **spirit host**) are on the [Haunts](Haunts) page.

---

## Genes

| Gene | Category | Complexity / Archite | Effect |
|---|---|---|---|
| **Grass Toucher** | Miscellaneous | - | Gives the **touched grass** condition. Its severity goes up for each plant within 6 cells of the pawn. |
| **illiterate** | Miscellaneous | - | The pawn cannot read books. |
| **gene integrator** | Archite | 3 / 1 | Gives the **integrate genes** ability. |
| **void's embrace** | Archite | 7 / 1 | The pawn can die only when the brain is destroyed. See [Void's Embrace](#voids-embrace). |

### Touched grass

The **touched grass** condition has three stages. The table shows the stat offsets for each stage.

| Stage | Severity | Positive offsets | Negative offsets | Consciousness, talking, breathing | Move speed |
|---|---|---|---|---|---|
| minor | below 0.2 | +0.1 | -0.1 | +5% | x1.1 |
| moderate | 0.2 to 0.5 | +0.2 | -0.2 | +10% | x1.1 |
| maximum | 0.5 and more | +0.3 | -0.3 | +15% | x1.1 |

- Positive offsets apply to: global learning factor, immunity gain speed, carrying capacity, pain shock threshold, negotiation ability, beauty, trade price improvement and social impact.
- Negative offsets apply to: mental break threshold and filth rate.

If the pawn loses the gene, the condition is removed.

### Integrate genes

The **integrate genes** ability works like the vanilla xenogerm reimplant, with these differences:

- The ability takes 4 seconds. The pawn must touch the target.
- The target cannot be an animal, a mechanoid or the caster. A hostile target must be downed.
- The caster must have xenogenes.
- After the implant, the caster loses all xenogenes and becomes a **Baseliner**.
- If the caster's genes are regrowing, the caster dies. A warning asks you to confirm first.

No xenotype gives this gene. Get it from a genepack.

### Alpha Genes cosmetic genes

**Needs:** Alpha Genes. See also [Mod Compatibility](Mod-Compatibility#alpha-genes).

These genes change how a pawn looks. They never appear on random pawns.

| Gene | Effect |
|---|---|
| **Leaper Head** | Gives the Leaper head. |
| **Leaper Body** | Gives the Leaper body fur. Complexity 1. |
| **Leaper Tongue** | Adds a long tongue to the head. The pawn has no beard. |
| **Chestnut Head** | Gives the Chestnut head. |

---

## Void's Embrace

**void's embrace** is an archite gene. It works like the vanilla **deathless** gene: the pawn goes into a coma instead of dying. The pawn dies only when the brain is destroyed.

Each time the pawn comes back from near-death, these things happen:

1. Each skill loses 0 to 5 levels.
2. The curse traits from the last near-death are removed. The void then gives 1 to 4 new curse traits.
3. There is a 25% chance that the void also gives one positive trait.

The letter tells you the new traits. For example: "The void has left its mark on Ada — they have become ugly."

### How curses are chosen

Each near-death has a budget of 4 points. Each curse trait has a cost. Harsh traits cost more, so a pawn gets several mild curses or one harsh curse. If no curse fits the budget, the pawn still gets one curse: the cheapest one.

The void never gives these traits:

- Pyromaniac
- Depressive
- Chemical fascination
- The warcasket traits from Vanilla Factions Expanded - Pirates

The void does not give a trait that the pawn already has, or a trait that conflicts with one the pawn has.

### Where to get it

- **The Thief** xenotype has this gene (see [Xenotypes](#xenotypes)).
- It can also appear, rarely, in genepacks.

### For developers

Other mods can change the void trait rules. See [Developer Guide](Developer-Guide#voids-embrace-traits).

---

## Xenotypes

Nothing in the game spawns these xenotypes by chance. You can select them when you create your starting pawns.

| Xenotype | Needs | Notes |
|---|---|---|
| **Sawclone** | Biotech | A fast, aggressive melee cyborg. Genes include archite metabolism, disease-free, perfect immunity, quick, hyper-aggressive, kill thirst and sterile. Inheritable. |
| **The Ascendant** | Biotech, Big and Small - Genes & More | A strong psycaster with a weak body. Inheritable. |
| **The Devourer** | Biotech | A psycaster and intellectual geneline. Inheritable. |
| **The Intruder** | Biotech | An ageless soldier. Inheritable. |
| **The Thief** | Biotech | A huge melee monster. Has **void's embrace**. With Alpha Genes, it also has the Leaper head, body and tongue genes. Inheritable. |
| **Cerebrex Persona** | Biotech | An android persona. The **Sarah Brex** and **Mechanoid Hivemind** AI personas use this xenotype. |

Many genes in these xenotypes come from other mods. If a mod is not active, the xenotype does not get the genes from that mod. For example, Sawclone gets extra genes from Alpha Genes and Big and Small.

---

## Genes from growth moments

### Pick a gene at a growth moment

1. Open **Options > Mod Settings > MSS Tweaks and Fun**, then select the **Genes** tab.
2. Turn on **Enable giving new genes on growth moments**.
3. Set **Gene Event Chance** and the four gene type sliders.

When a child has a growth moment, the growth moment window can show an extra list: "Choose a good gene for Ada to gain via mutation". **Gene Event Chance** sets how often the list appears.

- The gene type is good, bad, neutral or random. The four sliders set the chance of each type.
- The list shows 2 to 12 genes of that type. It does not show genes that conflict with the pawn's genes.
- You must select a gene before you can confirm the window.
- The gene is a xenogene 95% of the time. Otherwise it is a germline gene.

For full defaults, see [Mod Settings](Mod-Settings#genes).

### Random genes when a child becomes an adult

When a child becomes an adult at 13, the pawn gets 1 to 3 random xenogenes. This does not use a setting. A message tells you each gene: "Ada gained the attractive xenogene".

The genes come from this list of vanilla genes:

| Group | Genes |
|---|---|
| Beauty | attractive, very attractive, unattractive, very unattractive |
| Body | fat body, hulk body, standard body, thin body |
| Immunity | strong immunity, super immunity, weak immunity |
| Libido | high libido, low libido |
| Other | fertile, kind instinct, longjump legs |

A pawn gets at most one gene from each of the Beauty, Body, Immunity and Libido groups. The genes in Other do not exclude each other.

---

## Gene mutators

Some events can give genes to pawns. A message tells you: "Ada gained the heat tolerant gene due to: Heat wave".

### At birth

When a baby is born while an event is active, the baby can get one gene from the list for that event. The gene is a xenogene.

| Event | Chance | Genes |
|---|---|---|
| Heat wave | 50% | Mostly heat tolerant. Sometimes heat weakness or more heat tolerance. |
| Volcanic winter | 100% | Mostly cold tolerant. Sometimes cold weakness or more cold tolerance. |
| Cold snap | 50% | Same as volcanic winter. |
| Psychic drone | 50% | Mostly unhappy. Sometimes very unhappy or happy. |
| Psychic soothe | 50% | Mostly happy. Sometimes very happy or very unhappy. |
| Global warming (needs Vanilla Events Expanded) | 100% | Same as heat wave. |
| Psychic rain (needs Vanilla Events Expanded) | 5% | Psychic sensitivity genes |
| Nuclear Fallout (needs Vanilla Events Expanded) | 15% | Any gene |

### By exposure

**Needs:** Vanilla Events Expanded. See also [Mod Compatibility](Mod-Compatibility#vanilla-events-expanded). Turn on **Enable gene mutators, e.g Heat Wave has a chance to give heat related genes** in the **Genes** tab.

During these events, pawns outdoors (not under a roof) can get genes. The pawn must be flesh. The game checks each pawn about every 4 seconds at normal speed.

| Event | Effect |
|---|---|
| Psychic rain | 5% chance per check to get one psychic sensitivity gene. |
| Nuclear Fallout | Small chance per check to get 1 to 10 random genes. A smaller chance to lose 1 to 10 xenogenes. |

To keep pawns safe, keep them under a roof. For the Nuclear Fallout event, see [Mod Compatibility](Mod-Compatibility#nuclear-fallout).

---

## Big and Small options

**Needs:** Big and Small - Framework and Big and Small - Genes & More. See also [Mod Compatibility](Mod-Compatibility#big-and-small).

The **Genes** tab has two options for the Big and Small **Incorporate** gene. See [Mod Settings](Mod-Settings#genes).

| Setting | Effect |
|---|---|
| **Disable the complexity limit for the B&S Incorporate gene** | When on, Big and Small does not remove genes when the pawn's metabolism goes below the limit. The gene description changes to match. |
| **Enable the Gene Stealer need for the Big and Small Incorporate Gene** | When on, pawns with Incorporate get the **gene satiety** need. |

The mod also makes these changes when Big and Small is active:

- The Incorporate ability has a cooldown of 1 day.
- Each use of Incorporate makes the pawn 1% to 10% bigger. The size gain adds up.

### Gene satiety

The need shows only for pawns aged 13 or older.

- The need goes down by 1/6 each day. It is empty after 6 days.
- Below 2/3, the pawn gets **Genetic restlessness**. It lowers consciousness, beauty, social impact, work speed and learning.
- Below 1/3, the pawn gets **Genetic exhaustion**. It has the same effects, but much stronger.
- At 30% or less, the pawn gets the mood "need more genes". It is -14 at 30% and -50 when the need is empty.
- When the pawn gains any gene, the need goes back to full.

---

## Known limits

- The birth mutations happen even when **Enable gene mutators** is off. The setting controls only the exposure mutations.
- The **void's embrace** gene description says that each near-death gives a positive trait. The real chance is 25%.
- When Nuclear Fallout removes a gene, the message says "gained" instead of "lost".
- The **Chestnut Head** gene has the same description as **Leaper Head**.
- The **Gene Event Chance** slider tooltip shows a raw text key.
