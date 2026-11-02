# Events

The mod adds events that are not standard raids. The storyteller starts most of them. Each event has its own setting.

The information on this page is for RimWorld 1.7.

---

## Quick reference

All settings are in **Options > Mod Settings > MSS Tweaks and Fun > Memes**. For the default values, see [Mod Settings](Mod-Settings#memes).

| Event | Letter | Needs | Setting | Earliest day | Minimum days between |
|---|---|---|---|---|---|
| [Lovers' Retreat](#lovers-retreat) | **Lovers' Retreat** | A married couple | **Enable the Lover's Retreat Incidents** | 14 | 45 |
| [Mercenary offer](#mercenary-offer) | **Mercenary contract available** | Silver | **Enable mercenary hiring** | 30 | 60 |
| [Codex Punch](#codex-punch) | **A Failed God-Puncher Returns** | — | **Enable the Codex Punch incident** | 60 | 120 |
| [Raven visitor](#raven-visitor) | **An unsettling visitor** | Big and Small - Framework | **Enable raven creep joiner (a sapient raven may wander into your colony)** | 10 | 120 |
| [Skylantern raid](#skylantern-raid) | Part of the ritual result | Ideology | **Enable skylantern raids** | — | — |
| [Trek beam-out](#trek-beam-out) | **... loves and leaves.** | A Spacefarer pawn | **Enable Trek Beamers** | — | — |

All storyteller events on this page happen only on a player home map with colonists on it.

Related events on other pages:

- The template wanderer ("a familiar face arrives") is on [Pawn Export](Pawn-Export#load-submitted-pawns-into-a-series).
- IED pod scatter raids are on [Raids and Factions](Raids-and-Factions).

---

## Lovers' Retreat

A married couple leaves the colony for some time alone. They come back later, and one of them can be pregnant.

**Setting:** **Enable the Lover's Retreat Incidents** (**Memes** tab, Social section). It is off by default.

### When it can happen

All of these must be true:

- Both spouses are free adult colonists on the same home map.
- Neither spouse is downed or pregnant.
- The couple can have a child, as in normal RimWorld rules.
- No hostile pawns are on the map.

### What happens

1. You get a **Lovers' Retreat** letter. It tells you how many hours they will be away.
2. The two pawns meet, then walk to the map edge and leave the map.
3. After 6 to 24 game hours, they come back together at the map edge.
4. On return, there is a 50% chance that the woman becomes pregnant. Pregnancy needs Biotech.

The game also records a tale, so the retreat can appear in art.

### Allow any pawn to get pregnant

**Allow any pawn to get pregnant** shows when the Lover's Retreat setting is on. It is off by default. When it is on:

- The couple does not need to be able to have a child.
- On return, each pawn has its own 50% chance to become pregnant. Gender and fertility do not matter.

> **Caution:** The couple returns only while **Enable the Lover's Retreat Incidents** is on. If you turn it off while a couple is away, they stay away until you turn it on again.

---

## Mercenary offer

A mercenary service offers to hire out one fighter for silver. The fighter joins your colony for a fixed time, then leaves.

**Setting:** **Enable mercenary hiring** (**Memes** tab, Events section). It is on by default.

### The offer

The letter **Mercenary contract available** gives the mercenary's name, the price and the contract length.

- The price is 500 to 1500 silver.
- The contract lasts 1 to 3 seasons.
- The offer is open for one day. Then it goes away.
- A new offer does not come while a contract is active.

### Procedure

1. Open the letter.
2. Make sure that you have enough silver on the map. The game counts only silver that is not forbidden. If you do not have enough, **Accept** is not available.
3. Click **Accept**, **Reject** or **Postpone**.

When you accept:

- The silver is removed from the map.
- The mercenary arrives at the map edge and joins your colony.
- You get the letter **Mercenary contract accepted**.

When the contract ends, you get the letter **Mercenary contract ended**. The mercenary leaves your faction and walks to the map edge.

### Who comes

| Use Mr Streamer mercenaries | Mercenary |
|---|---|
| Off | A new pawn who can do violence, with Shooting or Melee at 3 or more and a soldier-type adult backstory. |
| On | One of the five characters that come with the mod and are tagged as mercenaries. |

**Use Mr Streamer mercenaries** shows when mercenary hiring is on. It is off by default.

> **Caution:** A contract ends only while **Enable mercenary hiring** is on. If you turn it off during a contract, the mercenary stays until you turn it on again.

---

## Codex Punch

Codex, a character that comes with the mod, teleports in, punches a colonist and teleports away. The punch does 1 blunt damage.

**Settings:** **Enable the Codex Punch incident** and **Codex Punch frequency** (**Memes** tab, Combat section). The frequency slider shows when the event is on. It goes from x0.5 to x5.

### What happens

1. You get the letter **A Failed God-Puncher Returns**. It names the colonist who is next on his list.
2. Codex appears 15 to 25 cells from that colonist. He is not hostile.
3. He runs to the colonist, punches once, waits a moment, then teleports away.

The event does not happen while a Codex pawn is alive in your game, for example as a prisoner.

---

## Raven visitor

A sapient raven arrives and joins your colony as a colonist. While it is near your pawns, it helps them. See [Buildings, Plants and Animals](Buildings-Plants-and-Animals) for the raven and its aura.

**Needs:** Big and Small - Framework. The event does not happen without it. The raven's full savant traits (high Intellectual and Social aptitude, and the Too Smart trait with Anomaly) also need Big and Small - Sapient Animals.

**Settings:** **Enable raven creep joiner (a sapient raven may wander into your colony)** and **Raven creep joiner frequency** (**Memes** tab, Events section). The frequency slider shows when the event is on. It goes from x0.1 to x5.

You get the letter **An unsettling visitor**. The raven is a young bird, but it counts as an adult, so it can do research.

---

## Skylantern raid

After a skylantern ritual, the skylanterns can land in another colony. That colony then raids you.

**Needs:** Ideology.

**Setting:** **Enable skylantern raids** (**Memes** tab, Events section). It is off by default. On 1.7, this setting does not stop the raid. See [Known limits](#known-limits).

### When it happens

| Ritual result | Raid chance |
|---|---|
| Positive | 10% |
| Negative | 50% |

The storyteller never picks this raid by itself. It comes only from a skylantern ritual. The ritual result text names the faction that comes for revenge. Some raiders arrive with burns.

---

## Trek beam-out

A pawn with the **Spacefarer** adult backstory can be beamed away after lovin'. For the backstory and its opinion effects, see [Backstories](Ideology-Traits-and-Cultures#backstories).

The Trek pod crash quest brings a Spacefarer pawn to your colony.

**Setting:** **Enable Trek Beamers** (**Memes** tab, Events section). It is on by default. It also controls the Trek pod crash quest.

### What happens

1. A Spacefarer pawn finishes lovin'.
2. There is a 25% chance that their people call them back.
3. About 10 seconds later at normal speed, you get the letter "*Name* loves and leaves." The pawn teleports off the map and leaves your colony.

---

## For the streamer

- Every event on this page has its own setting on the **Memes** tab. To stop an event at once, clear its setting. The skylantern raid is the exception (see [Known limits](#known-limits)).
- Base chances are low for Codex Punch and the raven visitor. Use the frequency sliders to see them more often in a series.
- Lovers' Retreat is off by default. Turn it on if you want it.

---

## Known limits

- **Enable skylantern raids** does not stop the skylantern raid on 1.7. A skylantern ritual can start a raid when the box is clear.
- If the mercenary is away from the map when the contract ends, for example in a caravan, the mercenary stays in your colony.
