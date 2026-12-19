# Bullion Dash: walkthrough

Replay it: `python -m amiga_devbench walkthrough bullion_dash` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Puzzle platformer: collect the gold, dig traps, escape.

## Controls

| |
|---|
| Cursor keys or joystick: run and climb |
| Hold Space / Return / fire + left or right: dig |
| Space, Return or fire: start, E: editor, Esc: quit |
| Editor: cursor/joystick move, fire place, Space next tile, |
| 1-0 pick tile, F1 save, F2 load, F3 test play |

## How it plays

Puzzle platformer: collect the gold, dig traps, escape. With a built-in level editor (E on the title).

![Bullion Dash](docs/screen.png)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Run right and collect gold
4. Climb a ladder
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
