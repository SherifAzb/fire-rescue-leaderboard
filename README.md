# fire-rescue-leaderboard

Score storage for the Fire Rescue Robot game.

The game is at https://sherifazb.github.io/fire-rescue-robot/ and its code is in [SherifAzb/fire-rescue-robot](https://github.com/SherifAzb/fire-rescue-robot), an AI course project where an agent searches the map with BFS, DFS or Greedy Best-First. This repository holds only the leaderboard data that the game reads and writes: one file, `scores.json`.

## What the file holds

`scores.json` has a single array named `scores`. One finished game adds one entry:

| Field | Meaning |
| --- | --- |
| `name` | player name, up to 16 characters |
| `points` | score for that game |
| `saved` | people rescued |
| `total` | people on the map |
| `turns` | turns used |
| `level` | map difficulty |
| `mode` | Manual or Agent |
| `algo` | search algorithm used in agent mode |
| `ts` | Unix timestamp in seconds |

Both writers keep the file at 300 rows at most.

## How the game connects to it

- **Reading.** The game page loads the raw file from `https://raw.githubusercontent.com/SherifAzb/fire-rescue-leaderboard/main/scores.json` and builds the leaderboard from it.
- **Writing.** The browser game posts a finished result to a Google Apps Script endpoint (`apps-script/Code.gs` in the game repository). That script appends the entry through the GitHub contents API, so the token stays in the script's properties and never in the page. The Streamlit version of the game writes with `leaderboard.py`, which uses the same API and needs a `GITHUB_TOKEN` with write access to this repository.

## Contents

- `scores.json`: the stored scores.

There is nothing to build or run here, and GitHub Pages is not enabled for this repository.
