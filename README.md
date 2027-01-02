# Nova packages

Software for [Nova](https://github.com/mordecaiderg/nova), the hobby operating system: Nova's
default package source. Install from Nova's Terminal with `pkg install NAME`, or from the Store.

`index.json` lists the packages (the format is in Nova's `docs/PACKAGES.md`); the package files
themselves are in the [`testing` release](../../releases/tag/testing). This repository is
written by Nova's `make publish`: don't edit it by hand.

| Package | Name | Version | Category | Download | About |
|---|---|---|---|---|---|
| Nova | `nova` | 2026.11.19.2244 | System | 46390 KB | Nova itself: the kernel and the system every app runs on |
| NVIDIA Graphics | `nvidia` | 570.144-30 | System | 59591 KB | NVIDIA's open GPU driver, for GeForce RTX 30 and 40 cards |
| NVIDIA Vulkan | `nvidia-vulkan` | 26.2.6-31 | System | 27196 KB | Vulkan and OpenGL for NVIDIA cards (Mesa's NVK and Zink, Google's ANGLE): vktest, gltest and zinktest check the card, vkcube and glcube spin cubes |
| Steam | `steam` | 1.0-5 | Games | 322 KB | Steam: starts the Windows Steam (installed under Wine) from the launcher |
| Wine | `wine` | 11.0-78 | System | 151337 KB | Wine: run Windows programs (early: a command, no app yet) |
| BUG Clicker | `bug-clicker` | 1.0-1 | Utilities | 678 KB | BUG Clicker: starts the Windows BUG Clicker, a character on the desktop, from the launcher |
