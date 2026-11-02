# Haunts

A haunt is a spirit that attaches to a living pawn. Good haunts come from bodies in your graves and give bonuses. Bad haunts come from people your colonists kill. They drain skills and can cause poltergeist events.

The information on this page is for RimWorld 1.7.

**Needs:** no DLC for haunts, poltergeist events or exorcism. The haunt genes need Biotech.

---

## Settings

All haunt settings are on the **Haunts** tab in **Options > Mod Settings > MSS Tweaks and Fun**. For the full list of defaults, see [Mod Settings](Mod-Settings#haunts).

The main switches are:

| Setting | What it does |
|---|---|
| **Show Haunts** | Draws the ghosts on the map. Haunts still work when this is off. |
| **Enable dynamic grave haunts (any buried colonist can haunt nearby pawns)** | Turns on grave haunts. |
| **Enable kill haunts (colonists may be haunted by their victims)** | Turns on kill haunts. |
| **Enable poltergeist events** | Lets bad haunts cause poltergeist events. |

The **Toggle Haunts** icon in the map controls (bottom right of the screen) also switches **Show Haunts**.

By default, a ghost appears all the time for grave and kill haunts. Named haunts appear only when the pawn is drafted. Turn on **Always show named haunt spirits (ignores drafted requirement)** to show them all the time.

---

## Grave haunts

A grave haunt is a good haunt. The spirit of a body in one of your graves attaches to a colonist near that grave.

### How a grave haunt starts

1. Turn on **Enable dynamic grave haunts**.
2. Bury a body in a grave on your home map.
3. Wait. The game checks every **Haunt check interval**. Each check picks one colonist within the **Grave proximity radius** of a filled grave.

When a haunt starts, you get the letter "A Lingering Spirit". After a haunt starts, the next check waits for the **Haunt post-fire cooldown** as well.

Rules:

- A colonist can have only one grave haunt.
- One spirit haunts only one living pawn at a time. If that pawn leaves the map or dies, the spirit can move to a new pawn.
- Colonists with the **haunt resistant** gene are never picked. Colonists with **haunt sensitive** are 1.5 times more likely to be picked.

### What a grave haunt gives

- **Skill boost:** the spirit's best skill, divided by 3 and rounded up, is added to the same skill on the haunted pawn. The skills panel tooltip shows the boost.
- **Stat bonuses:** these depend on the spirit's best skill. They are strongest when that skill is 20 and are zero at skill 8. If no skill reaches 8, the spirit gives no stat bonuses and no awakening gene.
- **Mood:** the haunted pawn gets "ghostly warmth" (+3).

| Spirit's best skill | Stat bonuses at full strength | Grows faster when the pawn... | Awakening gene |
|---|---|---|---|
| Melee | Melee damage +20%, melee hit chance +10% | kills a humanlike | combat memory |
| Shooting | Shooting accuracy +8%, ranged cooldown -15% | deals damage | combat memory |
| Animals | Animal gather yield +15%, tame chance +10% | kills an animal | wanderer's memory |
| Social | Negotiation +15%, trade price +8% | recruits a prisoner | social memory |
| Artistic | Global work speed +10%, social impact +10% | (no trigger) | social memory |
| Crafting | General labour speed +15%, global work speed +8% | (no trigger) | worker's memory |
| Medicine | Tend quality +15%, surgery success +10% | performs an operation | scholar's memory |
| Intellectual | Research speed +15% | (no trigger) | scholar's memory |
| Plants | Plant work speed +15%, harvest yield +10% | (no trigger) | wanderer's memory |
| Construction | Construction speed +15%, construct success +10% | (no trigger) | worker's memory |
| Cooking | Cooking speed +15%, butchery speed +10% | (no trigger) | wanderer's memory |
| Mining | Mining speed +15%, mining yield +10% | (no trigger) | worker's memory |

### Stages and growth

Each haunt has a severity from 0 to 1. The severity sets the stage.

| Stage | Severity | Stat bonus |
|---|---|---|
| Whisper | 0 to 0.33 | 33% |
| Presence | 0.34 to 0.66 | 67% |
| Awakened | 0.67 to 1 | 100% |

- A grave haunt starts at 0.05 and grows by 0.04 each day.
- Each time the pawn does the trigger action in the table, the haunt gains 0.02.
- If the pawn did a trigger action once, but not in the last 5 days, the haunt fades by 0.015 each day.
- A message shows when the haunt reaches a new stage.
- At 0.67 for the first time, the pawn gets the awakening gene for good. This happens one time per haunt.

The **Haunt progression speed** and **Haunt regression speed** sliders change these rates. At 0% regression, haunts never fade.

---

## Kill haunts

A kill haunt is a bad haunt. The victim's spirit attaches to the colonist who killed them. The health condition is "Guilt-Haunted".

### When a kill haunt can start

- A player colonist kills a humanlike pawn that is not of the colonist's faction.
- The chance is **Kill haunt base chance**, divided by 1 plus the number of bad haunts the killer has. **Haunt sensitive** killers get 1.5 times the chance.
- Killers with **haunt resistant** never get kill haunts.
- After a kill haunt, the same killer cannot get another one for the **Kill haunt cooldown**. This cooldown resets when you load a save.

You get the letter "A Vengeful Spirit".

### What a kill haunt does

- **Skill drain:** the victim's best skill, divided by 3 and rounded up, is taken from the same skill on the killer.
- **Stat penalties:** the same stats as the grave haunt table, but as penalties. They are zero if the victim had no skill at 8 or more.
- **Mood:** the killer gets "vengeful spirit" (-5).
- Kill haunts grow by 0.04 each day. They never fade. Only an [exorcism](#exorcism) removes them.
- The stages are "guilt-haunted", "tormented" and "consumed". Kill haunts do not give an awakening gene.

---

## Poltergeist events

Poltergeist events come only from bad haunts above the Whisper stage (severity above 0.33).

The game checks your home map every 6 hours:

1. It adds up the severity of each bad haunt above 0.33 on the map.
2. It multiplies the result by 1.5 at night (21:00 to 05:00), and by the **Poltergeist intensity multiplier**.
3. It compares the result with the **Poltergeist event threshold**. The threshold rises by 10% for each free colonist above 5.

If the result is high enough, one event happens near a colonist with a bad haunt. The strongest bad haunt on the map sets which events can happen. The first event on a map sends the letter "The Dead Do Not Rest".

| Event | Weight | Minimum severity | Effect |
|---|---|---|---|
| Flickering Lights | 30 | 0 | Lights near the pawn switch off for a short time. |
| Object Displacement | 25 | 0.3 | A nearby item moves 3 to 5 cells. |
| Cold Spot | 20 | 0.3 | Nearby pawns get "cold spot" (-3). |
| Ghostly Wail | 15 | 0.5 | Colonists get "heard an eerie sound" (-3). |
| Spontaneous Fire | 5 | 0.7 | A small fire starts on a flammable object. |
| Possession Attempt | 3 | 0.9 | The haunted pawn has a short mental state. |
| Manifestation | 2 | 0.9 | Haunts become visible. Witnesses get "witnessed apparition" (-8). |

---

## Exorcism

An exorcism removes one bad haunt. It cannot remove good haunts.

### Procedure

1. Research **spiritual medicine** (800 points, needs Psychite Refining).
2. Open the **Health** tab of a human with a bad haunt. Add the **perform exorcism** operation.
3. Stock 1 psychite tea and 10 gold. A doctor does the operation.

If the pawn has more than one bad haunt, the exorcism takes the weakest one.

### Outcome

The doctor's Medicine skill sets the outcome:

| Result | When | Effect |
|---|---|---|
| Success | Medicine is more than severity x 20 | The haunt is removed. |
| Partial | Medicine is more than severity x 10 | The haunt is removed. The pawn gets "spiritual trauma" (-15, 5 days). |
| Failure | Otherwise | The haunt gains up to 0.3 severity. The pawn may start to wander in sadness. |

**Example:** a haunt at 0.5 severity needs Medicine 11 or more for a success.

When a haunt with severity 0.3 or more is removed, the spirit can lash out:

- Severity 0.3 to 0.59: 20% chance. Humanlikes in the room get "ghostly backlash" (-5).
- Severity 0.6 or more: 40% chance. The backlash happens, the pawn gets "spiritual exhaustion" (work speed x0.7), and one poltergeist event happens if poltergeist events are on.

---

## Haunt genes

These genes are in the **Haunts** gene category.

| Gene | Effect |
|---|---|
| **haunt sensitive** | 1.5 times more likely to get grave haunts and kill haunts. Haunts grow 2 times faster. Gets "sensed a presence" (+5) near a haunted pawn. |
| **haunt resistant** | Never gets grave haunts or kill haunts. Haunts grow at half speed. |
| **spirit host** | Doubles echo skill boosts. Mental break threshold +20%. |

---

## Named haunts and haunt interactions

Named haunts are spirits of the mod's own characters. Nothing in normal play gives them. You can add them with the scenario editor or with dev mode.

| Spirit | Health condition | Grows when the pawn... | Awakening gene |
|---|---|---|---|
| Grignr | Empowered by Grignr | kills a humanlike | warrior's imprint |
| Frog | Haunted by Frog | recruits a prisoner | diplomat's imprint |
| Kekvit | Harassed by Kekvit | takes damage | survivor's imprint |
| Oskar | Nuzzled by Oskar | crafts an item | craftsman's imprint |
| Phil | Tormented by Phil | performs an operation | healer's imprint |
| Jade | Accompanied by Jade | deals damage | hunter's imprint |

Each haunt has an archetype: Aggressive, Trickster or Brooding. When two haunted pawns talk, their spirits can interact. For example, two Brooding spirits can give "shared sorrow" (+5). Frog and Grignr together give "eternal rivalry" (-5).

---

## For the streamer

- **Show haunts dev dashboard (requires dev mode)** shows a text panel on the map. It lists each haunt, its severity and the poltergeist status. You must turn on dev mode and dev gizmos to see it.
- In dev mode, pawns with a named haunt get **DEV: Haunt +0.1 severity** and **DEV: Haunt -0.1 severity** buttons.

---

## Related pages

- [Genes and Xenotypes](Genes-and-Xenotypes)
- [Events](Events)
- [Mod Settings](Mod-Settings#haunts)

## Known limits

- Echoes (the "Possessed" spirit and the **Spirit** inspector tab) need a Body Hop ability. The mod does not define this ability on 1.7, so echoes do not appear in normal play.
- The Randy Silverhand named haunt has no growth settings. Its severity does not change.
- A dead colonist named Grignr, Frog, Kekvit, Oskar, Phil or Jade gives a grave haunt with only the skill boost. It has no stat bonuses and does not grow.
