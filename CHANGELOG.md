# Changelog

All notable changes to `accento` (`nfd`) are documented in this file.

## [0.3.0] - 2026

### Added
- Unicode 16.0.0 canonical decomposition (`normalize`, `decompose_into`, `combining_class`, `is_mark`).
- Search-oriented `fold`, `words`, `find`, and `find_all` returning exact original UTF-8 byte spans with `Marks.All` and `Marks.Nonspacing`.
- Full UCD 16.0.0 conformance checker (`conformance/`): `1,355,244 checks, 0 wrong` on Blood 0.0.19.
- CI workflow, `JOIN.md`, `docs/ROADMAP.md`, `CONTRIBUTING.md`, and `llms.txt`.

## [0.2.0] - 2026
- Early search-folding and byte-span matching API.

## [0.1.0] - 2026
- Initial NFD table and decomposition release.
