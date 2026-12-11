---
layout: post
title: Raindrop
feature-img: assets/maya.jpg
thumbnail: assets/tools/raindrop.png
description: "The AFOP, Outlaws, Rayman Mod Loader"
order: 12
date: 2026-12-11
---

# Raindrop - The AFOP, Outlaws, Rayman Mod Loader
Allows modding the games:

- "Avatar Frontiers of Pandora"
- "Star Wars Outlaws"
- "Rayman Legends Retold"
 
by loading assets on disk.

## ❤️ Donate:
- I take time out of my day to make this happen.
- Show your support: [HERE](https://dtzxporter.com/donate)

## 💾 Download and version info:

> **IMPORTANT:** This software comes with no warranty what so ever.

> **NOTICE:** Please link back to this page in order for others to install raindrop to ensure they're using the latest version.

- Download (Windows x64): [Raindrop (v1.07)](https://tools.dtzxporter.com/raindrop/Raindrop-v1.0.7.zip).
  - Windows 10+ officially supported.
  - Some users have reported success on linux via wine.

## 👉 Usage:
Raindrop loads loose files when placed in the correct folders next to the game. You can find the file paths and export game assets for modification using [Hunter](https://dtzxporter.com/tools/hunter). If you're installing mods, make sure to follow the correct folder structure if the mod maker did not package it correctly for you.

### Installation
- Unzip the latest raindrop above.
- Copy `dinput8.dll` to the installation directory of one of the supported titles.
  - It should be placed in the same folder as one of the following files:
    - Avatar Frontiers of Pandora: `afop.exe`, `afop_plus.exe`.
    - Star Wars Outlaws: `outlaws.exe`, `outlaws_plus.exe`.
    - Rayman Legends Retold: `raymanlegendsretold.exe`, `raymanlegendsretold_steam.exe`.
- That's it! Be on the lookout for the "Raindrop" logo on the main menu to know it loaded properly.

## ⚙️ Utilities
A collection of small tools that will help with modding games that Raindrop supports.

- `uidrehash` Generates new hashes for the `uiddata` files in Avatar Frontiers of Pandora.
  - Drag and drop `uiddata` files into the exe.
  - [Download (v1.00)](https://tools.dtzxporter.com/uidrehash/Uidrehash-v1.0.0.zip)

## 📌 Versioning:
- 1.07 - Improve path sensitivity.
- 1.06 - Support for rayman.
- 1.05 - Fixed an issue with saving settings.
- 1.04 - Support loading asi plugins.
- 1.03 - Update error to warn about other modloaders.
- 1.02 - Fix crash that randomly occurred in outlaws.
- 1.01 - Improve streaming performance.
- 1.00 - Initial Release.