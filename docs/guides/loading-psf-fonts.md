# Loading PSF fonts at runtime

> **Last Updated**: 2026-12-23 (1.5.0 — ranges and sequences in text tables, streams; 1.4.0 — what built-in fonts map; 1.3.1 — compressed fonts, a table cut off at its start, the text format's limits; 1.2.1 — return convention, stride and attach-error corrections, the consumer include; 1.1.0 — built-in addressing note: codepoints map through `kashi_cp437_from_unicode`; 0.7.2 added sidecar Unicode tables)

The **library face** (`src/lib.cyr`; consumers vendor it as `lib/kashi.cyr` from `dist/kashi.cyr`) can import [PC Screen Font][psf] files
(PSF1 and PSF2) at runtime and serve their glyphs through the same accessor
shape as the built-in fonts. This is the stdlib-using path — a freestanding
kernel that only `include`s `src/font_data.cyr` does **not** get it (see
[ADR 0001](../adr/0001-freestanding-font-data-core.md)). The design is in
[ADR 0002](../adr/0002-runtime-font-registry.md).

[psf]: https://en.wikipedia.org/wiki/PC_Screen_Font

## Font ids

| id | font |
|---|---|
| `0` | built-in VGA 8×16 (`KASHI_FONT_VGA_8X16`) |
| `1` | built-in CGA 8×8 (`KASHI_FONT_CGA_8X8`) |
| `2` | built-in VGA 9×16, derived (`KASHI_FONT_VGA_9X16`; 0.5.1, ADR 0006) |
| `≥ 3` | runtime-loaded fonts, in load order (`KASHI_RT_FONT_BASE = 3`) |

## Loading

Start the file with `include "lib/kashi.cyr"` (`"src/lib.cyr"` inside this
repo). These lines belong inside a function, after `alloc_init()`:

```cyrius
# From a file:
var id = kashi_load_psf_file("default8x16.psfu");
if (id < 0) {
    # 0 - KASHI_EFORMAT / 0 - KASHI_EINVAL — malformed, unsupported, or unreadable
    return 1;
}

# Or from a buffer you already hold (e.g. an embedded asset):
var id2 = kashi_load_psf(buf, len);

# Or from a pipe or a decompressor, through a read function (1.5.0;
# ../api/loading.md, "Loading from a stream"):
var id4 = kashi_load_psf_stream(&file_read, 0);      # standard input

# Or register a raw 8-wide glyph table directly (bytes are copied):
var id3 = kashi_register_font(8, 16, glyph_bytes, 256);
```

Many distributions install these fonts gzip-compressed (`.psf.gz`,
`.psfu.gz`). kashi reads the raw PSF only, so decompress them first
(`gunzip -c /usr/share/kbd/consolefonts/default8x16.psfu.gz >
default8x16.psfu`); a compressed file is `0 - KASHI_EFORMAT`.

A malformed or cut Unicode table does not fail the load: the map holds what
came before the bad entry, and every other codepoint misses.

**Return convention**: success is a `font_id ≥ KASHI_RT_FONT_BASE` (3); failure is a **negative**
`0 - <code>` (`KASHI_EINVAL` = bad args/unreadable, `KASHI_EFORMAT` =
malformed/unsupported/truncated). Always check `if (id < 0)`.

## Reading glyphs

Use the **unified accessors** — they work for built-in *and* runtime ids:

```cyrius
var rows = kashi_rt_font_height(id);     # glyph height (runtime fonts)
var w    = kashi_rt_font_width(id);      # 1..32 since 0.5.0 (ADR 0005); stride = ceil(w / 8)
var n    = kashi_rt_font_count(id);      # number of glyphs

var row = 0;
while (row < rows) {
    var bits = kashi_font_row(id, codepoint, row);  # one byte; bit 7 = leftmost
    # ... blit bits ...
    row = row + 1;
}
```

For the render hot path, resolve once and read rows directly — one codepoint
lookup per glyph instead of per row:

```cyrius
var p = kashi_font_ptr(id, codepoint);   # one lookup
if (p != 0) {
    var row = 0;
    while (row < rows) { blit(load8(p + row)); row = row + 1; }
}
```

> **Addressing**: `kashi_font_row` / `kashi_font_ptr` are **codepoint**-addressed.
> Built-in fonts map the Unicode codepoint through `kashi_cp437_from_unicode`
> (1.1.0, ADR 0011): ASCII, the whole CP437 repertoire (accents, box drawing,
> Greek, maths), U+2302, the extension glyphs ('…', '�', and since 1.4.0 '—',
> '→', '✓' and others) and their aliases resolve. (Through 1.0.10 built-ins read the value as a CP437 cell, so
> U+00E7 'ç' drew 'τ'.) A runtime font that carried a PSF Unicode table
> resolves the codepoint through that table; a runtime font *without* a table
> falls back to treating the codepoint as a raw glyph index. An unmapped
> codepoint (or out-of-range row) returns `0` (blank), never a wild read.
>
> For explicit raw glyph-**index** access into a runtime font (tooling,
> enumeration), use `kashi_rt_glyph_ptr(id, idx)` / `kashi_rt_glyph_row(id,
> idx, row)`.

## Wide-glyph fonts (0.5.0+)

For fonts wider than 8 pixels, each row spans multiple bytes
(`stride = ceil(width/8)`). Use the byte-position accessors:

```cyrius
var stride = kashi_rt_font_stride(id);   # bytes per row; runtime ids only (built-ins: kashi_font_stride)
var row = 0;
while (row < rows) {
    var bi = 0;
    while (bi < stride) {
        var b = kashi_font_row_byte(id, codepoint, row, bi);  # codepoint-addressed
        # ... blit b at column (bi*8) ...
        bi = bi + 1;
    }
    row = row + 1;
}
```

`kashi_font_row(id, cp, row)` keeps returning a single byte — for wide
fonts that's the **leading byte** (`byte_idx 0`). Stride-1 fonts are
unchanged.

## Ligature lookup (0.5.0+)

PSF Unicode tables can record multi-codepoint→glyph sequences (e.g. an
"fi" ligature). `kashi_font_seq_glyph` resolves them:

```cyrius
var cps[16];                        # u64 per codepoint
store64(&cps + 0, 0x66);            # 'f'
store64(&cps + 8, 0x69);            # 'i'
var g = kashi_font_seq_glyph(id, &cps, 2);
if (g >= 0) {
    # render glyph index `g` via kashi_rt_glyph_row(id, g, row) ...
}
```

Returns `0 - 1` for no match, built-in ids, fonts without a sequence
table, null cps_ptr, or non-positive `len`. kashi exposes the data; the
shaping policy (when to look up a sequence vs render singles) belongs to
the consumer.

## Sidecar Unicode tables (0.7.2, ADR 0010)

If a PSF carries no inline Unicode table (mode `HASTAB` bit clear in
PSF1, or `HAS_UNICODE` flag clear in PSF2), the loaded font is
addressable only by raw glyph index. The same goes for a file that sets
the flag but ends exactly where the table would start. To make such a
font codepoint-addressable, attach an externally-supplied table after
loading. Two formats:

### Binary (raw PSF Unicode-table bytes)

```cyrius
# Tab buffer = the raw bytes a PSF Unicode table would contain.
# kind = KASHI_PSF_KIND_PSF1 (LE-u16 entries, 0xFFFF terminator) or
#        KASHI_PSF_KIND_PSF2 (UTF-8, 0xFF terminator).
var rc = kashi_attach_unicode_table(id, tab_buf, tab_len, KASHI_PSF_KIND_PSF1);

# Or from a file (256 KiB cap):
var rc2 = kashi_attach_unicode_table_file(id, "/path/to/font.tab", KASHI_PSF_KIND_PSF1);
```

### Text (psfgettable convention)

One line per glyph: `0x<hex_idx>` then one or more `U+<hex_cp>`
codepoints, with `#` starting a line comment. Multiple codepoints on
a line all map to the same glyph (common for alternate encodings —
e.g., LATIN CAPITAL A and GREEK CAPITAL ALPHA rendering identically).

```
# example .tab file
0x0020   U+0020
0x0041   U+0041 U+0391    # 'A' or Greek Alpha
0x0042   U+0042
0xFFFD   U+FFFD U+FFFC    # replacement chars
0x0061-0x007a   idem           # since 1.5.0: glyphs 0x61..0x7a draw their own numbers
0x0080-0x008f   U+0410-U+041F  # since 1.5.0: a range of glyphs, a range of codepoints
0x00f0   U+0066, U+0069        # since 1.5.0: the sequence <f i>, one glyph
```

```cyrius
var rc = kashi_attach_unicode_text(id, text_buf, text_len);
# Or from a file (256 KiB cap):
var rc2 = kashi_attach_unicode_text_file(id, "/path/to/font.tab");
```

**Semantics:**
- `font_id` must be a runtime id (≥ `KASHI_RT_FONT_BASE`). Built-in
  fonts return `0 - KASHI_EINVAL` — their mapping is fixed: the freestanding
  core's `kashi_cp437_from_unicode` (ASCII, CP437, the extension block and
  the aliases).
- Attach **replaces** any existing umap / seqs on the runtime record
  (the prior allocations leak-conceptually; the bump allocator
  reclaims at process exit). No "merge" mode.
- Out-of-range glyph indices in the text are silently skipped
  (matches the binary path's `if (glyph < count)` guard).
- One malformed line makes the whole text attach `0 - KASHI_EFORMAT`, and the
  font keeps its map ([the grammar](../api/attach.md#text-attach-psfgettable-format)).

## Limits

- **Width 1–32** (up to 4 bytes per row); PSF2 wider than 32 → `KASHI_EFORMAT`.
- **Unicode sequences** are now harvested into the lookup table above;
  kashi itself does not do shaping — that stays the consumer's job.
- **Validation-first**: magic, version, header size, geometry, glyph count,
  and total length are all checked before any glyph byte is read. The parser
  (`src/font_psf.cyr`) is fuzzed in `tests/kashi.fcyr`.
- **Strict UTF-8**: the PSF2 Unicode decoder rejects codepoints
  > U+10FFFF, the surrogate range U+D800..DFFF (audit F2, 0.6.0),
  and overlong sequences per RFC 3629 (ADR 0010, 0.7.2 — e.g.,
  `0xC1 0x81` "encoding" U+0041 is rejected). A PSF1 table's u16
  surrogates end the table as well (1.3.0), and the text attach refuses
  them and anything past U+10FFFF.
- **Duplicates and empty tables** (1.3.0): a codepoint listed for several
  glyphs resolves to the highest glyph index, as on the Linux console. A
  font whose table maps no single codepoint misses every codepoint rather
  than falling back to raw glyph indices.
- **Files**: `kashi_load_psf_file` takes a regular file of at most
  256 KiB. A larger file, or a FIFO / tty / device, is refused rather than
  truncated or waited on ([`../api/loading.md`](../api/loading.md#reading-font-files)).
- Loaded fonts own a copy of their glyph bytes, so you may free the source
  buffer after loading. Stores are not individually freed (bump allocator).
