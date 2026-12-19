# Lunar Rider: walkthrough

Replay it: `python -m amiga_devbench walkthrough lunar_rider` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Moon buggy ride: jump craters, shoot rocks, reach each zone.

## Controls

| |
|---|
| Cursor left / right (or D), joystick left/right: slow down / speed up |
| Cursor up, W, Space or joystick up: jump |
| A or fire: shoot (fire or jump starts) |
| Esc: quit |

## How it plays

Moon buggy ride: jump craters, shoot rocks, reach each zone.

![Lunar Rider](docs/screen.png)

## Tips

- The script starts the game with the `up` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Speed up along the moon
4. Jump a crater and shoot a rock
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
