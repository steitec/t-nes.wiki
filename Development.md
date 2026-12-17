# Development

```bash
pio run -e tdeck          # firmware
pio test -e native        # host tests of src/logic/
scripts/flash-slot.sh 1   # build and write slot 1 (0x1A0000); 2 = slot 2
python scripts/monitor.py # serial log
```

## Layout

| Path | What |
|---|---|
| `src/App.cpp` | flow: notice → game list → game → menu, sleep, power off |
| `src/ui/` | text screens (40×30, 8×8 font), menus, key mapping |
| `src/emu/` | nofrendo glue (`osd_tdeck.cpp`), frame loop (`NesRunner`), video, saves |
| `src/hw/` | display, keyboard, trackball, sound, SD, storage, clock, USB tools |
| `src/logic/` | hardware-free logic with host tests in `test/` |
| `lib/nofrendo/` | NES core |
| `lib/TBootApi/` | T-Boot slot API |

## How it runs

- **Emulation** on core 1, one frame per step, paced by the I2S sound buffer (32 kHz, 533 samples per frame).
- **Video:** the core renders palette indices into one of two 256×240 buffers; a task on core 0 converts the
  finished one and sends it in 16-line blocks. A frame is skipped while the previous one is still being sent.
- **Keyboard** polled on core 0 every 5 ms (T-Keyboard event mode).
- **Files** are written by a storage task on core 0 (atomic replace).

## Changes to the nofrendo core

See [lib/nofrendo/PATCHES.md](https://github.com/steitec/t-nes/blob/main/lib/nofrendo/PATCHES.md): frame-by-frame
`nes_frame()`, save states to any path, no SRAM file I/O in the core (t-NES does it), and no APU frame IRQ (it made
Super Mario Bros. 3 crash, as nofrendo does not model its acknowledge).
