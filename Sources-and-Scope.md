# Sources and scope

## Verification

Prepared on **27 October 2026** for `N0M4Dcode/FlipArt-Animation-Studio`, with a strict **v0.2.8 cutoff**.

The public [GitHub releases API](https://api.github.com/repos/N0M4Dcode/FlipArt-Animation-Studio/releases?per_page=100) supplied the release bodies and asset metadata for v0.2.0–v0.2.8. Direct retrieval confirmed v0.2.8 and its three downloadable assets even though a cached releases webpage initially stopped at v0.2.5. The linked tag pages are the primary references throughout this guide.

The [repository overview](https://github.com/N0M4Dcode/FlipArt-Animation-Studio) was also inspected. It is not a complete version-specific manual and mixes current descriptions with planned/target features. Release-specific notes take precedence where they provide clearer or newer behaviour.

## Evidence map

| Topic | Primary release evidence |
| --- | --- |
| Installer/ZIP/checksums | v0.2.8 asset metadata and download notes |
| Installation locations and updater | v0.2.2–v0.2.7 |
| Drawing, pixel selection, colours and images | v0.2.1–v0.2.7, applying later changes first |
| Preceding-frame count and ghost opacity | v0.2.2 and v0.2.5 |
| Current toolbar/menu layout and compact timeline | v0.2.8 |
| Reusable layers and layer export | v0.2.8 |
| Remote Studio connection and limitations | v0.2.8 |
| Theme and shortcut preferences | v0.2.1, v0.2.2, v0.2.7 and v0.2.8 |

All individual release links appear in [Release History](Release-History), and topic pages link their relevant notes.

## What verification means here

Feature statements are grounded in published release notes. The application was not installed or exercised for this documentation task, and its private source was not inspected. Release-author testing claims are not represented as independent testing by this wiki's author.

Practice exercises, backup recommendations and diagnostic checks are editorial guidance using confirmed features. Exact menu paths, executable names, hardware requirements, unsupported shortcut guesses and unconfirmed settings ranges are omitted.

## Features not established as available

The reviewed notes do not confirm MP4 export, PNG-sequence export, sprite-sheet/atlas packing, engine-specific importers, pivot/animation-clip metadata, audio timelines, tweening, cloud synchronisation or internet Remote Studio access in v0.2.8. Some are explicitly planned; others simply lack release evidence. Absence of documentation is not proof that every unlisted feature is absent from the binary.

Remote Studio remains a preview with physical-device/Wi-Fi acceptance work outstanding. No compatibility guarantee is inferred from source-build or automated-test claims.
