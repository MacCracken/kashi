# 0014 — Glyphs with their own box, text metrics, and stream loads

**Status**: Accepted
**Date**: 2026-12-23
**Amends**: [ADR 0008](0008-bdf-import.md) (strict BBX) and
[ADR 0009](0009-pcf-import.md) (uniform metrics). Both rules now hold for the
low-level parser calls only.
**Refines**: [ADR 0012](0012-loader-hardening-maps-and-file-reading.md) (how a
font's bytes are read)

## Context

Since 0.7.0 the BDF and PCF loaders took a font only if every glyph had the
same box. Of 2,098 bitmap fonts collected for this decision (362 BDF and 1,736
PCF, from Debian's packages and the upstream projects) 1.4.0 loaded 1,013.
Most of the others are proportional: a glyph's box is its ink, and the
distance to the next glyph is a number of its own.

Three facts shape the design:

1. **The store is fixed-stride and the accessors are frozen.** Consumers
   compute `ptr + row * stride`. A font has one width and one height.
2. **A cell alone does not place a glyph.** In a font with own boxes, the pen
   is not at the cell's left edge, the baseline is not its bottom, and the pen
   does not move by the cell's width.
3. **The parser calls are frozen too.** `kashi_bdf_next_glyph` has no way to
   say where a box was, so it must keep refusing what it refuses.

## Decision

### Every glyph is drawn into one cell when the font is loaded

- **BDF.** The cell is `FONTBOUNDINGBOX`. A glyph's `BBX w h x y` goes at
  column `x − X`, first row `(Y + H) − (y + h)`.
- **PCF.** It has no declared box that can be trusted, so the cell is the
  smallest box around every glyph's box.
- **An inked pixel outside the cell makes the font malformed.** Clipping would
  lose it silently. Blank pixels outside are dropped: in Tamzen's 8×16 files,
  16 or 23 glyphs have a box of 17 rows, whose extra row is blank.
- **A box without an area is a blank glyph** (a space), and has no rows.
- **Rows may be short or long**, as libXfont reads them: missing bytes are
  blank, surplus ones are dropped, and so are bits right of the box.
- **A font that loaded before loads with the same bytes.** A glyph whose box
  is the cell is copied bit for bit, stray bits right of its width included.

The caps stay: 32 × 32 for a box and for the cell.

### Six functions say how to lay the cells out

`kashi_font_advance` and `kashi_rt_glyph_advance`, `kashi_font_origin_x`,
`kashi_font_baseline`, `kashi_font_ascent`, `kashi_font_descent`:

```
draw the cell at   pen_x − origin_x,  baseline_y − baseline
then               pen_x += advance
next line          baseline_y += ascent + descent
```

- They answer for every font id, so placing text needs no case for the
  built-ins, PSF or registered fonts. There they describe the grid of cells
  those fonts always had. Only the cell's size still comes from two sets of
  calls: `kashi_font_width` / `_height` / `_stride` for a built-in,
  `kashi_rt_font_*` for a runtime font.
- A PSF or a registered font does not state a baseline. The cell's bottom edge
  is the answer for now; a later version may find a better one, with
  `ascent + descent` still the height.
- The numbers come from the file, so they are bounded: an advance is 0..255
  (otherwise the cell's width), a cell more than 255 pixels from the pen is
  taken to be at the pen, and a line of no height is replaced by the cell.
- A PCF's ascent and descent are read only from an accelerator table that lies
  between the directory and the metrics. A stream passes it there; reading it
  elsewhere from memory would give two answers for one font.
- Advances cost one byte per glyph, and nothing if they are all alike.

### A stream is a source for the same loader

`kashi_load_psf_stream`, `kashi_load_bdf_stream` and `kashi_load_pcf_stream`
take `read_fn(ctx, dst, n)`. BDF and PCF loading is written once, over a
*source* that is either the whole buffer or a window that moves forward.

- **One answer.** The parser is shown complete lines only and never looks past
  the line it is on, so what follows cannot change its answer.
- **Memory.** A window of 16 KiB, 64 KiB at most, plus the font. A BDF does
  not say how long it is, so its glyph store starts at 64 KiB and grows
  eightfold, never past what `CHARS` promises. A PCF's metrics, offset and
  encoding tables are copied, in blocks that grow fourfold as the bytes come.
  Neither is ever reserved from a count alone. The bump heap keeps the smaller
  blocks, and a refused stream keeps what it used: at most about 14.4 MB.
- **Forward only.** PCF tables must come as `bdftopcf` writes them, unless all
  that is still needed is in the window. All 1,736 PCFs above do.
- **At most 32 MiB** (`KASHI_STREAM_CAP`).

The `*_file` calls keep their caps and their reader.

### The low-level parser calls do not change

`kashi_bdf_next_glyph` and `kashi_pcf_parse_header` still take uniform fonts
only. The loaders use internal siblings that share their code.

## Consequences

- 1,869 of the 2,098 fonts load, against 1,013. The other 229 have a cell over
  32 pixels (all but three of them), a header that contradicts the glyphs, or
  no encoded glyph.
- Every font that loaded before gives the same glyphs, map, size and count.
- **A successful load no longer means that a width × height grid is right.**
  Of the 856 fonts that load now and did not, 13 fit a plain grid. A
  fixed-cell consumer has to ask ([accessors.md](../api/accessors.md#is-this-font-a-plain-grid)).
- A BDF and the PCF made from it draw the same text for the codepoints both
  map, but need not have the same cell size, glyph count or map: a PCF keeps
  its unencoded glyphs, and gives a glyph with `ENCODING -1 n` the code `n`.
- A glyph may now take 48 bytes of BDF text, so a font of small glyphs in a
  large cell, or one whose `CHARS` lies, can keep about three times its size
  (it was half).

## Alternatives considered

- **Keep each glyph's own box in the store.** It saves memory for symbol fonts,
  but every accessor's contract is one stride and one height per font.
- **Clip what does not fit.** Every font would load, some with parts of glyphs
  missing and no way to tell.
- **Take the cell from the glyphs for BDF too.** Then a declared cell with
  blank margins, which console fonts use for spacing, would shrink.
- **A font-wide advance only.** Enough for the 177 fixed-pitch fonts among the
  new ones, wrong for the 679 proportional ones.
- **An iterator that hands the stream caller one glyph at a time.** The caller
  would have to rebuild the registry's work to use the font.
