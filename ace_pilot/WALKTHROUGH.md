# Ace Pilot: walkthrough

Replay it: `python -m amiga_devbench walkthrough ace_pilot` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

3D wireframe biplane dogfights to the Blue Danube.

## Controls

| |
|---|
| Cursor keys / WASD or joystick: fly, Space, left Alt or fire: shoot |
| Q / E: throttle up / down |
| Title: F1 one player, F2 two players, P display mode, fire / Space start |
| Esc: back to the title, Esc on the title: quit |

## How it plays

3D wireframe biplane dogfights to the Blue Danube. Split-screen two players.

![Ace Pilot](docs/screen.png)

## Tips

- The script starts the game with the `f1` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Start a one-player dogfight
4. Climb and open fire
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
