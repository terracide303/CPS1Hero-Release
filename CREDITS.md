# Credits

CPS1Hero is built on the work of many people. Thank you all. These are ports: the credit belongs to them. I use Claude (an AI) to do the porting work, see [AI-DISCLOSURE.md](AI-DISCLOSURE.md).

## The CPS1 core

- **Jose Tejada Gomez (Jotego)**: [jtcores](https://github.com/jotego/jtcores): the **jtcps1** core (the CPS1 board in an FPGA), **jtframe** (the framework around it), **jt51** (the YM2151 FM chip), **jt6295** (the OKI MSM6295 sampler) and jteeprom. GPL-3.0-or-later. This whole project is his core on another board. Support his work: [patreon.com/jotego](https://patreon.com/jotego).
- **Andrea Bogazzi**: contributor to jtcps1.
- **Jorge Cwik (ijor)**: [fx68k](https://github.com/ijor/fx68k), the cycle-accurate Motorola 68000 that runs the game code. GPL-3.0.
- **Daniel Wallner** and contributors: the T80 Z80 core, as used in jtframe.
- **The jtbin `.mra` files** ([jotego/jtbin](https://github.com/jotego/jtbin)): they say which ROM file of a MAME zip goes where. The converter's game list (`data/games.json`) is made from them; it holds file names, checksums and layout rules, no game data.
- **The MAME team**: the names, file names and checksums of the CPS1 sets.

## Borrowed parts

- **FPGA-Companion** (the RP2350 firmware for the menu, SD card and USB gamepads): Till Harbaum and [MiSTle-Dev](https://github.com/MiSTle-Dev), [FPGA-Companion](https://github.com/MiSTle-Dev/FPGA-Companion), Apache 2.0.
- **The FPGA side of the menu, SD card and USB link** (`mcu_spi`, `sd_card`, `sd_rw`, `sdcmd_ctrl`, `osd_u8g2`, `rom_loader_sd`): from MiSTle-Dev / FPGA-Companion and [NanoMig](https://github.com/MiSTle-Dev/NanoMig) / [MiSTeryNano](https://github.com/MiSTle-Dev/MiSTeryNano) (GPL-3.0), by way of my own Neo Geo ECP5 port.
- **HDMI video and sound**: Sameer Puri, [hdl-util/hdmi](https://github.com/hdl-util/hdmi). MIT / Apache 2.0.
- **fflate** (reads the zip files in the web converter): Arjun Barrett, [101arrowz/fflate](https://github.com/101arrowz/fflate), version 0.8.2, MIT. Included in `docs/convert/vendor/` with its licence.

## Reference only

- **TANGFPGA** by retrodojo-co, a CPS1 port for the Tang Nano 20K (GPL-3.0-or-later): read for comparison, ideas only; no code from it is in the Icepi core.

## Scanlines

The CRT-Lite scanline effect is my own (PCEHero / CRTLiteTN), modelled on how a CRT beam spreads.

## Hardware

- The **[Icepi Zero](https://github.com/cheyao/icepi-zero)** FPGA board (cheyao and the Icepi Zero community).
- The **[MiSTle carrier](https://github.com/MiSTle-Dev/Boards/tree/main/icepi_carrier)** board by [MiSTle-Dev](https://github.com/MiSTle-Dev).

## Licences

This repository is **GPL-3.0** ([LICENSE](LICENSE)). The licence texts are in the `licenses` folder: GPL-3.0 and MIT (fflate).

CPS1 and the game titles belong to Capcom. This project has nothing to do with Capcom and contains none of their game data.

The source of the core (FPGA code, build scripts, developer notes, its own CREDITS and NOTICE with the full licence table) is in [terracide303/CPS1Hero](https://github.com/terracide303/CPS1Hero) (private until reviewed).
