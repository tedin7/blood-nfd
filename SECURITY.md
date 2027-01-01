# Security Policy

## Reporting a Vulnerability

Report security issues privately via GitHub Security Advisories:

https://github.com/tedin7/accento/security/advisories/new

Include the exact Unicode code point sequence (UTF-8 hex or `\u{...}` escapes) and your Blood toolchain version.

## Scope & Safety Model

- `nfd` has zero dependencies, zero capabilities (`caps: []`), zero `unsafe`, and zero FFI.
- Table data is deterministically generated from official Unicode 16.0.0 `UnicodeData.txt` by `tools/generate.py` under the Unicode License V3.
- Highest-priority reports: invalid UTF-8 byte offsets returned by `find`/`find_all` (must always slice whole characters), DoS on pathological combining-mark runs, or NFD conformance mismatches.
