# Projects and images

## Canvas dimensions

New projects use screen-resolution defaults, with presets and numeric width/height entry. The documented dimension range is 16–4096 pixels. Choose dimensions for your intended output before investing in detailed artwork.

Zoom and Fit change the working view; they are not project-resolution controls. The notes do not establish a post-creation canvas-resize procedure, so none is assumed here.

## Keep an editable copy

Use the application's project save/open commands for work you intend to edit later. `.flipart` is the editable format explicitly documented for reusable layers and project restoration in layered ZIP exports.

Back up a project before opening and saving it in a newer version. The v0.2.6 layer-aware format can migrate older projects, but projects saved by v0.2.6 cannot be reopened by earlier builds. No downgrade conversion is documented.

The notes do not establish autosave, recovery-file locations or cloud synchronisation. Save deliberately and keep your own backups.

## Import images

The v0.2.7 notes document **Ctrl+I** for adding an image layer. Multiple images can occupy the same frame and can be moved or resized independently. Image copy/paste can place them on another frame.

Image content and its transforms are embedded in the project. Importing an animated image uses only its first frame; it is not a documented animation-to-timeline import.

File commands also retain the shared tracing-reference import. In v0.2.8, **Canvas Options** contains tracing controls. Keep the distinction between a tracing reference and a layer-owned image in mind when organising your project; the notes do not fully specify shared tracing behaviour for every export mode.

For reusable animated components, use [Save Layer and Import Layer](Layers).

Sources: [v0.2.6](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.6), [v0.2.7](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.7), [v0.2.8](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8).
