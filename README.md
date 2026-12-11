# Gilbert Erik Garcia — Personal Workbench (`gilberterik.github.io`)

Static GitHub Pages workbench (Winter 2026–27 Edition) served directly from the `master` branch with `.nojekyll` enabled—zero build step, zero backend, and safe to leave online long-term.

## Site Map

- `/` (`index.html`) — Winter 2026–27 Workbench landing page with live `pixelfx` hearth canvas and project index.
- `/kitchen/` — *The Winter 2026–27 Coding Kitchen*: Hybrid Stove WIP model and local-first workflow notes.
- `https://gilberterik.github.io/palia-daily-timeline/` — External GitHub Pages project repo (linked directly; do not create a `palia-daily-timeline/` directory here).
- `/tools/cant-stop/` — Browser edition of Sid Sackson's *Can't Stop* (vs. CPU, Solo Challenge, and 2P Pass & Play).
- `/tools/wordle/` — Static Wordle clue solver (`words.json` dictionary + duplicate-letter filtering + daily local session).
- `/tools/pips/` — Backtracking NYT Pips domino puzzle solver with visual region & domino rendering.
- `/board-games/` — Sanitized 221-game collection browser (`collection.csv`) + *Winter Game Night Picker*.
- `/motion-lab/` — 7-framework Motion Graphics & 3D Physics Sketchbook (live Rapier physics, `pixelfx` sprites, Manim, Lemo, Librosa, ShotCraft, Blender MCP).
- `/escape-the-chat-bubble/` — Interactive edition of the *Escape the Chat Bubble* & *Surgical AI* 20-minute micro-courses.
- `/archive/github-universe/` — Preserved snapshot of the GitHub Universe '26 conference profile page.

## Local Preview

```powershell
python -m http.server 8799
```

Then visit `http://localhost:8799/`.
