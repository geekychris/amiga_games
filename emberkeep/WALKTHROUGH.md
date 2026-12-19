# Emberkeep: walkthrough

Replay it: `python -m amiga_devbench walkthrough emberkeep` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Top-down cavern explorer by lantern light: collect the runes, keep the lamp fuelled with oil, reach the exit portal.

## Controls

| |
|---|
| Cursor keys / WASD: walk |
| Space: start / back to the title, Esc: quit |

## How it plays

Top-down cavern explorer by lantern light: collect the runes, keep the lamp fuelled with oil, reach the exit portal. 256-colour AGA. Keyboard only; silent (the audio functions are stubs).

![Emberkeep](screenshots/emberkeep_68k.png)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.
- Keyboard only; silent (the audio functions are stubs).

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Walk by lantern light
4. Head for the next rune
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
