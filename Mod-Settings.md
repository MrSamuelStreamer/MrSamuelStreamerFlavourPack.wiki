# Mod Settings

This page lists every option in the mod settings window. It gives the default and the range of each option, grouped by tab and section. Each section links to the page that explains the feature.

The information on this page is for RimWorld 1.7.

---

## Open the settings

1. In the main menu or in a game, open **Options**.
2. Click **Mod Settings**, then select **MSS Tweaks and Fun**.
3. Select a tab at the top of the window. The **Main** tab opens first.

Some options show only when the option above them is on. The tables tell you when this is the case.

### Tabs

| Tab | Shown when |
|---|---|
| [Main](#main) | Always |
| [Haunts](#haunts) | Always |
| [Genes](#genes) | Always |
| [Memes](#memes) | Always |
| [Pawn Portability](#pawn-portability) | Always |
| [Label Icons](#label-icons) | Always |
| [Font](#font) | Always |
| [Golden Cube](#golden-cube) | Always. The options need Anomaly. |
| [Tunnels](#tunnels) | Always |
| [Implant Salvage](#implant-salvage) | Implant Salvage is active |
| [Graffiti](#graffiti) | Graffiti Mod is active |
| [Black Hole](#black-hole) | Always |

The tabs show in the order above. **Golden Cube**, **Tunnels** and **Implant Salvage** have the same sort position, so their order can change.

---

## Main

### Gameplay

See [Gameplay Tweaks](Gameplay-Tweaks), [Interface and Controls](Interface-and-Controls) and [Colonist Actions](Colonist-Actions).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable wander delay modification** | Off | | Adds a delay before pawns start to wander. |
| **Include humanoid pawns** | Off | | Shown when wander delay is on. When off, only non-humanlike pawns get the delay. |
| **Wander delay: N seconds** | 0 | -2 to 200 seconds | Shown when wander delay is on. The wait never goes below 0.5 seconds. |
| **Enable 10 Seconds to Speed** | Off | | Changes to ultrafast speed after a delay. |
| **Delay: N seconds** | 10 | 1 to 60 seconds | Shown when 10 Seconds to Speed is on. |
| **Monitor these speeds:** | Paused, Normal | Paused, Normal, Fast | Shown when 10 Seconds to Speed is on. Click the button to add or remove a speed. |
| **Enable sub-normal speeds (1/2, 1/4, 1/8)** | On | | Adds three slow speed buttons above the speed bar. |
| **Enable lockpicking hostile-faction doors** | On | | Colonists can lockpick doors of hostile factions. |
| **Lockpicking minigame** | On | | Shown when lockpicking is on. When off, the lockpick succeeds when the wait ends. |
| **Enable reverse pick-pocket** | On | | A drafted colonist can put an explosive on a hostile pawn. |

### Ideology

**Needs:** Vanilla Ideology Expanded - Memes and Structures. This section shows only when that mod is active. See [Ideology, Traits and Cultures](Ideology-Traits-and-Cultures).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Blood Court leadership duels end on knockdown (non-lethal)** | On | | |
| **Days before another leadership challenge can be held [N]** | 15 | 1 to 60 days | Shown when non-lethal duels are on. |

### Mechanics

See [Gameplay Tweaks](Gameplay-Tweaks#mech-gestation-time).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Mech gestation time: ×N** | ×1 | ×0.025 to ×2, step 0.025 | Below the slider, a line shows the base gestation cycle time in hours (48 hours at ×1). |

### Spawning

See [Viewer Structures](Viewer-Structures) and [Raids and Factions](Raids-and-Factions).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Show "By Mr Samuel Streamer" label in the bottom left** | Off | | For the streamer only. Leave it off. |
| **Generate viewer-submitted structures in settlements and quest sites (disable if they cause issues)** | On | | Needs: Vanilla Expanded Framework. See [Viewer Structures](Viewer-Structures). |
| **Viewer structure spawn frequency [xN]** | x1 | x0 to x5 | Shown when viewer structures are on. 0 stops them at quest sites and encounter maps. |
| **Point of interest frequency [xN]** | x1 | x0 to x5 | Shown when viewer structures are on. 0 stops points of interest on the world map. |
| **Allow faction leaders to spawn on maps.** | On | | |
| **Faction leader raid chance [N]** | 40% | 0% to 100% | Shown when faction leaders can spawn. |
| **Boosts the chance for worldpawns to be part of raids, settlements, etc.** | On | | |

### Reformation Points

See [Ideology, Traits and Cultures](Ideology-Traits-and-Cultures).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable extra reformation points** | Off | | The other options in this section show only when this is on. |
| **Annual reformation points to give [N]** | 5 | 0 or more | |
| **Reformation points per baby born [N]** | 1 | 0 or more | |
| **Reformation points per defeated faction [N]** | 5 | 0 or more | |
| **Tech levels to get reformation points [N]** | 5 | 0 or more | |
| **Reformation points each set of tech levels [N]** | 1 | 0 or more | |
| **Reformation points per season change [N]** | 1 | 0 or more | |

### Colonist Bar

See [Interface and Controls](Interface-and-Controls).

| Setting | Default | Notes |
|---|---|---|
| **Enable colonist portrait hiding** | On | |
| **Show hidden portraits** | Off | Shown when portrait hiding is on. |
| **Restore all hidden colonists** | Button | Shown when portrait hiding is on. Shows all hidden colonists in the current game again. |

### Gravship

See [Pondering Orb](Pondering-Orb).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable Pondering Orb jump-events** | On | | |
| **Orb jump-event chance [N]** | 5% | 0% to 100% | Shown when jump-events are on. The chance is per gravship jump with an active Pondering Orb. |

### Technical

| Setting | Default | Notes |
|---|---|---|
| **Filter null defs in research unlocks (compatibility fix)** | On | Prevents errors from research projects that point to missing defs. |

### Factions

See [Raids and Factions](Raids-and-Factions) and [Gameplay Tweaks](Gameplay-Tweaks#breakdown-interval).

| Setting | Default | Notes |
|---|---|---|
| **Only replace faction leaders if they die** | Off | |
| **Breakdown MTB Days [N]** | 228 | The mean time between breakdowns of buildings, in days. 228 is the vanilla value. If you type 0 or less, the value goes back to 228. |

---

## Haunts

See [Haunts](Haunts).

### Core

| Setting | Default | Notes |
|---|---|---|
| **Show Haunts** | Off | |
| **Enable dynamic grave haunts (any buried colonist can haunt nearby pawns)** | Off | |
| **Show haunts dev dashboard (requires dev mode)** | On | |
| **Always show named haunt spirits (ignores drafted requirement)** | Off | |

### Progression

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Haunt progression speed [N]** | 100% | 25% to 400% | How fast named haunts get stronger. |
| **Haunt regression speed [N]** | 100% | 0% to 400% | How fast neglected haunts fade. At 0%, haunts never fade. |

### Kill Haunts

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable kill haunts (colonists may be haunted by their victims)** | On | | |
| **Kill haunt base chance [N]** | 15% | 1% to 50% | The chance after a colonist kills a humanlike pawn. |
| **Kill haunt cooldown: N day(s)** | 1 day | 0 or more, step 1 day | |
| **Max bad haunts per pawn: N** | 5 | 1 or more | |

### Poltergeist

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable poltergeist events** | Off | | |
| **Poltergeist intensity multiplier [N]** | 100% | 50% to 200% | |
| **Poltergeist event threshold [N]** | 0.50 | 0.25 to 2.00 | |

### Proximity & Cooldowns

| Setting | Default | Range |
|---|---|---|
| **Grave proximity radius [N cells]** | 50 cells | 1 or more |
| **Haunt check interval [N days]** | 2 days | 1 or more |
| **Haunt post-fire cooldown [N days]** | 4 days | 1 or more |

---

## Genes

See [Genes and Xenotypes](Genes-and-Xenotypes).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Disable the complexity limit for the B&S Incorporate gene** | Off | | Needs: Big and Small - Genes & More. |
| **Enable the Gene Stealer need for the Big and Small Incorporate Gene** | Off | | Needs: Big and Small - Genes & More. |
| **Enable gene mutators, e.g Heat Wave has a chance to give heat related genes** | Off | | |
| **Enable giving new genes on growth moments** | Off | | The options below show only when this is on. |
| **Gene Event Chance** | 100% | 0% to 100% | The chance that a gene choice appears, for example on a growth moment. |
| **Good Gene Chance N%** | 25% | 0% to 100% | |
| **Bad Gene Chance N%** | 25% | 0% to 100% | |
| **Neutral Gene Chance N%** | 25% | 0% to 100% | |
| **Random Gene Chance N%** | 25% | 0% to 100% | |

When you move one of the four gene type sliders, the other three change in proportion.

---

## Memes

### Social

See [Events](Events).

| Setting | Default | Notes |
|---|---|---|
| **Enable the Lover's Retreat Incidents** | Off | |
| **Allow any pawn to get pregnant** | Off | Shown when Lover's Retreat is on. |

### Events

See [Events](Events) and [Raids and Factions](Raids-and-Factions).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable Trek Beamers** | On | | Controls the Trek pod crash quest. It also controls the beam-out after lovin' for pawns with the **Spacefarer** backstory. See [Trek beam-out](Events#trek-beam-out). |
| **Enable mercenary hiring** | On | | |
| **Use Mr Streamer mercenaries** | Off | | Shown when mercenary hiring is on. |
| **Enable skylantern raids** | Off | | On 1.7, this setting does not stop the raid after a skylantern ritual. See [Skylantern raid](Events#skylantern-raid). |
| **Enable IED pod scatter raids** | On | | |
| **Enable raven creep joiner (a sapient raven may wander into your colony)** | On | | |
| **Raven creep joiner frequency [xN]** | x1.0 | x0.1 to x5 | Shown when the raven creep joiner is on. |
| **IED lifespan before decay -> N days (0 = never)** | 45 days | 0 or more, step 5 days | Always shown, so IEDs from past raids continue to decay. |
| **Chance a decaying IED detonates instead of fizzling [xN]** | 0.3 | 0 to 1 | Always shown. |
| **Days between fissions -> N days** | 7 days | 1 or more | Always shown. Needs: Alpha Genes and Vanilla Expanded Framework. Sets the interval of the Alpha Genes asexual fission. |

### Combat

See [Gameplay Tweaks](Gameplay-Tweaks) and [Events](Events).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable recoil damage for small pawns** | Off | | |
| **Recoil damage multiplier [xN]** | x0.1 | x0 to x2 | Always shown. |
| **Enable recoil knockback for small pawns** | Off | | |
| **Recoil knockback multiplier [xN]** | x0.1 | x0 to x2 | Always shown. |
| **Enable the Codex Punch incident** | On | | |
| **Codex Punch frequency [xN]** | x1.0 | x0.5 to x5 | Shown when Codex Punch is on. |

---

## Pawn Portability

See [Pawn Export](Pawn-Export) for what each option does.

| Setting | Default | Range |
|---|---|---|
| **Show Export Pawn gizmo on colonists** | Off | |
| **Enable Pawn Export/Import Debug Logging** | Off | |
| **Enable template character wanderer joins (named characters may wander into your colony)** | Off | |
| **Template wanderer frequency [xN]** | x1.0 | x0.1 to x5 |
| **Template characters can appear in raids, caravans and other non-player groups** | Off | |
| **Chance per generated pawn: N** | 2% | 0% to 100% |
| **Colour template character names** | Off | |
| **Name colour (name such as green, or #hex)** | green | |
| **Also colour hostile template characters (off keeps the vanilla red enemy name)** | Off | |
| **Excluded templates (never appear randomly)** | None | |
| **Load user-exported pawn templates for use in events** | On | |

---

## Label Icons

These options control the icons beside the map labels of humanlike pawns. All icons are on by default. See [Interface and Controls](Interface-and-Controls).

| Setting | Default |
|---|---|
| **Dying (life-threatening condition, or bleeding out within 6 hours)** | On |
| **Bleeding** | On |
| **Mental break** | On |
| **Drafted** | On |
| **User-submitted template character** | On |
| **Sick (disease or infection)** | On |
| **Needs tending** | On |
| **Toxic buildup (moderate or worse)** | On |

---

## Font

This tab changes the font of the game interface. You can use any font that is installed on your computer. See [Interface and Controls](Interface-and-Controls).

| Control | Default | Notes |
|---|---|---|
| **Current font: N** | Vanilla (game default) | Shows the selected font. |
| **Choose font...** | Button | Opens a list of fonts with a search box. |
| **Reset to the default font** | Button | Goes back to the vanilla font. |

Some open windows keep the old font until you open them again or restart the game.

---

## Golden Cube

**Needs:** Anomaly. Without Anomaly, the tab shows only a message. See [Raids and Factions](Raids-and-Factions).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable Golden Cube Implant on raiders** | On | | |
| **Implant chance per raider: N** | 0.5% | 0% to 25% | Shown when the implant is on. |
| **Transfer-on-kill chance: N** | 50% | 0% to 100% | Shown when the implant is on. |

---

## Tunnels

See [Tunnel Network](Tunnel-Network).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable tunnels on new worlds** | Off | | Applies only to new worlds. Existing saves do not change. A line below shows the state of the current save. |

### Travel speed

| Setting | Default | Range |
|---|---|---|
| **Default tiles/hour: N** | 3 | 1 to 20, step 0.5 |
| **Researched tiles/hour: N** | 12 | 3 to 30, step 0.5 |

### Map generation

| Setting | Default | Range |
|---|---|---|
| **Ruby vein spawn chance: N** | 0.5% | 0% to 5%, step 0.1% |

### Incidents

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Disable tunnel incidents entirely** | Off | | |
| **Incident weight multiplier: N** | 1.00 | 0.05 to 2, step 0.05 | Shown when tunnel incidents are not disabled. |
| **Allow combat tunnel incidents (insects, factions)** | On | | Shown when tunnel incidents are not disabled. |

### Quest sites

These options work even when tunnels are off.

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Quest site radius step (0 = disabled): N** | 0 | 0 to 4 | Steps: vanilla, 4x, 8x, 16x, unlimited. |
| **Quest site min radius step: N** | 0 | 0 to 3 | Steps: vanilla, 4x, 8x, 16x. |

---

## Implant Salvage

**Needs:** Implant Salvage. See [Mod Compatibility](Mod-Compatibility).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Chance a surviving implant is biocoded: N** | 75% | 0% to 100% | A biocoded implant becomes one **biocoded remains** item (15 silver). It cannot be installed. See [Mod Compatibility](Mod-Compatibility#implant-salvage). |

---

## Graffiti

**Needs:** Graffiti Mod. See [Mod Compatibility](Mod-Compatibility).

| Setting | Default | Notes |
|---|---|---|
| **Graffiti is permanent** | Off | Colonists do not clean graffiti. Deconstruct it, or build or smooth over the surface, to remove it. |

---

## Black Hole

This tab changes the look of the sky. The changes apply immediately. See [Gameplay Tweaks](Gameplay-Tweaks#black-hole-and-sun-growth).

| Setting | Default | Range | Notes |
|---|---|---|---|
| **Enable black hole (replaces the home star with a black hole)** | Off | | |
| **Sunlight cap: N** | 25% | 5% to 100% | Shown when the black hole is on. |
| **Enable black hole growth over time** | On | | Shown when the black hole is on. |
| **Growth rate (area doublings per year): N** | 1 | 0 to 5 | Shown when black hole growth is on. |
| **Growth max (radius multiplier cap): N** | 16 | 1 to 32 | Shown when black hole growth is on. |
| **Enable sun size growth over time (independent of black hole)** | Off | | |
| **Sun growth rate (area doublings per year): N** | 1 | 0 to 5 | Shown when sun size growth is on. |
| **Sun growth max (radius multiplier cap): N** | 4 | 1 to 32 | Shown when sun size growth is on. |

---

## Known limits

- The **Resource Generator**, **Generator Mod** and **Pawn Lifting** tabs do not show on 1.7. Their compatibility parts do not load on 1.7.
- Some slider tooltips on the **Wander delay** and **Genes** options show a raw text key instead of a description.
