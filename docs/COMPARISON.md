# BlastLoop compared to nearby public approaches

| Approach | Useful overlap | Where BlastLoop differs |
| --- | --- | --- |
| General vibe coding | Encourages momentum and direct code writing | BlastLoop adds explicit altitude control and a fixed test order |
| Focused local implementation prompts | Tight local execution on bounded changes | BlastLoop routes that work through Inner inside a broader structure-first loop |
| GitHub Spec Kit | Clear staged delivery and convergence | Spec Kit is spec -> plan -> tasks -> implement; BlastLoop is write-at-altitude first, then T1 -> T2 -> T3 |
| Red/blue or adversarial testing | Close cousin to T3 | BlastLoop treats adversarial work as the final test layer, not the entire method |
| Grill interview ([mattpocock/skills](https://github.com/mattpocock/skills) `grill-me`, MIT) | An interview that resolves open decisions before work | BlastLoop caps it at 10 questions, one at a time, and stores the answers in the brief |
| Fresh-session review ([elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), Apache-2.0) | A reviewer with no earlier conversation | BlastLoop's cold review is optional and reads the handoff packet only |
| Prove-it-wrong audit ([security-audit-skill](https://github.com/cloudflare/security-audit-skill), MIT) | A verifier tries to disprove a hunter's candidate | BlastLoop uses that inside T3 only, on one repo, with three verdicts and a coverage ledger |

## Short version

- If you need a **planning framework**, Spec Kit can sit before BlastLoop.
- If you need **direct code-writing momentum**, vibe coding can sit inside an altitude.
- If you need **focused local implementation prompting**, that can sit inside Inner.
- If you need **attacker pressure**, red/blue testing maps to T3. Inside T3, a separate verifier tries to disprove each candidate.
- If you need **alignment before code**, the grill writes a short brief. It is not a spec stage.
- If you need **a second pair of eyes with no builder context**, the cold review reads the packet only. It is optional.
- If you need a **practical coding loop across structure, subsystem, local code, and staged testing**, use BlastLoop.
