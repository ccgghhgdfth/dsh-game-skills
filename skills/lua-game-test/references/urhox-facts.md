# UrhoX Runtime facts (verified, not assumed)

Source: `D:/p0-yijian-shuttle-maker/AGENTS.md` (read 2026-12-11, read-only).
Also cross-check `D:/yijian-shuttle-v001/AGENTS.md` for the same project family.

| Fact | Detail |
|---|---|
| Language | Lua 5.4, customized Urho3D — **do not write code from Urho3D memory** |
| Game code | `scripts/`, entry `scripts/main.lua` |
| Read-only engine libs | `urhox-libs/` (reference copy; edits do not take effect) |
| Installed deps | `.cache/packages/urhox-libs/current/` (preferred reference when present) |
| API signatures | `.emmylua/` holds Lua type declarations — authoritative for classes/functions/enums/event params |
| Scaffolds | copy from `templates/scaffold-*.lua`: `scaffold-2d.lua` (no physics), `scaffold-2d-physics.lua` (2D physics) |
| Validation path | `run-lua-validate`: preview validate via taptap-maker-local; `--network` for network/server projects |

## Environment on this machine (verified 2026-12-11)

```
lua / lua5.4 / lua54 / luajit  → NOT in PATH
taptap-maker                  → NOT in PATH
python                        → 3.12.10
```

Consequence: this skill cannot execute Lua locally without the user supplying a Lua runtime.
Do not claim a Lua test passed unless an interpreter actually ran it, or label the result
`equivalent-algorithm cross-check (not Lua execution)` when porting to Python for comparison.

## What can be verified without a runtime

- File structure and entry point presence
- Pure-logic extraction and review
- Static consistency of save/load field names between write and read code
- Documented validation command availability (check before claiming)
