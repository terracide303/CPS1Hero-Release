# CPS1Hero — Capcom CP System 1 arcade games on the Icepi Zero 45F

**Navigation:** 📥 **Downloads, docs and converter: you are here** · 🧩 [**Source code**: terracide303/CPS1Hero](https://github.com/terracide303/CPS1Hero) · 🔄 [Online converter](https://terracide303.github.io/CPS1Hero-Release/convert/) · 📦 [Latest release (v0.1.0-beta6)](https://github.com/terracide303/CPS1Hero-Release/releases/tag/v0.1.0-beta6)

[![Support me on Ko-fi](https://img.shields.io/badge/Support%20me%20on%20Ko--fi-%E2%98%95-FF5E5B?style=flat&logo=ko-fi&logoColor=white)](https://ko-fi.com/terracide)
*This is free and always will be: no paywall, no catch. I build it in my spare time and don't earn a cent from it. If it saved you an evening or brought your gear back to life, a coffee on [Ko-fi](https://ko-fi.com/terracide) helps me keep going.*

<p align="center"><img src="images/menu-main.jpg" alt="Photo of a monitor: the CPS1Hero main menu (Game (.cps1), Screen, Mixer, Setup) open over a running CPS1 game" width="720"></p>
<p align="center"><em>The main menu on the board, opened with Select + Start over a running CPS1 game (photo of my monitor). Scanlines (CRT) are switched on in this photo.</em></p>

Capcom **CP System 1 (CPS1)** arcade games for the **Icepi Zero 45F**: Final Fight, Street Fighter II, Ghouls'n Ghosts, Strider, Mercs, 1941, Captain Commando, Knights of the Round and about 150 more. HDMI picture and sound, a menu on the screen, USB gamepads, and your games on an SD card.

The game logic is **[Jotego's jtcps1](https://github.com/jotego/jtcores)** core (GPL-3.0), moved to the Lattice ECP5 and the open-source toolchain (yosys + nextpnr). The rest — HDMI, SD card, menu, scanlines — comes from the same MiSTle family as [PCEHero](https://github.com/terracide303/PCEHero-Release), my PC Engine core for the same board.

**This is a beta.** It works on my board; I would like to know how it does on yours. What I have seen and what I have not is listed honestly in [Status](#status) below.
**The core is out:** download `CPS1Hero_beta6.bit` from the [Releases page](https://github.com/terracide303/CPS1Hero-Release/releases/tag/v0.1.0-beta6). **The FPGA source code is public, in its own repository: [terracide303/CPS1Hero](https://github.com/terracide303/CPS1Hero).** It is GPL-3.0. The converter for your game files is ready too: see [Convert your games](#convert-your-games).

## Convert your games

The core does not play MAME zip files directly. Your own MAME CPS1 zips have to be turned into `.cps1` files first. There are two tools for that, both in this repository, both private to your computer (nothing is uploaded):

- **In the browser (easiest):** open **[https://terracide303.github.io/CPS1Hero-Release/convert/](https://terracide303.github.io/CPS1Hero-Release/convert/)**, drop your zip files or a whole folder on it, and press download. It all happens in your browser; nothing is uploaded. (The same page is `docs/convert/index.html` in this repository; it also works from a file.) Step by step: [CONVERT.md](docs/CONVERT.md).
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
| `docs/convert/` | The converter as a web page, online at [https://terracide303.github.io/CPS1Hero-Release/convert/](https://terracide303.github.io/CPS1Hero-Release/convert/): runs in your browser, nothing is uploaded |
| `data/games.json` | The game list both converters use: which file of a MAME zip goes where. No game data in it |
| `CPS1Hero_beta6.bit` | The core (FPGA bitstream). It is on the [Releases page](https://github.com/terracide303/CPS1Hero-Release/releases/tag/v0.1.0-beta6), not in the repository. SHA-256 `9f7c3fb974b9abd0aa14064c3aab30921d8ab2f1e6b958249a3fffd31b545a0b` |

## Install

The full steps are in [INSTALL.md](docs/INSTALL.md). In short:

1. Put the core on the board once: `openFPGALoader -b icepi-zero --write-flash <bitstream>.bit` (writes to the flash, so it stays after you unplug).
2. Convert your zips (above) and copy the `.cps1` files to the SD card, for example into a folder `/games`.
3. Power on: you see colour bars. Press **Select and Start together** on the pad, choose **Game (.cps1)**, pick a file. The game loads and starts.

**Loading is fast, if the file lies in one piece on the card:** the FPGA reads the SD card itself. A game of 5.6 MB loads in about 2.5 seconds (the picture is there after 4 to 5 seconds); Final Fight about 1 to 2 seconds. Confirmed on my board (beta6). For this, each `.cps1` file must be **contiguous** on the SD card: copy the big files first onto a freshly formatted card (the script `tools/check_contiguous.py` in the [core repository](https://github.com/terracide303/CPS1Hero) checks a card). A file in pieces still loads, but slower. See [FAQ.md](docs/FAQ.md).

## Play

- **Select + Start** opens the menu (keyboard: **F12**; the USER button on the board does it too). Details: [MENU.md](docs/MENU.md)
- **Select** = insert coin, **Start** = start. Free play is on by default, so you do not need a coin
- The whole button list, keyboard and second player: [CONTROLS.md](docs/CONTROLS.md)

## Status

Honest list. This is a beta.

**Seen working on my board:** Final Fight, Mercs and Strider: picture, sound, gamepad, picking a second game without switching off, a stable HDMI start-up. The **mixer** (Main, FM music and OKI voice levels) works well. **Scanlines: CRT** are visible in the picture, and **Aspect 4:3** can be selected while the game keeps a normal picture (the 4:3 crash of earlier betas does not show up in beta6). The menu opens with Select+Start (with Save settings and Reset in the root), the keyboard works in the menu, and you can pick games in it. **The fast SD loader (beta6, direct mode)**: a 5.6 MB game loads in about 2.5 s, and the menu is there directly after power-up. **Save settings** writes `cps1.ini` with the game line `drive0=/sd/game.cps1` (the path of the file you picked) and the game loads from it at the next power-up.

**Built, but I have not tried it myself on a board yet:**
- Almost every other game: they convert, and they use the same core, so they are expected to run. See [GAMES.md](docs/GAMES.md) for the list with status
- Scanlines **saving** with Save settings (the CRT scanlines themselves are visible in the picture and in the photos), swap pads and turbo, Autoload, the second player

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

---

## AI disclosure

**These are ports. I did not invent any of this.** The CPS1 game logic is [Jotego's jtcps1](https://github.com/jotego/jtcores); the 68000 is [Jorge Cwik's fx68k](https://github.com/ijor/fx68k); the framework, menu and firmware belong to [MiSTle-Dev](https://github.com/MiSTle-Dev) and the people behind FPGA-Companion; the games are Capcom's. **I stand on the shoulders of giants, and all the credit goes to them** (see [CREDITS.md](CREDITS.md)). My part is to bring their work to one more platform, the Icepi Zero 45F.

**I use Claude, Anthropic's AI (through Claude Code), wherever I can** to get more cores onto this platform. Claude wrote most of the code, the converter, the tests and these pages: by my honest estimate roughly 80% of the work. I decide what gets built, I run every build on real hardware, I test as well as I can, and I correct what is wrong.

**I do this as well and as honestly as I can.** I test everything I am able to test, and the [Status](#status) section says plainly what I have confirmed on my board and what I have not. AI-written code can contain mistakes that I did not catch, so please tell me when something is wrong.

**I want to be fully transparent.** The commits show how much Claude did: every commit Claude worked on carries a `Co-Authored-By: Claude` line, so `git log` is the honest record. Full text: [AI-DISCLOSURE.md](AI-DISCLOSURE.md).
