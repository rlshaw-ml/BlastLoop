# Attribution

These three steps are adaptations of public ideas. BlastLoop restates them in its own words, inside the existing altitudes and the T1, T2, T3 loop. They are not copies, and this repo does not vendor those projects.

| Step | Source | License | What was adapted |
| --- | --- | --- | --- |
| Grill, before the brief | [mattpocock/skills](https://github.com/mattpocock/skills), `grill-me` skill ([source file](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)) | MIT | A short interview that settles open decisions before the brief. BlastLoop asks one question at a time and stops at 10, or sooner when the brief would not change. |
| Cold review | [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Apache-2.0 | A fresh session that challenges a design without the builder's context. BlastLoop gives that reviewer the handoff packet only, and the pass is optional. |
| T3 verifier and coverage ledger | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | MIT | Hunters propose findings. A separate fresh pass tries to disprove each one. BlastLoop keeps three verdicts (`confirmed`, `needs_validation`, `rejected`) and a checked / not-checked ledger. One repo only. |

This repository stays under the MIT license in [`LICENSE`](../LICENSE). The table names the upstream licenses so a reader can find them. It does not relicense those projects, and it does not ship their files.
