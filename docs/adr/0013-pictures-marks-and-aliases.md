# 0013 — CP437's pictures, thirteen marks, and aliases

**Status**: Accepted
**Date**: 2026-12-23
**Extends**: [ADR 0011](0011-unicode-to-cp437-and-extension-glyphs.md) (its extension block grows from 2 cells to 46,
and its "no aliases" rule is relaxed)

## Context

ADR 0011 gave kashi a map from Unicode to cells and two glyphs CP437 lacks. It left CP437's pictures for the bytes
`0x01..0x1F` (☺ ♥ ♪ ► ↑ …) and all aliases for later, "when a consumer asks".

Consumers now show the gap. The agnos console decodes UTF-8 and maps it through kashi since agnos 1.57.18, and draws
'�' for whatever kashi can't answer. aethersafha draws a blank, dhancha and crab draw '?', puka draws nothing. The
window renderers of thoth and jalwa keep private tables that turn '—' into '-' and '•' into '·'; thoth's console table
draws '—' as '─' and '•' as '∙'.

What they can't draw is common. Counted over the tracked Markdown and Cyrius files of the repositories in
`~/Repos`, kashi included, without vendored `lib/` and generated `dist/` copies (2026-12-23):

| Character | Occurrences | Repositories |
|---|---|---|
| — | 319,000 | 168 |
| → | 82,000 | 167 |
| − (minus) | 32,000 | 139 |
| – | 25,000 | 160 |
| × | 23,000 | 162 |
| ⚠ | 20,000 | 117 |
| § | 18,000 | 138 |
| ³ | 4,100 | 76 |

'—' is in the string literals of 83 other repositories' programs, not only in comments and documents. (Tests and examples
are not counted.)

Three things limit the answer:

- **The freeze.** Bytes `0x20..0xFF` draw what they always did, and extension cells keep their glyphs once released.
  (1.4.0 also corrects 86 cells of the 8×8, a decision of its own: [ADR 0007](0007-cga-high-half-from-linux-pd.md),
  amendment.)
- **The freestanding boundary** (ADR 0001): constants and compares, no include, no heap.
- **Approval prompts.** Some programs draw a command and ask the user to approve it. If kashi answered '’' with the
  cell of `'`, or '−' with that of '-', two different commands would be drawn with exactly the same pixels.

## Decision

**Add 44 extension cells and 91 aliases to `kashi_cp437_from_unicode`. An alias is only allowed between codepoints that
are the same character, or the same shape in another size or line style, with β as the one exception. No codepoint past
ASCII ever answers a printable ASCII cell.**

361 codepoints map now: 95 ASCII, U+2302, CP437's high half (128), the extension block (46) and the aliases (91).

### 1. The new cells

| Cells | Glyphs | Source |
|---|---|---|
| `0x102..0x120` | CP437's 31 pictures, in the order of the bytes `0x01..0x1F`: ☺ ☻ ♥ ♦ ♣ ♠ • ◘ ○ ◙ ♂ ♀ ♪ ♫ ☼ ► ◄ ↕ ‼ ¶ § ▬ ↨ ↑ ↓ → ← ∟ ↔ ▲ ▼ | Linux's `font_8x16.c` and `font_8x8.c` (v6.12), the files kashi's high half cites; codepoints from the Unicode Consortium's `IBMGRAPH.TXT` |
| `0x121..0x12D` | — – − × ‘ ’ “ ” ● ✓ ✗ ⚠ ³ | drawn for kashi, below |

The **bytes** `0x01..0x1F` stay blank. A console reads them as control characters, and `kashi_glyph_encoded(0x07)` is
still `0`. The pictures are reachable by codepoint only.

The thirteen drawn glyphs, VGA 8×16 (rows 1 – 11; the others are blank):

```text
row  U+2014    U+2013    U+2212    U+00D7    U+2018    U+2019    U+201C
  1  ........  ........  ........  ........  .....##.  .###....  .##..##.
  2  ........  ........  ........  ........  ....##..  .###....  ##..##..
  3  ........  ........  ........  ........  ....###.  ..##....  ###.###.
  4  ........  ........  ........  ........  ....###.  .##.....  ###.###.
  5  ........  ........  ........  .##..##.  ........  ........  ........
  6  ........  ........  ........  ..####..  ........  ........  ........
  7  ........  ........  .######.  ...##...  ........  ........  ........
  8  ########  .######.  ........  ..####..  ........  ........  ........
  9  ........  ........  ........  .##..##.  ........  ........  ........
 10  ........  ........  ........  ........  ........  ........  ........
 11  ........  ........  ........  ........  ........  ........  ........

row  U+201D    U+25CF    U+2713    U+2717    U+26A0    U+00B3
  1  ###.###.  ........  ........  ........  ........  ..####..
  2  ###.###.  ........  ........  ........  ...#....  .##..##.
  3  .##..##.  ........  ......#.  #.....#.  ...#....  ....##..
  4  ##..##..  ........  .....##.  ##...##.  ..#.#...  .....##.
  5  ........  ..####..  .....##.  .##.##..  ..#.#...  .##..##.
  6  ........  .######.  ....##..  ..###...  .#.#.#..  ..####..
  7  ........  .######.  ....##..  ..###...  .#.#.#..  ........
  8  ........  .######.  #..##...  .##.#...  #..#..#.  ........
  9  ........  .######.  ##.##...  ##..##..  #.....#.  ........
 10  ........  ..####..  .###....  #....##.  #..#..#.  ........
 11  ........  ........  ..#.....  ......#.  #######.  ........
```

CGA 8×8 (rows 0 – 6):

```text
row  U+2014    U+2013    U+2212    U+00D7    U+2018    U+2019    U+201C
  0  ........  ........  ........  ........  .....##.  .###....  .##..##.
  1  ........  ........  ........  .##..##.  ....##..  ..##....  ##..##..
  2  ........  ........  ........  ..####..  ....###.  .##.....  ###.###.
  3  ........  ........  .######.  ...##...  ........  ........  ........
  4  ########  .######.  ........  ..####..  ........  ........  ........
  5  ........  ........  ........  .##..##.  ........  ........  ........
  6  ........  ........  ........  ........  ........  ........  ........

row  U+201D    U+25CF    U+2713    U+2717    U+26A0    U+00B3
  0  ###.###.  ........  ......#.  #.....#.  ...#....  .####...
  1  .##..##.  ..####..  .....##.  ##..##..  ..#.#...  ....##..
  2  ##..##..  .######.  ....##..  .####...  .#.#.#..  ..###...
  3  ........  .######.  #...##..  ..##....  .#.#.#..  ....##..
  4  ........  .######.  ##.##...  .####...  #.....#.  .####...
  5  ........  .######.  .###....  ##..##..  #..#..#.  ........
  6  ........  ..####..  ..#.....  #....##.  #######.  ........
```

- The 9×16 font derives from the 8×16 as before, with column 9 blank.
- Each new glyph differs from every other one in its font, with one exception: in the 8×8, '—' is the same full line on
  row 4 as '─'. The difference is not always large: '−' is 1 pixel from '-', '’' is 1 or 2
  from `'`, and '–' is '-' one pixel narrower and one row lower. At normal size they look the same unless they stand
  side by side. The ASCII cells leave no room for more: '-' is already seven pixels wide, and `'` already has a comma's
  tail. Other drawings were tried and were no clearer. ('─' was already 1 pixel from '-' in the 8×16.)
- In the 8×8, Linux's ♠ and § are not the drawings in the CGA card's character ROM; the other 29 are. The 8×8 font in
  the IBM PC's BIOS also draws ♣ and ☼ differently.
- '—' is as wide as the cell, so two of them join at an 8-pixel advance. In the 9×16, and in an 8-wide font drawn 9
  pixels apart, they leave a one-pixel gap: column 9 repeats only for CP437's box cells (ADR 0006).

### 2. The aliases

| Codepoints | Drawn as | Why |
|---|---|---|
| U+03BC μ, U+2126 Ω, U+212B Å, U+22C5 ⋅ | `0xE6` µ, `0xEA` Ω, `0x8F` Å, `0xFA` · | the same character, or for ⋅ the same centred dot, under a second codepoint |
| U+03B2 β | `0xE1` ß | IBM's cell serves both; the one look-alike (below) |
| ▶ ▸, ◀ ◂, ▴, ▾, ◆ | ► ◄ ▲ ▼ ♦ | the same shape in another size |
| ✔, ✘ | ✓, ✗ | the same mark, bolder |
| 77 heavy, dashed, rounded and mixed box lines (U+2501..U+254F, U+256D..U+2570, U+257C..U+257F) | the light line with the same arms | the same line in another weight |

- **β on ß.** 'ß' and 'β' are different letters. The cell was drawn to serve both, and Linux's console map, kbd's and
  Microsoft's `437.txt` all send U+03B2 there. It is the only exception to the rule.
- **Heavy lines become light, not double.** The console world leans the other way: 61 of kbd's fonts share one glyph
  between '━' and '═', and the header of `cp437.uni` says thick lines "probably should be replaced with double-line
  ones". But 28 of the 46 joints that mix heavy and light arms have no single/double counterpart in CP437. Double
  would leave those blank or make lines that don't meet. With light every box closes. thoth's own table does the same.
- **Diagonals and half lines** (U+2571..U+257B) have no cell to stand for them and stay `0`.

### 3. The lookup

- The 128-entry reverse index, its order and the search are unchanged. Consumers' tests read `kashi_cp437_n` and
  expect 128, and an index entry has one byte for the cell, which can't hold `0x100`.
- The new codepoints are compared after the search has missed. Two ranges hold no high-half codepoint and skip the
  search: U+2000..U+203F (dashes, quotes, '•', '…') and everything above U+25A0.
- Every alias answers a constant. None looks its target up through the public function: with an empty index that would
  recurse without end, which a prototype did.
- Before `kashi_font_init` the extension block and its aliases resolve. Aliases of high-half cells answer `0`, as those
  cells do.

## Consequences

- **Positive** — one tested table instead of private ones, and the agnos console draws '—', '→' and '✓' where it drew
  '�'.
- **Positive** — the new cells and aliases change nothing that drew before: of the 678 lines of 1.3.1's glyph sheet, only the
  86 cells ADR 0007's amendment corrects are different.
- **Negative** — every program that links the core gets 2,464 B more storage and 5,240 B more code. agnos keeps 7,712 B
  less headroom under its image ceiling (683,768 → 676,056 B). Sizes and times are in [`docs/benchmarks.md`](../benchmarks.md).
- **Negative** — a codepoint that has no glyph costs more to look up, since it is compared with the new list first. So
  does '⌂', which used to be answered before the search.
- **Negative** — the map is no longer the inverse of one published codec. The suite keeps its own table of all 361, and
  the release was compared with one built from Python's `cp437` codec, `IBMGRAPH.TXT` and Unicode's character names.
- **Negative** — tests in aethersafha, dhancha and thoth state the old answers and need an edit when those repositories
  take 1.4.0. The CHANGELOG lists them.
- **Neutral** — a fold like thoth's turns '’' into `'` on purpose. A program that drops its own fold for kashi's map
  sees '’' drawn as itself. That is better on a prompt that shows a command, and different from before.
- **Neutral** — the map is **not a security boundary**. A program can tell '’' from `'` by its cell. A reader at normal
  size can't be expected to. A prompt that guards something should mark or refuse what isn't plain ASCII.
- **Neutral** — a later minor may draw an aliased codepoint its own glyph, such as a real '━'. Its cell changes then,
  and `docs/api/core.md` says so.

## Alternatives considered

- **Draw '–', '‘' and '−' with the ASCII glyphs**, as thoth and jalwa do for the quotes, their window renderers
  for '–', and thoth's console table for '−'. No new cells needed for them, and the shapes
  are close. Rejected for the approval prompts above.
- **Superscripts and subscripts** beyond '³' (⁻ ⁰ ¹ ⁴ – ⁹ ⁺ ₀ ₁ ₂). About 29,000 occurrences. '³' is here because
  it completes CP437's '²'. The rest are a set of their own, booked in the roadmap.
- **✅ ⛔ ⭐**: common in documents, but terminals give them two columns. One cell would break the alignment.
- **✕ and ✖.** By name they are multiplication signs, in use they are crosses. No console or fallback table we
  checked (Linux, kbd, Microsoft, glibc) has a glyph or a substitute for them; Unicode's names list only
  cross-references ✕ with ×.
- **Dropping accents or meaning** (À → A, © → C), as the Linux console does. It loses information, and it answers an
  ASCII cell for something that isn't ASCII.
- **Put the pictures on their own bytes** `0x01..0x1F`. It would change what `kashi_glyph_encoded` and every byte
  consumer see for control characters, and `KASHI_GLYPH_FIRST` is frozen at `0x20`.
- **A bigger index** holding every codepoint. It needs two bytes per cell, and changes `kashi_cp437_n`, which consumers'
  tests read.
