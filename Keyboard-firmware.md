# Keyboard firmware

The T-Deck's keyboard has its own small controller (ESP32-C3). With LilyGO's **stock firmware** it only reports
*which character was typed*, not when a key is pressed and released. A gamepad needs exactly that: running right
while holding jump.

The **[T-Keyboard firmware](https://github.com/steitec/t-keyboard)** adds an event mode: every key reports press
and release, so keys are held as long as you hold them and several keys work at once. t-NES needs it for proper
playing.

## What t-NES does at start

t-NES asks the keyboard controller for its firmware version. If it is not the T-Keyboard firmware, it shows:

> Old or incompatible keyboard firmware found.
> t-NES needs the T-Keyboard firmware: github.com/steitec/t-keyboard

plus what was found:

| Found | What happens |
|---|---|
| *Found: original firmware (raw mode)* (newer LilyGO firmware) | keys are polled; holding works, but less reliably |
| *Found: original firmware (characters only)* | every key counts as held for 50 ms: games are not really playable |
| *Found: no keyboard* | only the trackball works (menus) |

Click or Enter continues to the game list.

## Installing the T-Keyboard firmware

Installing it means opening the T-Deck and flashing the keyboard controller with a USB-TTL adapter. Follow
[Flashing step by step](https://github.com/steitec/t-keyboard/wiki/Flashing-step-by-step) and mind its antenna
warning. Releases: [t-keyboard/releases](https://github.com/steitec/t-keyboard/releases/latest).
