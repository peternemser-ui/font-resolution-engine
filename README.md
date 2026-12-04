# Font Resolution Engine

A CSS font-matching engine: given a page, decide **which font file actually draws each run of text** —
and be scored against what Chrome really did.

MIT licensed. Runs entirely offline on saved page snapshots. No network, no browser at test time, no
language model.

## The problem

Asking "what fonts does this page use?" is easy and almost useless. The CSS names a stack; the browser
paints something else. Between the declaration and the pixels sit:

- **`unicode-range` subsetting**, which splits one family across a dozen files, so which file paints a
  glyph depends on the character
- **`local()`**, which can hit a system font that differs per machine — the answer isn't a property of
  the page alone
- **synthetic bold and italic**, where no real weight exists and the browser fakes it, so the file used
  is not the one the CSS names
- **per-glyph fallback**, which is why a page can silently render in three typefaces the author never
  chose, usually at the exact characters that matter
- **variable fonts**, where one file serves weights the stack lists separately

The engine has to reproduce that resolution, per text run, from the page and its font files alone.

## The bar

Correctness here is decidable, which is the reason this problem is worth picking.

Chrome's DevTools Protocol reports, per node, the platform fonts it actually used and how many glyphs
each one drew. That is the oracle. Against a committed corpus of hand-written snapshots:

> **At least 95% of text nodes match Chrome's recorded platform fonts and per-font glyph counts, and
> every miss carries a reason code** — never a silent guess.

Chrome's output is recorded ahead of time and committed alongside each case, so the test suite needs no
browser and no network.

### Why the corpus is hand-written

System-font fallback depends on the operating system, so a corpus built from real sites would encode
whichever machine recorded it. Every case here is written by hand and ships only
[OFL](https://openfontlicense.org/)-licensed font files, which makes the ground truth reproducible and
keeps third-party pages out of the repository entirely.

## What is here today

The analysis modules extracted from Site Mechanic, a website-diagnostics product, where this work began:

| Module | Lines | What it does |
|---|---|---|
| `src/analyzers/fontAnalyzer.js` | 1,181 | Classifies the fonts a page references — system stacks, Google Fonts, self-hosted, icon fonts |
| `src/analyzers/fontLicensingDetector.js` | 779 | Identifies licence families and flags redistribution exposure |
| `src/analyzers/fontPairingAnalyzer.js` | 357 | Scores typographic pairing and hierarchy |
| `src/analyzers/advancedFontMetrics.js` | 337 | Metric extraction and comparison |

**These detect fonts by heuristic. They do not resolve them.** There is no `unicode-range` handling, no
`local()`, no cmap coverage test, no synthetic-styling logic anywhere in them — which is precisely the
gap this repository exists to close. They are published as the honest starting point, not as the answer.

The live-capture variant stays in the private product: it drives a headless browser, and this engine
works from snapshots instead.

## Planned work

1. **Corpus, recorded reference, comparison harness** — hand-written cases with OFL fonts, Chrome's CDP
   output recorded and committed, and a harness that reports per-node agreement.
2. **Family and `@font-face` matching** with weight and style, following the CSS font-matching
   algorithm rather than approximating it.
3. **`unicode-range` and per-glyph cmap fallback** — read real coverage from the font binary and decide
   per character.

Then: synthetic bold/italic, `local()`, variable axes, and accuracy tuning against the 95% bar.

## Third-party material

No font files, vendor assets or third-party code are included here. The source names typefaces,
foundries and services in order to *identify* them; those names are trademarks of their owners, used
nominatively, implying no affiliation. The test corpus ships only SIL Open Font License fonts, each
with its own licence file. See `NOTICE.md`.

## Licence

MIT — see `LICENSE`. Font files committed under `corpus/` carry their own OFL terms.
