# Evidence — Blood Boil

Original receipts recorded 2026-12-25 at the cast; retrofit receipts re-run fresh 2026-12-27 (Milestone 3). Toolchain: blood 0.0.23 (#304e45c1, store vintage #ce5d0f30).

- `blood check` — pass.
- `blood lint` — 0 findings.
- `blood test` — 4 of 4 pass, including the order proof: `trim,dedupe` collapses `␣x␣` and `x` to one line; `dedupe,trim` keeps both.
- Binary: `blood_boil`, 163,480 bytes, native ELF.
- Fixtures: `fixtures/pot.txt` (the README's own example: `boil: trim,purge` over three lines) → `hello`, `world`, `BOILED in=3 out=2 purged=1`. An unknown op (`boil: trim,frobnicate`) → `BOIL unknown op=frobnicate`, exit 2.
- Independent implementation: at the cast, 60 randomized boils (random op chains, messy line sets) matched an independent Python implementation exactly.
- Independent review: pending. The spell stands at Cast, not Verified.
