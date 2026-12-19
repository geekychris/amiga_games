# Miner Meteor: walkthrough

Replay it: `python -m amiga_devbench walkthrough miner_meteor` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Single-screen platformer: collect the keys, reach the exit before the air runs out.

## Controls

| |
|---|
| Cursor left/right or A/D: walk |
| Space or cursor up: jump (Space: start / return on the title) |
| Joystick fire: jump / start; Esc: quit |

## How it plays

Single-screen platformer: collect the keys, reach the exit before the air runs out. 256-colour AGA. Silent (the audio functions are stubs).

![Miner Meteor](screenshots/miner_meteor_68k.png)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.
- Silent (the audio functions are stubs).

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Walk right along the platform
4. Jump to the next ledge
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
