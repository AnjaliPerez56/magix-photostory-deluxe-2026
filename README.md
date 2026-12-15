<h1 align="center">Magix Photostory Deluxe 2026 - Slideshow and Photo Presentation Editor for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-23a5d5?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Magix Photostory Deluxe 2026 - slideshow software, photo presentation editor, 4K video export, timeline editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Magix Photostory Deluxe 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://anjaliperez56.github.io/magix-photostory-deluxe-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added GPU-accelerated decoding for HEVC and AV1 source clips, cutting preview render time on 4K timelines.
* Fixed an audio drift issue where imported MP3 tracks longer than 40 minutes slipped out of sync against the timeline.
* Improved the guided template browser so filter and sort settings persist between sessions.
* Added native export presets for vertical 9:16 slideshows targeting mobile and social playback.
* Fixed a crash when dragging more than 200 photos into a single chapter at once.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3.1 | 2026-06-18 | HEVC/AV1 decode acceleration, 9:16 export presets, template browser fixes |
| 2026.3 | 2026-05-27 | Music sync beat detection rework, batch chapter naming, MP3 drift fix |
| 2026.2.2 | 2026-04-09 | Timeline zoom performance, RAW thumbnail cache, crash fix on slideshow undo |
| 2026.2 | 2026-03-12 | Guided templates refresh, 4K export queue, color grading presets |
| 2026.1.1 | 2026-01-29 | First maintenance patch, Windows 11 file dialog fix, codec updates |

## Core features

* Edits slideshows on a multitrack timeline with per-clip transitions, pan and zoom keyframes, and audio tracks.
* Exports finished presentations at up to 4K resolution using MP4, MOV, and AVI containers.
* Syncs slideshow pacing to imported music through beat detection and track markers.
* Applies guided templates that build a sequence from a selected photo folder and chosen style.
* Organizes projects into chapters with independent intros, title cards, and background music.
* Supports photo formats including JPEG, PNG, TIFF, and common camera RAW files.
* Renders title and text overlays with adjustable animation, font, and position settings.
* Includes a media pool with tagging, search, and thumbnail preview across all imported assets.

## Migration from previous versions
​
Photostory Deluxe 2026 reads project files saved by version 2025 and earlier, but it writes a new `.msp2026` project format that older releases cannot open. Custom template folders moved from `Documents\Magix\Photostory Deluxe\Templates` to `Documents\Magix\Photostory Deluxe 2026\Templates`, and the legacy music library database is rebuilt on first launch. The bundled 3D transition pack from 2025 is no longer included and is not carried over.

Before upgrading, export any slideshow you still need to open in 2025 as a video or archive the `.msp` project separately. Launch the 2026 installer, let it detect and import your existing settings when prompted, then confirm the migrated template path in `Settings > Folders`. Keep a backup copy of the 2025 project folder until you have verified the imported projects.
​
## FAQ

### Can I open my 2025 slideshow projects in Photostory Deluxe 2026?

Yes, version 2026 imports `.msp` projects from 2025 and earlier on first open. Once saved, they use the `.msp2026` format and will not reopen in older releases.

### Why does my slideshow preview stutter after importing 4K HEVC clips?

Check that GPU decoding is enabled under `Settings > Performance`. On systems without supported hardware decoding, set the preview resolution to half and render in full quality on export.

### Can I export a slideshow without a music track?

Yes, disable the audio track or leave it empty and export as usual. Music sync markers are ignored when no track is assigned, and the sequence keeps its manual timing.

### Does the music sync feature detect beats automatically for any audio file?

Beat detection runs on imported MP3, WAV, and AAC files and sets markers you can adjust by hand. Tracks with heavy compression or spoken word may need manual marker placement.

## Notes

Magix and Photostory Deluxe are trademarks of Magix Software GmbH. Windows is a trademark of Microsoft Corporation. Feature availability and performance vary by hardware and source media format.

<!-- m:10279c6107 -->
