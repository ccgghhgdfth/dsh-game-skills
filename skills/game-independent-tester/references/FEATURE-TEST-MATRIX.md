# Universal Game Feature Test Matrix

Apply this matrix to **every** game feature. Not a checklist to recite — a generator of concrete checks. Mark `N/A` with reason when a dimension does not apply.

## The six dimensions (mandatory per feature)

| # | Dimension | What to ask | Concrete checks |
|---|---|---|---|
| 1 | **Normal operation** | Does the feature work as a player expects? | Standard input → expected state change; visible feedback; correct HUD/audio update |
| 2 | **Abnormal operation** | What happens with wrong/unexpected input? | Wrong key, input during transition, null/empty, action while paused/over, out-of-order actions |
| 3 | **Boundary condition** | What are the exact edges? | 0 / 1 / max-1 / max / over-max; empty & full collection; first/last index; t=0 and threshold edges; min/max speed |
| 4 | **Repeated operation** | Does repetition break state? | Same action ×N (10, 100); rapid double/triple click; spam while animating; count/memory must stay sane |
| 5 | **Combination** | Does it still work with other features? | feature + pause, + save/load, + item, + time limit, + win/lose, + high score, + another player input |
| 6 | **State consistency** | Is state correct before/after transitions? | enter/leave menu, pause/resume, save/load, win/lose, restart — list exactly what persists and what resets |

## Special mandatory probes

### Save/load (all key fields)
Before save, record every critical field; after load in a **fresh context**, compare each:
`hp/lives`, `score`, `position`, `inventory/items`, `shield/buffs`, `time`, `progress flags`, `speed/level`, `status/mode`.
A matching "Continue" button or a single matching field is **not** a pass.

### Random obstacles (multi-round traversability)
- Generate ≥20 rounds with different seeds / unseeded runs.
- For each round, verify at least one reachable path exists (no full-width wall, no unavoidable spawn-on-player).
- Record the distribution (min/max obstacle count, worst-case gap). A single benign round proves nothing.

### Audio (real output evidence)
- `AudioContext.state === 'running'` after user gesture.
- Actual node creation / `play()` / oscillator start calls observed (counters or audio graph inspection).
- Distinct events (music loop, hit, pickup, UI) produce distinct observable audio events.
- Volume/gain non-zero for the intended channel.
- Headless cannot prove speaker audible output → mark that part UNVERIFIED, never claim "sounds good" from config.

### Performance / long-run
- Run time-based or step-based long session; check entity count, score/time monotonicity, memory proxy (object/array length), speed curve.
- Report sustained behaviour, not a single frame.

## Feature catalogue (generate matrix rows for whatever exists)

menu / start / pause / resume / restart / return-to-menu / quit · movement / collision / attack / item pickup / shield / health / death / win · score / speed curve / level / timer · save / load / continue · random generation / obstacles / spawn safety · UI buttons / HUD / overlays / notifications · audio (music + SFX) · settings / accessibility · platform-specific (touch, save persistence).

## Output format

```markdown
| Feature | Normal | Abnormal | Boundary | Repeated | Combination | State consistency | Evidence |
|---|---|---|---|---|---|---|---|
| movement | PASS | PASS | N/A(reason) | PASS | PASS | PASS | snapshot#1..#5 |
```

Each cell: `PASS` / `FAIL` (link finding) / `UNVERIFIED` (reason) / `N/A` (reason).
Every FAIL must have a finding entry in the main report with repro + evidence.
