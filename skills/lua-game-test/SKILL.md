---
name: lua-game-test
description: Test Lua game logic with assertions, boundary cases, save-game consistency, numeric/economy checks, regression suites and test reports. Use whenever the user asks to test, verify or regression-check Lua game code — including TapTap Maker UrhoX Runtime projects (Lua 5.4), standard Lua 5.x modules, inventory/economy formulas, save/load round-trips, or "does this Lua game still work after the change". Distinguishes standard Lua testing from UrhoX-Runtime-specific validation and never claims unverified platform compatibility.
---

# Lua Game Test

Test Lua game logic in two clearly separated modes. The mode determines what can actually be executed and what must be reported as unverified.

## Two modes — decide first

| Mode | When | What can be asserted | What must NOT be claimed |
|---|---|---|---|
| **standard-lua** | Plain Lua 5.x modules with no engine API calls | Pure functions, tables, state transitions, math/economy determinism | Any engine behaviour (scene, input, audio, persistence on a device) |
| **urhox-runtime** | TapTap Maker UrhoX Runtime project (`scripts/main.lua`, UrhoX APIs) | Static structure, syntax via available Maker validation path, logic that can be isolated into pure Lua functions | Runtime behaviour on a device unless actually run on a Maker preview/device |

**Always state the mode at the start of the report.** If the Lua runtime or Maker validation path is unavailable, say `unverified` for the affected checks instead of implying they passed.

### Environment check (do this before testing)

```bash
# Is a Lua interpreter available?
command -v lua lua5.4 lua54 luajit 2>/dev/null || echo "NO_LUA_IN_PATH"

# Is the Maker CLI available?
command -v taptap-maker 2>/dev/null || echo "NO_MAKER_CLI_IN_PATH"
```

On this machine (verified 2026-12-11): **no Lua interpreter in PATH**, **no taptap-maker CLI in PATH**, **Python 3.12 available**. Therefore:
- standard-lua execution tests require a Lua interpreter to be supplied or an equivalent pure-logic reimplementation to be reviewed explicitly; never fabricate pass results.
- UrhoX-specific checks are limited to static/structural review plus any validation the MCP/CLI actually exposes; report the exact command that was run.

If a Lua interpreter is unavailable but the logic is pure, you may port the function under test to Python **only for cross-checking the algorithm**, and label the result `equivalent-algorithm cross-check, not Lua execution`.

## Core workflow

1. **Inventory the test target** — list Lua files, entry point, and which functions are pure vs engine-coupled.
2. **Classify each check** into: pure logic (can assert), engine-coupled (needs runtime), platform-specific (needs Maker device/preview).
3. **Write assertions** as a table of `{name, input, expected, actual, pass, evidence}`.
4. **Run what can actually run**; mark the rest `unverified` with the reason.
5. **Generate a report** (see Report format) with an explicit pass rate and a separate `unverified` count.

## Coverage areas

### 1. Game logic assertions
- Given a state and input, assert the exact output state.
- Compare against the source formula (read the actual `.lua`, do not guess).
- Use deterministic inputs; record the seed if RNG is involved.

### 2. Boundary conditions
Test at minimum:
- zero / negative / maximum values
- empty table / nil / missing field
- off-by-one on loops and array indices
- integer vs float behaviour (Lua 5.4 distinguishes them)

### 3. Save-game consistency
- Write a known snapshot, load it in a fresh process (or fresh state object), and assert field-by-field equality.
- Check that `nil` vs missing keys are handled as the game intends.
- Report "presence of a save file" as insufficient — assert restored **values**, not just existence.

### 4. Numeric and economy systems
- Assert currency conservation (no creation/destruction outside intended sinks/sources).
- Assert monotonicity where intended (price tiers, upgrade costs).
- Assert overflow/underflow guards on large values.
- For probabilistic systems, run n≥20 seeded trials and report a range, not a single point estimate.

### 5. Regression
- Keep a stable set of assertions that must not change after edits.
- After a code change, rerun the same set and diff pass/fail against the recorded baseline.
- A previously passing assertion that now fails is a regression, even if the new behaviour looks reasonable — require explicit acknowledgement.

### 6. Test report
ALWAYS use this structure:

```markdown
# Lua Game Test Report
- mode: standard-lua | urhox-runtime
- target: <files / entry>
- environment: <lua version / maker validation command / unavailable>
- date: <ISO datetime>

## Results
| # | check | type | expected | actual | status | evidence |
|---|---|---|---|---|---|---|
| 1 | ... | pure\|engine\|platform | ... | ... | PASS\|FAIL\|UNVERIFIED | ... |

## Summary
- pass: N / M executed
- unverified: K (reason for each)
- regressions vs baseline: ...
```

`UNVERIFIED` is a legitimate outcome and must never be counted as `PASS`.

## UrhoX Runtime specifics (TapTap Maker)

Facts verified from the local Maker project docs (`D:/p0-yijian-shuttle-maker/AGENTS.md`, read 2026-12-11):
- UrhoX uses **Lua 5.4**, distinct from stock Urho3D — do not write code from Urho3D memory.
- Game code lives in `scripts/`, entry `scripts/main.lua`.
- `urhox-libs/` is a read-only reference copy; installed dependencies live in `.cache/packages/urhox-libs/current/`.
- `.emmylua/` holds Lua API type declarations — the authoritative source for class/function signatures and event parameters.
- The documented validation path is `run-lua-validate` (preview validate; `--network` for network/server projects).

For UrhoX projects:
- Prefer extracting testable logic into pure Lua modules and testing those in standard-lua mode.
- For engine-coupled behaviour, state the exact Maker validation command used. If none was run, mark `UNVERIFIED`.
- Never claim "works on TapTap Maker" from a pure-Lua test alone.

## Relationship to other skills
- `godot-4-development` / `godot-bridge`: Godot only, not Lua.
- `playtest-report`: generates report templates for manual playtests; this skill executes assertions for Lua logic.
- `asset-license-audit`: unrelated domain.

If the request is about Godot GDScript/C#, use those skills instead.

## Bundled resources
- `references/urhox-facts.md` — verified UrhoX facts and source paths.
- `evals/evals.json` — test prompts used to validate this skill.
