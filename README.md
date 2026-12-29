# JW Fuses

Five free Fusion fuses for DaVinci Resolve, built by John W. with help from Claude AI, for the [Duofun](https://www.youtube.com/@Duofun-x7q) YouTube channel.

Each fuse is a single `.fuse` file. No installers, no account, no watermarks.

> **Flashing images:** strong Glitch settings flash quickly, which can affect people with photosensitive epilepsy.

## The Fuses

| Fuse | What it does | Manual |
|---|---|---|
| **JW Smoke Effect** | Cinematic smoke with 6 effect modes, all in one node | [PDF](smoke/JW%20Smoke%20fuse%20user%20manual.pdf) |
| **JW Burnaway** | Burning text / burn-away effects with drifting plume, glow and embers | [PDF](burnaway/JW%20Burnaway%20fuse%20user%20manual.pdf) |
| **JW Glitch** | Glitch, RGB split, scanlines and old-TV effects, fully time-deterministic | [PDF](glitch/JW%20Glitch%20fuse%20user%20manual.pdf) |
| **JW Pencil Sketch** | Turns any photo or clip into an animated pencil sketch on paper | [PDF](pencil-sketch/JW%20Pencil%20Sketch%20fuse%20user%20manual.pdf) |
| **JW Puzzle** | Jigsaw-puzzle reveal with interlocking pieces, 3D tilt and drop shadow | [PDF](puzzle/JW%20Puzzle%20fuse%20user%20manual.pdf) |

## Install

1. Close DaVinci Resolve.
2. Download the `.fuse` file for the effect you want: open its folder above, click the `.fuse` file, then click the download button.
3. Copy it into your Fuses folder:
   - **Windows:** `%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Fuses\`
   - **macOS (not tested):** `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Fuses/`
4. Open Resolve. It only finds new fuses when it starts.
5. On the Fusion page, press **Shift + Space**, type `JW` and pick the fuse.

Keep only one copy of each fuse in that folder. Two copies clash.

## Not sure about it? Check it first

Give the `.fuse` file and its manual to Claude and ask whether anything in it is harmful, and whether it will work on your computer. The playlist below has a short video showing how. It is a helpful guide, not a guarantee.

## Video walkthroughs

Demonstration videos are in the [DaVinci Resolve playlist](https://www.youtube.com/playlist?list=PLAfuAsHObDuQ) on the Duofun channel.

## Compatibility & testing

- Tested on **DaVinci Resolve Studio 21.2.2 on Windows** with an AMD graphics card.
- **Not yet tested on macOS or Linux** — if you try it, please tell us how it went.
- The free (non-Studio) version of Resolve is untested.

## Feedback

Got it running on a Mac, or made something with it? Leave a comment on the [Duofun YouTube channel](https://www.youtube.com/@Duofun-x7q).

The fuses are shared as they are, with no support or updates. You are welcome to change them yourself. We recommend Claude Code: give it the `.fuse` file and describe what you want.

## Notes

- Fuses are free to use, including in commercial work.
- **You may not sell the fuses themselves**, changed or unchanged, on their own or as part of a paid pack.
- The Pencil Sketch fuse's Magic Mask input requires Resolve Studio (Magic Mask is a Studio feature).
- Every fuse is deterministic: the same settings always produce the same result, frame for frame.
