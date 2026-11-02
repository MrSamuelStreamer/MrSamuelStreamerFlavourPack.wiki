# Pawn Export (Pawn Portability)

Pawn Portability lets you save a pawn from one game as an XML file. Another game can then load that file. The pawn can join the colony as a wanderer, or appear in raids, caravans and other groups.

This page has three parts:

1. [Export a pawn and send it in](#export-a-pawn-and-send-it-in) (for viewers)
2. [Load submitted pawns into a series](#load-submitted-pawns-into-a-series) (for the streamer)
3. [Reference](#reference) (settings, file format and rules)

The information on this page is for RimWorld 1.7.

---

## Export a pawn and send it in

### Requirements

- RimWorld with **MSS Tweaks and Fun** active.
- The pawn must be a colonist that you control, or a prisoner of your colony. You cannot export animals.

### Procedure

1. Open **Options > Mod Settings > MSS Tweaks and Fun**, then select the **Pawn Portability** tab.
2. Turn on **Show Export Pawn gizmo on colonists**.
3. In your game, select the pawn. Click the **Export Pawn** button in the button bar.
4. Fill in the export window:
   - **Def Name:** the file name and internal ID. The default is `MSSFP_Pawn_<FirstName>`. Make it unique, for example `MSSFP_Pawn_Ada_YourName`.
   - **Origin Series:** optional. Where the pawn comes from.
   - **Narrative Notes:** optional. A short story about the pawn.
5. Read the **Required Mods** list on the right. "Core only" means the pawn needs no other mods.
6. Click **Export**. A message shows the path of the new file.

### Where the file goes

The file is saved to the `ExportedPawns` folder in your RimWorld save-data folder. Spaces in the Def Name become underscores in the file name.

| System | Folder |
|---|---|
| Windows | `%USERPROFILE%\AppData\LocalLow\Ludeon Studios\RimWorld by Ludeon Studios\ExportedPawns\` |
| macOS | `~/Library/Application Support/RimWorld/ExportedPawns/` |
| Linux | `~/.config/unity3d/Ludeon Studios/RimWorld by Ludeon Studios/ExportedPawns/` |

> **Caution:** An export with the same Def Name replaces the old file without a warning. Two pawns with the same first name get the same default Def Name. Change the Def Name before you click **Export**.

### Send it in

Send the `.xml` file. Tell the streamer which mods are in the **Required Mods** list. If the streamer does not run a mod, the items, genes, traits or hediffs from that mod are removed from the pawn when it loads.

### What is saved

| Saved | Not saved |
|---|---|
| Name, gender, age | Inventory (items carried) |
| Body type, head, hair, hair colour, skin colour, beard, tattoos, favourite colour | Item colours |
| Backstories, traits | Memories, ideology, royal titles, work priorities |
| Skill levels and passions | Relationships |
| Xenotype and genes | |
| Abilities | |
| Weapons and apparel (type, material, quality, hit points) | |
| Implants, bionics and permanent scars | Fresh wounds, diseases, temporary conditions |

---

## Load submitted pawns into a series

You do not need to change the mod. The game loads submitted files from the `ExportedPawns` folder.

### Procedure

1. Put the submitted `.xml` files in the `ExportedPawns` folder (see [Where the file goes](#where-the-file-goes)). If the folder does not exist, create it.
   - Put the files directly in the folder. The game does not read subfolders.
   - If two files have the same name, rename one before you copy it.
2. Open **Options > Mod Settings > MSS Tweaks and Fun > Pawn Portability**.
3. Make sure that **Load user-exported pawn templates for use in events** is on. It is on by default.
4. Click **Reload user templates**. Read the message: "Reloaded user templates: N loaded." Restarting the game does the same thing.
5. Turn on one or both ways for the pawns to appear. **Both are off by default.** If both are off, the loaded pawns never appear.
   - **Enable template character wanderer joins (named characters may wander into your colony)**: a loaded pawn can arrive as a wanderer and join the colony ("A familiar face" letter). Use **Template wanderer frequency** to make it more or less frequent (x0.1 to x5).
   - **Template characters can appear in raids, caravans and other non-player groups**: the game can use a loaded pawn in place of a pawn it makes for another faction. Set the chance with **Chance per generated pawn** (default 2%).
6. Optional: to stop a pawn from appearing, select it in **Excluded templates (never appear randomly)**.

### What happens in the game

- Each template appears **one time per game**. The settings tab shows "Templates used this game". Click **Reset used templates for this game** to allow them to appear again.
- A template does not appear if a pawn with the same first and last name is alive in the game.
- Template pawns get a hidden marker. Because of this marker, you can colour their names (see [Settings](#settings)). You can also show a map label icon for them: turn on **User-submitted template character** in **Mod Settings > MSS Tweaks and Fun > Label Icons**.
- Templates only replace pawns that have a human body. Humanlike races with a different body, for example sapient animals from Big and Small, are never replaced. A faction made only of these races never brings a template.
- The Hire Mercenaries event uses only the characters that come with the mod. It does not use submitted pawns.
- There is no menu option to spawn one specific submitted pawn by hand.

> **Tip:** Most templates arrive as raiders, and each one appears only once per game. A template raider can die before anyone sees its name. To check whether templates appeared, read "Templates used this game" in the settings tab. To make them easy to see, turn on **Colour template character names** and the **User-submitted template character** label icon.

### If a pawn does not load

1. Turn on **Enable Pawn Export/Import Debug Logging**.
2. Click **Reload user templates**.
3. Open the debug log and look for lines that start with `[PawnPortability]`.

Common causes:

| Cause | Result |
|---|---|
| The file is in a subfolder | The game does not see the file. |
| The file has no `defName` | The game skips the file and writes a warning. |
| The `defName` is the same as a character that comes with the mod | The game skips the file. The mod character is used. |
| Two files have the same `defName` | The game loads only the first file. |
| The file is broken XML | The game skips the file and writes an error. |
| The file contains two exports pasted together | The game skips the file. The error is "Unexpected XML declaration". Split it into two files, each with one `<?xml ...?>` line at the top. |

---

## Reference

### Settings

All settings are in **Options > Mod Settings > MSS Tweaks and Fun > Pawn Portability**.

| Setting | Effect |
|---|---|
| **Show Export Pawn gizmo on colonists** | Shows the **Export Pawn** button on colonists and prisoners. |
| **Enable Pawn Export/Import Debug Logging** | Writes detailed export, load and spawn messages to the log. |
| **Enable template character wanderer joins (named characters may wander into your colony)** | Lets loaded templates arrive as wanderers who join the colony. |
| **Template wanderer frequency** | Multiplies the chance of the wanderer event. Shown only when wanderer joins are on. |
| **Template characters can appear in raids, caravans and other non-player groups** | Lets the game use a template for pawns of other factions. |
| **Chance per generated pawn** | Chance that one generated pawn becomes a template. |
| **Templates used this game** / **Reset used templates for this game** | Shows which templates have appeared in this game, and clears the list. Shown only in a game. |
| **Colour template character names** | Colours the names of template pawns. |
| **Name colour (name such as green, or #hex)** | A colour name or a `#hex` value. The tab shows a preview. |
| **Also colour hostile template characters (off keeps the vanilla red enemy name)** | Also colours enemy template pawns. When off, enemies keep the red name. |
| **Excluded templates (never appear randomly)** | Selected templates never appear from the wanderer event or in other factions' groups. |
| **Load user-exported pawn templates for use in events** | Loads files from `ExportedPawns` at start-up. Shows the folder path, the number loaded, and the **Reload user templates** button. |

For defaults and ranges, see [Mod Settings](Mod-Settings#pawn-portability).

### When files load

- At game start-up, if **Load user-exported pawn templates for use in events** is on.
- When you click **Reload user templates**.

Files do not reload when you load a save. If you turn the setting off, templates that are already loaded stay loaded until you restart the game.

### File format

Each file contains one template:

```xml
<MSSFP.PawnPortability.Defs.PawnTemplateDef>
    <defName>MSSFP_Pawn_Ada</defName>
    <label>Ada</label>
    <schemaVersion>1</schemaVersion>
    <mode>Template</mode>
    <requiredMods>...</requiredMods>
    <originSeries>My Series</originSeries>
    <narrativeNotes>Why this pawn matters.</narrativeNotes>
    <kindDef>Colonist</kindDef>
    <gender>Female</gender>
    <name><first>Ada</first><last>Smith</last></name>
    <story>...</story>
    <skills>...</skills>
    <genes>...</genes>
    <hediffs>...</hediffs>
    <equipment>...</equipment>
    <apparel>...</apparel>
    <abilities>...</abilities>
    <style>...</style>
</MSSFP.PawnPortability.Defs.PawnTemplateDef>
```

You can edit the file in a text editor. The full list of fields is in [`Defs/PawnTemplates/README.md`](https://github.com/MrSamuelStreamer/MrSamuelStreamerFlavourPack/blob/main/1.7/Defs/PawnTemplates/README.md).

Notes:

- If you remove `<gender>`, the pawn becomes male.
- `<requiredMods>` is for information only. The game does not check it.
- `<mode>Snapshot</mode>` exports all hediffs, not only implants and scars. The **Export Pawn** button always uses `Template`. Only the structure exporter (Vanilla Factions Expanded integration) uses Snapshot.

### Missing mods

The exporter adds a `MayRequire="<packageId>"` attribute to each reference to a def from a mod other than Core. If that mod is not active when the file loads:

- Items, hediffs, traits, genes and abilities from that mod are removed.
- If an item has no valid material, the game uses the default material for that item.
- If the file has a `<genes>` block and Biotech is active but the xenotype is missing, the pawn becomes a Baseliner.

### How a template becomes a pawn

The game makes a normal new pawn, then replaces parts of it with the data in the template:

- Fields that are not in the template keep the values that the game generated.
- Traits, genes, hediffs, weapons and apparel are replaced completely.
- Only the skills in the template change. Other skills keep their generated values.
- Abilities are added to the abilities that the pawn already has.

## Related pages

- [Interface and Controls](Interface-and-Controls#label-icons): the map label icon for template pawns.
- [Raids and Factions](Raids-and-Factions#familiar-faces): how the game reuses known pawns in raids.
- [Viewer Structures](Viewer-Structures): the other thing that viewers can send in.
- [Developer Guide](Developer-Guide): the repository and its guides.

## Known limits

- The **Export Pawn** button and its window are in English only.
- Inventory, item colours, memories, ideology, royal titles and work priorities are not exported.
- There is no in-game way to spawn one specific template or to check a file. These debug actions exist only in the 1.6 version of the mod.
