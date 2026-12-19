# Void Trader: walkthrough

Replay it: `python -m amiga_devbench walkthrough void_trader` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Space combat and trading in filled 3D.

## Controls

| |
|---|
| W/S pitch, A/D yaw, Q/E roll, R/F thrust |
| Space: fire / start, Tab: dock (near the station), U: undock |
| Docked: W/S move the menu, B buy, N sell; Esc: quit |

## How it plays

Space combat and trading in filled 3D. Earn 5000 credits to win. 256-colour AGA screen. Keyboard only.

![Void Trader](screenshots/void_trader_os4.png) (this committed screenshot is of the OS4 build; `--record` makes a 68k one)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.
- Keyboard only.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Throttle up and yaw
4. Fire the lasers
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
