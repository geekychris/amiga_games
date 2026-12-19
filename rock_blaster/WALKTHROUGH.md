# Rock Blaster: walkthrough

Replay it: `python -m amiga_devbench walkthrough rock_blaster` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Vector rock shooter: rotate, thrust and blast the drifting rocks.

## Controls

| |
|---|
| Cursor left/right, A/D or Z/C, or joystick: rotate |
| Cursor up, W or joystick up: thrust |
| Space, left Shift, left Alt or fire: shoot (and start) |
| Esc: quit |

## How it plays

Vector rock shooter: rotate, thrust and blast the drifting rocks. Original ProTracker music on Paula.

![Rock Blaster](docs/screen.png)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Rotate to face a rock
4. Thrust and shoot
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
