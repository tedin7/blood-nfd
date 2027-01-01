# AGENTS.md

This is a Blood package (`package.blood` + `nfd.blood` + generated `table.blood`).

- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood map --sig` for exported package signatures.
- Run `blood check --all-errors`, `blood lint`, and `BLOOD_NO_VERDICT_CACHE=1 blood test` after edits.
- Never hand-edit `table.blood`; regenerate it from official Unicode `UnicodeData.txt` with `tools/generate.py`.
- Keep zero dependencies, zero `unsafe`, and zero FFI. Verify NFD changes against official UCD 16.0.0 `NormalizationTest.txt` and `UnicodeData.txt` (`conformance/`).
