# Onion skinning

Onion skinning displays guide artwork from other frames so you can compare positions while drawing the current frame.

## Use previous-frame guides

1. Create artwork on an earlier frame, then move to a later frame.
2. Open **Animation More**, which contains the onion-skin and ghost controls in v0.2.8.
3. Enable the available onion-skin guide and choose how many preceding frames to show. Support for up to 60 preceding frames is documented from v0.2.2.
4. Adjust **Ghost opacity** to make the guides useful without overwhelming the current drawing.

Ghost opacity has a documented 0–100% range and is saved. At 0%, a previous-frame guide will not be visible. The ghost guide is not exported.

## Practical use

Start with a small number of preceding frames for a clear reference. Add more when you want to inspect a longer motion path. This is a workflow suggestion, not an application default.

If no guide appears, check that earlier frames actually contain artwork, that you have moved beyond the first frame, and that opacity is above zero. Reduce the number of guides or their opacity when the canvas becomes cluttered.

The repository overview mentions previous and upcoming frames, but the detailed release notes establish the preceding-frame count and opacity controls. This guide does not invent next-frame configuration, tint controls or keyboard shortcuts.

Sources: [v0.2.2](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.2), [v0.2.5](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.5), [v0.2.8](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8).
