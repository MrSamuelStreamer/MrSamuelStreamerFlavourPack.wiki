# Developer Guide

This page is for people who change the mod's code or add content to it. It tells you how to build the mod, how settings tabs and compatibility folders work, and where you can extend the mod with XML or C#.

The information on this page is for RimWorld 1.7.

---

## Repository layout

| Folder or file | Contents |
|---|---|
| `About/` | `About.xml`. The package ID is `MSS.FlavourPack`. The only hard dependency is Harmony (`brrainz.harmony`). |
| `loadFolders.xml` | The folders that RimWorld loads for each game version. |
| `Common/` | Textures, sounds, languages and other files for all game versions. Keyed text is in `Common/Languages/English/Keyed`. |
| `1.7/` | Defs, patches, shaders and the main assembly for RimWorld 1.7. |
| `1.7/Source/` | The C# solution `MSSFP.sln` and one project for each assembly. |
| `Compatibility/<packageId>/1.7/` | Content that loads only when the mod with that package ID is active. |
| `UnityAssets/` | The Unity project for the 1.6 shader bundles. |
| `Examples/` | Sample XML for the def extensions. RimWorld does not load this folder. |
| `Archive/` | Content kept from older mods. RimWorld does not load this folder. |
| `Docs/` | Local notes. Git ignores this folder. |

`_PublisherPlus.xml` lists the files that the Steam Workshop upload leaves out, for example `1.7\Source`, `Examples` and `UnityAssets`.

---

## Build the mod

### Requirements

- A .NET SDK that can build `net10.0`. `1.7/Source/global.json` asks for 9.0.0 or a later major version.
- RimWorld 1.7. The build reads `Assembly-CSharp.dll`, `UnityStubs.dll` and `Waylith.dll` from the game folder.
- The Harmony mod from the Steam Workshop (item 2009463077). The build reads `1.7/Assemblies/0Harmony.dll` from it.
- Vanilla Expanded Framework from the Steam Workshop (item 2023507013). The main project reads `VEF.dll` from it.

`1.7/Source/Directory.Build.props` finds the game folder and the Workshop folder from the location of the repository. If your folders are in a different place, set `RimWorldDir` or `WorkshopDir` on the command line.

### Procedure

1. Put the repository in the `Mods` folder of your RimWorld installation.
2. Run `dotnet build 1.7/Source/MSSFP.sln -c Release` from the repository root.
3. Start RimWorld and look for errors that start with `[MSSFP]` or `[Mr_Samuel_Streamer_Flavour_Pack]` in the log.

The Debug configuration also sets `Harmony.DEBUG`, and `ModLog.Debug` messages appear only in a Debug build.

### Assemblies

Each compatibility project references `MSSFP.csproj` with `Private` set to false, so the main DLL is not copied into the compatibility folder.

| Project | Assembly | Output folder | Loads on 1.7 |
|---|---|---|---|
| MSSFP | `MSSFP.dll` | `1.7/Assemblies` | Always |
| MSSFP-BS | `MSSFP.BS.dll` | `Compatibility/RedMattis.BetterPrerequisites/1.7/Assemblies` | Yes |
| MSSFP-GRF | `MSSFP.GRF.dll` | `Compatibility/Mlie.GraffitiMod/1.7/Assemblies` | Yes |
| MSSFP-IS | `MSSFP.IS.dll` | `Compatibility/luke.implantsalvage/1.7/Assemblies` | Yes |
| MSSFP-VEE | `MSSFP.VEE.dll` | `Compatibility/vanillaexpanded.vee/1.7/Assemblies` | Yes |
| MSSFP-VFE | `MSSFP.VFE.dll` | `Compatibility/OskarPotocki.VanillaFactionsExpanded.Core/1.7/Assemblies` | Yes |
| MSSFP-VME | `MSSFP.VME.dll` | `Compatibility/VanillaExpanded.VMemesE/1.7/Assemblies` | Yes |
| MSSFP-BW | `MSSFP.BW.dll` | `Compatibility/cp.uncle.boris.brainwash.chair/1.7/Assemblies` | No |
| MSSFP-DBG | `MSSFP.DBG.dll` | `Compatibility/RER.GravshipLoanScenario/1.7/Assemblies` | No |
| MSSFP-Generator | `MSSFP.GeneratorMod.dll` | `Compatibility/vanillaquestsexpanded.generator/1.7/Assemblies` | No |
| MSSFP-RB | `MSSFP.RB.dll` | `Compatibility/Maux36.Rimbody/1.7/Assemblies` | No |
| MSSFP-ResourceGenerator | `MSSFP.ResourceGeneratorMod.dll` | `Compatibility/Mlie.ResourceGenerator/1.7/Assemblies` | No |
| MSSFP-VET | `MSSFP.VET.dll` | `Compatibility/OskarPotocki.VFE.Tribals/1.7/Assemblies` | No |
| MSSFP-VGE | `MSSFP.VGE.dll` | `Compatibility/vanillaexpanded.gravship/1.7/Assemblies` | No |

`MSSFP.sln` contains only six projects: MSSFP, MSSFP-BS, MSSFP-GRF, MSSFP-IS, MSSFP-VEE and MSSFP-VFE. Build the other projects one at a time with `dotnet build <project>.csproj`.

Each compatibility project looks for the other mod's DLL in several places: next to this mod in `Mods`, by Workshop item number, or in the Steam Workshop folder. MSSFP-BS and MSSFP-VEE can also build against the 1.6 DLLs of Big and Small and Vanilla Events Expanded. They use a 1.7 DLL when one exists.

### Release build

A Release build of the main project also does these steps:

1. It copies `About/`, `Common/`, `Compatibility/` and the version folders (without `Source`) to `Release/`.
2. It makes `MSSFP.zip` from `Release/` in the repository root.

The code formatter is CSharpier. Its version is in `.config/dotnet-tools.json`, and its XML rules are in `1.7/Source/.csharpierrc.yaml`.

---

## Add a compatibility integration

1. Make the folder `Compatibility/<packageId>/1.7/` and put the defs, patches and languages in it.
2. Add a line to the `<v1.7>` list in `loadFolders.xml`:
   `<li IfModActive="<packageId>">Compatibility/<packageId>/1.7</li>`
3. If you need C#, add a project in `1.7/Source/` that sets `OutputPath` to `Compatibility/<packageId>/1.7/Assemblies`. Add the project to `MSSFP.sln`.

> **Caution:** A folder that is not in the `<v1.7>` list does not load, even if it contains a built DLL. The `RER.GravshipLoanScenario` folder has a built DLL that does not load for this reason.

Put the word `MSSFP` in the assembly name. The settings tab loader and the orb jump-event loader read only assemblies with `MSSFP` in their full name.

For the list of integrations that players see, go to [Mod Compatibility](Mod-Compatibility).

---

## Add a settings tab

The settings window shows one tab for each subclass of `MSSFP.Utils.SettingsTab`. You do not register a tab by hand. When the `Settings` object is made, it finds all non-abstract subclasses in the `MSSFP` assemblies and makes one instance of each. If one type in an assembly does not load, the loader writes an error and uses the other types.

### Procedure

1. Make a class that extends `SettingsTab`. Give it a constructor with the parameters `(ModSettings settings, Mod mod)`. The loader calls this constructor.
2. Override `TabName` and `TabOrder`. Tabs show from the lowest `TabOrder` to the highest. Only the **Main** tab sets `IsDefault`.
3. Override `DoTabContents`. Add the height of each control to `scrollViewHeight`.

```csharp
public class MyFeatureSettingsTab(ModSettings settings, Mod mod) : SettingsTab(settings, mod)
{
    public override string TabName => "MSSFP_MyFeature_Tab".Translate();
    public override int TabOrder => 50;

    public override void DoTabContents(Listing_Standard options, Rect scrollViewRect, ref float scrollViewHeight)
    {
        MSSFP.Settings s = (MSSFP.Settings)settings;
        DrawSectionHeader(options, "MSSFP_MyFeature_Header".Translate(), ref scrollViewHeight);
        DrawCheckBox(options, "MSSFP_MyFeature_Enable".Translate(), ref s.MyFeatureEnabled, ref scrollViewHeight);
    }
}
```

### Helpers

| Member | Use |
|---|---|
| `DrawSectionHeader` | A line and a medium-size heading. |
| `DrawCheckBox` | A labelled checkbox. |
| `DrawIntAdjuster` | A label and buttons that change an integer. |
| `ExposeData()` | Saves the tab's own fields. `Settings.ExposeData` calls it for each tab. |
| `PostSaveActions` | A static list of actions. Each action runs one time when the settings are saved, then the list is cleared. |

The tab draws its contents in a scroll view. If `DoTabContents` throws an exception, the tab writes an error and the window stays open.

### Where to keep the saved fields

- For a tab in `MSSFP.dll`, you can keep the fields on `MSSFP.Settings` or on the tab.
- For a tab in a compatibility assembly, keep the fields on `MSSFP.Settings` and save them in `Settings.ExposeData`. The tab's `ExposeData` stays empty. Then the saved values stay in the settings file when the other mod is not active. The **Generator Mod** and **Resource Generator** tabs use this method.

Put the text in Keyed language files, not in the code. Some older tabs still use English text in the code.

For the list of tabs and their settings, go to [Mod Settings](Mod-Settings).

---

## Harmony patches

The Harmony ID is `MrSamuelStreamer.rimworld.MSSFP.main`. The mod constructor in `MSSFPMod.cs` calls `PatchAll` on the main assembly, then adds the patches below.

### Patches for other mods without a reference

Some patches fix errors that other mods cause. These patches do not reference the other mod at compile time. Each class has a `TryRegister(Harmony)` method that does these steps:

1. It finds the type of the other mod by name. If the type is not there, it stops and writes nothing.
2. It finds the target method and fields. If one is missing, it writes one warning and stops.
3. It applies the patch in a try/catch, so an error cannot stop the mod from loading.

The current guards are for Humanoid Alien Races, Xenomorphtype, Intimacy - Socio Butterfly, Expanded Incidents (Continued) and RimHUD. Use this pattern when you patch a mod that is not a dependency.

### Patches that change at run time

Some patches are applied or removed when the player changes a setting:

| Patch | Setting |
|---|---|
| `SettlementDefeatUtility.CheckDefeated` | Extra reformation points for a defeated faction |
| `Harmony_BlackHoleSun` | Black hole |
| `Harmony_SunSizeScale` | Sun size growth |

Harmony does not remove duplicate patches. Make each toggle method do nothing when the patch is already in the requested state, as `ToggleSettlementDefeatPatch` does.

### Targets that can change

If a patch target can change in a game update, find it first. If you cannot find it, write a warning and skip the patch. An exception in the mod constructor stops every patch after it. The patch on the `Dialog_NamePawn` name length uses this pattern.

---

## Extension points

### Void's Embrace traits

The trait rules for the Void's Embrace gene are in the def `MSSFP_VoidsEmbraceConfig` (`1.7/Defs/Genes/MSSFP_VoidsEmbraceConfig.xml`). Another mod can add entries to its `<traits>` list with a patch:

```xml
<Operation Class="PatchOperationAdd">
    <xpath>Defs/MSSFP.Defs.VoidsEmbraceConfigDef[defName="MSSFP_VoidsEmbraceConfig"]/traits</xpath>
    <value>
        <li>
            <trait>YourTraitDef</trait>
            <vetoed>true</vetoed>
        </li>
    </value>
</Operation>
```

| Entry field | Effect |
|---|---|
| `trait` | The trait def. |
| `degree` | One degree of the trait. If you leave it out, the entry applies to all degrees. |
| `vetoed` | The gene never gives the trait. |
| `severity` | A fixed cost in curse budget points. |
| `boon` | The trait can be given as a boon. |

The def also has these fields:

| Field | Default | Effect |
|---|---|---|
| `curseBudget` | 4 | Points that the curses of one near-death can spend. |
| `minCurses` | 1 | Fewest curses. The cheapest curse is given even if it is over budget. |
| `maxCurses` | 4 | Most curses. |
| `boonChance` | 0.25 | Chance of one positive trait. |

A trait with no fixed `severity` costs its market value offset x 10. Add 3 if it disables work. Add 2 if it causes mental states. The lowest cost is 0.5.

When a save loads, the gene removes any void trait that is now vetoed.

For the gene itself, go to [Genes and Xenotypes](Genes-and-Xenotypes).

### Orb jump events

An orb jump event is a subclass of `MSSFP.Gravship.OrbJumpEvent`. The game finds all subclasses in the `MSSFP` assemblies and makes one instance of each with a constructor that has no parameters.

1. Override `Label`, `Flavour` and `Fire`.
2. Override `Weight` to change how often the event is selected. The default is 1.
3. Do not let `Fire` throw an exception. The caller catches it, but the event does not complete.

For the player view of these events, go to [Pondering Orb](Pondering-Orb).

### AI core personas

An `AIPersonalityDef` refers to rule packs that the AI core uses for its text. The resolver reads these root rules: `r_chatter`, `r_address`, `r_title`, `r_desc` and `r_social`. The full guide is in [`1.7/Defs/AICore/README.md`](https://github.com/MrSamuelStreamer/MrSamuelStreamerFlavourPack/blob/main/1.7/Defs/AICore/README.md).

### Other guides in the repository

- Haunts and echoes: [`1.7/Defs/Haunts/README.md`](https://github.com/MrSamuelStreamer/MrSamuelStreamerFlavourPack/blob/main/1.7/Defs/Haunts/README.md). For the player guide, go to [Haunts](Haunts).
- Pawn templates: [`1.7/Defs/PawnTemplates/README.md`](https://github.com/MrSamuelStreamer/MrSamuelStreamerFlavourPack/blob/main/1.7/Defs/PawnTemplates/README.md). For the player guide, go to [Pawn Export](Pawn-Export).

### Def extensions

The `Examples/` folder has sample XML for these classes:

| Example file | Class |
|---|---|
| `MSSFP_OnUseDefModExtension.xml` | `MSSFP.ModExtensions.OnUseDefModExtension`: gives an item or a hediff when a pawn uses a thing. |
| `MSSFP_TraitModDefExtension.xml` | `MSSFP.ModExtensions.TraitModDefExtension`: shows a trait name in colour, bold, italic or rainbow text. |
| `MSSFP_Hediff_ApplyWithinRadius.xml` | `MSSFP.Hediffs.HediffCompProperties_ApplyHediffWithinRadius`: gives a hediff to pawns near the pawn that has it. |
| `MSSFP_MapwideHediff.xml` | `MSSFP.Defs.MapwideHediffDef`: gives a hediff across the map at an interval. |

---

## Shaders

RimWorld 1.7 uses GLSL shaders that a `ShaderDef` declares. RimWorld 1.6 uses Unity AssetBundles.

| Game version | Shader files | Declared in |
|---|---|---|
| 1.7 | `1.7/Shaders/*.glsl` | `1.7/Defs/ShaderDefs/MSSFP_ShaderDefs.xml`: `MSSFP_BlackHole`, `MSSFP_AICoreOrb`, `MSSFP_HoloMono` |
| 1.6 | `Common/AssetBundles/mssfp_linux`, `mssfp_mac`, `mssfp_win` | Built from `UnityAssets/` |

The holo shader exists in both forms. If you change one, change the other by hand. If the `MSSFP_HoloMono` ShaderDef is missing, the mod writes an error and draws holos with the vanilla cutout shader.

To build the 1.6 bundles:

1. Install Unity 2022.3.35f1 and open the `UnityAssets/` folder as a project.
2. Select **Assets > Build MSSFP AssetBundles (LZ4)**.
3. Look for the bundles in `Common/AssetBundles/`.

---

## Known limits

- The Release build does not copy `loadFolders.xml` to `Release/` or into `MSSFP.zip`. Add it by hand before you use the zip.
- `release.bat` builds a 1.5 solution that is not in the repository. Use `dotnet build` instead.
