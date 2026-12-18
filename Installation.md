# Installation

## With T-Boot (recommended)

1. Install [T-Boot](https://github.com/steitec/t-boot) from the browser: **[T-Boot web flasher](https://steitec.github.io/t-boot/)**
   (Chrome, Edge or Firefox 151+, T-Deck connected over USB).
2. Start T-Boot and connect to WiFi.
3. Open the **Catalog**. t-NES is listed under **Tools** as *t-NES (NES Emulator)*. Install it into a free slot.
   Updates appear in the catalog too.
4. Put your games into `/nes/` on the SD card (see [[Games]]) and start t-NES from T-Boot.

Without WiFi: download `t-nes-vX.Y.Z-app.bin` from the [latest release](https://github.com/steitec/t-nes/releases/latest),
copy it to the SD card and install it in T-Boot: **SD** → choose the file → choose a slot.

Settings of t-NES live in the slot's own storage: T-Boot's *clear data* for the slot resets them.

## Write a slot over USB

```bash
esptool.py --chip esp32s3 write_flash 0x6A0000 t-nes-v0.1.0-app.bin   # slot 2 (slot 1: 0x1A0000)
```

After writing, the T-Deck restarts into T-Boot; start the slot there.

## Standalone (without T-Boot)

Installing with T-Boot is recommended. Without it, the **[t-NES web flasher](https://steitec.github.io/t-nes/)**
(Chrome, Edge or Firefox 151+, T-Deck connected over USB) installs t-NES on its own. **This replaces T-Boot and the firmwares in its slots.**
To go back, use the [T-Boot web flasher](https://steitec.github.io/t-boot/).

From the source, `pio run -e tdeck -t upload` writes bootloader, partition table and app. **This replaces T-Boot
and all its slots.**

## Build from source

```bash
git clone https://github.com/steitec/t-nes.git && cd t-nes
pio run -e tdeck        # .pio/build/tdeck/firmware.bin
pio test -e native      # host tests
scripts/flash-slot.sh 2 # build and write slot 2 over USB
```

Needs [PlatformIO](https://platformio.org/); the `tdeck` environment fetches pioarduino (Arduino core 3.3 / ESP-IDF 5.5).
