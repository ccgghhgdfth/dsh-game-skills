# Common licence patterns (quick reference, not legal advice)

Use this to route an asset to a status, then read the actual licence text to confirm. A package name, README claim, or marketplace label is never sufficient by itself.

## Usually CLEARED (verify exact text and obligations first)

| Licence | Allows commercial game use | Typical obligation |
|---|---|---|
| MIT | Yes | Include copyright + licence text in distribution |
| Apache-2.0 | Yes | Include licence + NOTICE; patent grant; state changes |
| BSD-2/3 | Yes | Retain copyright notice and disclaimer |
| OFL (fonts) | Yes, embedding in games normally fine | Ship OFL text; don't sell font standalone; reserved font name rules |
| CC0 / public domain dedication | Yes | No obligation, but keep provenance record |

## RESTRICTED for a commercial game

| Pattern | Why |
|---|---|
| "Free for personal use" / "non-commercial" | Explicitly bars commercial use |
| CC BY-NC / NC-SA | Non-commercial clause |
| GPL / AGPL code linked into a closed release | Copyleft distribution obligations; engine/linkage context matters — mark TO_VERIFY unless reviewed |
| Trial/demo assets with redistribution ban | Cannot ship in a build |
| "Royalty-free" with per-seat/per-title caps exceeded | Check the exact scope |

## TO_VERIFY (never auto-clear)

- No licence file anywhere in the asset/package
- "Free" claim only in a README, filename, or store listing
- AI-generated asset with no documented tool terms
- Stock asset where composition/master rights differ
- Screenshot/meme/fan art derived from another IP
- Source URL dead, or licence changed after download

## Evidence to retain per asset

1. Licence file (verbatim copy)
2. Source URL + access date (or receipt/order record)
3. Author/publisher identity
4. Generation log for AI assets (tool, model, prompt, date)
5. The report row linking the asset to the above

Keep these in a project-local folder (e.g. `evidence/licences/`) and reference paths in the audit report.
