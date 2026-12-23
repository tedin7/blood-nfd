# blood-nfd

Unicode canonical decomposition (NFD) for [Blood](https://github.com/anomalyco/blood), and text folded for search:
lowercase, no accents, split into words. Pure Blood, no dependencies.

`é` can be one code point (`U+00E9`) or two (`e` and `U+0301`). They look the same and compare as different.
NFD gives both the same form, and separates accents from letters, which is the first step of a search that ignores them.

This is an independent project. It is not part of Blood and is not made by the Blood team.

## Use

```sh
blood pkg add github:tedin7/blood-nfd@v0.2.0 --name nfd
```

```blood
namespace app

test "one word, two spellings" {
    assert "perch\u{E9}" != "perche\u{301}"
    assert nfd.normalize("perch\u{E9}") == nfd.normalize("perche\u{301}")
}

test "search ignores case and accents" {
    assert nfd.fold("PERCHÉ") == "perche"
    assert nfd.words("L'Été, 2024!") == ["l", "ete", "2024"]
}
```

| Function | What it does |
|---|---|
| `nfd.normalize(s) -> str` | `s` in Normalization Form D |
| `nfd.decompose_into(c, mut out)` | appends the full decomposition of one scalar, without reordering marks |
| `nfd.fold(s) -> str` | `s` in lowercase and without marks, for comparing; not for showing |
| `nfd.words(s) -> Vec<str>` | the runs of letters and numbers of `s`, folded |
| `nfd.is_mark(c) -> bool` | General_Category M |
| `nfd.combining_class(c) -> u8` | Canonical_Combining_Class, 0 for a base character |

## Limits

- NFD only. There is no NFC, NFKC or NFKD, and no streaming or "is it already normalized" check.
- `fold` works one character at a time: `ß` does not become `ss`, and a ligature such as `ﬁ` stays whole. Both `σ` and `ς` give `σ`.
- `fold` drops every mark, so scripts that write vowels as marks (Devanagari, Thai, ...) lose them. Compare two folded texts; do not show them.
- `words` does not segment languages written without spaces: a run of Chinese characters is one word.
- Unicode 16.0.0; lowercase and "is a letter or a number" come from Blood's `std.text`, which may be newer. Characters added later are left as they are.
- Written and tested with Blood 0.0.19, which is pre-alpha: a newer compiler may need changes here.

## Checks

`blood test` runs the unit tests. The full check reads the official
[NormalizationTest.txt](https://www.unicode.org/Public/16.0.0/ucd/NormalizationTest.txt), which is not in this repository:

```sh
curl -O https://www.unicode.org/Public/16.0.0/ucd/NormalizationTest.txt
curl -O https://www.unicode.org/Public/16.0.0/ucd/UnicodeData.txt
blood build conformance.main --release -o conformance-check
./conformance-check NormalizationTest.txt UnicodeData.txt
```

It tests every NFD rule in the file, then that each code point the file does not list stays unchanged.
With `UnicodeData.txt` it also checks `is_mark` and `fold` on every character listed there.
Version 0.2.0 prints `1275024 checks, 0 wrong` with Blood 0.0.19 on Linux x86-64.

`table.blood` is generated from
[UnicodeData.txt](https://www.unicode.org/Public/16.0.0/ucd/UnicodeData.txt) by `tools/generate.py`.

## License

[MIT](LICENSE). The tables are derived from the Unicode Character Database, under the
[Unicode License V3](UNICODE-LICENSE.txt).

Written with the help of an AI assistant (Claude).
