# Troubleshooting

These are practical checks based on documented behaviour, not guarantees of a particular diagnosis. Keep a project backup before making significant changes.

## Installation or update

**I cannot find the application in a download.** Check that you downloaded the Windows installer or application ZIP from the v0.2.8 Assets list, not GitHub's source archive. Extract the whole application ZIP before launching it.

**An update reports a locked folder.** Save your work and close FlipArt and any other copy of it before retrying. Releases v0.2.2–v0.2.4 improved shutdown, progress, retries and folder-lock reporting. If the problem remains, record the exact stage and message. Do not manually delete project files as an update repair.

**An older build cannot open my project.** Version 0.2.6 introduced a compatibility boundary: projects saved there cannot be reopened by older builds. Use a compatible version or an older backup; a downgrade converter is not documented.

## Drawing and colours

**My artwork is missing or cannot be edited.** Check the current frame, active layer, layer visibility and lock state. Use Fit if you may have zoomed or panned away from the drawing.

**A swatch did not retain my colour.** Mixing a colour does not overwrite a slot. Select the intended slot and use Save to slot, or its replacement command. Also check which hotbar is selected.

**An imported animated image is still.** Image import uses its first frame. Importing an animated image as a full timeline is not documented.

**Imported layer artwork is the wrong size or position.** Import Layer preserves original coordinates without automatic rescaling. Compare the source and destination canvas dimensions and adjust the imported content as needed.

**A shortcut does something unexpected.** Check Keybind hints and your custom bindings. Resolve duplicate assignments or use Restore defaults if you want to reset them.

## Animation and exports

**No onion skin appears.** Move to a frame after one containing artwork; check the preceding-frame setting and raise ghost opacity above zero.

**Playback speed is wrong.** Check FPS in Animation More and inspect the frame sequence. Remote Studio's approximately 10 FPS stream limit is separate from animation timing.

**Only one still image exported.** Check whether you chose a selected-frame format. Choose animated GIF for the moving sequence.

**Layer PNGs have empty space.** Layer export retains full canvas dimensions to preserve alignment; it does not crop to visible content.

**A hidden layer is in my layered ZIP.** This is intentional. Hidden layers are included as separate images, with their visibility recorded in `layers.json`; the composition preview represents visible content.

## Remote Studio

| Symptom | Checks |
| --- | --- |
| Device cannot connect | Same trusted local network; correct Wi-Fi/Ethernet address; FlipArt allowed through Windows Firewall on private networks |
| Guest Wi-Fi fails | Guest-network or client isolation may prevent communication; use a trusted network that permits local device connections |
| Browser certificate warning | Compare address and certificate fingerprint/details with FlipArt before proceeding; some browsers may refuse the temporary certificate |
| Old invitation fails | Start a new session and scan its fresh QR code; session port, certificate and invitation change |
| Input or sharing pauses | Return FlipArt to the foreground and keep the PC unlocked; choose Return to Drawing after pairing |
| Another device cannot pair | Only one device can be paired at a time; stop the current session before pairing again |
| Preview looks slow | The preview is capped at approximately 10 FPS and 1440 pixels wide |

Do not work around these limits by exposing the service to the internet or disabling the firewall broadly. Internet access is outside the v0.2.8 preview's supported scope.

## Report a reproducible problem

Check the project's [GitHub Issues](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/issues) for related reports. Include the app version, Windows version, installer/ZIP/Steam edition, steps to reproduce, expected result, actual result and exact error text. For Remote Studio, add device/browser details and whether the network is guest Wi-Fi. Share only a non-sensitive example project and omit invitation tokens and PINs.

Sources: [v0.2.2](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.2), [v0.2.3](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.3), [v0.2.4](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.4), [v0.2.6](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.6), [v0.2.7](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.7), [v0.2.8](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8).
