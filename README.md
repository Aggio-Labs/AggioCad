<h1><picture><source media="(prefers-color-scheme: dark)" srcset="images/aggiocad-banner-dark.svg"><img src="images/aggiocad-banner.svg" width="720" alt="AggioCad, formerly DynALisp"></picture></h1>

[![Latest release](https://img.shields.io/github/v/release/Aggio-Labs/AggioCad?label=Download)](https://github.com/Aggio-Labs/AggioCad/releases/latest)
[![User Guide](https://img.shields.io/badge/Docs-User%20Guide-78dad9)](https://aggio-labs.github.io/AggioCad.docs/)
[![Discord Server](https://img.shields.io/discord/1181042941859467284?logo=discord&logoColor=white)](https://discord.gg/hP2UEVpK)
[![Licence](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](LICENSE)

**English** | [Français](README.fr.md)

AggioCad (formerly DynALisp) is a free plugin for AutoCAD, by Aggio Labs. Its tools come in modules: **DynALisp**, about 50 tools to draw, organize layers, clean up and prepare drawings for output, and over 100 tools by Lee Mac. Everything is in one **AggioCad** tab of the ribbon, every tool has its page in the User Guide, and every setting is in one window, off until you turn it on.

DynALisp is now AggioCad: its tools keep their names and their commands (`Dyl-*`).

> [!WARNING]
> **AggioCad is under heavy development.** Installing it is not recommended for now: tools and settings still change from one version to the next, and some may not work as described. If you install it anyway, you do so at your own risk.

**[Download AggioCad](https://github.com/Aggio-Labs/AggioCad/releases/latest)** &nbsp;·&nbsp; **[Read the User Guide](https://aggio-labs.github.io/AggioCad.docs/)**

&nbsp;

## What It Does

- **Draw faster** - Quick Draw and Quick Shape draw a hatch, its outline and its layer in one command, from presets you pick in a gallery. Assemblies draw a whole wall or roof, layer by layer, and each object remembers its material.
- **Keep layers in order** - layer keys, phases, filters, groups, transfers, draw order, CSV import and export, pen colors.
- **Clean up** - colors ByLayer, blocks ByBlock, data links.
- **Get drawings ready to print** - Prep Drawing checks layers, hidden objects, xrefs, tables and draw order before you save, plot or publish.
- **Set up every drawing the same way** - units, grid, file preferences and system variables, checked as each drawing opens.
- **Check a detail** - the simulation of a 2D detail shows heat, vapour and condensation (ISO 10211, 6946, 13788).
- **And more** - switch drawing scale, revisions, batch insert, count by layers, text prefix and suffix, spell dictionaries...

Each tool and its options are described in the [User Guide](https://aggio-labs.github.io/AggioCad.docs/), in English and French.

Want to ask Claude about your drawing? Install the [Aggio Labs Assistant for AutoCAD](https://github.com/Aggio-Labs/Assistant-forAutocad), a plugin of its own: with AggioCad, it knows your materials, assemblies and presets and can use them in the drawing, each change approved first.

&nbsp;

## Requirements

- **AutoCAD 2025 or later**, on Windows (64-bit). AutoCAD LT can't run AggioCad: it has no AutoLISP.
- **AutoCAD 2015 to 2024**: install [DynALisp 1.2](https://github.com/Aggio-Labs/AggioCad/releases/tag/v1.2), the last version for them (it still gets fixes).

## Install

1. Close AutoCAD.
2. Download `AggioCad-Setup-<version>.exe` (`DynALisp-Setup-<version>.exe` up to version 2.1) from the [latest release](https://github.com/Aggio-Labs/AggioCad/releases/latest) and run it. It installs for your Windows user only, without admin rights.
3. Start AutoCAD. If it asks whether to load AggioCad, choose **Always Load**.

Windows may warn about an unknown publisher (the setup is not signed yet): click **More info**, then **Run anyway**.

Coming from another computer? Pick your saved `DynALisp-Settings.txt` on the **Import Saved Settings** page of the setup.

## Getting Started

Open the **AggioCad** tab of the ribbon: one panel per group of tools, and the arrow of a button lists its presets. Or type `Dyl` in the command line to see the main commands.

| Command | What it does |
| --- | --- |
| `Agl-Info` | Your version, new versions, links |
| `Agl-Docs` | Opens the User Guide |
| `Agl-Settings` | Every setting of AggioCad, in one window |
| `Agl-Suite` | Turn tools on or off, change their short names (aliases) |
| `Agl-UserFiles` | Your edited presets and lists: reset them, or export and import your settings |
| `Agl-Diagnostics` | A report to attach when something goes wrong |

Every window has an **Open Docs** button that opens its page of the User Guide.

## Updates

`Agl-Info` tells you when a new version is out: **Update to...** shows what changed and installs it when you close AutoCAD. To install updates without being asked, turn on **Install updates automatically** in `Agl-Settings` (checked once a day). Your edits and settings are kept by every update. Each [release](https://github.com/Aggio-Labs/AggioCad/releases) lists what changed.

## Uninstall

Uninstall AggioCad from Windows **Settings > Apps**. It first offers to save your settings in a folder you choose, then removes everything AggioCad added. To move your settings without uninstalling, use **Export settings** and **Import settings** in `Agl-UserFiles`.

## Help And Ideas

- Read the [User Guide](https://aggio-labs.github.io/AggioCad.docs/), or ask on [Discord](https://discord.gg/hP2UEVpK).
- Found a problem, or have an idea? Open an [issue](https://github.com/Aggio-Labs/AggioCad/issues): say what you did and what happened, and attach the report of `Agl-Diagnostics` (it holds no personal information, and you can read it before sending).

&nbsp;

## Programmers And Power Users

Want to write your own tools, read the code or build AggioCad yourself? Head to **[AggioCad.bundle](https://github.com/Aggio-Labs/AggioCad.bundle)**, the source repository: how AggioCad is made, how to install it from source, extend it and contribute. Its [Developer docs](https://aggio-labs.github.io/AggioCad.docs/dev/) explain the code of each tool.

## Licence

AggioCad is free software, released under the [GNU GPL v3](LICENSE). The Lee Mac tools are the work of [Lee Mac](https://www.lee-mac.com/) and keep their own licence, included in the setup.
