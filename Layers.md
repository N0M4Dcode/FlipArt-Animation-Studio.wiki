# Layers

Layers organise drawing, text and images into separately managed parts of a project. Their thumbnails show the current frame over a transparency checkerboard in v0.2.8.

## Manage a layer

Use the layer panel to add layers, change their order, rename them, show or hide them, lock them or delete them. The **Layer More** menu includes renaming, reordering and saving. Visibility controls what is shown; locking helps protect a layer while working on other content.

Check the active layer and current frame before editing. Use meaningful names such as Background, Character and Foreground to make a larger project easier to navigate. These are suggested names, not built-in categories.

## Save a reusable layer

Use **Save Layer** to write one layer as a reusable `.flipart` project. The v0.2.8 notes confirm preservation of its animation frames, editable strokes, text, images and referenced assets.

This is useful for a component you want to reuse while retaining editability. A layer PNG is a different output: it is an image export, not the editable layer project.

## Import a reusable layer

1. Open the destination project and select the frame where the imported animation should begin.
2. Use **Import Layer** and choose the saved layer project.
3. Review its position and frames. Import begins at the current frame and extends the timeline if required.
4. Use Undo if you need to reverse the import.

Imported components receive independent identities. Original coordinates are retained without automatic scaling, so content from another canvas size may need adjustment. Legacy tracing references are converted into image content owned by the imported layer.

Save Layer and Import Layer can be assigned shortcuts, but no default bindings are stated in the v0.2.8 notes.

See [Export](Export) for a transparent PNG of one layer or a ZIP containing all layers.

Sources: [v0.2.6](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.6), [v0.2.7](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.7), [v0.2.8](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8).
