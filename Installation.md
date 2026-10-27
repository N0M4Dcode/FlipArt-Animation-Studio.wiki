# Installation

## Choose the v0.2.8 download

Open the [v0.2.8 release](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8), then expand **Assets**.

| Asset | Purpose |
| --- | --- |
| `FlipArt-Setup-0.2.8.exe` | Windows installer |
| `FlipartAnim-win-x64.zip` | Extractable Windows x64 application package |
| `SHA256SUMS.txt` | Checksums for checking download integrity |

Use this specific release page to stay on v0.2.8. GitHub's source-code archives are not the application packages. The public repository distributes releases rather than application source.

## Installer

1. Download `FlipArt-Setup-0.2.8.exe`.
2. Run the installer and choose an installation location using its folder browser.
3. Follow the installation prompts. All-users installation defaults to `Program Files\FlipArt Animation Studio` and can require administrator approval; per-user installation is also documented.
4. Launch the installed application.

## ZIP application package

1. Download `FlipartAnim-win-x64.zip`.
2. Extract the complete archive to a folder before launching the application inside it.
3. Keep its supporting files together and follow any instructions included in the package.

The release notes do not specify the executable name inside the archive or promise that this package keeps all settings in its own folder. Do not assume it is a fully portable settings installation.

## Optional download check

Download `SHA256SUMS.txt` from the same release. In PowerShell, compute a file's SHA-256 and compare the result with its matching entry:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\path\to\FlipArt-Setup-0.2.8.exe'
```

Replace the example path with your downloaded file's location. A mismatch means the files should not be treated as matching copies.

## Updating and existing projects

Back up editable projects before changing versions. The v0.2.6 notes explicitly warn that projects saved in that version cannot be reopened by older builds. Do not assume later project files are backward-compatible.

The community release includes a separate updater and uninstaller. Steam builds use Steam for updates. The v0.2.4 notes say uninstalling preserves artwork, but retaining your own backup is still sensible.

The notes do not establish a minimum Windows build, RAM requirement or separate runtime installation procedure. This guide does not invent those requirements.

Sources: [v0.2.8](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.8), [v0.2.7](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.7), [v0.2.6](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.6), [v0.2.5](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.5), [v0.2.4](https://github.com/N0M4Dcode/FlipArt-Animation-Studio/releases/tag/0.2.4).
