# Canyon Rescue: walkthrough

Replay it: `python -m amiga_devbench walkthrough canyon_rescue` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Fly over fractal terrain and rescue downed pilots.

## Controls

| |
|---|
| A/D or cursor left/right: turn, W/up: thrust, S/down: brake |
| Q / Z: pitch, Space: fire / start, L: land |
| Return: restart after a mission, Esc: quit |

## How it plays

Fly over fractal terrain and rescue downed pilots. 256-colour AGA screen, generated metal soundtrack. Keyboard only. Goes into an attract demo after ~5 s idle on the title; any key returns.

![Canyon Rescue](screenshots/canyon_rescue_os4.png) (this committed screenshot is of the OS4 build; `--record` makes a 68k one)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.
- Keyboard only. Goes into an attract demo after ~5 s idle on the title; any key returns.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Thrust and turn over the canyon
4. Fire, then pitch down to look for pilots
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
