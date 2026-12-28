# Blood Boil — agent brief

You call this spell by piping a declared boil to the binary `blood_boil`. You never modify the spell.

## Call

```
blood_boil < pot.txt     # first line: boil: <op,op,...>; the rest is the set
```

## Output

The boiled lines, then `BOILED in=<n> out=<m> purged=<p>`. An unknown op prints `BOIL unknown op=<name>` and exits 2 — the whole boil is refused.

## Rules for the caller

- Name the ops in the order you mean. The spell applies them in that order and no other.
- A refused boil produced no output set. Do not fall back to boiling the set yourself and present it as the spell's work.
- The account line is part of the result. Report it when the counts matter.
