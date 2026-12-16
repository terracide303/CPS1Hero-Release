# Changes

## Release v0.1.0-beta6 (16 December 2026)

First download of the core: `CPS1Hero_beta6.bit` on the [Releases page](https://github.com/terracide303/CPS1Hero-Release/releases/tag/v0.1.0-beta6) (SHA-256 `9f7c3fb974b9abd0aa14064c3aab30921d8ab2f1e6b958249a3fffd31b545a0b`). The FPGA source is in [terracide303/CPS1Hero](https://github.com/terracide303/CPS1Hero), which is private for now and becomes public after review; until then it is available on request (open an issue).

## Core beta6 (direct-mode loader), status confirmed on my board

- **Fast loading**: a 5.6 MB game loads in about 2.5 s (picture after 4 to 5 s), Final Fight about 1 to 2 s. The `.cps1` file must lie contiguous on the SD card (`tools/check_contiguous.py` in the core repository checks it). `cps1.ini` uses `drive0=/sd/game.cps1`; the old `image1=` line was the slow route (65 to 70 s) and should be removed; Save settings writes `drive0=`.
- Confirmed on the board: menu with Save settings and Reset in the root, keyboard in the menu, pad, Final Fight / Mercs / Strider, the mixer (Main, FM, OKI), Scanlines CRT visible, Aspect 4:3 selectable with a normal picture.
- Not confirmed: second player, turbo, scanlines saved by Save settings, Autoload.
- First real photos of the menu (`images/menu-main.jpg`, `menu-screen.jpg`, `menu-setup.jpg`).

## This repository (first version)

What is in it:

- **The converter**, in two forms that make identical files: `cps1convert.py` (command line, Python only) and the web page in `docs/convert/` (runs in the browser, nothing is uploaded)
- A **game list** (`data/games.json`) made by `scripts/gen_games.py` from the layout files of the jtcps1 core. 178 games: 159 that the core can play, 19 QSound (CPS1.5) games that it cannot
- Plain messages for everything that can go wrong: damaged zip, missing file, missing parent zip, wrong MAME version, QSound, unknown set, in English and Dutch
- The trailer with the default DIP switches is written into every `.cps1` file, so the menu options Free play, Flip screen, Difficulty and Test mode work per game
- Documentation: install, controls, menu, games, converting, FAQ, troubleshooting, the file format
- Tests with made-up data only (no game files), run by GitHub Actions on every push

Checked on my own romset: of 137 files, 92 games convert and the result is byte for byte the same as the files I made before with the earlier tool (command line and browser both). The other 44 are QSound games (16), sets that are not in the list, such as bootlegs and hacks (23), and sets with missing files (5).

## Not in it yet

- The core itself (bitstream) and its source
- Screenshots and photos
