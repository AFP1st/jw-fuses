# JW Fuses

Five free Fusion Fuses for DaVinci Resolve — built by John W. on the [Duofun](https://www.youtube.com/@Duofun-x7q) YouTube channel.

Each fuse is a single `.fuse` file. No installers, no account, no watermarks.

## The Fuses

| Fuse | What it does | Manual |
|---|---|---|
| **JW Smoke Effect** | Cinematic smoke with 6 effect modes, all in one node | [PDF](smoke/JW%20Smoke%20fuse%20user%20manual.pdf) |
| **JW Burnaway** | Burning text / burn-away effects with drifting plume, glow and embers | [PDF](burnaway/JW%20Burnaway%20fuse%20user%20manual.pdf) |
| **JW Glitch** | Glitch, RGB split, scanlines and old-TV effects, fully time-deterministic | [PDF](glitch/JW%20Glitch%20fuse%20user%20manual.pdf) |
| **JW Pencil Sketch** | Turns any photo or clip into an animated pencil sketch on paper | [PDF](pencil-sketch/JW%20Pencil%20Sketch%20fuse%20user%20manual.pdf) |
| **JW Puzzle** | Jigsaw-puzzle reveal with interlocking pieces, 3D tilt and drop shadow | [PDF](puzzle/JW%20Puzzle%20fuse%20user%20manual.pdf) |

## Install

1. Download the `.fuse` file for the effect you want (or grab the whole folder).
2. Copy it into your Fuses folder:
   - **Windows:** `C:\Users\<you>\AppData\Roaming\Blackmagic Design\DaVinci Resolve\Fusion\Fuses\`
   - **macOS:** `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Fuses/`
3. Restart DaVinci Resolve.
4. In Fusion, right-click in the node graph → **Fuses** → the fuse appears under its category.

(If you prefer not to copy files, you can also drag the `.fuse` file straight into a Fusion composition — it becomes a node.)

## Video walkthroughs

Each fuse has a free, full demonstration video on the [Duofun YouTube channel](https://www.youtube.com/@Duofun-x7q).

## Compatibility & testing

- Tested on **DaVinci Resolve Studio 21.2.2 on Windows** with an AMD graphics card.
- **Not yet tested on macOS or Linux** — the code is platform-neutral (standard DCTL/Lua), so it's expected to work, but reports are very welcome.
- The free (non-Studio) version of Resolve is untested.
- Built for 1080p HD timelines and runs comfortably at that resolution.

## Feedback

Found a bug, have an idea for a new fuse, or got it running on a Mac? Please:
- open an **Issue** in this repo, or
- leave a comment on the [Duofun YouTube channel](https://www.youtube.com/@Duofun-x7q).

## Notes

- Fuses are free to use, including in commercial work.
- The Pencil Sketch fuse's Magic Mask input requires Resolve Studio (Magic Mask is a Studio feature).
- Every fuse is deterministic: the same settings always produce the same result, frame for frame.
