---
name: game-visual-review
description: Review real game screenshots and running frames with a 7-dimension 100-point visual quality report — composition, colour/value/contrast, style consistency, HUD defects, character/scene readability, before/after comparison and concrete fix suggestions. Use whenever asked to judge how a game actually looks, audit a screenshot or recording, compare visual iterations, or score art quality. Distinguishes observable defects from subjective taste and marks unverifiable dynamic/audio claims UNVERIFIED.
---

# Game Visual Review

Judge what is actually on screen, from real screenshots or running frames — not from generated art, file formats, or self-reported quality.

## Evidence rules

- Use the actual image (`read_image` or equivalent). If the image cannot be viewed, report `UNVERIFIED` and stop.
- One static frame supports only static claims. Animation, juice and audio need running frames / video / actual audio analysis; otherwise `UNVERIFIED`.
- Separate three buckets; never mix them:
  - **Objective defect** — a specific, locatable observation (e.g. "HUD at top-left overlaps the character at x=450,y=150"; "player and floor share similar value, low separation").
  - **Subjective taste** — "feels generic", "palette mood". State it, but do not convert it into points.
  - **Unverified** — no evidence available.

## Seven-dimension 100-point scoring

Set weights **before** review based on game type. Defaults:

| Dimension | Default | Pixel | 3D/casual | Narrative |
|---|---|---|---|---|
| A Style consistency | 20 | 25 | 18 | 20 |
| B Readability & hierarchy | 20 | 20 | 20 | 18 |
| C Colour, value & light | 15 | 15 | 18 | 16 |
| D UI / HUD design | 15 | 12 | 15 | 14 |
| E Animation & feedback | 15 | 15 | 16 | 12 |
| F Audio aesthetics | 10 | 8 | 8 | 15 |
| G Standards & licensing | 5 | 5 | 5 | 5 |

Anchors:
- A: locked style/palette with role assignment; cross-asset family match; native-size coherence; new content blind-tested.
- B: player/key info highest contrast; grayscale test; background density below foreground; redundant cues.
- C: palette roles; varied saturation; consistent light direction; no muddy colours.
- D: information hierarchy; legible font + licence; style-matched; safe areas.
- E: anticipation/easing/settle; hit/pickup feedback; seamless loop; measured performance.
- F: sound family; music-mood match; frequency-role separation.
- G: naming/size/format + licence evidence (see `asset-license-audit`).

**No ART_BIBLE / style spec → A max 10/20. No real screenshot → no score. No running frames → E `UNVERIFIED`. No audio playback/analysis → F `UNVERIFIED`.**

Major defects (unreadable player, blocked HUD, missing licence evidence for shipped asset) and licensing issues are handled separately: they cannot be offset by high scores elsewhere.

## Before/after comparison

When given two images, do not assume which is the improved one. Compare both against the same rubric, list observable differences with locations, and state which better satisfies each dimension. If no real difference is visible, say so.

## Output template

```markdown
# Game Visual Review
- evidence: <screenshot paths / frames>, date, game type, weights used (fixed before scoring)
## Findings
| # | dimension | severity | location | evidence (what is observed) | fix |
## Score
A xx/20 | B xx/20 | ... | Total xx/100 (or UNVERIFIED per dimension)
## Subjective notes (not scored)
## Unverified claims
## Verdict
辅助评分，不替代制作人最终验收。
```

AI scoring is decision support, not final acceptance.
