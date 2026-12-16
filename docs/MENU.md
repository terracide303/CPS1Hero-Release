# The menu

Open it with **Select + Start** on the pad (keyboard **F12**, or the USER button on the board). Move with the d-pad. The main buttons choose and go back. The screen is small, so a long page shows four lines at a time and scrolls.

```
Game (.cps1)
Screen
Mixer
Setup
Save settings
Reset
```

> **[SCREENSHOT PLACEHOLDER — photo of the menu on the monitor goes here: `images/menu.jpg`. Not taken yet.]**

## Game (.cps1)

The file browser. Pick a `.cps1` file and the core loads it and starts it. You can pick another one at any moment; the core restarts. Loading takes time ([FAQ](FAQ.md#why-does-loading-take-so-long)). At power-up the board always shows colour bars until you pick a game, unless **Autoload** is on.

## Screen

| Option | Values | What it does |
|---|---|---|
| **Scanlines** | Off / CRT | *CRT* is the CRT-Lite effect from [PCEHero](https://github.com/terracide303/PCEHero-Release): dark lines between the picture lines, like the beam of a tube. The picture does not move when you switch it |
| **Aspect** | Fill / 4:3 | *Fill* stretches the 384-pixel game picture over the full widescreen picture. *4:3* keeps the original proportions: black bars left and right, drawn by the FPGA (many monitors ignore the aspect flag of HDMI) |
| **Flip screen** | Off / On | Turns the picture upside down (the game's own DIP switch), for games that have it |

## Mixer

Three volumes, 0 to 32. **16 is normal.**

| Option | What it is |
|---|---|
| **Main** | The whole sound |
| **FM music** | The YM2151 music chip |
| **OKI voice** | The OKI MSM6295 voices and sound effects |

## Setup

### Controller

- **Swap pads**: player 1 and 2 change places
- **Turbo**: Off / Fire 1 / Fire 2 / Fire 3
- **Turbo rate**: Slow / Fast

### Game options

These change the game's own DIP switches. They work for every game whose switch list has that option (the converter stores where the switches are in the `.cps1` file).

- **Free play**: On by default, so you never need a coin
- **Difficulty**: Game default / Easiest / Easy / Hard / Hardest. *Game default* leaves the game as it is. Which way is easier is read from the switch labels; check it in a game you know
- **Test mode**: shows the game's own test screen
- **Service**: the cabinet's service button

If a game has no such switch, the option does nothing for that game.

### Autoload

On: the last game you saved starts by itself at power-up. Off (default): colour bars until you pick a game.

## Save settings

Writes all your settings and the last game to `cps1.ini` on the SD card. They stay for every game after that.

## Reset

Restarts the game.

*Status: the menu opens on the board and picks games. Scanlines, Mixer, Controller, Aspect 4:3, Autoload and Save settings are built and simulated; I have not individually confirmed them on a board.*
