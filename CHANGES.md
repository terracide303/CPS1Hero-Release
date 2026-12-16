# Changes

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
