---
name: asset-license-audit
description: Audit game assets for licensing and commercial-release risk — images, fonts, music/SFX, third-party code licences, source provenance, evidence retention, and a clear to-verify state for anything undetermined. Use whenever the user asks whether game art, fonts, audio, code libraries or purchased assets can be used commercially, before a game release, when importing store assets, or to build a licence evidence file. Never declare an asset commercially safe without verifiable licence evidence; mark unknowns as TO_VERIFY.
---

# Asset License Audit

Audit **licensing and commercial-use risk** for game assets. This is distinct from `asset-audit`
(the game-studio skill that checks naming conventions, file size and format) — that skill checks
whether an asset is *technically correct*; this skill checks whether you are *allowed to ship it*.

## Core principle

> If authorisation cannot be verified from evidence, the status is `TO_VERIFY`, never `CLEARED`.

Absence of a licence file, a README saying "free", a marketplace listing, or a filename like
`free_sprite.png` is **not** proof of commercial permission. Record what evidence exists,
what is missing, and what would resolve it.

## Status vocabulary (use exactly these)

| Status | Meaning |
|---|---|
| `CLEARED` | Verifiable licence explicitly permits the intended commercial use; evidence archived |
| `RESTRICTED` | Licence exists but forbids or limits commercial use, or requires attribution/share-alike/payment not satisfied |
| `TO_VERIFY` | Evidence missing, ambiguous, or only third-party claim — cannot decide |
| `NOT_APPLICABLE` | Item is self-created with documented provenance and no third-party material |

Never collapse `TO_VERIFY` into `CLEARED`. The safest incorrect-looking result is still preferable to shipping an uncleared asset.

## Audit workflow

1. **Inventory** — list assets by category: images/textures, fonts, music, SFX, third-party code/libraries, AI-generated material, store purchases.
2. **Locate evidence** — for each asset look for:
   - licence files (`LICENSE`, `LICENCE`, `COPYING`, `*.license`)
   - metadata/EXIF author and source URL
   - purchase receipts, store order records, download-page snapshots
   - generated-asset logs (tool, model, prompt, date) for AI material
   - project docs / credit files / source manifests
3. **Classify rights** — determine: who owns it, what licence applies, does it permit commercial redistribution in a game, are attribution or share-alike obligations satisfied, are there territory/time limits.
4. **Check code licences** — for bundled libraries inspect actual licence, not package name:
   - MIT / Apache-2.0 / BSD: usually commercial-use OK with attribution/notice
   - GPL / AGPL: distribution obligations; engine linkage matters — flag `TO_VERIFY` unless reviewed
   - "free for personal use" / non-commercial: `RESTRICTED` for a commercial game
   - unknown/proprietary: `TO_VERIFY`
5. **Source tracking** — record where each asset came from, when, and under what terms. If a source URL is gone, preserve a snapshot/metadata.
6. **Commercial release risk** — produce a release-blocking list: any `TO_VERIFY` or `RESTRICTED` item that ships in the build is a blocker requiring a decision.
7. **Evidence retention** — copy licence files/evidence into a project-local evidence folder and record their paths in the report. Never rely on a memory of "I saw it somewhere".

## Category-specific checks

### Images / textures
- Verify licence of artwork itself **and** of any stock-photo source used to create it.
- AI-generated: check the generation tool's terms on commercial use and whether a training-data claim exists; record prompt/tool/date. Absence of terms → `TO_VERIFY`.

### Fonts
- Check the font's OFL/Apache/MIT licence; OFL requires the licence text to accompany redistribution and prohibits selling the font by itself (embedding in a game is normally fine — verify).
- "Free demo" / "personal use" fonts → `RESTRICTED` for shipping.
- Webfont CDN usage → check embedding/hosting terms.

### Music / SFX
- Distinguish: composition copyright, recording/master rights, and performance rights. A licence covering one does not automatically cover the others.
- Stock-library licences often forbid redistribution as standalone assets but allow use in a game — record the exact clause.
- AI-generated audio: same caution as AI images.

### Third-party code
- Read the actual `LICENSE` in the installed package, not the README or npm description.
- Check transitive dependencies that get bundled into the release.
- Note copyleft obligations (`LICENSE` text inclusion, source offer) in the report.

## Report format (always)

```markdown
# Asset License Audit
- target: <project/path>
- date: <ISO datetime>
- scope: <categories audited>

## Findings
| # | asset | category | source | licence evidence | intended use | status | blocker | evidence path |
|---|---|---|---|---|---|---|---|---|
| 1 | boss.png | image | URL/receipt | MIT LICENSE | in-game sprite | CLEARED | no | evidence/boss/LICENSE.txt |

## Release blockers
- <asset>: <status> — <what is missing>

## Evidence retained
- <path>: <what it proves>

## Summary
- cleared: N | restricted: N | to_verify: N | not_applicable: N
- release recommendation: <proceed | hold pending N items>
```

## Relationship to other skills

- `asset-audit` (game-studio): naming/size/format — **different purpose**, run both when preparing a release.
- `software-copyright-materials`: generates copyright registration paperwork, not licence verification.
- `image_generate` / audio tools: creation, not rights clearing.

If the user asks "can I sell a game with these assets", use this skill. If they ask "are these files named correctly", use `asset-audit`.

## Bundled resources
- `references/licence-patterns.md` — quick reference for common licence families (not legal advice).
- `evals/evals.json` — validation prompts used for this skill.
