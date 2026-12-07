# Quark Debloat

**English** | [简体中文](README_CN.md)

PowerShell script for Windows that blocks silent Quark Browser updates and hides selected Quark Netdisk promotions while keeping the file list accessible.

[![Release](https://img.shields.io/github/v/release/SanJerry007/quark-debloat)](https://github.com/SanJerry007/quark-debloat/releases/latest)
[![Built with app-debloat](https://img.shields.io/badge/Built%20with-app--debloat-blue?style=flat)](https://github.com/SanJerry007/app-debloat)

## Quick Start

1. Download and extract [quark-debloat-1.2.0.zip](https://github.com/SanJerry007/quark-debloat/releases/download/v1.2.0/quark-debloat-1.2.0.zip). Both launchers use the PowerShell script beside them.
2. To preview changes, open PowerShell in the extracted folder and run `powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1`. A preview requires no administrator rights.
3. To apply, double-click `一键去广告.cmd` and approve elevation under your own Windows account. Choose any features to keep, or press Enter for the defaults. The launcher closes Quark, applies the changes and reopens it. A scheduled task checks the settings at logon and every six hours.
4. To undo, double-click `撤销.cmd` and approve elevation. Undo restores backed-up files and settings. Quark must download any discarded update installers and any optionally removed AI runtime again.

For a one-time change, exit Quark from the system tray and run `powershell -ExecutionPolicy Bypass -File .\QuarkDebloat.ps1 -Apply` in an elevated PowerShell. See the [command reference](docs/how-it-works.md#命令行用法) for all switches.

## Defaults and Keep Switches

| Default Change | Effect | Switch to Keep the Feature |
|---|---|---|
| Block the updater and staged installers | Automatic Chromium security updates also stop | None |
| Remove Quark's Explorer context menu | Quark AI and upload commands disappear from the menu | `-KeepContextMenu` |
| Remove the Netdisk entry from This PC | The Explorer shortcut disappears | `-KeepThisPCEntry` |
| Turn off torrent and magnet handling | Another handler is needed to open these links or files | `-KeepTorrentMagnet` |
| Turn off the floating ball and clipboard watcher, and remove the browser native messaging host | Quark loses these desktop and browser integrations | None |
| Edit the local Netdisk interface archive | Targets membership badges, promotional tiles, popups and four types of promotional notification | None |

## Verified Behavior

On Quark 7.4.9.1045, Netdisk opened with the edited archive and displayed the file list. The membership badge and three tiles disappeared from the tools card. The backup offer and the quick-transfer notification dot remained. Uploads, downloads, sharing and a reboot with the edited archive were not verified. [Recorded observations](docs/how-it-works.md#测过什么)

Other 7.4 builds can apply the version-independent changes. The interface edits require a matching archive hash. The script refuses to apply changes outside 7.4. [Version support](docs/how-it-works.md#碰上新版本)

## Which Tool Fits?

| Tool | When to Use It | What It Does |
|---|---|---|
| Quark Debloat | Keep using Quark and remove selected Netdisk promotions | Edits Quark's local interface archive and blocks its updater |
| [PopKiller](https://github.com/lmg325586/PopKiller#功能特性) | Close recurring popup windows across Windows apps | Matches windows by criteria such as process name and window title |
| [Win11Debloat](https://github.com/Raphire/Win11Debloat#win11debloat) | Clean up Windows 10 or 11 itself | Removes selected preinstalled apps and can disable Windows telemetry |

## Acknowledgements and Citation

This script embeds version 1.8.1 of the MIT-licensed app-debloat engine. For an agent skill that builds a debloat script for another Windows app, see the [app-debloat installation instructions](https://github.com/SanJerry007/app-debloat#install).

This project is independent of Alibaba and Quark. [Citation](CITATION.cff) · [MIT license](LICENSE)
