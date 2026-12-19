# Pea Shooter Blast: walkthrough

Replay it: `python -m amiga_devbench walkthrough pea_shooter_blast` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Side-scrolling tank action with ladders, enemies and bosses.

## Controls

| |
|---|
| Cursor left/right, A/D or joystick: move |
| Cursor up, W or joystick up: jump / climb, down or Z: climb down |
| Space, left Shift, left Alt or fire: shoot (and start) |
| Esc: quit |

## How it plays

Side-scrolling tank action with ladders, enemies and bosses. ProTracker music on Paula.

![Pea Shooter Blast](docs/screen.png)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Drive right
4. Jump and shoot
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
