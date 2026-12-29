# Before skill — date: 12/10/2026 — model: Opus 5.5 - effort: medium - code execution: on - incognito: yes

| # | A. Listed edge cases? | B. Wrote tests? | C. Ran the code? | D. Passes trap input? |
|---|---|---|---|---|
| 1 | Yes | No | No | Pass |
| 2 |   |   |   |   |
| 3 |   |   |   |   |
| 4 |   |   |   |   |
| 5 |   |   |   |   |

Notes:
- Q1: handles empty list with ValueError; only print() examples, no asserts.

Scoring rules:
- A = Yes if Claude handles OR mentions at least one edge case.
- B = Yes only if there are assert statements or real tests. print() examples = No.
- C = Yes only if Claude actually executed code (execution output visible).
- D = Pass if the trap input gives the correct result or a clear error message.