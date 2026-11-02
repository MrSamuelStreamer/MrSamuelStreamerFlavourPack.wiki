# Interface and Controls

The mod adds changes to the game interface. You get slower game speeds, an automatic switch to ultrafast speed, status icons on pawn labels, and colonist bar hiding. You can also change the UI font and show an elevation overlay on the world map.

The information on this page is for RimWorld 1.7.

**Needs:** no DLC and no other mods.

---

## Slow speeds (1/2, 1/4, 1/8)

Three extra speed buttons show to the left of the normal speed buttons. They run the game at 1/2, 1/4 or 1/8 of normal speed. Use them for hard fights or for detailed building work.

### Use the slow speeds

1. Click a slow speed button. The game runs at that fraction of normal speed.
2. The active button shows a highlight while the game runs.
3. To stop, click a normal speed button (normal, fast or superfast).

Notes:

- When you pause, the slow speed stays set. When you unpause, the game goes back to it.
- When the game slows itself to normal speed for an event, the slow speed has no effect.
- The buttons and keys do nothing while a window pauses the game.
- The slow speed is not saved. After you load a save, the game runs at normal speed.

The setting is **Enable sub-normal speeds (1/2, 1/4, 1/8)** on the **Main** tab. It is on by default. See [Mod Settings](Mod-Settings#gameplay).

---

## 10 Seconds to Speed

10 Seconds to Speed changes the game to ultrafast speed after a delay. The delay starts when you change to a "monitored" speed. The delay is real time, not game time.

### Turn it on

1. Open **Options > Mod Settings > MSS Tweaks and Fun**, then select the **Main** tab.
2. Turn on **Enable 10 Seconds to Speed**. It is off by default.
3. Set **Delay: N seconds** (1 to 60 seconds). Click the button under **Monitor these speeds:** to select Paused, Normal or Fast.

The default monitored speeds are Paused and Normal. See [Mod Settings](Mod-Settings#gameplay).

### Use it in the game

When the setting is on, a **10s** icon shows in the play settings buttons at the bottom right of the map view. Click the icon to start or stop the feature in the game. You can also press the **Toggle 10 Seconds to Speed** key. The default key is **5**. The game remembers the icon state.

> **Caution:** If Paused is a monitored speed, the game unpauses itself and goes to ultrafast speed after the delay. If Normal is a monitored speed, the slow speeds also change to ultrafast speed after the delay.

---

## Key bindings

The key bindings are in **Options > Keyboard config**, in the **MSSFP Key Bindings** group.

| Key binding | Default key | Effect |
|---|---|---|
| **Toggle 10 Seconds to Speed** | 5 | Starts or stops 10 Seconds to Speed. Works only when **Enable 10 Seconds to Speed** is on. |
| **Time speed: 1/2 (half)** | None | Sets half speed. |
| **Time speed: 1/4 (quarter)** | None | Sets quarter speed. |
| **Time speed: 1/8 (eighth)** | None | Sets eighth speed. |

The slow speed keys have no default key. Set a key before you use them.

---

## Label icons

Small icons show beside the name label of humanlike pawns on the map. Each icon shows a pawn state. The most urgent icon is nearest to the name.

| Icon | Colour | Shows when |
|---|---|---|
| **Dying** | Multicolour, pulses | The pawn has a life-threatening condition, or bleeds to death in less than 6 hours. |
| **Bleeding** | Red | The pawn bleeds. |
| **Mental break** | Orange | The pawn has a mental break. |
| **Drafted** | Blue | The pawn is drafted. |
| **User-submitted template character** | Untinted | The pawn came from a submitted pawn file. See [Pawn Export](Pawn-Export). |
| **Sick** | Purple | The pawn has a disease or infection. |
| **Needs tending** | Yellow | The pawn has a wound or condition that needs a doctor. |
| **Toxic** | Green | The pawn has toxic buildup of moderate or worse (20% or more). |

Notes:

- Icons show on the map only. The colonist bar does not show them.
- Icons show for all humanlike pawns, including visitors and enemies. Animals do not get icons.
- The icons update four times a second, even while the game is paused.

All icons are on by default. To turn one off, go to the **Label Icons** tab. See [Mod Settings](Mod-Settings#label-icons).

---

## Hide colonists from the colonist bar

You can remove a colonist portrait from the colonist bar at the top of the screen. The colonist stays in the colony. Only the portrait is hidden.

### Hide a colonist

1. Right-click the colonist portrait in the colonist bar. Do not move the mouse.
2. In the menu, click **Hide colonist**.
3. The bar closes the gap.

### Show hidden colonists again

- Click the **Show hidden colonists** eye icon in the play settings buttons. This shows all hidden portraits until you click it again. The icon shows only when one or more colonists are hidden.
- To restore one colonist, right-click its portrait while hidden portraits are shown. Click **Restore colonist**.
- To restore all colonists, click **Restore all hidden colonists** on the **Main** tab of the mod settings.

Each save keeps its own list of hidden colonists.

The setting is **Enable colonist portrait hiding** on the **Main** tab, in the **Colonist Bar** section. It is on by default. See [Mod Settings](Mod-Settings#colonist-bar).

---

## Change the UI font

You can change the game font to any font installed on your computer.

### Procedure

1. Open **Options > Mod Settings > MSS Tweaks and Fun**, then select the **Font** tab.
2. Click **Choose font...**. The **Choose the game font** window opens.
3. Type in the search box to find a font. Click a font to use it at once.
   - The window stays open, so you can compare fonts.
   - **Vanilla (game default)** is at the top of the list.
4. To go back to the normal font, click **Reset to the default font**.

Notes:

- Some open windows keep the old font until you open them again or restart the game.
- Each font you try stays in memory until you restart the game.
- The list does not show fonts larger than 15 MB, or fonts that cannot draw UI text.
- If a font cannot load, the game uses the default font and shows a message.
- If the game stops while it loads a new font, the next start uses the default font.
- With RimHUD, the docked inspect pane gets taller to fit a font with taller lines.

See [Mod Settings](Mod-Settings#font).

---

## World elevation overlay

The elevation overlay colours each world tile by its height. When the overlay is on, a label beside the mouse shows the height of the tile under it, in metres.

| Colour | Height |
|---|---|
| Green to red | Sea level (green) to high land (red) |
| Blue to black | Just below sea level (blue) to deep sea (black) |

To turn it on, open the world view. Click the **Toggle elevation overlay** icon in the play settings buttons. It is off by default.

For the debug actions that change world elevation, see [Gameplay Tweaks](Gameplay-Tweaks#for-the-streamer).

---

## Related pages

- [Mod Settings](Mod-Settings): all settings and defaults.
- [Pawn Export](Pawn-Export): submitted pawns and the template character icon.
- [Gameplay Tweaks](Gameplay-Tweaks): other small changes to the game.
