# Pixel Art

Choose the **Pixel Art** workspace for pixel drawing. This is the v0.2.7/v0.2.8 arrangement; older notes place the tools elsewhere.

## Draw and fill

Choose a pixel pencil or eraser and a size expressed in canvas pixels. The initial pixel tool release documented 1, 2, 4, 8, 16 and 32-pixel cells; consult the current size chooser for available choices. Use the current drawing colour for pixel marks. Bucket fill is also documented.

Pixel mode became persistent across tool changes in v0.2.5, so the older v0.2.1 instruction to select Brush to exit pixel mode is not used here.

## Select, move and resize

1. Draw a freehand lasso around the pixels you want. Selection follows the lasso outline, rather than selecting everything inside its rectangular bounds.
2. Use Ctrl-click to add or remove individual pixels.
3. Drag inside the selection to move it.
4. Drag a resize handle to resize the selection. Handles take precedence over beginning another lasso and retain an eight-screen-pixel hit area.

Copy/paste to a new layer is available. Check which layer is active before continuing to draw.

## Grid and rulers

The pixel workspace provides a cell grid, coordinate feedback and native-resolution previews. In v0.2.8, horizontal and vertical rulers track zoom and pan. Number labels become more detailed as you magnify the canvas.

The grid uses stronger divisions every eight pixels and adjusts its line thickness with zoom. Use **Canvas Options** for rulers and guides. These overlays are viewing aids and do not alter exported artwork.

## Export sharp artwork

Individual-layer PNG export uses the original canvas dimensions. When importing pixel art into a game engine or another tool, choose nearest-neighbour or point filtering to avoid smoothing its edges. This is guidance in the v0.2.8 release notes, not an automatic FlipArt engine integration.

Sources: [v0.2.1](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.1), [v0.2.5](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.5), [v0.2.7](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.7), [v0.2.8](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8).
