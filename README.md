<h1 align="center">Vienna Symphonic Library Vienna Ensemble Pro 7 - Network Sample Host on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ff8c00?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Vienna Symphonic Library Vienna Ensemble Pro 7 - network host, multi-instrument server, orchestral scoring, sample library routing</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Vienna Symphonic Library Vienna Ensemble Pro 7 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Windows 10/11 Download</h2>

<p align="center">
  <a href="https://prpetrov5435.github.io/vienna-symphonic-library-vienna-ensemble-pro-7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-instance latency compensation in the Server Preferences dialog so slave machines no longer need manual sample offset entry.
* Fixed a crash when loading Vienna Instruments Pro presets containing more than 64 articulation slots on a single channel.
* Improved the Event Input plugin buffer handling, reducing reported round-trip latency on Gigabit Ethernet connections.
* Added support for FLAC-compressed sample content in the Instance Preserve cache.
* Removed the legacy 32-bit slave mode from the installer, since no current Vienna Instruments library ships 32-bit binaries.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 7.3.2 | 2026-02-11 | Per-instance latency compensation, FLAC preserve cache, 32-bit mode removed |
| 7.3.1 | 2025-12-09 | Crash fix for large articulation presets, Event Input buffer tuning |
| 7.3.0 | 2025-10-21 | Reworked Server Preferences layout, instance preset export presets |
| 7.2.4 | 2025-08-04 | Audio input routing fix, faster local server startup |
| 7.2.2 | 2025-05-19 | Decoupled plugin scanning, Windows 11 24H2 compatibility fixes |

## Core features

* Hosts multiple instrument instances on one machine and serves them to any DAW over the network.
* Routes MIDI and audio between master and slave computers using the Vienna Ensemble Pro Event Input and Audio Input plugins.
* Preserves instance states between sessions so loaded libraries stay resident when the DAW song is closed.
* Decouples plugin instances from the DAW process, so a plugin crash does not stop playback or take down the session.
* Assigns up to 512 MIDI ports per server and maps them to individual instrument channels.
* Loads Vienna Instruments, Vienna Instruments Pro, and third-party VSTi libraries into named instances.
* Provides sample and license management through the Vienna Synchron Player and eLicenser on the host machine.

## Migration from previous versions

Version 7 stores instance presets in a new `.vep7` container and moves server settings from the registry to `%APPDATA%\VSL\Vienna Ensemble Pro 7\`. Version 6 `.vep` presets still open, but saving converts them to the new format and drops 32-bit instrument references. The legacy 32-bit slave host and the standalone VST2-only server mode are no longer installed.

Before upgrading, back up your `Documents\VSL` folder and export every active instance preset from the Version 6 server menu. Run the Version 7 installer over the existing installation, then use the Import Settings command in the Server Preferences dialog to pull your audio device, port mapping, and buffer entries forward. Reassign any 32-bit plugin slots manually before your first session.

## FAQ

### Can a single slave machine run Version 7 server alongside a Version 6 master?
​
Yes, but only when the server is started explicitly from the installed Version 7 server executable and the master uses the matching Event Input plugin version. Mixed version sessions are not covered by the preset conversion path, so keep the Version 6 installer handy.

### Where are instance presets stored after the upgrade?
​
Instance presets now live in `%APPDATA%\VSL\Vienna Ensemble Pro 7\Instances` by default, with server settings in the sibling `Server` folder. The old `Documents\VSL` presets are read once during import and are not modified.

### Does the Instance Preserve cache survive a reboot?

Yes. The cache files are written to disk when an instance is preserved and reloaded on the next server start, provided the same library content and licensing are present on the host.

### Can I keep using multiple network adapters on the slave?
​
Yes. Bind the server to a specific adapter in Server Preferences, and reserve a fixed port range so Windows firewall rules do not need to be recreated after each update.

## Notes

Vienna Ensemble Pro, Vienna Instruments, Vienna Synchron Player, and eLicenser are trademarks of Vienna Symphonic Library GmbH. Windows is a trademark of Microsoft Corporation. This page describes software distributed by Vienna Symphonic Library; licensing, activation, and warranty terms are set by the vendor.

<!-- m:bcfb764359 -->

