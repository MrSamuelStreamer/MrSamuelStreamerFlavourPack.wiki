# Gameplay Tweaks

The mod makes a number of small changes to vanilla gameplay. Some changes have a setting. Other changes are always on. This page also covers the black hole sky option and the mod's scenario parts.

The information on this page is for RimWorld 1.7.

**Needs:** no DLC. Mech gestation time and the war orchin need Biotech.

This page has these parts:

1. [Tweaks with a setting](#tweaks-with-a-setting)
2. [Changes that are always on](#changes-that-are-always-on)
3. [Black hole and sun growth](#black-hole-and-sun-growth)
4. [Scenario parts](#scenario-parts)
5. [For the streamer](#for-the-streamer)
6. [Known limits](#known-limits)

To open the settings, go to **Options > Mod Settings > MSS Tweaks and Fun**. For all defaults and ranges, see [Mod Settings](Mod-Settings).

---

## Tweaks with a setting

### Wander delay

When a pawn has nothing to do, it wanders. Between steps, it waits for a short time. This tweak makes that wait longer or shorter.

- **Setting:** **Enable wander delay modification** (**Main** tab, Gameplay section). See [Mod Settings](Mod-Settings#gameplay).
- **Wander delay: N seconds** adds the value to each wait. A negative value makes the wait shorter.
- The wait is never shorter than 0.5 seconds.
- By default, only animals and other non-humanlike pawns get the delay. To include colonists and other humanlike pawns, turn on **Include humanoid pawns**.

### Mech gestation time

**Needs:** Biotech.

This tweak changes how long a mech gestator takes to make a mech.

- **Setting:** **Mech gestation time: ×N** (**Main** tab, Mechanics section). See [Mod Settings](Mod-Settings#mechanics).
- A value below ×1 makes gestation faster. A value above ×1 makes it slower. For example, ×0.5 halves the time.
- Below the slider, the line **Base gestation cycle time** shows the result in hours.
- The value applies when the game starts and each time you close the settings.

### Breakdown interval

This tweak changes how often buildings break down.

- **Setting:** **Breakdown MTB Days [N]** (**Main** tab, Factions section). See [Mod Settings](Mod-Settings#factions).
- The value is the mean time between breakdowns, in days, for each building that can break down.
- The vanilla value is 228 days. A smaller number gives more breakdowns. A larger number gives fewer.

### Recoil

When recoil is on, a pawn can get hurt or pushed back when it fires a ranged weapon.

- **Settings:** **Enable recoil damage for small pawns** and **Enable recoil knockback for small pawns** (**Memes** tab, Combat section). Both are off by default. See [Mod Settings](Mod-Settings#combat).
- Recoil applies only when one of these is true:
  - The pawn's body size is less than 1.
  - The weapon's mass is more than 10 kg.
- Recoil applies to pawns only, not to turrets.

The game calculates recoil after each shot:

| Effect | Formula | Extra for body size less than 0.5 |
|---|---|---|
| Damage (blunt, to the shooter) | weapon mass ÷ body size × **Recoil damage multiplier** | +1 to 12 damage |
| Knockback (away from the target) | weapon mass ÷ body size × **Recoil knockback multiplier** | +0.5 to 3 cells |

Both multipliers are x0.1 by default. For example, a pawn with body size 0.8 fires a 4 kg weapon. The pawn takes 0.5 blunt damage and moves back 0.5 cells.

The pawn moves back only if the new cell is on the map and a pawn can stand there.

---

## Changes that are always on

These changes have no setting.

| Change | What you see |
|---|---|
| Ageing sliders | In custom difficulty, the child and adult ageing sliders can go down to 0. They move in steps of 0.1. |
| Longer pawn names | The rename window accepts names of up to 4096 characters. The text box is wider. |
| Drug binges | Pawns can binge on every drug, including drugs from other mods. |
| Social text | Chitchat, rapport, romance attempts and insults can use extra slang lines, for example "rizzed" or "the sigma male grindset". |
| Trader names | Trader names can use extra business names, for example "Rizz Corp", "Hustle University" and "Drop-shipping Co.". |
| War urchin | Needs: Biotech. The war urchin mech is renamed to "war orchin". |

The mod also changes other vanilla content. These changes are on their own pages:

- Mech serum changes, and new smelter and crematorium bills: [Items and Crafting](Items-and-Crafting).
- New wild plants and animals in vanilla biomes: [Buildings, Plants and Animals](Buildings-Plants-and-Animals).
- The pirate culture: [Ideology, Traits and Cultures](Ideology-Traits-and-Cultures).
- The exorcism operation: [Haunts](Haunts).
- The world map elevation overlay button: [Interface and Controls](Interface-and-Controls).

---

## Black hole and sun growth

This option replaces the home star with a black hole. The sky gets dark, and the black hole can grow over time. A separate option makes the normal sun grow.

**Settings:** the **Black Hole** tab. See [Mod Settings](Mod-Settings#black-hole). Both options are off by default.

### Turn on the black hole

1. Open **Options > Mod Settings > MSS Tweaks and Fun**, then select the **Black Hole** tab.
2. Turn on **Enable black hole (replaces the home star with a black hole)**.
3. Optional: set **Sunlight cap**, and the growth options.

The change applies immediately, even in a game in progress. You do not need to restart.

### What the black hole does

On the map:

- The game adds a permanent "black hole" condition.
- The light level moves to the **Sunlight cap** value (25% by default). The change is gradual.
- Pawns do not do recreation outdoors.
- The condition cannot run at the same time as an eclipse or a volcanic winter.

On the world map:

- A black hole with a glowing disc replaces the sun.
- The planet is darker, and the sky background is almost black.
- The stars have different colours, and the black hole bends their light.

If you turn the option off, the condition ends. The message is "The black hole has dissipated. The star's light slowly returns."

### Growth

- **Enable black hole growth over time** is on by default.
- **Growth rate** is in area doublings per in-game year. At rate 1, the black hole doubles its area each year.
- **Growth max** limits the size. At 16, the black hole grows to 16 times its start radius.
- Growth uses game time. It stops when the game is paused.

### Sun growth

**Enable sun size growth over time (independent of black hole)** makes the normal sun on the world map grow. It has its own rate and maximum. It has no effect while the black hole is on.

---

## Scenario parts

The mod adds three parts to the scenario editor.

| Part | Category | What it does |
|---|---|---|
| **Pursuing Faction** | Misc | Insects hunt the colony. See [Pursuing Faction](#pursuing-faction). |
| **Start with all research** | Rule | All research projects are complete when the game starts. |
| **Enable tunnel system** | Rule | Turns on the tunnel network for this game. See [Tunnel Network](Tunnel-Network). |

You can add each part one time per scenario.

### Pursuing Faction

With this part, the insect faction hunts your colony. The game adds the insect faction if the world does not have it.

What happens on the start map:

1. Soon after the game starts, the letter "Incoming Pursuers" arrives. It tells you to gather your supplies and flee.
2. An alert shows "Pursuers" and the time until the raid. The alert turns red in the last day.
3. After about half a day, an insect raid walks in from the map edge and attacks at once.
4. While you stay on the map, a new raid comes each half day.

Each raid has at least 5000 points. If the normal threat points × 1.5 is larger, the raid uses that value.

When the game removes a map, for example after you abandon it, the timers for that map stop. On each new map, the warning comes after 14 to 16 days. The first raid comes after 18 to 35 days.

In the scenario editor, you can change these values:

- The faction, the raid arrival mode, the delays and the raid points.
- **Allow on non-player home maps**.
- The **Map generators**, **Landmarks**, **Mutators** and **Things** lists. An entry in these lists makes a map safe. On a safe map, the pursuit stops and the letter "Safe from ..." arrives.

---

## For the streamer

These debug actions need development mode:

| Category | Action | What it does |
|---|---|---|
| Scenario | **Reset Pursuer Timers** | Starts the Pursuing Faction timers again on all maps. |
| Elevation Painting | **Paint Elevation +250 / -250** (single tile, radius 5 or radius 10) | Raises or lowers the elevation of world tiles. |
| Elevation Painting | **Reset Elevation to 0** (single tile, radius 5 or radius 10) | Sets the elevation of world tiles to 0. |
| Landmarks | **Clear All Landmarks** | Removes all landmarks from the world. |
| Landmarks | **Clear All Features** | Removes all world feature names, then makes new ones. |

---

## Known limits

- Sun growth starts again at normal size each time you load a save. Black hole growth continues from the save.
- In the Pursuing Faction part, the safe lists are empty by default. If you do not fill them, the pursuit does not stop.
- The **Wander delay** slider tooltip shows a text key, not a description.
