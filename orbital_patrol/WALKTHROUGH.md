# Orbital Patrol: walkthrough

Replay it: `python -m amiga_devbench walkthrough orbital_patrol` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Side-scrolling planet defence: protect the humans from abductors.

## Controls

| |
|---|
| Cursor keys, WASD or joystick: fly |
| Space, Alt, left Shift or fire: shoot |
| Z: smart bomb, H or X: hyperspace |
| Return, Space or fire: start; Esc: quit |
| High-score entry: cursor keys / joystick pick letters, fire: confirm |

## How it plays

Side-scrolling planet defence: protect the humans from abductors. ProTracker music on Paula.

![Orbital Patrol](docs/screen.png)

## Tips

- The script starts the game with the `return` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Fly right along the planet
4. Shoot an abductor
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
