# Usage

## Game list

After start t-NES shows the game list: **Settings** at the top, then the games.

<img src="images/gamelist.png" alt="Game list" width="320">

| Input | Effect |
|---|---|
| Trackball up/down, or W / S | select |
| Trackball left/right, or A / D | page (long lists) |
| Click or Enter | start the game / open the settings |
| Backspace | back to T-Boot (under T-Boot) |

The battery voltage is shown at the top right.

## Controls in the game

| NES | T-Deck (default) |
|---|---|
| D-pad | W A S D |
| B | K |
| A | L |
| Start | Enter |
| Select | right Shift |
| **Menu** | **trackball click** or **Alt + Backspace** |

Alt + Backspace always opens the menu, whatever the key mapping.

<img src="images/game.png" alt="Super Mario Bros. 3" width="320"> <img src="images/worldmap.png" alt="Super Mario Bros. 3 world map" width="320">

## Game menu

<img src="images/menu.png" alt="Game menu" width="320">

| Item | Effect |
|---|---|
| Continue | back to the game |
| Save state | save the state into one of 4 slots (see [[Saves and save states|Saves]]) |
| Load state | load a save state |
| Volume | 0–10 (left/right) |
| Key mapping | see below |
| Reset | the console's reset button |
| Game list | back to the game list |
| Power off | power off; a trackball click switches on again |
| Back to T-Boot | back to T-Boot (only under T-Boot) |

The game pauses while the menu is open; keys held when it closes stay silent until pressed again.

## Key mapping

*Settings → Key mapping* (or in the game menu): choose a NES button, then press the new key. A click
cancels. A key can only have one function: taking it for another button removes it from the old one (shown as
"-"). *Restore defaults* restores the defaults. The mapping applies to all games.

<img src="images/keys.png" alt="Key mapping" width="320">

## Settings

<img src="images/settings.png" alt="Settings" width="320">

| Setting | |
|---|---|
| Key mapping | see above |
| Volume | 0–10 |
| Display | safe (30 fps, default) or fast (60 fps), see below |
| Sleep after | off/1/5/10 min (standalone only; under T-Boot, T-Boot's setting applies) |
| Keyboard light | off/low/medium/high (standalone only; under T-Boot, T-Boot's setting applies) |

### Display: safe or fast

Game speed and sound are always full speed; the setting only changes how many frames the display shows.

- **safe** (default): about 30 of the 60 frames per second. The display runs within its specification (40 MHz).
- **fast**: all 60 frames per second. The display runs above its specification (80 MHz), which not every T-Deck may
  manage.

If games show wrong colours, pixel errors or shifted lines with *fast*, set it back to *safe*. The menus are always
drawn at the safe speed.

## Sleep

Without input for the sleep time, t-NES writes the battery save, the display and keyboard light go off, and the
game pauses. A trackball click wakes it; the game continues where it stopped.
