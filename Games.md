# Games

Games are iNES files (`.nes`, also `.NES`) in the folder **`/nes/`** on the SD card (FAT32). No ROMs are included:
use dumps of games you own. Zip files are not read; unpack them first.

The game list shows all `.nes` files sorted by name (long names are shortened). Without a card reader, copy games
over USB: [[USB tools|USB-Tools]]. The list updates by itself after an upload.

## Tested

| Game | Mapper | Notes |
|---|---|---|
| Super Mario Bros. 3 | 4 (MMC3) | |
| The Legend of Zelda | 1 (MMC1) | battery save |
| DuckTales | 2 (UxROM) | |
| Donkey Kong Classics | 3 (CNROM) | |
| Tetris (Tengen) | 4 | |

## Supported mappers

0–5, 7–11, 15, 16, 18, 19, 24, 32–34, 40–42, 46, 50, 64–66, 70, 73, 75, 78, 79, 85, 87, 93, 94, 99, 160, 229, 231.
A game with another mapper shows *Cannot load the game (file or mapper)*. Some mappers in nofrendo are incomplete, so a
game can start but show errors.

## Limits

- NTSC timing only: PAL versions run too fast. Prefer (USA) versions.
- No Famicom Disk System (`.fds`).
- The display shows about 30 frames per second by default, 60 with *Settings → Display: fast* (see [[Usage]]); the game
  itself and the sound always run at full speed.
