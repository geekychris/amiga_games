# Sky Knights: walkthrough

Replay it: `python -m amiga_devbench walkthrough sky_knights` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Aerial jousting on winged mounts, one or two players.

## Controls

| |
|---|
| P1: cursor keys / A,D move, up / W / Space flap |
| P2: joystick in port 2, up or fire flaps |
| F1 or 1: one player, F2 or 2: two players; Esc: quit |

## How it plays

Aerial jousting on winged mounts, one or two players. Strike from above, grab the pods before they hatch.

![Sky Knights](docs/screen.png)

## Tips

- The script starts the game with the `f1` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Flap to gain height
4. Fly right
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
