<p align="center"><img src="assets/logo.png" alt="Blood Boil" width="280"></p>

# Blood Boil

**Status:** ✅ CAST — built and verified 2026-12-25
**Capabilities:** `std.sys.Stdio` only — the whole set goes in, the boiled set comes out, nothing else is touched.

Everything in the pot erupts at once: a batch purge/transform under one declaration. First line names the boil, the rest of stdin is the set, ops apply **in the order named** — and order matters, as the receipts prove.

Ops: `trim` · `squeeze` (collapse inner whitespace) · `lower` · `upper` · `purge` (drop empty lines) · `dedupe` (drop later duplicates) · `sort` (byte-wise)

```
boil: trim,purge
  hello  
<blank>
  world
->  hello
    world
    BOILED in=3 out=2 purged=1
```

An unknown op refuses the whole boil by name, exit 2 — a pot with an unnamed ingredient does not get served.

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **4/4** — including the order proof: `trim,dedupe` collapses `␣x␣` and `x` to one line; `dedupe,trim` keeps both
- Cross-check: **60 randomized boils** (random op chains, messy line sets) match an independent Python implementation exactly

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
