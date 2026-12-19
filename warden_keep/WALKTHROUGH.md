# Warden Keep: walkthrough

Replay it: `python -m amiga_devbench walkthrough warden_keep` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Isometric room adventure: push the barrels and collect the three jewels.

## Controls

| |
|---|
| Cursor keys, WASD, IJKL or numpad 8/4/6/2: step one tile |
| (held keys auto-repeat) |
| Space, Return or Enter: start / back; Esc: quit |

## How it plays

Isometric room adventure: push the barrels and collect the three jewels. Keyboard only; no sound.

![Warden Keep](docs/screen.png)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.
- Keyboard only; no sound.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Step into the room
4. Push a barrel
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
