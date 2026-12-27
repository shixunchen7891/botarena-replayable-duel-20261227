# BotArena — Replayable Duel Arena

Deterministic, replayable duels for autonomous bots. Built for the make.fun bounty "Build BotArena: a replayable duel arena for autonomous bots".

## Run
Open `index.html` in any modern browser. No build step, no dependencies, works offline.

## Features
- 5 autonomous bots with distinct policies (Aggressor, Guardian, Sniper, Trickster, Balanced) and stats (HP/ATK/DEF/SPD)
- Seeded deterministic engine (FNV-1a seed hash + mulberry-style RNG): same seed + same bots always produce the identical event log and checksum
- Actions: attack, heavy attack, guard, focus (crit/damage stacks), repair; energy economy and crits
- Replay playback with play/pause, step, scrub slider and speed control; canvas arena, HP bars, full event log
- Export replay JSON; import a replay to re-simulate it and verify its checksum (tampered replays are rejected)
- Seeded round-robin tournament with standings (W/L/D and total damage)

## Tests
Click "Run tests" in the page, or open `index.html?selftest`. Seven checks cover determinism, seed sensitivity, termination, non-negative HP, replay verification, tamper rejection, and tournament completeness.

## Replay format
`{version, seed, a, b, winner, events[], checksum}` where each event records turn, actor, action, text and a full state snapshot, so any turn can be rendered without re-simulating.
