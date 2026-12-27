# blood-slugs

A Blood library and a small CLI that turn a title into a URL slug, including accented Latin letters and non-Latin scripts.

```text
"Crème Brûlée & Co."  ->  creme-brulee-co
"Привет мир"          ->  privet-mir   (or привет-мир with --unicode)
"Straße" / "Łódź"     ->  strasse / lodz
```

It lowercases, trims, turns whitespace and punctuation into one separator, collapses repeats, strips separators from both ends, and spells Latin, Cyrillic and Greek letters in ASCII. It runs entirely offline: no network calls, no accounts, no analytics.

> **Blood is pre-alpha.** The language and its standard library change between releases with no backward compatibility before 1.0. This library was built and tested with **Blood 0.0.24**, which `workspace.blood` pins.

## Build

You need the Blood toolchain and Clang 16 or newer (`sudo apt install clang lld` on Debian or Ubuntu).

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

blood pkg fetch
blood check
blood test
blood build slug.main -o slug
./slug "Hello, World!"
```

The pin lives in `workspace.blood` (`toolchain: "0.0.24"`). A different installed Blood switches to the pinned version and asks before downloading it; set `BLOOD_TOOLCHAIN=X.Y.Z` to override the pin, for example to try a newer toolchain.

The repository is a workspace with two packages:

- `slugs/` is the library (package `slugs`, no host capabilities).
- `cli/` is the `slug` command (package `slug`, entry `slug.main`).

## Use the library

Add the `slugs` package from this repository to your `package.blood`, pinned to a commit:

```blood
Package {
    name: "app"
    deps: [
        Dep { name: "slugs", source: .Git { url: "https://github.com/coreyhaines31/blood-slugs", rev: "<40-hex commit SHA>", path: "slugs" }, caps: [] }
    ]
}
```

Then run `blood pkg lock` and call it:

```blood
namespace app

test "slugs" {
    assert slugs.slugify("Crème Brûlée & Co.") == "creme-brulee-co"
    assert slugs.slugify("Ærø") == "aero"
    assert slugs.slugify("Straße") == "strasse"
    assert slugs.slugify("Łódź") == "lodz"
    assert slugs.slugify("Привет мир") == "privet-mir"
    assert slugs.slugify("Καλημέρα κόσμε") == "kalimera-kosme"

    let o = slugs.Options { separator: .Underscore, max_length: 20 }
    assert slugs.slugify_with("A very long article title here", o) == "a_very_long_article"
    assert slugs.slugify_with("Привет мир", slugs.Options { unicode: true }) == "привет-мир"
    assert slugs.slugify_with("Hello World", slugs.Options { keep_case: true }) == "Hello-World"

    assert slugs.transliterate("Crème Brûlée & Co.") == "Creme Brulee & Co."
}
```

The API:

| Item | What it does |
|---|---|
| `slugs.slugify(text: str) -> str` | The slug with default options: lowercase ASCII, hyphens, no length limit. |
| `slugs.slugify_with(text: str, options: slugs.Options) -> str` | The slug built with `options`. |
| `slugs.Options` | `separator: Separator = .Hyphen`, `max_length: u64 = 0` (no limit), `keep_case: bool = false`, `unicode: bool = false`. |
| `slugs.Separator` | `.Hyphen` (`-`) or `.Underscore` (`_`); `.text()` and `.byte()` give the character. |
| `slugs.transliterate(text: str) -> str` | `text` with covered letters spelled in ASCII, keeping case, spacing and ASCII punctuation; other non-ASCII characters are dropped. |
| `slugs.ascii_spelling(c: u32, prev: u32) -> Option<str>` | The ASCII spelling of one lowercase code point, for callers building their own rules. |

None of these fail or trap: empty input, punctuation-only input, emoji and very long input all return a string, which is empty when the input has no letters or digits.

## Use the CLI

```sh
$ slug "Crème Brûlée & Co."
creme-brulee-co
$ slug --separator _ "Hello, World!"
hello_world
$ slug --max-length 20 "A very long article title here"
a-very-long-article
$ slug --unicode "Привет мир"
привет-мир
$ slug --keep-case "Crème Brûlée & Co."
Creme-Brulee-Co
$ slug --json "Crème Brûlée & Co."
{"input":"Crème Brûlée & Co.","slug":"creme-brulee-co"}
$ printf 'Hello World\nŁódź\n' | slug --stdin
hello-world
lodz
```

Options (`slug --help` prints them):

| Option | Meaning |
|---|---|
| `-s, --separator SEP` | `-` (default) or `_`; `hyphen` and `underscore` also work. |
| `-m, --max-length N` | Longest slug in characters, cut at a word boundary; `0` (default) means no limit. |
| `-k, --keep-case` | Keep upper-case letters. |
| `-u, --unicode` | Keep letters of every script as Unicode instead of transliterating. |
| `--stdin` | Read one title per line from standard input; blank lines are skipped. |
| `--json` | Print `{"input":…,"slug":…}` per input (one object per line with `--stdin`); an empty slug adds `"error":"no letters or digits"`. |
| `-h, --help` / `-V, --version` | Print help or the version. |

Several `TEXT` arguments are joined with spaces, so `slug Hello World` prints `hello-world`. Put `--` before a title that starts with `-`.

Exit status: `0` when every input made a slug, `1` when a slug is empty (the input had no letters or digits) or output failed, and `2` for bad usage: an unknown flag, a separator other than `-` or `_`, a max length that is not a non-negative number, missing `TEXT`, or both `TEXT` and `--stdin`.

## How text becomes a slug

Each character is one of four kinds:

- **Letters and digits** are kept: ASCII as is, other letters spelled in ASCII from the tables below (or kept as Unicode with `--unicode`). Lowercased unless keep case is set.
- **Silent characters** vanish without splitting a word: the apostrophes `'`, `’` and `ʼ`, the soft hyphen, zero-width spaces and joiners, and emoji variation selectors. So `Don't Stop` gives `dont-stop`.
- **Combining marks** (decomposed accents such as U+0301) are dropped in ASCII mode, so decomposed `e` + `◌́` gives `e`. In Unicode mode they stay attached to the letter before them.
- **Everything else ends a word**: whitespace, ASCII and Unicode punctuation, symbols, emoji, and letters with no ASCII spelling. A run of these becomes one separator, and none appear at either end.

The maximum length counts characters (Unicode scalar values). The slug is cut at the last separator that fits, or mid-word when the first word alone is longer than the limit, and never ends in a separator.

### Scripts that are transliterated

| Script | Coverage | Examples |
|---|---|---|
| Latin | Latin-1 Supplement, Latin Extended-A, common Latin Extended-B letters (Romanian, Pinyin tones, Croatian digraphs), African and Azerbaijani letters, Latin Extended Additional including Vietnamese | `é`→`e`, `ü`→`u`, `ß`/`ẞ`→`ss`, `æ`→`ae`, `œ`→`oe`, `ø`→`o`, `ł`→`l`, `đ`/`ð`→`d`, `þ`→`th`, `ĳ`→`ij`, `ŋ`→`ng`, `ș`→`s`, `ə`→`e`, `ế`→`e` |
| Cyrillic | Russian, Ukrainian, Belarusian, Bulgarian, Serbian, Macedonian and Kazakh letters, with one Russian-based table | `ж`→`zh`, `х`→`kh`, `ц`→`ts`, `щ`→`shch`, `ю`→`yu`, `я`→`ya`, `ё`→`yo`, `є`→`ye`, `ї`→`yi`, `љ`→`lj`, `ъ` and `ь`→nothing |
| Greek | Modern monotonic Greek and polytonic Greek (Greek Extended), after a simplified ELOT 743 | `θ`→`th`, `χ`→`ch`, `ψ`→`ps`, `η`→`i`, `ου`→`ou`, `αυ`/`ευ`/`ηυ`→`av`/`ev`/`iv` |
| Digits | Arabic-Indic, Extended Arabic-Indic (Persian), Devanagari and fullwidth digits | `٢٠٢٦`→`2026` |
| Fullwidth Latin | Fullwidth A–Z and a–z | `ＡＢＣ`→`abc` |

A few letter-like Latin-1 signs are spelled too: `ª`→`a`, `º`→`o`, `µ`→`u`, `¹²³`→`123`.

### Scripts that are kept or dropped

Every other script has no ASCII table in v1: CJK (Han, Hiragana, Katakana), Hangul, Arabic and Persian letters, Hebrew, Devanagari and other Indic scripts, Thai, Armenian, Georgian, Ethiopic and the rest. In the default ASCII mode their letters end the word like punctuation, so `Tokyo 東京 Tower` gives `tokyo-tower` and `東京タワー` gives an empty slug (the CLI exits `1`). With `--unicode` (`unicode: true`) they are kept, so `東京タワー 2026` gives `東京タワー-2026`.

Unicode mode keeps every letter and digit as Unicode, including accented Latin, Cyrillic and Greek: `Crème Brûlée` gives `crème-brûlée`. It lowercases with Unicode simple case mapping unless keep case is set.

## Limits of v1

- One Cyrillic table serves every language, so Ukrainian `и` gives `i` (not `y`) and Bulgarian `щ` gives `shch` (not `sht`): `Київ` gives `kiyiv`.
- Umlauts and rings take their base letter (`ä`→`a`, `ö`→`o`, `å`→`a`), not German or Scandinavian digraphs such as `ae`.
- Greek follows simplified ELOT 743: `αυ` and `ευ` always give `av` and `ev`, and `μπ` and `ντ` are not special.
- With keep case, a multi-letter spelling capitalizes its first letter only: `Ж` gives `Zh` and `Æ` gives `Ae`.
- There is no Unicode normalization. ASCII mode handles precomposed and decomposed accents alike, but Unicode mode keeps whichever form the input used.
- The length limit counts Unicode scalars, not bytes or grapheme clusters; a mid-word cut in Unicode mode can separate a letter from a combining mark that follows it.
- `&` is not spelled `and`; there are no stop words, no per-language rules and no duplicate-slug suffixes.
- Separators are `-` or `_` only.

## Data source and license

The transliteration tables in [`slugs/translit.blood`](slugs/translit.blood) were written for this project from the Unicode code charts and are covered by this project's MIT license; they copy no third-party table or ISO standard text. The Latin base letters were cross-checked against Unicode canonical decompositions. Case mapping and letter classes come at runtime from the Blood standard library (MIT), which reports Unicode 18.0.0 in Blood 0.0.24; no Unicode data files are bundled here. [`slugs/NOTICE`](slugs/NOTICE) records the same.

## Other Blood base libraries

- [blood-currency](https://github.com/coreyhaines31/blood-currency): looks up ISO 4217 currencies and their minor units, and rounds and formats an amount for a locale
- [blood-countries](https://github.com/coreyhaines31/blood-countries): normalizes country names and codes to ISO 3166 codes and lists states and provinces
- [blood-language-tags](https://github.com/coreyhaines31/blood-language-tags): parses and canonicalizes BCP 47 language tags and reports the language and script
- [blood-units](https://github.com/coreyhaines31/blood-units): converts and formats length, mass, volume, temperature, and data sizes
- [blood-holidays](https://github.com/coreyhaines31/blood-holidays): checks public holidays and business days for a country and adds a number of business days
- [blood-recurrence](https://github.com/coreyhaines31/blood-recurrence): parses an iCalendar RRULE and lists the dates it produces
- [blood-file-types](https://github.com/coreyhaines31/blood-file-types): identifies a file from its leading bytes and extension and returns the MIME type
- [blood-cron](https://github.com/coreyhaines31/blood-cron): parses a cron expression and returns the next run times
- [blood-test-data](https://github.com/coreyhaines31/blood-test-data): generates fake names, emails, addresses, and dates from a seed

## License

MIT. Copyright (c) 2026 Corey Haines. See [LICENSE](LICENSE).
