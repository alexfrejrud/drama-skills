# Glampire projects

This tree is Glampire Labs' own micro-drama work, in Alex Frejrud's fork of zenstory-ai/drama-skills (MIT).

Glampire's projects live here, under `projects/`. The upstream suite — `skills/`, `src/`, `tools/`, and the other files that ship with drama-skills — stays as it is, so a later `git pull upstream main` can merge cleanly.

## Layout

- `kaliber/` is one project.
- `wonderlife/` is the umbrella. `season-01/`, `season-02/`, `character-01/`, and `character-02/` are separate sub-projects. See `wonderlife/README.md`.

Kaliber and each Wonderlife sub-project use the same stage skeleton:

| Folder | What it holds |
|---|---|
| `00-brief/` | Brief |
| `01-bible/` | Season bible and episode outlines, from `short-drama-develop` |
| `02-look/` | Look lock |
| `03-scripts/` | Episode scripts, from `short-drama-write` |
| `04-cast/` | Character, wardrobe, location and prop locks |
| `05-storyboards/` | Storyboards |
| `06-shot-lists/` | Shot lists |
| `07-prompts/` | Image and video prompts |
| `08-assets/stills/` | Generated stills |
| `08-assets/clips/` | Generated clips |
| `09-cut/` | Cut |
| `10-report/` | Report |

Empty directories carry a `.gitkeep` so Git keeps them.

## Stage order

Each project README repeats this order. Four approval points gate the work.

1. Brief
2. Season bible and episode outlines. **Approval 1.**
3. Look lock
4. Scripts, after a polish pass. **Approval 2.**
5. Cast lock, with written faces and wardrobe, then portraits. **Approval 3.**
6. Staging, storyboards and shot lists
7. Image and video prompts
8. Cost card. **Approval 4.** No paid generation without it.
9. Generation
10. Cut
11. Report

House format: about 35-second episodes, 9:16 vertical, English, and no voiceover.

## Media

Leave media files over about 50 MB out of Git. `.gitignore` in this directory ignores `*.mp4`, `*.mov`, and `*.wav` under `08-assets/clips/` and `09-cut/`, and it keeps the `.gitkeep` files in those folders. A large still, or any other heavy file those patterns do not name, stays out of Git once it is over about 50 MB.
