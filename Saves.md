# Saves and save states

All files live next to the game in `/nes/`.

| File | What |
|---|---|
| `<game>.sav` | battery save of the cartridge (e.g. Zelda) |
| `<game>.sav.bak` | the battery save from before the last *Spielstand laden* |
| `<game>.ss0` … `.ss3` | save states 1–4 |

## Battery saves

Games with a battery save their progress the same way as on the console. t-NES writes the `.sav` about 3 s after
the game changed it, and also when the menu opens, before sleep, power off and going back to T-Boot. A battery
save is loaded automatically when the game starts.

## Save states

*Spielstand speichern* stores the whole console state in one of 4 slots per game; *Spielstand laden* returns to it.
The slots show date and time, e.g. `Platz 2 – 17.12. 18:40`. A used slot is overwritten without asking.

Loading a state also restores the battery save from that moment. So that no progress is lost, t-NES first copies
the current `.sav` to `.sav.bak`. To go back, rename `.sav.bak` to `.sav` (card reader).

## Safe against power loss

Files are written as `<file>.tmp`, synced, and only then put in place. If the power fails in between, the next
start finishes or drops the `.tmp`; the old file stays whole.

## The time

Under T-Boot the clock set by T-Boot is used. If it is not set and T-Boot's WiFi is on, t-NES fetches the time
over WiFi (NTP) for up to 10 s after start, in the background; starting a game ends this and switches WiFi off.
Without a time the slots show *belegt* instead of a date.
