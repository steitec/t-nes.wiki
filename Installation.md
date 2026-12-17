# Installation

## With T-Boot (recommended)

1. Install [T-Boot](https://github.com/steitec/t-boot) from the browser: **[T-Boot web flasher](https://steitec.github.io/t-boot/)**
   (Chrome/Edge, T-Deck connected over USB).
2. Download `t-nes-vX.Y.Z-app.bin` from the [latest release](https://github.com/steitec/t-nes/releases/latest).
3. Copy it to the SD card, start T-Boot and install it: **SD** → choose the file → choose a slot.
4. Put your games into `/nes/` on the SD card (see [[Games]]) and start t-NES from T-Boot.

Settings of t-NES live in the slot's own storage: T-Boot's *clear data* for the slot resets them.

## Write a slot over USB

```bash
esptool.py --chip esp32s3 write_flash 0x6A0000 t-nes-v0.1.0-app.bin   # slot 2 (slot 1: 0x1A0000)
```

After writing, the T-Deck restarts into T-Boot; start the slot there.

## Standalone (without T-Boot)

`pio run -e tdeck -t upload` from the source writes bootloader, partition table and app. **This replaces T-Boot
and all its slots.** Standalone mode is untested on hardware so far.

## Build from source

```bash
git clone https://github.com/steitec/t-nes.git && cd t-nes
pio run -e tdeck        # .pio/build/tdeck/firmware.bin
pio test -e native      # host tests
scripts/flash-slot.sh 2 # build and write slot 2 over USB
```

Needs [PlatformIO](https://platformio.org/); the `tdeck` environment fetches pioarduino (Arduino core 3.3 / ESP-IDF 5.5).
