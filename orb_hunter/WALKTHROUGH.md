# Orb Hunter: walkthrough

Replay it: `python -m amiga_devbench walkthrough orb_hunter` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Cavern exploration: rooms, power-ups and bosses.

## Controls

| |
|---|
| Cursor keys / WASD or joystick: move |
| Up: jump / aim up, down or Z: roll form |
| Space, left Shift, left Alt or fire: shoot |
| Return or fire: start; Esc: quit |

## How it plays

Cavern exploration: rooms, power-ups and bosses. Plays Rock Blaster's MOD when it is beside the program.

![Orb Hunter](docs/screen.png)

## Tips

- The script starts the game with the `return` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Walk right into the first room
4. Jump and shoot
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
