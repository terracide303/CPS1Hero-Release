# CPS1Hero — Capcom CP System 1 arcade games on the Icepi Zero 45F

[![Support me on Ko-fi](https://img.shields.io/badge/Support%20me%20on%20Ko--fi-%E2%98%95-FF5E5B?style=flat&logo=ko-fi&logoColor=white)](https://ko-fi.com/terracide)
*This is free and always will be: no paywall, no catch. I build it in my spare time and don't earn a cent from it. If it saved you an evening or brought your gear back to life, a coffee on [Ko-fi](https://ko-fi.com/terracide) helps me keep going.*

> **[SCREENSHOT PLACEHOLDER — two photos from the monitor go here: Final Fight in the game (left) and Street Fighter II or Strider with scanlines (right). Files to add: `images/final_fight.jpg`, `images/scanlines.jpg`. Not taken yet.]**

Capcom **CP System 1 (CPS1)** arcade games for the **Icepi Zero 45F**: Final Fight, Street Fighter II, Ghouls'n Ghosts, Strider, Mercs, 1941, Captain Commando, Knights of the Round and about 150 more. HDMI picture and sound, a menu on the screen, USB gamepads, and your games on an SD card.

The game logic is **[Jotego's jtcps1](https://github.com/jotego/jtcores)** core (GPL-3.0), moved to the Lattice ECP5 and the open-source toolchain (yosys + nextpnr). The rest — HDMI, SD card, menu, scanlines — comes from the same MiSTle family as [PCEHero](https://github.com/terracide303/PCEHero-Release), my PC Engine core for the same board.

**This is a beta.** It works on my board; I would like to know how it does on yours. What I have seen and what I have not is listed honestly in [Status](#status) below.
**The bitstream is not published yet** (it follows), and so is the FPGA source. The converter for your game files is ready: see [Convert your games](#convert-your-games).

## Convert your games

The core does not play MAME zip files directly. Your own MAME CPS1 zips have to be turned into `.cps1` files first. There are two tools for that, both in this repository, both private to your computer (nothing is uploaded):

- **In the browser:** open the converter page (`docs/convert/index.html`, a web page that runs from a file or from GitHub Pages), drop your zip files or a whole folder on it, and press download. Step by step: [CONVERT.md](docs/CONVERT.md).
- **On the command line:** one Python file, nothing to install:

  ```
  python3 cps1convert.py ~/roms/cps1 -o ~/cps1-games
  ```

Both read the same game list, say per file what happened (OK / not supported / which file is missing / wrong MAME version / damaged), and make byte-identical files. They know **159 CPS1 games** with MAME 0.282 names; older MAME names are found by the files inside. **I can't give you any game files.** You need your own romset.

## What you need

- An **Icepi Zero 45F** on the MiSTle carrier board, with an **RP2350** (Pico 2)
- A micro SD card (FAT32)
- A USB gamepad (an SNES-style one is perfect), or a keyboard
- An HDMI screen or TV that plays HDMI sound
- **A power supply plugged into the carrier.** USB power alone from a computer can give a black or flickering picture (see [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md))
- A computer, with the free tool [openFPGALoader](https://github.com/trabucayre/openFPGALoader), to put the core on the board
- Your own MAME CPS1 zip files, and Python 3 *or* a web browser to convert them

## Files

| File | What it is |
|---|---|
| `cps1convert.py` | The converter for the command line (one file, Python 3.8+) |
| `docs/convert/` | The converter as a web page: runs in your browser, nothing is uploaded |
| `data/games.json` | The game list both converters use: which file of a MAME zip goes where. No game data in it |
| *(bitstream)* | **Follows.** No `.bit` file in this repository yet |

## Install

The full steps are in [INSTALL.md](docs/INSTALL.md). In short:

1. Put the core on the board once: `openFPGALoader -b icepi-zero --write-flash <bitstream>.bit` (writes to the flash, so it stays after you unplug).
2. Convert your zips (above) and copy the `.cps1` files to the SD card, for example into a folder `/games`.
3. Power on: you see colour bars. Press **Select and Start together** on the pad, choose **Game (.cps1)**, pick a file. The game loads and starts.

**Loading takes time:** about a minute for a 4.5 MB game today (Final Fight about 45 seconds). A faster loader is on the way. See [FAQ.md](docs/FAQ.md).

## Play

- **Select + Start** opens the menu (keyboard: **F12**; the USER button on the board does it too). Details: [MENU.md](docs/MENU.md)
- **Select** = insert coin, **Start** = start. Free play is on by default, so you do not need a coin
- The whole button list, keyboard and second player: [CONTROLS.md](docs/CONTROLS.md)

## Status

Honest list. This is a beta.

**Seen working on my board:** Final Fight, Mercs and Strider: picture, sound, gamepad, picking a second game without switching off, loading from the SD card, a stable HDMI start-up. The menu opens with Select+Start and you can pick games in it.

**Built, but I have not tried it myself on a board yet:**
- Almost every other game: they convert, and they use the same core, so they are expected to run. See [GAMES.md](docs/GAMES.md) for the list with status
- Scanlines, the mixer, swap pads and turbo, Aspect 4:3 on a monitor, Autoload, the second player
- The faster SD loader (works in simulation only)

**Not supported:**
- **CPS1.5 / QSound** games (Cadillacs and Dinosaurs, The Punisher, Warriors of Fate, Saturday Night Slam Masters ...): there is no QSound in the core yet
- **CPS2** games
- Vertical games are shown sideways (no rotation yet), rotary-dial games only get buttons

## The menu, the pads, the games

- [MENU.md](docs/MENU.md): the on-screen menu: Game, Screen (scanlines, 4:3), Mixer, Setup, Save settings
- [CONTROLS.md](docs/CONTROLS.md): pad and keyboard, player 1 and 2, turbo
- [GAMES.md](docs/GAMES.md): which games work, which do not, which I have seen run
- [CONVERT.md](docs/CONVERT.md): converting your zips, step by step
- [FAQ.md](docs/FAQ.md), [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)
- [CONTAINER.md](docs/CONTAINER.md): what is inside a `.cps1` file, for the curious

## About MiSTle

CPS1Hero is not an official MiSTle core, but it runs on the same hardware and uses the same on-board microcontroller firmware. **[MiSTle-Dev](https://github.com/MiSTle-Dev)** is the *FPGA Retro Computing Framework*: an FPGA core plus a small microcontroller (here the RP2350 with [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion)) that takes care of the SD card, USB gamepads and the on-screen menu. The carrier board is the [Icepi Zero carrier](https://github.com/MiSTle-Dev/Boards/tree/main/icepi_carrier); the FPGA board is the **[Icepi Zero](https://github.com/cheyao/icepi-zero)**.

## Thanks

Above all **Jose Tejada (Jotego)**, whose jtcps1 core this is. Everyone else is in [CREDITS.md](CREDITS.md). The licence is **GPL-3.0** ([LICENSE](LICENSE)); other licence texts are in the `licenses` folder.
