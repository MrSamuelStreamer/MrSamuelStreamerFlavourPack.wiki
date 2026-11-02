# Ideology, Traits and Cultures

The mod adds traits, backstories and cultures for pawns. With Ideology, it also adds a body mechanisation issue, extra sources of reformation points, and less specific names for the real-world religion structures.

The information on this page is for RimWorld 1.7.

| Section | Needs |
|---|---|
| [Traits](#traits) | Nothing |
| [Backstories](#backstories) | Nothing |
| [Cultures](#cultures) | Nothing. Some style parts need Ideology or Alpha Memes. |
| [Body mechanisation](#body-mechanisation) | Ideology |
| [Extra reformation points](#extra-reformation-points) | Ideology |
| [Non-lethal leadership duels](#non-lethal-leadership-duels) | Ideology and Vanilla Ideology Expanded - Memes and Structures |
| [Religion structure names](#religion-structure-names) | Ideology |

---

## Traits

No pawn gets these traits at random.

| Trait | Effect |
|---|---|
| **Mary Sue** | The pawn's name shows in **bold**, *italic* and rainbow colours. The trait has no other effect. The mod does not give this trait to any pawn. |
| **AI personality** | The Artistic skill of the pawn cannot go above 4. The mod gives this trait to the hologram of the [Pondering Orb](Pondering-Orb). |

The **Sarah Brex** and **Mechanoid Hivemind** holograms also get the Cerebrex Persona xenotype. See [Pondering Orb](Pondering-Orb#personas) and [Genes and Xenotypes](Genes-and-Xenotypes#xenotypes).

---

## Backstories

These backstories never appear on random pawns.

| Backstory | Slot | Skills | Work | Used by |
|---|---|---|---|---|
| **archotech spy** | Adulthood | Shooting +8, Construction +4, Intellectual +4, Melee +2, Crafting +2, Cooking -2 | No Mining | Codex, a character that comes with the mod |
| **Spacefarer** | Adulthood | Intellectual +5, Social +5, Shooting +4, Medicine +4, Melee +2 | Must be able to do Social work | The "space traveller" pawn of the Trek pod crash quest |

### Spacefarer effects

A Spacefarer pawn changes how other pawns see it:

| Thought | Who gets it | Opinion |
|---|---|---|
| **strangely attracted to spacefarer** | A pawn that is not a Spacefarer, about each Spacefarer that it knows | +100 |
| **the rimfleet academy effect** | A Spacefarer, about each pawn that is not a Spacefarer and that it knows | +100 |

After lovin', a Spacefarer can be beamed away from the map. See [Trek beam-out](Events#trek-beam-out). The setting **Enable Trek Beamers** is on the **Memes** tab. See [Mod Settings](Mod-Settings#memes).

---

## Cultures

| Culture | Names | Style | Used by |
|---|---|---|---|
| **benefactor** | Names of the streamer's Patreon supporters | Spikecore (needs Ideology). Punk hair and tattoos. | The Wealthy Settlers faction |
| **Buckoneers** | Pirate names | Corsair (needs Alpha Memes). Punk hair and tattoos. | The vanilla Pirate faction |

- The mod replaces the vanilla Kriminul culture of the Pirate faction with **Buckoneers**.
- With Vanilla Factions Expanded - Pirates, the Junkers faction (`VFEP_Junkers`) also uses **Buckoneers**.
- With Ideology, both cultures use the Kriminul names for ideoligions, deities, leader titles and festivals.

For the factions, see [Raids and Factions](Raids-and-Factions).

---

## Body mechanisation

**Needs:** Ideology.

The mod adds the issue **body mechanisation** to ideoligions. It has three precepts:

| Precept | Impact | Conflicts with meme | Linked meme |
|---|---|---|---|
| **abhorrent** | High | Transhumanist | Flesh Purity |
| **disapproved** | Medium | Transhumanist | Flesh Purity |
| **approved** | Medium | Flesh Purity | Transhumanist |

### What counts as a part

A part is any added body part or implant, for example a bionic arm. Parts from the Anima Bodies mod do not count.

### Thoughts

| Precept | Situation | Thought | Effect |
|---|---|---|---|
| abhorrent | The pawn has a part | **artificial technological enhancement** | -18 mood |
| abhorrent | Another pawn has a part | **artificial technological enhancement** | -5 opinion |
| abhorrent | Another pawn gets a prosthetic installed | **installed technological enhancement** | -10 opinion for 20 days. Stacks up to 3 times for the same pawn. |
| disapproved | The pawn has a part | **artificial technological enhancement** | -4 mood |
| disapproved | Another pawn has a part | **artificial technological enhancement** | -3 opinion |
| approved | The pawn has no part | **no artificial technological enhancement** | -3 mood. Only at Moderate expectations or higher. |
| approved | Another pawn has no part | **no artificial technological enhancement** | -3 opinion |
| approved | The pawn has parts | See the next table | Bonus that rises with the number of parts |

| Parts | Thought | Mood |
|---|---|---|
| 1 | **transhumanist modded** | +1 |
| 2 | **transhumanist connected** | +1 |
| 3 | **transhumanist enhanced** | +2 |
| 4 | **transhumanist synchronized** | +2 |
| 5 | **transhumanist integrated** | +3 |
| 6 | **transhumanist transformed** | +3 |

Traits that stop these thoughts:

- **Transhumanist** stops all of the thoughts above, except the "no artificial technological enhancement" thoughts. It also stops the approved bonus.
- **Body purist** stops the two "no artificial technological enhancement" thoughts.

---

## Extra reformation points

**Needs:** Ideology. Your primary ideoligion must be fluid.

When this feature is on, your colony gets reformation points from more sources. The points go to the primary ideoligion of your faction. A message shows each time you get points.

| Source | When |
|---|---|
| New year | One time each game year. |
| Every five years | In years 5, 10, 15 and so on, you also get points equal to the number of years. For example, year 10 gives 10 points. |
| Baby | When a birth ritual ends. |
| Defeated faction | When another faction loses its last settlement and becomes defeated. |
| Research | Each time you complete the set number of research projects. |
| Season | Each time the season changes. |

### Turn it on

1. Open **Options > Mod Settings > MSS Tweaks and Fun**, then select the **Main** tab.
2. In the **Reformation Points** section, turn on **Enable extra reformation points**.
3. Set the number of points for each source. A value of 0 turns that source off.

The five-year bonus has no setting of its own. For the defaults, see [Mod Settings](Mod-Settings#reformation-points).

> **Note:** The research setting is named **Tech levels to get reformation points**. It counts completed research projects, not tech levels.

---

## Non-lethal leadership duels

**Needs:** Ideology and Vanilla Ideology Expanded - Memes and Structures.

The Blood Court leadership challenge from that mod is a duel to the death. This mod changes it:

- The duel ends when the first fighter is knocked down. Duellists do not kill a downed opponent, and they cannot die in the duel.
- The fighter who is still standing gets or keeps the leader role.
- After a duel, you must wait a number of days before the next challenge. The ritual shows "A leadership challenge was held recently. Wait N day(s)." No new challenge obligations appear during the wait.

The settings are in the **Ideology** section of the **Main** tab. The section shows only when the memes mod is active. See [Mod Settings](Mod-Settings#ideology).

---

## Religion structure names

**Needs:** Ideology.

The mod gives some structure memes less specific names. It also changes their descriptions and some deity names.

| Vanilla structure | New label |
|---|---|
| Christian origin | **Church Origin** |
| Islamic origin | **Mosque Origin** |
| Hindu origin | **Dharma Origin** |
| Buddhist origin | **Nirvana Origin** |

- The Church Origin deity names become God, Lord and Holy One.
- The Mosque Origin deity names become a list of the traditional titles, for example Ar-Rahman and Al-Malik.

Alpha Memes and Vanilla Ideology Expanded - Memes and Structures get the same type of change. See [Mod Compatibility](Mod-Compatibility).

---

## Known limits

- The body mechanisation precepts list mood penalties for the pawn that gets a part installed. These thoughts never appear, because the game event that starts them is never sent.
- With **disapproved**, other pawns get no opinion penalty when a part is installed.
- The **Transhumanist** trait also stops the approved bonus.
