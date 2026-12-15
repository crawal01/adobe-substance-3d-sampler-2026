<h1 align="center">Adobe Substance 3D Sampler 2026 - Photo to PBR Material Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-166534?style=flat" alt="Release 2026"></p>

<p align="center"><i>Adobe Substance 3D Sampler 2026 - PBR material authoring, photo to material, 3D texture generator, scan processing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Adobe Substance 3D Sampler 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://crawal01.github.io/adobe-substance-3d-sampler-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added Layer Stack presets that carry over filter chains between materials in the same project.
* Improved Image to Material processing time on 4K and 8K source photos by roughly 30% on GPU.
* Fixed a crash when exporting tiled materials to USD with displacement enabled.
* Updated OpenImageDenoise to 2.3 for cleaner baked ambient occlusion in the Bake Actions panel.
* Removed the legacy Delight filter from the Filters library; existing layers convert to Automatic Delight on open.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-10 | Layer Stack presets, faster Image to Material, USD export fix |
| 2026.2.0 | 2026-01-28 | Automatic Delight, 8K source support, height blending rework |
| 2026.1.2 | 2025-12-09 | Fixed SBSAR parameter refresh, improved tiling seam preview |
| 2026.1.1 | 2025-11-18 | Windows 11 24H2 compatibility, color picker fix, EXR profile fix |
| 2026.1.0 | 2025-11-04 | New filter set, USDZ export, revised baking presets |

## Core features
​
* Convert photos and photogrammetry scans into PBR materials with Image to Material.
* Blend layers, masks, and filters in a non-destructive Layer Stack.
* Generate patterns, noise, and grunge from the built-in Filters library.
* Export materials as SBSAR, SBS, USD, USDZ, FBX, OBJ, and glTF.
* Send materials directly to Substance Painter and other Adobe apps via the Send to menu.
* Bake maps such as ambient occlusion, curvature, and world space normals.
* Edit tiling and tile offset with live seam preview on the canvas.
* Run on Windows 10 and 11 with DirectX 12 GPU acceleration for preview and baking.

## Migration from previous versions

Projects saved in 2025.x open in 2026 with filters intact, but the Delight filter is retired and any layer already using it will prompt to switch to Automatic Delight on first open. Custom shelf locations and user presets moved from `%APPDATA%\Adobe\Substance3DSampler\presets` to `%APPDATA%\Adobe\Substance3DSampler\2026\presets`, and the old folder is read once on first launch. Materials exported as SBSAR keep their parameters, but SBSARs authored against the 2025 filter set that reference Delight need to be re-saved before sharing.

Before installing 2026, export any unexported materials from 2025 and copy your presets and shelves backup to a separate folder. Uninstall the previous version through Windows Settings, install 2026, then launch once so the legacy preset folder is read. Verify your shelf entries in the Assets panel and re-link any custom image sources that pointed to the old preset path. Existing SBSAR, USD, and mesh exports on disk do not need changes.

## FAQ

### Do 2026 projects still open in 2025 versions?

No. Project files saved in 2026 use a newer schema and will not open in 2025 releases. Keep separate copies if you need to share work back to 2025.

### Can I keep the 2025 Delight filter after upgrading?

The filter is removed in 2026. Layers that used it convert to Automatic Delight on open, and manual Delight parameters carry over as starting values you can adjust.
​
### Where do my custom filter presets go after the upgrade?

They are read from the 2025 preset folder on first launch and then imported into `%APPDATA%\Adobe\Substance3DSampler\2026\presets`. Check the Assets panel to confirm the list matches.

### Is the USD export pipeline different in 2026?

USD export now writes displacement as a separate map instead of baking it into the mesh, and USDZ archives pack textures by default. Adjust your downstream import if you relied on pre-baked displacement.
​
## Notes

Adobe, Substance 3D Sampler, and related marks are trademarks of Adobe Inc. or its affiliates. This page is an independent reference for release information and is not affiliated with or endorsed by Adobe. Version numbers and release dates are presented for identification purposes only.

<!-- m:bb717c68df -->
