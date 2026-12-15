<h1 align="center">Toontrack Grand Piano Ezx - Grand Piano Expansion for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Toontrack Grand Piano Ezx - grand piano, EZkeys expansion, piano samples, studio piano, Windows audio plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Toontrack Grand Piano Ezx on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Windows Installer</h2>

<p align="center">
  <a href="https://stephanieworks.github.io/toontrack-grand-piano-ezx/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added velocity curve presets under the Sound menu, offering four curated response profiles for soft and hard playing styles.
* Fixed an issue where pedal release samples were truncated when the buffer size was set to 128 samples or lower.
* Improved sample streaming performance during patch loading, reducing initial load time for the full microphone position set.
* Updated the EZkeys host integration layer to build against version 1.3.4 of the engine, preserving project compatibility.
* Removed the legacy stereo-only mix preset from the Factory Presets folder after the release of the remastered wide mix.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-09-18 | Velocity curve presets, pedal sample fix, faster patch load |
| 2026.2 | 2026-06-04 | Remastered wide mix, microphone position recall, engine 1.3.4 |
| 2026.1 | 2026-02-27 | Room and close pair balance, preset browser search, bug fixes |
| 2025.4 | 2025-11-12 | Sustain resonance tuning, MIDI learn for resonance, installer cleanup |
| 2025.3 | 2025-08-21 | Half-pedal support, stereo mix refresh, patch naming fixes |
​
## Core features

* Sample set captured on a studio grand piano with close, room and far microphone positions.
* Runs as an expansion library inside the EZkeys songwriting engine, with the piano mapped to the built-in key layout.
* Mixer panel for balancing close and room pairs, with per-position level and pan controls.
* Sustain and soft pedal sample layers that follow continuous pedal movement in supported hosts.
* Preset browser with folder sorting, search and user preset storage.
* MIDI note mapping for split and layered playing across the keyboard range.
* Patch files stored in the EZkeys library path, with settings recalled per project.
* Standalone and plugin builds for VST and AAX hosts on 64-bit Windows.

## Migration from previous versions
​
Existing users keep their stored patch files, since the folder layout under the EZkeys library path has not changed. The legacy stereo-only mix preset was removed from the Factory Presets folder, so any project that referenced it will fall back to the remastered wide mix on load. Velocity curve settings now live in the Sound menu rather than the per-patch settings pane, and custom curves saved in the old location are not carried over.
​
Before upgrading, open each active project and note the mix preset and microphone position selection it uses, in case the wide mix substitution alters the balance. Then back up the entire EZkeys library folder and the user preset folder to a separate drive. Run the installer for the new version, open EZkeys, and rescan the library so the new patch metadata is picked up. Re-select microphone positions where needed and save the project.

## FAQ

### Does the new velocity curve setting apply per patch or globally?

It applies per patch and is saved with the patch file, so the same curve can differ between a close-miked preset and a room-heavy preset. The four included profiles can be edited and saved as user presets.

### Can I keep using a project created with the 2025 releases after updating?

Yes. Patches and mixer states load as before. The only visible change is the substitution of the remastered wide mix wherever the removed legacy stereo preset was referenced.

### Where are my custom patches stored after the update?

Custom patches remain in the EZkeys library path used by earlier versions. The new browser reads the same folder, so no file moves or re-saves are required.

### Why does a pedal-heavy part now sound more continuous?

The pedal release and half-pedal sample layers were retuned, and the truncation bug affecting low buffer sizes was fixed. Parts programmed with multiple pedal changes will sound smoother without any project edits.

## Notes

Toontrack and EZkeys are trademarks of Toontrack Music AB. Grand Piano EZX is an expansion library for EZkeys and requires the EZkeys engine. Windows is a trademark of Microsoft Corporation. Version numbers and dates in this page reflect release notes as published, and features may vary between editions.

<!-- m:3d677a75ef -->

