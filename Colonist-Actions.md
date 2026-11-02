# Colonist Actions

The mod adds three right-click actions for colonists. A colonist can lockpick a locked door, slip a live explosive onto an enemy, or send a downed pawn to a bed with a balloon.

The information on this page is for RimWorld 1.7.

**Needs:** no DLC and no other mods.

| Action | Right-click on | Colonist must be | Setting |
|---|---|---|---|
| [Lockpick a door](#lockpick-a-door) | A door that the colonist cannot open | Drafted | **Enable lockpicking hostile-faction doors** (on) |
| [Reverse pick-pocket](#reverse-pick-pocket) | A hostile pawn | Drafted | **Enable reverse pick-pocket** (on) |
| [Balloon extraction](#balloon-extraction) | A downed pawn | Drafted or undrafted | None |

All three actions need a colonist with the Manipulation capacity. Mechanoids cannot lockpick or reverse pick-pocket. You can give the order to one selected colonist only.

---

## Lockpick a door

A lockpicked door stays the property of its faction. After the lockpick, your colonists can open it and walk through it.

### Procedure

1. Select one colonist and draft it.
2. Right-click a door that the colonist cannot open, for example a door of a hostile faction.
3. Click **Lockpick &lt;door&gt;**.

The colonist walks to the door and works on the lock. A progress bar shows the wait. When the wait ends, one of two things happens:

- If **Lockpicking minigame** is on, the minigame opens. See [The minigame](#the-minigame).
- If **Lockpicking minigame** is off, the lockpick succeeds.

When the lockpick succeeds, the door opens. The inspect pane of the door shows "Lockpicked — colonists can open this door."

If the option shows **Cannot lockpick &lt;door&gt;**, the colonist has no path to the door, or another pawn has reserved it.

### Time to lockpick

The base time is 8 seconds (480 ticks). Two things make it shorter:

| Factor | Effect |
|---|---|
| Manipulation | The time is divided by the Manipulation level. Levels below 15% count as 15%. |
| Crafting skill | The time is divided by 1 + (Crafting level / 20). Crafting 20 halves the time. |

The time is never shorter than 1 second (60 ticks). The colonist gets a small amount of Crafting experience during the wait.

### The minigame

The game pauses while the minigame window is open.

1. Look at the bar. A yellow marker moves from side to side. A green zone is on the bar.
2. Click when the marker is in the green zone. You can also press Space or Enter.
3. Do this 3 times to set all 3 tumblers.

| Rule | Value |
|---|---|
| Tumblers to set | 3 |
| Tries | 3. A miss uses 1 try. A hit does not use a try. |
| Green zone width | 10% of the bar at Crafting 0, up to 35% at Crafting 20 |
| Marker speed | Faster after each tumbler you set |
| Reward for a win | 200 Crafting experience |

The lockpick fails if you use all 3 tries. It also fails if you click **Cancel**, click the close button, or press Escape. After a failure, give the order again to make a new attempt.

### Rules

- Doors that need hacking and jammed doors cannot be lockpicked.
- Only pawns of your faction that can open doors get through a lockpicked door.
- The game saves which doors are lockpicked, for each map.
- If you turn off **Enable lockpicking hostile-faction doors**, lockpicked doors lock again for your colonists.

---

## Reverse pick-pocket

A colonist slips a live explosive into the pocket of an enemy. The explosive goes off a short time later.

### What the colonist needs

One of these:

- A worn grenade belt with at least 1 charge. The option shows **Reverse pick-pocket a grenade**.
- A mortar shell in its inventory. The option shows the shell name, for example **Reverse pick-pocket a high-explosive shell**.

The menu shows one option for each grenade belt and for each type of shell that the colonist carries.

### Procedure

1. Select one colonist and draft it.
2. Right-click a hostile pawn.
3. Click the **Reverse pick-pocket** option for the explosive that you want to use.

The colonist walks to the target and plants the explosive. This takes less than 1 second (45 ticks). Then:

1. The colonist uses 1 belt charge or 1 shell.
2. The target gets a **planted explosive** condition with a countdown. A message says "&lt;colonist&gt; slipped a live explosive onto &lt;target&gt;. 5 seconds!"
3. The colonist sprints out of the blast radius. Your own orders override this.

### What happens to the explosive

| Event | Result |
|---|---|
| The 5-second fuse (300 ticks) ends | The explosive goes off at the target's position. |
| The target dies before the fuse ends | The explosive goes off at once. |
| The target is not on a map when the fuse ends | Nothing explodes. |

The explosion has the same damage and radius as the grenade or shell that you used. Your colonist is the cause of the explosion.

### Rules

- The action always succeeds. If the job stops before the plant, the colonist keeps the explosive.
- More than one colonist can plant on the same target. Each explosive has its own fuse and its own explosion.

---

## Balloon extraction

A colonist ties a balloon to a downed pawn. The pawn flies up off the map and lands in a free bed in your colony.

The balloon is the **Rimton Surface to Air Recovery Device**. For how to get it, see [Items and Crafting](Items-and-Crafting).

### Procedure

1. Put at least 1 balloon in the inventory of a colonist.
2. Select that colonist. It can be drafted or undrafted.
3. Right-click a downed pawn and click **Extract &lt;pawn&gt;**.

The colonist walks to the pawn and attaches the balloon. The colonist uses 1 balloon.

### Where the pawn goes

| Pawn | Bed |
|---|---|
| Your colonist | A free bed for patients |
| A hostile pawn | A free prisoner bed. The pawn becomes your prisoner. |
| Any other pawn that is not in your colony | A free prisoner bed. The pawn becomes a guest of your colony. |

The bed is assigned to the pawn. If the bed is gone when the pawn lands, the pawn drops at the landing position.

### Why the option is not available

| Message | Cause |
|---|---|
| **Cannot extract &lt;pawn&gt;: Not downed** | The pawn is not downed. |
| **Cannot extract &lt;pawn&gt;: No path** | The colonist cannot reach the pawn. |
| **Cannot extract &lt;pawn&gt;: No beds available** | No free bed of the correct type exists. |
| No **Extract** option | The selected colonist has no balloon in its inventory. |

---

## Settings

The lockpick and reverse pick-pocket settings are in **Options > Mod Settings > MSS Tweaks and Fun > Main**, in the **Gameplay** section:

- **Enable lockpicking hostile-faction doors**
- **Lockpicking minigame** (shown only when lockpicking is on)
- **Enable reverse pick-pocket**

For the defaults, see [Mod Settings](Mod-Settings#gameplay). Balloon extraction has no setting.

## Related pages

- To move colonists through tunnels, see [Tunnel Network](Tunnel-Network).

## Known limits

- The **Extract** option can show for a guilty pawn that is not downed. The job then stops before the colonist attaches the balloon.
