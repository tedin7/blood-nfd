---
name: accento
description: Use when working with `accento` (`nfd`, tedin7/accento) — pure-Blood Unicode 16.0.0 canonical decomposition (NFD), accent/case folding, word splitting, and span-preserving search with zero dependencies.
---

# accento — Unicode 16.0.0 NFD & Search Folding for Blood

`accento` (`nfd`, `v0.3.0`) provides Unicode 16.0.0 canonical decomposition (NFD) and search-oriented folding (`fold`, `find`, `find_all`, `words`) returning exact original byte spans. Zero dependencies, zero `unsafe`, zero FFI, `caps: []`.

## Install

```sh
blood pkg add github:tedin7/accento@v0.3.0 --name nfd
```

## Inspect Live Signatures

```sh
blood map --sig
```

## Key API (`namespace nfd`)

- `nfd.normalize(s) -> str` — Normalization Form D
- `nfd.decompose_into(c, mut out)` — append full canonical decomposition of one scalar (no mark reordering)
- `nfd.fold(s, drop) -> str` — lowercase without marks (`Marks.All` default, or `Marks.Nonspacing`)
- `nfd.find_all(text, what, max, drop) -> Vec<nfd.Match>` — non-overlapping whole-character matches with original byte offsets `start..end`
- `nfd.find(text, what, drop) -> Option<nfd.Match>` — first match
- `nfd.words(s) -> Vec<str>` — runs of letters and numbers, folded
- `nfd.is_mark(c) -> bool` — General_Category M
- `nfd.combining_class(c) -> u8` — Canonical_Combining_Class (`0` for base)

## Verification

1. `blood check --all-errors`
2. `BLOOD_NO_VERDICT_CACHE=1 blood test`
3. `blood lint`
4. Full UCD 16.0.0 conformance (`1,355,244 checks, 0 wrong`):
   `blood build conformance.main --release -o conformance-check && ./conformance-check NormalizationTest.txt UnicodeData.txt`
