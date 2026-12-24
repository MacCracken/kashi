# Loading BDF fonts at runtime

> **Last Updated**: 2026-12-23 (1.5.0 — glyphs with their own box, metrics, streams; 1.3.1 — comments after the rows, lost lines; 1.2.1 — the consumer include; 0.7.0)

The **library face** (`src/lib.cyr`; consumers vendor it as `lib/kashi.cyr` from `dist/kashi.cyr`) can import [BDF][bdf] (Bitmap
Distribution Format) source files at runtime alongside the PSF1/PSF2
path — same runtime registry, same codepoint-addressed accessors. BDF
is the de-facto X11 source format for bitmap fonts (Terminus, Spleen,
Tamzen, Cozette, Unifont all ship as BDF first). The freestanding core
(`src/font_data.cyr`) does **not** get this path; only the library
face does. Design rationale: [ADR 0008](../adr/0008-bdf-import.md) and, for
glyphs with their own box, [ADR 0014](../adr/0014-own-boxes-metrics-and-streams.md).

[bdf]: https://en.wikipedia.org/wiki/Glyph_Bitmap_Distribution_Format

## Loading

Start the file with `include "lib/kashi.cyr"` (`"src/lib.cyr"` inside this
repo). These lines belong inside a function, after `alloc_init()`:

```cyrius
# From a file:
var id = kashi_load_bdf_file("/usr/share/fonts/X11/misc/terminus-bold-12.bdf");
if (id < 0) {
    # 0 - KASHI_EFORMAT / 0 - KASHI_EINVAL — malformed, unsupported, or unreadable
    return 1;
}

# Or from a buffer you already hold (e.g. an embedded asset):
var id2 = kashi_load_bdf(buf, len);
```

**Return convention**: success is a `font_id ≥ KASHI_RT_FONT_BASE`;
failure is a **negative** `0 - <code>` (`KASHI_EINVAL` for bad args /
unreadable file, `KASHI_EFORMAT` for malformed / unsupported /
truncated BDF). Always check `if (id < 0)`.

The runtime registry that holds BDF-loaded fonts is the same one PSF
populates — loaded ids are interleaved across formats in load order.

## Reading glyphs

BDF fonts plug into the same codepoint-addressed accessors as PSF:

```cyrius
var rows = kashi_rt_font_height(id);
var w    = kashi_rt_font_width(id);
var n    = kashi_rt_font_count(id);

var row = 0;
while (row < rows) {
    var bits = kashi_font_row(id, codepoint, row);   # leading row byte
    row = row + 1;
}
```

For wide fonts (`width > 8`), use the byte-position accessor exactly as
the PSF guide describes — `kashi_rt_font_stride(id)` reports bytes/row;
`kashi_font_row_byte(id, cp, row, bi)` reads one byte of a wider row.
See [loading-psf-fonts.md](loading-psf-fonts.md#wide-glyph-fonts-050)
for the pattern (it's identical for BDF).

**To put the glyphs on a line of text**, use the font's metrics: a BDF can be
proportional, and its cells can overlap. [Laying out
text](../api/accessors.md#laying-out-text) has the formula. A terminal that
wants cells side by side should ask [whether the font is a plain
grid](../api/accessors.md#is-this-font-a-plain-grid).

> **Addressing**: `kashi_font_row` / `kashi_font_ptr` resolve the
> codepoint through the BDF font's `ENCODING` map (built at load time).
> An unencoded codepoint returns `0` (blank), never a wild read.

## What kashi accepts (the BDF subset)

Bitmap fonts with a cell of at most 32 × 32 pixels, fixed-pitch or
proportional. Specifically:

- **`STARTFONT`** at the first non-blank line (any 2.x version).
- **`FONTBOUNDINGBOX w h xoff yoff`** with `1 ≤ w ≤ 32`, `1 ≤ h ≤ 32`.
- **`CHARS n`** with `1 ≤ n ≤ 65536`.
- A **`STARTPROPERTIES`/`ENDPROPERTIES`** block, if present. kashi reads
  `FONT_ASCENT` and `FONT_DESCENT` from it (1.5.0) and skips the rest.
- One **`STARTCHAR..ENDCHAR`** block per glyph, each carrying
  `ENCODING <int>`, `BBX w h xoff yoff`, `BITMAP` + `h` hex-byte rows,
  `ENDCHAR`, and `DWIDTH <int>` for its advance. Order within the block is
  flexible.
- Any unrecognized lines inside or outside glyph blocks (`FONT`,
  `SIZE`, `SWIDTH`, `COMMENT`, `FONT_NAME`, …) are skipped.
  Between a glyph's first `BITMAP` row and its `ENDCHAR` the rules are
  tighter: see *Strictness*.

### Glyphs with their own box

Every glyph of a loaded font has the same cell: the font's `FONTBOUNDINGBOX`.
A glyph's own `BBX w h xoff yoff` may be smaller, and then says where in the
cell its rows go. Until 1.5.0 such a font was refused.

```
FONTBOUNDINGBOX 8 10 0 -2      the cell: 8 wide, 10 high, 2 rows below the baseline

STARTCHAR comma
ENCODING 44
DWIDTH 4 0                     the pen moves 4 pixels
BBX 2 3 1 -2                   2 wide, 3 high, 1 right of the pen, from 2 below the baseline
BITMAP
C0                             -> cell row 7: 01100000
40                             -> cell row 8: 00100000
80                             -> cell row 9: 01000000
ENDCHAR
```

- **Ink outside the cell** makes the whole font `KASHI_EFORMAT`, because it
  could only be lost. Blank pixels may lie outside.
- **A box of width or height 0** is a blank glyph, with no `BITMAP` rows.
- **Rows** need an even number of hex digits. Too few bytes are filled with
  blanks, too many are dropped.
- **A box is at most 32 × 32**, like the cell.
- The low-level `kashi_bdf_next_glyph` still takes only glyphs whose box is
  the cell ([`../api/parsers.md`](../api/parsers.md)).

### `ENCODING -1` glyphs are skipped

A BDF may carry named glyphs with no codepoint (`ENCODING -1`). kashi
drops these entirely — they're neither in the glyph store nor in the
codepoint→glyph map. The runtime font's `kashi_rt_font_count` reports
the **kept** count, which may be less than the declared `CHARS n`.

### File-size cap

`kashi_load_bdf_file` takes a regular file of at most **4 MiB**
(`KASHI_BDF_FILE_CAP`). BDF is verbose text (~8–16× a PSF of the same
font), and 4 MiB covers every console BDF in the wild plus most
display BDFs. A larger file is rejected (`0 - KASHI_EINVAL`). Until
1.3.0 it was cut at the cap and loaded as a partial font. A FIFO, tty or
device path is refused too; see
[`../api/loading.md`](../api/loading.md#reading-font-files).

For a larger file or a pipe, use `kashi_load_bdf_stream` (1.5.0), which reads
through a function you give it. GNU Unifont (9.4 MB) loads this way, in a
fraction of its size: see [Loading from a
stream](../api/loading.md#loading-from-a-stream).

### Strictness

Two audits found BDFs that loaded wrong instead of failing. Each of these
is now `0 - KASHI_EFORMAT`:
- **A font without its `ENDFONT` line** (1.3.0). A file cut short used to
  load the glyphs before the cut.
- **A line after a glyph's `BITMAP` rows that is not `ENDCHAR`** (1.3.0),
  such as an extra row. Blank and `COMMENT` lines may stand there, but not
  between the rows. (1.3.0 itself refused the comment as well.)
- **A `STARTCHAR` or `ENDFONT` inside a glyph, or an `ENDFONT` before the
  first glyph** (1.3.1). The file has lost lines. It used to load, with one
  glyph's codepoint drawing the next glyph's bitmap.
- **A number with trailing characters** (1.3.0). `ENCODING 0x41` used to
  load as U+0000.
- **A repeated `STARTFONT`, `FONTBOUNDINGBOX` or `CHARS`** (1.3.0).

When two glyphs carry the same `ENCODING`, the later one (the higher
glyph index) wins.

## Minimal example BDF

A small complete BDF:

```
STARTFONT 2.1
FONTBOUNDINGBOX 8 8 0 0
CHARS 1
STARTCHAR A
ENCODING 65
BBX 8 8 0 0
BITMAP
18
24
42
7E
42
42
42
00
ENDCHAR
ENDFONT
```

After `kashi_load_bdf` of the above:

```cyrius
kashi_font_row(id, 0x41, 0);   # -> 0x18
kashi_font_row(id, 0x41, 3);   # -> 0x7E
kashi_font_row(id, 0x41, 7);   # -> 0x00
kashi_font_row(id, 0x42, 0);   # -> 0 (unmapped — 'B' isn't in this font)
```

## Limits and posture

- **Width 1–32, height 1–32** (matching the PSF parser's caps).
- **Glyph count ≤ 65,536** (declared via `CHARS`).
- **Validation-first**: header keywords, geometry, glyph count, and
  each glyph's BBX are checked before the BITMAP hex is read. The
  parser (`src/font_bdf.cyr`) is heapless and dependency-free
  (`cyrius vet` reports "no dependencies"), and is fuzzed in
  `tests/kashi.fcyr`: 6,000 rounds of random bytes and of generated fonts
  that are mutated, truncated or both, and 4,000 valid generated fonts whose
  every answer is checked, 3,000 of them with own boxes.
- Loaded fonts own a copy of their glyph bytes — the source buffer is
  free to reuse after loading. The runtime registry's bump allocator
  does not individually free per-font storage.

## Picking between PSF and BDF

| | PSF | BDF |
|---|---|---|
| **Format** | binary, packed | text, verbose |
| **Source size** | tight | ~10× of PSF for the same font |
| **Loaded via** | `kashi_load_psf*` | `kashi_load_bdf*` |
| **File cap** | 256 KiB | 4 MiB |
| **Unicode table** | PSF1 LE-u16 / PSF2 UTF-8 (separate table) | per-glyph `ENCODING <int>` lines |
| **Ligatures** | yes — `kashi_font_seq_glyph` (ADR 0005) | no |
| **Glyph boxes** | uniform | placed in the font's cell (ADR 0014) |
| **Advance, baseline** | not in the format | `DWIDTH`, `FONT_ASCENT`, `FONT_DESCENT` |
| **Use when** | shipping the font compiled-in or to a kernel | loading from an X11 source distribution |

If you have a font available in both formats, prefer PSF — smaller
files, slightly faster parse. Use BDF when the upstream only ships
source (Terminus distributes both; Unifont's primary form is BDF).
