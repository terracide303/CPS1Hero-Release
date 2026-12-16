# Troubleshooting

## Black picture or flicker

**Power first.** If the picture is black, flashes on and off, or the monitor says "no signal" (or its LED turns red), the board is most likely getting too little power from a USB port.

- Plug a **power supply into the carrier board**, not only the USB cable of your computer.
- You can leave the USB cable in for flashing, but add the carrier supply.
- This was the cause of exactly this problem on my board: with the supply on the carrier the picture was stable.

## The picture is there but my monitor does not like it

The core sends **768x448 inside a 864x524 frame at about 59.6 Hz** (a line frequency of about 31 kHz, a pixel clock of 27 MHz). That is an unusual timing. It works on my monitor; **not every monitor or TV has to accept it**. If yours shows "out of range" or nothing, try another screen and tell me which one did not work.

## Colour bars, nothing else

That is normal at power-up: **no game starts by itself.** Open the menu (Select + Start, or F12, or the USER button) and choose *Game (.cps1)*. Or turn on *Setup → Autoload* and *Save settings* (Autoload itself is not confirmed on a board yet).

## The menu does not open

- Press **Select and Start at the same time** on the pad. Pads differ in which buttons they call Select and Start; try the keyboard (**F12**) or the **USER** button on the board.
- A pad that stopped working after the first use of the menu was a bug of earlier beta versions, fixed since.

## I picked a game and nothing happens for a long time

A game should load in a few seconds (about 2.5 s for 5.6 MB; the picture after 4 to 5 s). If it takes a minute or more:

- **`cps1.ini` has an old `image1=/sd/game.cps1` line.** That is the old slow route (65 to 70 s at power-up, and the menu is blocked until it is done). Delete the line, or pick the game with **Game (.cps1)** and press **Save settings**: that writes `drive0=/sd/game.cps1`.
- **The `.cps1` file is not contiguous** on the card (it was copied in pieces, or the card is full of old files). It still loads, but slower. Copy the big files first onto a freshly formatted card; `tools/check_contiguous.py` in the core repository checks it ([FAQ](FAQ.md#why-does-loading-take-so-long)).

During the load the screen stays black or on colour bars; then the game's self-test appears, then the game.

## My game is not in the file list

- The file must end in `.cps1`. A zip does not work: convert it first ([CONVERT.md](CONVERT.md)).
- The SD card must be **FAT32**.
- The menu shows all folders; look in the folder where you put it.

## The game starts but looks scrambled, or does not start

- Convert it again with the current converter. Earlier converters made wrong files for some games (Ghouls'n Ghosts and the other games with padding).
- Check the game is in [GAMES.md](GAMES.md). QSound games and CPS2 games do not run.
- A game other than Final Fight, Mercs and Strider may be one that nobody has tried on a board yet. Tell me the set name and what you see.

## No sound

- The sound is on HDMI: the monitor or TV must play HDMI sound, and its volume must be up.
- Menu → Mixer: all three volumes should be at 16 (normal) or higher.
- Crackling or clicks: tell me the game and what you hear.

## Settings are not remembered

Choose **Save settings** in the main menu. It writes `cps1.ini` on the SD card. If the card is write-protected or not FAT32, nothing can be saved.

## The converter says...

See the table in [CONVERT.md](CONVERT.md#what-the-messages-mean). Short version: **Files missing** → add the parent zip; **Other MAME version** → get the MAME 0.282 set; **CRC error / Not a readable zip** → download the file again; **QSound / Unknown set** → this game cannot run on the core.

## Flashing does not work

- Check the cable and use the USB-C port next to the HDMI socket. Scanning for the board can be unreliable; just try the command again.
- Use `--write-flash` if you want the core to stay after unplugging.
