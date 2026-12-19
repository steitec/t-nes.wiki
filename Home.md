# t-NES

t-NES is an **NES emulator for the LilyGO T-Deck** and **T-Deck Plus**, based on the nofrendo core from
[Esp32-S3-nes-emulator-by-DSN](https://github.com/derdacavga/Esp32-S3-nes-emulator-by-DSN) and
[espressif/esp32-nesemu](https://github.com/espressif/esp32-nesemu). It is made for playing NES games on the go:
the built-in keyboard is the gamepad, games are `.nes` files on the SD card, and the sound comes out of the
built-in speaker.

<p>
<img src="images/game.png" alt="Super Mario Bros. 3 on the T-Deck" width="320">
<img src="images/gamelist.png" alt="Game list" width="320">
</p>
<p>
<img src="images/menu.png" alt="Game menu" width="320">
<img src="images/zelda.png" alt="The Legend of Zelda" width="320">
</p>

> **Keyboard firmware required:** the keyboard works as a gamepad only with the
> [T-Keyboard firmware](https://github.com/steitec/t-keyboard) on the keyboard controller. See [[Keyboard firmware|Keyboard-firmware]].

## Features

- **NES picture 1:1** (256×240) in the middle of the 320×240 display, **sound** through the speaker.
- **Up to 60 frames per second** (*Settings → Display: fast*; default: safe, about 30).
- **Keyboard as gamepad:** several keys held at once; keys can be remapped.
- **Games from the SD card:** `.nes` files in `/nes/`, game list sorted by name.
- **Battery saves** (Zelda, …) and **4 save states per game** with date and time.
- **USB tools:** copy games to the SD card and take screenshots without a card reader.
- **Runs under [T-Boot](https://github.com/steitec/t-boot)** or standalone.

## Pages

- [[Installation]] – with T-Boot (recommended), flashing the `.bin`, building from source
- [[Keyboard firmware|Keyboard-firmware]] – why the T-Keyboard firmware is needed and what happens without it
- [[Games]] – the SD card folder, which games work
- [[Usage]] – game list, controls, menu, settings, key mapping
- [[Saves and save states|Saves]] – battery saves, save states, `.sav.bak`, the time
- [[USB tools|USB-Tools]] – upload, list, delete, screenshots
- [[Troubleshooting]] – common problems
- [[Development]] – project layout, tests, changes to the nofrendo core
- [[Changelog]] – all versions and their changes

## License

GPL-3.0; the nofrendo core is LGPL-2.0. No ROMs are included. Source: [github.com/steitec/t-nes](https://github.com/steitec/t-nes).
