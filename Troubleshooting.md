# Troubleshooting

**"No games found in /nes/."**
The folder must be `/nes/` (lower case) on a FAT32 card, the files must end in `.nes` (unpacked, not `.zip`).
Without a card reader: [[USB tools|USB-Tools]].

**"No SD card found (insert it and restart)."**
Insert the card and restart t-NES: the card is only checked at start.

**A notice about the keyboard firmware appears**
The keyboard controller does not run the T-Keyboard firmware. See [[Keyboard firmware|Keyboard-firmware]].

**"Cannot load the game (file or mapper)"**
The file is damaged or uses a mapper nofrendo does not support (see [[Games]]).

**A game shows wrong graphics or hangs**
Not every game runs with nofrendo. Try another version (USA) of the game.

**Wrong colours, pixel errors or shifted lines in games, but the menus look fine**
Set *Settings → Display* to *safe*: not every display manages the *fast* setting (see [[Usage]]).

**The picture is not smooth**
Set *Settings → Display* to *fast* for 60 frames per second.

**The game runs too fast**
It is probably a PAL version; t-NES runs every game at NTSC speed.

**No sound**
Check *Volume* in the menu (0 is silent).

**Save slots show "used" instead of a date**
t-NES had no time: start it from T-Boot after T-Boot was online, or switch WiFi on in T-Boot.

**The screen stays black**
That is sleep or *Power off*: click the trackball.

**The upload script says "no answer from t-NES"**
t-NES must be running (not T-Boot or another slot). Close other programs that use the serial port.
