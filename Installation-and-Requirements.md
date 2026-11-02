# Installation and Requirements

MSS Tweaks and Fun is a flavour pack for Mr Samuel Streamer's RimWorld playthroughs. This page tells you how to install the mod, what it needs, and where to put it in your load order.

The information on this page is for RimWorld 1.7.

---

## Requirements

**Needs:** [Harmony](https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077) (`brrainz.harmony`).

| Item | Value |
|---|---|
| Mod name | MSS Tweaks and Fun |
| Package ID | `MSS.FlavourPack` |
| Steam Workshop ID | 3379574408 |
| Supported game versions | 1.6, 1.7 |
| Hard dependency | Harmony |
| DLC | All optional |
| Other mods | All optional |

---

## Install the mod

### From the Steam Workshop

1. Subscribe to Harmony.
2. Subscribe to MSS Tweaks and Fun.
3. Start RimWorld and open **Mods**. Make sure that both mods are active.

### By hand

1. Install Harmony.
2. Copy the mod folder into the `Mods` folder of your RimWorld installation.
3. Start RimWorld and open **Mods**. Make sure that both mods are active.

After you install the mod, its settings are in **Options > Mod Settings > MSS Tweaks and Fun**. See [Mod Settings](Mod-Settings) for each tab and its defaults.

---

## Load order

Put Harmony at the top of the list. Put MSS Tweaks and Fun after Core, the DLCs and the large mods that it works with.

The mod tells the game to load after these mods. The game's auto-sort uses this list.

| Group | Package IDs |
|---|---|
| Framework | `brrainz.harmony` |
| Core and DLC | `Ludeon.RimWorld`, `Ludeon.RimWorld.Ideology`, `Ludeon.RimWorld.Royalty`, `Ludeon.RimWorld.Biotech`, `Ludeon.RimWorld.Anomaly`, `Ludeon.RimWorld.Odyssey` |
| Other mods | `Mlie.GraffitiMod`, `redmattis.bigsmall.core`, `vanillaexpanded.achievements`, `Aoba.Fortress.Industrial.Citadel`, `Azazellz.TransportShuttleStandalone`, `oskarpotocki.vanillafactionsexpanded.core`, `mlie.resourcegenerator`, `rebuild.cotr.doorsandcorners`, `void.charactereditor`, `vanillaexpanded.vee`, `sarg.alphagenes`, `oskarpotocki.vfe.tribals`, `vanillaquestsexpanded.generator`, `cp.uncle.boris.brainwash.chair`, `rh2.handtohand`, `VanillaExpanded.VMemesE`, `kindseal.ufli`, `oskarpotocki.vfe.pirates` |

You do not need any of the mods in the "Other mods" row. The list only controls the order when they are active.

---

## What loads

On RimWorld 1.7, the game always loads the `Common` and `1.7` folders. It loads each `Compatibility/<mod>/1.7` folder only when that DLC or mod is active. For the full list of supported mods, see [Mod Compatibility](Mod-Compatibility).

---

## DLC features

All DLCs are optional. Content that needs a DLC appears only when that DLC is active.

| DLC | What it adds in this mod |
|---|---|
| Ideology | Generic names for the real-world religion memes (for example "Church Origin"). Skylantern raids after a skylantern ritual. See [Events](Events#skylantern-raid). Body mechanisation precepts. See [Ideology, Traits and Cultures](Ideology-Traits-and-Cultures). |
| Biotech | When a child becomes an adult, the pawn gets 1 to 3 random genes from a list. The Cleansweeper mech can do Minesweeping work. The war urchin is renamed "war orchin". Extra xenotypes. See [Genes and Xenotypes](Genes-and-Xenotypes), [Raids and Factions](Raids-and-Factions#minesweeping-work-type) and [Gameplay Tweaks](Gameplay-Tweaks#changes-that-are-always-on). |
| Anomaly | The golden cube implant condition and its removal surgery. The "void insanity" condition on pawns that the mod's resurrector items bring back. See [Raids and Factions](Raids-and-Factions#golden-cube-implant) and [Items and Crafting](Items-and-Crafting#mech-serums). |
| Odyssey | A powered Pondering Orb on a gravship adds 5 tiles to the gravship launch range. Tunnel entrances get a world landmark. See [Pondering Orb](Pondering-Orb) and [Tunnel Network](Tunnel-Network). |

---

## Known limits

- Some compatibility folders load only on RimWorld 1.6. Their settings tabs do not appear on 1.7. See [Mod Compatibility](Mod-Compatibility).
- Without Biotech, some patches in the `1.7/Patches` folder do not find their target. The game log can show patch errors at start-up.
