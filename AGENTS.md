# Tetris

Single-file Tetris with full SRS rotation and wall kicks, T-spin detection
(full and mini), 7-bag randomizer, lock delay, DAS/ARR, combo and back-to-back
scoring, procedural Web Audio, and desktop + mobile touch layouts — all in one
self-contained HTML file. Owner: John Nikolaidis.

## Bootstrap

Read the relevant durable-memory files before starting work, and update `STATUS.md`, `MEMORY.md`, or `CHANGELOG.md` when state, traps, or durable decisions change:

- [STATUS.md](STATUS.md) — current state, open items, and next steps
- [MEMORY.md](MEMORY.md) — active traps and gotchas
- [PROJECT.md](PROJECT.md) — product baseline and key decisions
- [CHANGELOG.md](CHANGELOG.md) — verified milestones
- [README.md](README.md) — project overview and setup

## Boundaries

1. **Single-file portability is a product decision**: the whole game lives in
   `index.html` (~2,000 lines inline). Do not split it into modules or add
   external script dependencies.
2. `tetris.html` is the byte-identical shareable copy — after every change,
   re-sync it (`cp index.html tetris.html`) before committing.
3. No email, publication, deployment, or other external effect without John's
   explicit approval for that action.
4. No secrets, credentials, personal data, or bulk contact data in commits,
   logs, fixtures, or model calls.
5. Changes that affect live or user-visible behavior need a representative
   preview John has seen and a recorded activation (rollback point) before
   going live. Agents never self-activate their own proposals.

## Working rules

- Verify before claiming done: relevant tests actually run and passing. Report
  failures plainly. (This repo has **no test suite by design** — see MEMORY.md
  for the hand-verification rule.)
- **Production here is** the shipped `index.html` / `tetris.html` pair. The
  live public copy is deployed from the `jnikolaidis.com` repo's
  `games/tetris.html` — never deploy or "fix" the live site from this repo;
  land changes here first.
- Ask before destructive or irreversible actions (history rewrites, deletions
  of things you didn't create, dropping data).

## Layout

- `index.html` — the entire game (~63 KB, ~2,000 lines inline; Section 1
  holds `calculateScore` / `detectTSpin`)
- `tetris.html` — byte-identical shareable copy (re-sync after every change)
- `README.md` — controls and behavior docs
- Flat repo; no build system, no dependencies, no CI

## Commands

```sh
open index.html    # run — no build, no server needed
cp index.html tetris.html   # after every change: re-sync the shareable copy
```
