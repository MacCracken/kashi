# Loading PCF fonts at runtime

> **Last Updated**: 2026-12-23 (1.5.0 — glyphs with their own box, metrics, streams; 1.3.1 — `.pcf.gz`, what 4 MiB holds, Unifont, the padded last table; 1.2.1 — the consumer include; 0.7.1)

The **library face** (`src/lib.cyr`; consumers vendor it as `lib/kashi.cyr` from `dist/kashi.cyr`) can import [PCF][pcf] files
(Portable Compiled Format — X11's compiled binary bitmap font). PCF
is what `bdftopcf` produces and what X servers actually load at
runtime; many distributions ship bitmap fonts (Terminus, Spleen,
Tamzen, Cozette) as PCF only. The freestanding core
(`src/font_data.cyr`) does **not** get this path. Design rationale:
[ADR 0009](../adr/0009-pcf-import.md) and, for per-glyph metrics,
[ADR 0014](../adr/0014-own-boxes-metrics-and-streams.md).

[pcf]: https://en.wikipedia.org/wiki/Portable_Compiled_Format

## Loading

Start the file with `include "lib/kashi.cyr"` (`"src/lib.cyr"` inside this
repo). These lines belong inside a function, after `alloc_init()`:

```cyrius
# From a file:
var id = kashi_load_pcf_file("/usr/share/fonts/X11/misc/ter-u14n.pcf");
if (id < 0) {
    # 0 - KASHI_EFORMAT / 0 - KASHI_EINVAL — malformed, unsupported, or unreadable
    return 1;
}

# Or from a buffer you already hold (e.g. an embedded asset):
var id2 = kashi_load_pcf(buf, len);
```

**Decompress first.** Distributions usually install PCF fonts as
`.pcf.gz`. kashi reads the raw PCF only (`gunzip` it); a compressed file is
`0 - KASHI_EFORMAT`.

**Return convention**: success is a `font_id ≥ KASHI_RT_FONT_BASE`;
failure is a **negative** `0 - <code>` (`KASHI_EINVAL` for bad args /
unreadable file, `KASHI_EFORMAT` for malformed / unsupported PCF).
Same shape as PSF and BDF.

## Reading glyphs

PCF fonts plug into the same codepoint-addressed accessors as PSF
and BDF:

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

For wide fonts (`width > 8`), use the byte-position accessor exactly
as the PSF guide describes — `kashi_rt_font_stride(id)` reports
bytes/row; `kashi_font_row_byte(id, cp, row, bi)` reads one byte of
a wider row.

**To put the glyphs on a line of text**, use the font's metrics: many PCFs are
proportional. [Laying out text](../api/accessors.md#laying-out-text) has the
formula. A terminal that wants cells side by side should ask [whether the font
is a plain grid](../api/accessors.md#is-this-font-a-plain-grid).

**Check the encoding.** kashi takes a PCF's codes as Unicode. A font named
`…-iso10646-1`, `…-iso8859-1` or `…-iso646…` fits that. Others (KOI8-R, JIS,
`fontspecific` symbols) load, but their glyphs answer to the wrong codepoints
until you [attach a table](../api/attach.md).

> **Addressing**: `kashi_font_row` / `kashi_font_ptr` resolve the
> codepoint through the font's `PCF_BDF_ENCODINGS` table (built at
> load time). An unencoded codepoint returns `0` (blank), never a
> wild read.

> **Canonical bytes**: regardless of the source PCF's byte/bit order,
> the runtime glyph store always holds the kashi convention — byte 0
> of each row = leftmost 8 pixels, bit 7 = leftmost pixel. The
> parser canonicalizes on load (scan-unit byte swap + bit reverse as
> needed).

## What kashi accepts (the PCF subset)

Bitmap fonts whose glyphs fit one cell of at most 32 × 32 pixels, fixed-pitch
or proportional. Specifically:

- **Magic** `0x01 'f' 'c' 'p'` (the X11 `PCF_FILE_VERSION` u32).
- **Table-of-contents** with up to 64 entries.
- **Required tables**: `PCF_METRICS` (0x04), `PCF_BITMAPS` (0x08),
  `PCF_BDF_ENCODINGS` (0x20). Any missing → `KASHI_EFORMAT`.
- **Optional table**: `PCF_ACCELERATORS` (0x02), for the line's ascent and
  descent (1.5.0). It counts only between the TOC and `PCF_METRICS`, where
  `bdftopcf` puts it.
- **Ignored tables**: `PCF_PROPERTIES`,
  `PCF_INK_METRICS`, `PCF_SWIDTHS`, `PCF_GLYPH_NAMES`,
  `PCF_BDF_ACCELERATORS`. Their TOC entries are walked past without
  parsing the bodies.

### Glyphs with their own box

A PCF gives each glyph `(left_sb, right_sb, char_width, ascent, descent)`: a
box around its ink, `right_sb - left_sb` wide and `ascent + descent` high,
where it lies from the pen, and its advance. Since 1.5.0 they may differ from
glyph to glyph. Until then such a font was refused.

- **The cell** is the smallest box around all of them, and every glyph is
  placed in it. It must fit 32 × 32, or the font is `KASHI_EFORMAT`.
- **A glyph without an area** (a space) is blank and does not count for the
  cell.
- The cell is often smaller than the one of the BDF the PCF was made from,
  because a PCF does not keep the BDF's `FONTBOUNDINGBOX`. The text drawn is
  the same.
- The low-level `kashi_pcf_parse_header` still takes uniform metrics only
  ([`../api/parsers.md`](../api/parsers.md)).

### Both compressed and uncompressed metrics

The METRICS table's two on-disk layouts are both supported:
- **Compressed** (`format & 0x100` set): 5 bytes/glyph, each field
  biased by `+0x80`. Modern `bdftopcf` produces this.
- **Uncompressed** (`format & 0x100` clear): 12 bytes/glyph,
  i16 fields in the table's byte order.

### All four byte-order × bit-order combos

PCF can be stored LSB-byte / MSB-byte and LSB-bit / MSB-bit
(format byte bits 2 and 3). On load, the parser canonicalizes to
MSB-bit / 1-byte-stride form:

1. **Scan-unit byte swap** if `byte_order != bit_order`.
2. **Bit-reverse each byte** if `bit_order != MSB`.

After this, byte 0 of each row holds the leftmost 8 pixels with bit
7 = leftmost. Matches kashi's existing convention for built-ins,
PSF, and BDF.

The parser requires `glyph_pad >= scan_unit` so the per-row
byte-swap stays within row boundaries; pathological PCFs with
smaller `glyph_pad` than `scan_unit` are rejected with
`KASHI_EFORMAT`. Real PCFs all satisfy this.

### Geometry caps

- **Width 1–32, height 1–32** (matching PSF and BDF caps).
- **Glyph count ≤ 65,536**.
- **TOC ≤ 64 entries** (real PCFs have 5–10).
- **Every required table ends inside the file.** A writer that rounds the
  TOC's size of its *last* table up to 4 bytes, but does not write the
  padding, produces a file that ends 1 – 3 bytes early. If that table is
  `PCF_BDF_ENCODINGS`, libXfont2 and FreeType load the font and kashi
  refuses it. `bdftopcf`'s output is not affected (it ends in a table
  kashi ignores). Padding the file to a multiple of 4 bytes fixes it.

### File-size cap

`kashi_load_pcf_file` takes a regular file of at most **4 MiB**
(`KASHI_PCF_FILE_CAP`). PCF is binary and ~10× denser than BDF:
4 MiB holds about 45,000 glyphs of 16×16 in `bdftopcf`'s default layout.
A larger file is rejected (`0 - KASHI_EINVAL`)
— since 1.3.0; until then it was cut at the cap and loaded. A FIFO, tty
or device path is refused too; see
[`../api/loading.md`](../api/loading.md#reading-font-files).

For a larger file or a pipe, use `kashi_load_pcf_stream` (1.5.0): see [Loading
from a stream](../api/loading.md#loading-from-a-stream). Unless the font is
small, it needs the tables in `bdftopcf`'s order.

## Limits and posture

- **Validation-first**: magic, TOC, table bounds, glyph boxes,
  glyph_count consistency across METRICS and BITMAPS — all checked
  before any glyph byte is read. Since 1.3.1 so is every glyph's offset,
  and that the encodings map something, so a font in a buffer that cannot load
  allocates nothing. (`kashi_load_pcf_file` keeps the bytes it read. A stream's glyphs come before its encodings, so a stream
  that is refused can have used memory:
  [Loading from a stream](../api/loading.md#loading-from-a-stream).)
- The parser (`src/font_pcf.cyr`) is heapless and dependency-free
  (`cyrius vet` → "no dependencies").
- Fuzzed in `tests/kashi.fcyr` (5,000 rounds of random bytes and of
  generated fonts that are mutated, truncated or both, and 1,500 valid
  generated fonts whose every answer is checked).
  PCF is kashi's biggest untrusted-input surface; the fuzz harness
  is sized accordingly.
- Loaded fonts own a copy of their canonicalized glyph bytes — the
  source buffer is free to reuse after loading. The runtime
  registry's bump allocator does not individually free per-font
  storage.

## Picking between PSF, BDF, and PCF

| | PSF | BDF | PCF |
|---|---|---|---|
| **Format** | binary, packed | text, verbose | binary, table-of-contents |
| **Source size** | tight | ~10× of PSF | similar to PSF |
| **Loaded via** | `kashi_load_psf*` | `kashi_load_bdf*` | `kashi_load_pcf*` |
| **File cap** | 256 KiB | 4 MiB | 4 MiB |
| **Codepoint map** | PSF1 LE-u16 / PSF2 UTF-8 | per-glyph `ENCODING <int>` | `PCF_BDF_ENCODINGS` 2D table |
| **Ligatures** | yes — `kashi_font_seq_glyph` (ADR 0005) | no | no |
| **Glyph boxes** | uniform | placed in the font's cell | placed in the cell around them all |
| **Advance, baseline** | not in the format | `DWIDTH`, `FONT_ASCENT`, … | `PCF_METRICS`, `PCF_ACCELERATORS` |
| **Use when** | shipping the font compiled-in or to a kernel | loading from an X11 source distribution | loading what X servers / pre-built bitmap fonts ship |

If a font is available in multiple formats, prefer PSF (smallest,
fastest parse). PCF is the closest alternative — same binary density
as PSF, no ligature concept, but the X11 ecosystem's primary runtime
form so most upstreams ship it.
