# FAQ

## What is this?
CPS1 is the arcade board Capcom used from 1988 for Final Fight, Street Fighter II, Ghouls'n Ghosts and many more. CPS1Hero plays those games on an **Icepi Zero 45F** (an FPGA board), using [Jotego's jtcps1](https://github.com/jotego/jtcores) core.

## Do you give me the games?
No, and nobody here can. You need your own game files: MAME zips of CPS1 games you own. The converter turns them into `.cps1` files.

## Is my data safe? Is anything uploaded?
The converter (web page and command line) runs on your computer. The web page has no server part: your zips are read from your disk by the browser, and the result is made in the browser. Once the page has loaded you can switch your network off and it still works.

## Which games work?
159 CPS1 games are in the list: [GAMES.md](GAMES.md). I have seen **Final Fight, Mercs and Strider** run on the board. The others use the same core and are expected to run; they are marked *untested*.

## Which games do not work?
- **QSound (CPS1.5):** Cadillacs and Dinosaurs, The Punisher, Warriors of Fate, Saturday Night Slam Masters, Muscle Bomber ... The core has no QSound yet.
- **CPS2** games.
- Bootlegs and hacks the jtcps1 authors do not list.

## Which MAME version do I need?
The list uses the names and file contents of **MAME 0.282**. Older zips often work: the converter recognises a game by the files inside, not by the zip's name (an old `captcomm.zip` is found as the game it is called today). If the files themselves differ (another dump), the converter says so.

## Why do clone sets need the parent zip?
MAME stores the files that two versions share only once, in the parent zip. `sf2ce.zip` has only the differences with `sf2.zip`. Put both in the same folder or drop both together.

## Why does loading take so long?
Today the game goes from the SD card through the RP2350 microcontroller into the FPGA in small pieces: about 80 KB per second. **A 4.5 MB game takes about a minute; Final Fight (3.5 MB) about 45 seconds.** The screen stays black or on colour bars meanwhile. That is slow and I know it.

A faster way (the FPGA reading the SD card itself, one to three seconds in simulation) is built, but I have **not tested it on a board yet**. When it works it will need no changes on your side, except that the `.cps1` files should lie in one piece on the card (copy them one by one onto a freshly formatted card).

## Do I need a coin?
No. **Free play is on by default.** You can switch it off in the menu (Setup → Game options) and use Select as the coin button.

## Can I use a keyboard?
Yes: [CONTROLS.md](CONTROLS.md). A gamepad is nicer, and the menu is easiest with a pad (Select + Start).

## Can two people play?
Player 2 is a second USB pad or the second keyboard block. I have not tested a second player on the board yet.

## Why is there no sound on my monitor?
The sound goes over HDMI. The monitor or TV must play HDMI sound (a monitor without speakers needs headphones or speakers on its own audio jack). The mixer in the menu sets the volumes.

## Is it exactly like the arcade?
It is Jotego's jtcps1, which is made to be very close to the arcade board. I have not compared timing or sound myself.

## Can I rotate vertical games?
Not yet: they are shown sideways.

## The picture is black or flickers
Power: [TROUBLESHOOTING.md](TROUBLESHOOTING.md#black-picture-or-flicker).

## Where does the code come from, and can I get the source?
The game logic is Jotego's (GPL-3.0). The bitstream and the FPGA source are not published yet. The core is GPL-3.0, so the source has to come with the bitstream. The converter, its tests and the docs are in this repository.

## Can I help or report something?
Yes. Tell me the **set name** (for example `sf2ce`), what you did and what you saw. A photo of the screen helps.
