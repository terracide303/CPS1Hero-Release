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

![Photo of a monitor: the CPS1 main menu with Game (.cps1), Screen, Mixer and Setup, over a running CPS1 game](../images/menu-main.jpg)

*The main menu (Select + Start). Save settings and Reset are below Setup; the menu scrolls to them. Photo of my monitor, a CPS1 game running behind the menu.*

![Photo of a monitor: the Screen page with Scanlines: CRT, Aspect: 4:3, Flip screen: Off](../images/menu-screen.jpg)

*The Screen page: Scanlines CRT (the dark picture lines are visible in the photo), Aspect 4:3 selected, Flip screen Off. The game picture is normal.*

![Photo of a monitor: the Setup page with Controller, Game options, Game (slow) and Autoload: Off](../images/menu-setup.jpg)

*The Setup page: Controller, Game options, Game (slow) (the old slow loader, only for emergencies), Autoload: Off.*

## Game (.cps1)

The file browser. Pick a `.cps1` file and the core loads it and starts it. You can pick another one at any moment; the core restarts. Loading is fast when the file is contiguous on the card (about 2.5 s for 5.6 MB, [FAQ](FAQ.md#why-does-loading-take-so-long)). At power-up the board always shows colour bars until you pick a game, unless **Autoload** is on.

## Screen

| Option | Values | What it does |
|---|---|---|
| **Scanlines** | Off / CRT | *CRT* is the CRT-Lite effect from [PCEHero](https://github.com/terracide303/PCEHero-Release): dark lines between the picture lines, like the beam of a tube. The picture does not move when you switch it |
| **Aspect** | Fill / 4:3 | *Fill* stretches the 384-pixel game picture over the full widescreen picture. *4:3* keeps the original proportions: black bars left and right, drawn by the FPGA (many monitors ignore the aspect flag of HDMI) |
| **Flip screen** | Off / On | Turns the picture upside down (the game's own DIP switch), for games that have it |

## Mixer

Three volumes, 0 to 32. **16 is normal.** (Confirmed on my board: the Main, FM and OKI levels work well.)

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

Writes all your settings and the last game to `cps1.ini` on the SD card. The game is written as `drive0=/sd/game.cps1` (the path of the file you picked; `image1=` is the old slow route and is not written any more). They stay for every game after that.

## Reset

Restarts the game.

*Status, confirmed on my board: the menu opens (pad and keyboard), Game (.cps1) picks and loads games, Save settings and Reset in the root work, and a saved game loads at the next power-up. Scanlines are visible in the picture, but I have not separately confirmed that they are saved. The Mixer (Main, FM, OKI levels) works well, and the Screen page shows Scanlines CRT and Aspect 4:3 selected with a normal game picture (photos above). Autoload, Controller (swap pads, turbo), the second player and the saving of scanlines are built and simulated; I have not confirmed them on a board.*
