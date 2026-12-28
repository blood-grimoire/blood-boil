# Security — Blood Boil

The spell declares one capability: standard input and output. The whole set goes in, the boiled set comes out, nothing else is touched — no file, no environment, no network.

The transform is destructive by declaration: `purge` and `dedupe` drop lines, and the spell keeps no copy. The caller owns the original. Boil a copy when the set matters, and read the account line — `in`, `out`, `purged` — before trusting the result.

Blood is an early pre-alpha language. The upstream project states that the ownership checker has known defects and that the cryptographic and TLS code is unaudited. This spell uses no cryptographic function. It holds no keys, signs nothing, and moves no money.
