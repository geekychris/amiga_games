# StakAttack: walkthrough

Replay it: `python -m amiga_devbench walkthrough stakattack` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Falling-block puzzle in a 12-wide well, with original MOD music.

## Controls

| |
|---|
| Cursor keys / WASD: move, up / W: rotate, down / S: soft drop |
| Space: hard drop (start on the title) |
| Return, Alt or P: start / pause; Esc: quit |
| Joystick: move and rotate, fire: start |

## How it plays

Falling-block puzzle in a 12-wide well, with original MOD music.

![StakAttack](docs/screen.png)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Move and rotate the falling piece
4. Drop it
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
