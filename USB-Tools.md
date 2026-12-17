# USB tools

While t-NES runs (game list or game), `scripts/nes_upload.py` talks to it over the USB cable. It needs pyserial,
e.g. PlatformIO's Python: `~/.platformio/penv/bin/python`. The port is found automatically (`-p` to choose).

```bash
python scripts/nes_upload.py put "Super Mario Bros. 3 (USA).nes" other.nes   # copy into /nes/
python scripts/nes_upload.py ls                                              # list /nes/
python scripts/nes_upload.py rm other.nes                                    # delete
python scripts/nes_upload.py shot screen.png                                 # screenshot (PNG, 320x240)
```

Uploads are checked with a CRC32 and written via a temporary file, so a broken transfer never leaves half a game.
The game list updates by itself after an upload. A screenshot takes about 3 s and shows what the display shows:
the game picture or the menu.
