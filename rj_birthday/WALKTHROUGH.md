# RJ's Birthday Bash: walkthrough

Replay it: `python -m amiga_devbench walkthrough rj_birthday` (needs a DevBench with WinUAE; the button *Watch walkthrough* on the DevBench header does the same). The script is `walkthrough.inputs`.

> **Status:** the script follows the controls documented below and has not yet been recorded against a live WinUAE: run it once with `--record` to replace the screenshots with `screenshots/wt_*.png` and add `expect` lines for what you see.

## Goal

Run RJ Mical's 70th birthday party across six rooms.

## Controls

| |
|---|
| Cursor keys or joystick: move, Space, left Alt or fire: act |
| Title: H help, E guest list, Q quit |
| E in play: guest list (up/down, Return add, Del remove, Esc save) |
| Esc: leave the party (credits, then title) |

## How it plays

Run RJ Mical's 70th birthday party across six rooms. Party and birthday MOD music, synthesised arcade voices.

![RJ's Birthday Bash](docs/screen.png)

## Tips

- The script starts the game with the `space` key; the controls table lists how to quit.
- The replay does not press Esc, so the game is left running for you to continue from the end of the script.

## Walkthrough

The script plays these steps in order (the same captions the DevBench shows):

1. Title screen
2. The game starts
3. Walk into the party
4. Act on what you meet
5. End of the script

> **Status:** this script was written from the documented controls and has not yet been recorded on a live WinUAE. It has no `expect` assertions and uses the committed `docs/screen.png` as its screenshot, so a replay only proves it plays to the end.
