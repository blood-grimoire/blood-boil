# Blood Boil — the spell

**Status:** Cast

## Purpose

Everything in the pot erupts at once: a batch purge/transform under one declaration. The first line names the boil, the rest of stdin is the set, and the ops apply **in the order named** — order matters, as the receipts prove.

## Ops

`trim` · `squeeze` (collapse inner whitespace) · `lower` · `upper` · `purge` (drop empty lines) · `dedupe` (drop later duplicates) · `sort` (byte-wise)

## Protocol

```
boil: trim,purge
  hello  
<blank>
  world
```

comes back as the boiled lines followed by the account:

```
hello
world
BOILED in=3 out=2 purged=1
```

## Failure modes

- An unknown op refuses the whole boil by name — `BOIL unknown op=<name>`, exit 2. A pot with an unnamed ingredient does not get served: there is no partial boil.
- Op order is part of the declaration. `trim,dedupe` and `dedupe,trim` are different boils with different results, by design.

## Limits

The declared operating limit is 1,048,576 input bytes and 1,000 ms of execution. The host enforces the limits. The spell holds the whole set in memory.
