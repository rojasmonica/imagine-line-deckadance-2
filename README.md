<h1 align="center">Imagine Line Deckadance 2 - DJ Mixing and Performance Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-dc2626?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Imagine Line Deckadance 2 - DJ mixing software, four-deck playback, VST plugin hosting, MIDI controller mapping</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Imagine Line Deckadance 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Launch the Installer</h2>

<p align="center">
  <a href="https://rojasmonica.github.io/imagine-line-deckadance-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a MIDI learn overlay in the Preferences > Controllers panel that highlights the currently mapped control while you move it.
* Fixed audio dropouts occurring when two VST plugins were hosted on the same deck during 96 kHz playback.
* Improved beat detection accuracy on tracks with tempo changes by reworking the analysis pass in the deck load queue.
* Removed the legacy Windows 8 compatibility shim from the installer and updated the bundled ASIO driver check.
* Reduced startup time by caching the VST plugin scan results in `%APPDATA%\Deckadance2\vstcache.xml` instead of rescanning on every launch.
​
## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 20.8.2 | 2026-02-11 | MIDI learn overlay, VST scan cache, beat detection rework |
| 20.8.1 | 2026-01-22 | Hotcue color picker, recorder bitrate fix, ASIO buffer presets |
| 20.8.0 | 2025-12-09 | Four-deck mixer routing, VST3 hosting, new browser filter bar |
| 20.7.4 | 2025-10-30 | Waveform rendering fix, MIDI clock sync drift patch |
| 20.7.3 | 2025-09-16 | Playlist drag reorder, sample rate switching fix, installer cleanup |

## Core features

* Four-deck playback with independent tempo, pitch, and loop controls per deck.
* VST and VST3 plugin hosting for insert and master effects chains.
* MIDI controller mapping with learn mode, preset import, and export to `.ddmap` files.
* Waveform, spectrum, and timecode display modes for the deck view.
* Built-in sampler with eight slots and sync to deck tempo.
* Recorded sets export to WAV and MP3 with configurable bitrate.
* Browser with folder watch, tag reading, and search across the music library.
* Keylock and time-stretch processing on all four decks.

## Migration from previous versions

Version 20.8 moves controller mappings, VST scan results, and library settings to per-user storage under `%APPDATA%\Deckadance2`. Settings written by 20.7 and earlier to the old ProgramData location are no longer read at startup, and the legacy `.ddcfg` single-file profile format has been retired in favor of the folder-based layout. Recorded sets and playlists are unaffected.

Before upgrading, open Preferences > Export and save a copy of your controller mappings, then close Deckadance 2. Run the 20.8 installer and use Preferences > Import to bring your mappings into the new profile folder. If you rely on a specific VST chain, note the plugin list in Preferences > Plugins first, then confirm it after the first launch.

## FAQ

### How do I move my MIDI mappings from 20.7 to 20.8?

Export them from Preferences > Controllers in 20.7, then use Preferences > Import in 20.8. The `.ddmap` file format is unchanged, so exported mappings load directly.

### Does version 20.8 still read `.ddcfg` profiles?

No. The `.ddcfg` format was retired in 20.8. Use the Export button in 20.7 to convert your mappings to `.ddmap` before upgrading.

### Where are VST scan results stored in the new version?

At `%APPDATA%\Deckadance2\vstcache.xml`. You can delete this file to force a full rescan under Preferences > Plugins.

### Can I run 20.7 and 20.8 side by side on the same machine?

No, both versions share the Deckadance 2 application registration. Uninstall 20.7 first, then install 20.8 and import your exported mappings.

## Notes

Deckadance is a trademark of Image-Line Software NV. Windows is a trademark of Microsoft Corporation. Image-Line is not affiliated with Microsoft.

<!-- m:3e8b474c06 -->

