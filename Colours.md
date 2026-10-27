# Colours

Drawing colour and interface tint are separate. Use the Colours controls for artwork; use [Settings](Settings) to change the app's appearance.

## Hotbars and slots

There are ten colour hotbars with ten slots each. In the v0.2.7 behaviour used by this guide, hotbar 1 retains ten presets and custom hotbars 2–0 start empty. Previously edited banks are preserved during migration; untouched generated preset banks 2–0 become empty.

- Left-click a slot to select it.
- Right-click a slot for **Edit**, **Replace with current colour** or **Remove**.
- Use the numbered dropdown to change hotbars with the mouse.
- The documented bindings are 1–0 for slots and Alt+1–0 for hotbars.

## Save a custom colour

1. Select the destination slot.
2. Mix a drawing colour with the wheel or enter it in the HEX field.
3. Press **Save to slot [number]**. The documented shortcut is Ctrl+Shift+K and can be rebound.

Changing the drawing colour alone does not overwrite a saved swatch or deselect the target slot. Saving is a deliberate step. Slots are independent, so duplicate colours are allowed. Empty slots and custom colours persist after restart in the existing `settings.json`; the notes do not specify that file's location.

## Sample a colour from the screen

Activate the screen eyedropper in Colours, then click a visible colour. It can sample outside FlipArt. Press Escape to cancel sampling.

If a custom colour seems to have disappeared, check both the selected hotbar and slot, and confirm that you used the save action. Do not assume merely mixing a colour stored it.

Sources: [v0.2.6](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.6), [v0.2.7](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.7).
