# Banglish for Typst

**Type Bangla in Roman letters (`ami`), get a proper Bangla PDF (আমি).**
A tiny, dependency-free tool for Linux terminals and Android (Termux) that
turns Banglish into Bangla for [Typst](https://typst.app) documents. Free software, GPL-3.0-or-later.

```typst
= amar prothom dolil

ami bhat khai| tumi kOthay?
#en[Typst] diye bangla lekha ekodom sohoj|
```

compiles to a PDF that reads:

> **আমার প্রথম দলিল**
> আমি ভাত খাই। তুমি কোথায়?
> Typst দিয়ে বাংলা লেখা একদম সহজ।

বাংলা নির্দেশিকা: [README.bn.md](README.bn.md) · Font help: [docs/FONTS.md](docs/FONTS.md) · Typing rules: [docs/SPEC.md](docs/SPEC.md)

## Why

Writing Bangla documents on Linux usually means a heavy word processor or a GUI
input method, which is slow and clunky on low-spec machines and phones. LaTeX and
Typst show a better way: plain text in, PDF out. Banglish for Typst adds the missing
piece: you keep Typst's syntax exactly as it is, and only the words you write are
Banglish. It needs only a terminal and a few hundred kilobytes.

## Features

- **Typst stays Typst.** Code, math (`$...$`), raw text, comments, strings, labels,
  references and URLs are never touched; only prose is converted.
- **Conjuncts (যুক্তাক্ষর)** and **conjunct analysis** for grammar assignments (ক্ষ = ক্ + ষ).
- **`#en[...]`** keeps English; plain digits become ০-৯; `|` is the danda (।).
- **Multi-file projects** with `#include`, a **user dictionary** for names and loanwords.
- **Warnings instead of guessing**: likely typos are reported with file, line and column.
- **Fonts included** (Noto Sans / Serif Bengali), so a fresh install just works.
- **Avro-style typing**, so Avro users feel at home (a few details differ, see below).
- `bt` helper: `init`, `compile`, `watch`, `check`, `fonts`, `doctor`.

It is not an input method and not a GUI. Typst and Avro are separate projects; this
tool is not affiliated with either.

## Install

Requirements: a C99 compiler, `make`, and [Typst](https://github.com/typst/typst/releases).

```sh
# from a release tarball
tar xzf banglish-0.1.0.tar.gz
cd banglish-0.1.0

# or from git
# git clone <this repository's URL> && cd <folder>

./install.sh        # builds, tests, installs, then checks your setup
```

`install.sh` installs into `$PREFIX` (Termux sets it) or `~/.local`; use
`PREFIX=/usr/local ./install.sh` to choose. Remove with `make uninstall`.

| System | Install Typst |
|---|---|
| Termux | `pkg install typst` |
| Debian / Ubuntu | release binary or `cargo install typst-cli` (may not be packaged) |
| Arch | `sudo pacman -S typst` |
| Fedora | `sudo dnf install typst` |
| Alpine | `apk add typst` |

**Fonts are included.** Noto Sans Bengali and Noto Serif Bengali (SIL Open Font
License) are installed with the tool and used automatically. To use another font,
see [docs/FONTS.md](docs/FONTS.md), a step-by-step guide for beginners (`bt fonts`
lists what Typst can use).

> **Tested on:** Termux (Android), Arch Linux (btw), Alpine Linux (the distro I am using on my laptop), Fedora KDE Plasma 44, so far. The other rows come from package
> documentation and package names change; please open an issue if something needs
> correcting. `bt doctor` checks your whole setup.

## Quick start

```sh
mkdir mybook && cd mybook
bt init                 # creates banglish.typ and main.typ
bt compile main.typ     # creates main.pdf
```

More: `bt watch main.typ` rebuilds on every save, `bt check main.typ` shows warnings
only, `bt init assignment` creates a grammar-assignment template, `bt doctor` checks
Typst and fonts.

## Typing guide

### Vowels

| Type | Alone | After a consonant |
|---|---|---|
| `o` | অ | (nothing: the inherent o) |
| `a` | আ | া |
| `i` | ই | ি |
| `I` / `ii` | ঈ | ী |
| `u` | উ | ু |
| `U` / `uu` | ঊ | ূ |
| `e` | এ | ে |
| `OI` | ঐ | ৈ |
| `O` | ও | ো |
| `OU` | ঔ | ৌ |
| `rri` | ঋ | ৃ |

`boi` = বই, `bou` = বউ, `bOIshakh` = বৈশাখ, `bhalO` = ভালো.

### Consonants and signs

| | | | | |
|---|---|---|---|---|
| `k` ক | `kh` খ | `g` গ | `gh` ঘ | `Ng` ঙ |
| `c` `ch` চ | `chh` ছ | `j` জ | `jh` ঝ | `NG` ঞ |
| `T` ট | `Th` ঠ | `D` ড | `Dh` ঢ | `N` ণ |
| `t` ত | `th` থ | `d` দ | `dh` ধ | `n` ন |
| `p` প | `ph` `f` ফ | `b` ব | `bh` `v` ভ | `m` ম |
| `z` য | `r` র | `l` ল | `sh` শ | `Sh` ষ |
| `s` স | `h` হ | `R` ড় | `Rh` ঢ় | `y` য় |
| `ng` ং | `^` ঁ | ``t` `` ৎ | `:` ঃ (between letters) | |

Examples: `bangla` বাংলা, `cha^d` চাঁদ, `du:kho` দুঃখ, `rriShi` ঋষি, ``bidyut` `` বিদ্যুৎ.

### Conjuncts (যুক্তাক্ষর)

- Two consonants in a row join automatically: `bondhu` = বন্ধু, `uttor` = উত্তর.
- Put `o` between consonants to keep them apart: `bolochhi` = বলছি, but `bolchhi` = বল্ছি.
- `kkh` = ক্ষ, `GG` = জ্ঞ. After a consonant, `y` = ্য and `w` = ্ব: `byobohar` = ব্যবহার, `swadhIn` = স্বাধীন.
- Remember `j` = জ and `z` = য: `zuktakkhor` = যুক্তাক্ষর.

### Conjunct analysis (for grammar assignments)

| Type | Get |
|---|---|
| `kkh = k,, + Sh` | ক্ষ = ক্ + ষ |
| `GG = j,, + NG` | জ্ঞ = জ্ + ঞ |
| `,,r` `,,y` | ◌্র ◌্য |
| `%a %i %e %O` | ◌া ◌ি ◌ে ◌ো |

`,,` is an explicit hasanta; a space always stops joining; `%` plus a vowel
gives a stand-alone kar (shown on a dotted circle, as in grammar books).

### Punctuation, digits, quotes

- `|` = ।   `||` = ॥   `.` and `,` `?` `!` `;` `...` are never changed
- `:` stays a colon unless it sits between two letters (`du:kho`)
- digits become Bengali: `2026` = ২০২৬; `%T 500` = ৳ ৫০০
- type quotes normally (`"..."`, `'...'`); Typst makes them curly. A `'` between
  two letters is a breaker: `bon'go` = বনগ (not বং)

### In Typst files

- `#en[...]` (or `#e[...]`) keeps its content as English; `#bn("ami")` converts one string
- Everything in `[...]` content blocks is converted, e.g. `#strong[amar nam]`
- A line-start list marker like `1.` keeps ASCII digits so Typst lists keep working
- `#include "chapter.typ"` files are converted too; `#import` files (libraries) are not.
  To skip an included file, start it with `// banglish: off`
- Dictionary: lines like `Linux ==> লিনাক্স` in `banglish.dict` next to your
  document (or `banglish -d file`). See `examples/banglish.dict.example`

### Warnings

`banglish` warns (with file, line and column) instead of guessing:

- a capital `T D N R O I U Sh` at the start of a sentence: `Tumi` = টুমি, so write `tumi`
- an unmapped letter such as `q`, an unclosed `#en[`, `[`, string, backtick or `$`

`bt check main.typ` shows them without writing files; `banglish --strict` makes them errors.

## Troubleshooting

- *unknown font family* from Typst: the font name is wrong or the font was not found. Run `bt doctor` and `bt fonts`, and see [docs/FONTS.md](docs/FONTS.md).
- *unknown variable: en*: your file lacks `#import "banglish.typ": *`. Run `bt init`.
- A word came out wrong: check `o` between consonants, `j`/`z`, `boi`/`OI`, and capitals.
- A chapter shows raw Banglish: it must be pulled in with `#include` (not `#import`).

## Status and ideas

Version 0.1.0 covers the typing rules in [docs/SPEC.md](docs/SPEC.md), Typst-aware
conversion, multi-file projects, dictionaries and the `bt` helper. Ideas for later:
warnings for a stray `,,` or `%`, a `j`/`z` check for common words, static (non-variable)
bundled fonts for true bold, and verified install notes for more distributions.

## Repository layout

```
src/        the converter (C99): banglish.c (engine), typst.c (Typst-aware), main.c (CLI)
bin/bt      the helper script (POSIX sh)
typst/      banglish.typ and assignment.typ, the Typst-side library and template
examples/   starter project, assignment example, dictionary example
fonts/      bundled Noto Bengali fonts and their licence
tests/      golden tests and shell tests (run with: make test)
docs/       SPEC.md (typing rules), FONTS.md / FONTS.bn.md (font guides)
```

## Contributing

Bug reports and pull requests are welcome. The most useful report is a **word that came
out wrong**: add a line `input ==> expected` to `tests/golden.txt` (or
`tests/golden_typst.txt` for Typst-mode cases), run `make test`, and open an issue or
pull request. Keep the code C99 with no dependencies, and shell scripts POSIX `sh`
(they should run under dash and BusyBox). Checking the install steps on another
distribution is a great first contribution.

## License

Copyright (C) 2026 Mushfiqur Rahman. GNU General Public License v3.0 or later (see
`LICENSE`). The bundled Noto fonts are separate works under the SIL Open Font License
1.1 (see `NOTICE` and `fonts/OFL.txt`). Documents and PDFs you make with it are yours;
the output of the program is not covered by the GPL. A copy of `banglish.typ` in your
project keeps its own license header.

Inspired by Avro Phonetic, LaTeX and Typst.
