# Export

Save your editable project before exporting. Choose the output that matches how you intend to use the artwork.

## Confirmed formats through v0.2.8

| Output | Use |
| --- | --- |
| Animated GIF | Share a moving animation |
| Selected-frame GIF | Export a single selected frame as GIF |
| Selected-frame PNG | Export a single selected frame as PNG |
| Individual-layer PNG | Export one layer with transparency at original canvas resolution |
| Layered ZIP | Transfer layer images, metadata, a composition preview and an editable project together |

## GIF or selected-frame PNG

1. Open the application's export controls.
2. Choose animated GIF, selected-frame GIF or selected-frame PNG. Use the frame selector when exporting a single frame.
3. Choose the destination before starting the export. The documented default folder is `Documents\FlipArt Animation Export`.
4. Export and inspect the completion preview.
5. Use **Open exported file** to inspect the result or **Show in folder** to locate it.

Check the animation's FPS and frame sequence before exporting a moving GIF. The release notes do not establish codec options, GIF palette settings, loop controls or all resolution choices, so this guide does not prescribe them.

## Individual-layer PNG

Select the layer and choose the layer PNG export option. In v0.2.8 this preserves transparency, positioning and the exact original canvas size. A hidden layer can be exported without changing its visibility.

The full canvas dimensions are intentional: the image is not automatically cropped to its visible pixels. This helps separately exported layers line up.

## Layered ZIP

The ZIP contains:

- A transparent PNG for each layer, including hidden layers.
- `layers.json`, recording names, stacking order, visibility, dimensions and origin.
- A preview of the visible composition.
- `editable.flipart`, for restoring the editable project.

Layer images all use the original full canvas dimensions. Hidden-layer visibility is retained in the metadata. Keep the ZIP's contents together if you want the editable project and associated information available later.

The notes do not establish a per-frame image sequence inside this ZIP. Do not treat it as a documented animation atlas or PNG-sequence exporter.

## Guides and game tools

Pixel rulers and grid overlays do not affect exported artwork. Previous-frame ghost guides are also excluded.

Use nearest-neighbour/point filtering when importing pixel art into another tool. Engine-specific importers, atlas packing, pivot metadata and animation clip metadata remain planned in v0.2.8. MP4/video export and sprite-sheet export are not confirmed by the reviewed release notes.

Sources: [v0.2.5](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.5), [v0.2.6](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.6), [v0.2.7](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.7), [v0.2.8](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8).
