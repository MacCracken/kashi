# Sidecar Unicode-table attach API (`src/lib.cyr`)

> **Frozen as of 0.9.0**. Attach an externally-supplied
> codepoint→glyph mapping to an already-loaded runtime font. Added
> in 0.7.2 ([ADR 0010](../adr/0010-psf-u-variant.md)); the
> CVE-2015-1803 stale-state issue was closed in 0.8.0
> ([audit F9](../audit/2026-05-28-audit-0.8.0.md#f9--kashi_attach_unicode_table-left-font-with-no-map-on-failed-attach--medium--fixed)).

The use case: you have a tableless PSF (loaded via
`kashi_load_psf`), or a font you've registered via
`kashi_register_font`, and you want codepoint addressing to work
without rebuilding from scratch.

## Replace semantics + atomic failure

All four attach functions:

- **Replace** any existing umap / seqs on the runtime font record.
  The previous arrays leak conceptually; the bump allocator
  reclaims at process exit.
- **Are atomic on failure**: a returned negative code implies "no
  observable state change" (audit F9, 0.8.0). Since 1.3.0 the new maps
  are built aside and stored only once the table has parsed, so the
  record is never cleared in between. That holds for a single-threaded
  caller; see [Thread safety](README.md#thread-safety).
- **Build the map like a load does** (duplicates: the highest glyph wins;
  a table of only sequences makes every single codepoint miss). See
  [loading.md, Codepoint maps](loading.md#codepoint-maps).
- **Refuse a table that maps nothing** with `0 - KASHI_EFORMAT`, even when it
  is well-formed: an empty buffer, only comments or terminators, or only glyph
  indices the font doesn't have. The font keeps its map. (A PSF whose inline
  table maps nothing still loads.)
- **Read a binary table up to its first malformed unit** (bad or cut UTF-8, a
  surrogate). What came before it is attached and the call returns
  `KASHI_OK`, so a damaged table can replace a good map with a shorter one.
  Only the text format is all or nothing.
- **Reject built-in font IDs** (< `KASHI_RT_FONT_BASE`) with
  `KASHI_EINVAL`. Built-ins carry their own fixed mapping — the
  freestanding core's
  [`kashi_cp437_from_unicode`](core.md#kashi_cp437_from_unicodecp)
  (ASCII, the CP437 repertoire, U+2302, the extension block and the
  aliases; 361 codepoints since 1.4.0); attach is runtime-only.

Return convention: `KASHI_OK` (0) on success, `0 - <KashiResult>`
on failure (`KASHI_EINVAL` = 102 for bad args; `KASHI_EFORMAT` =
103 for a text table with a syntax error, or any table that maps nothing).

## Binary attach (raw PSF table bytes)

### `kashi_attach_unicode_table(font_id, buf, len, kind)`

```cyrius
fn kashi_attach_unicode_table(font_id, buf, len, kind);
#   font_id: runtime font id (>= KASHI_RT_FONT_BASE)
#   buf:     ptr to raw PSF Unicode-table bytes
#   len:     length of buf in bytes
#   kind:    KASHI_PSF_KIND_PSF1 (LE-u16 entries) or KASHI_PSF_KIND_PSF2 (UTF-8)
#   -> KASHI_OK or 0 - <KashiResult>
```

Attaches a raw PSF Unicode-table byte stream — the same byte
format `kashi_psf_uni_token` walks for inline tables, built into maps by
the same code; the whole buffer is the table.

```cyrius
# Load a tableless PSF (mode = 0, no inline Unicode table).
var id = kashi_load_psf(psf_buf, psf_len);
if (id < 0) { return 1; }

# Attach a PSF1-format table: 256 entries, each "cp, 0xFFFF" pairs
# of LE-u16 — i.e., one cp per glyph followed by 0xFFFF terminator.
var tab = build_my_psf1_table();
var tab_len = ...;
if (kashi_attach_unicode_table(id, tab, tab_len, KASHI_PSF_KIND_PSF1) != KASHI_OK) {
    # The font's previous map (if any) is unchanged.
    return 2;
}
# Codepoint addressing now works:
var bits = kashi_font_row(id, 0x0041, 0);
```

### `kashi_attach_unicode_table_file(font_id, path, kind)`

```cyrius
fn kashi_attach_unicode_table_file(font_id, path, kind);
#   path: file path (cstr)
#   -> KASHI_OK or 0 - <KashiResult>
```

File companion: takes a regular file of at most `KASHI_TAB_FILE_CAP`
(256 KiB) and delegates to `kashi_attach_unicode_table`. The font id and
`kind` are validated before the path is opened. A file over the cap, a
missing or unreadable path, or a FIFO / tty / device (Linux) returns
`0 - KASHI_EINVAL`; an empty file returns `0 - KASHI_EFORMAT`. Until 1.3.0
a larger file was cut at the cap and attached
([loading.md, Reading font files](loading.md#reading-font-files)).

```cyrius
kashi_attach_unicode_table_file(id, "/path/to/font.tab", KASHI_PSF_KIND_PSF1);
```

## Text attach (`psfgettable` format)

### `kashi_attach_unicode_text(font_id, buf, len)`

```cyrius
fn kashi_attach_unicode_text(font_id, buf, len);
#   buf: ptr to UTF-8 / ASCII text
#   len: length of buf in bytes
#   -> KASHI_OK or 0 - <KashiResult>
```

Parses the text tables of the [kbd tools](https://kbd-project.org/): what
`psfgettable` prints and `psfaddtable` reads. One entry per line:

```
# Comments start with `#`, on a line of their own or after an entry.
0x0020   U+0020
0x0041   U+0041 U+0391         # both codepoints draw glyph 0x41
0x0042   U+0042 U+0042, U+0301 # U+0042, and the sequence <U+0042 U+0301>
0x0061-0x007a   idem           # glyphs 0x61..0x7a draw U+0061..U+007A
0x0080-0x008f   U+0410-U+041F  # glyph 0x80 draws U+0410, 0x81 U+0411, ...
```

| Line | Maps | Since |
|---|---|---|
| `0x<index> U+<cp> U+<cp> ...` | each codepoint to the glyph | 0.7.2 |
| `0x<index> ... U+<cp>, U+<cp> ...` | codepoints joined by commas: one sequence, for [`kashi_font_seq_glyph`](accessors.md) | 1.5.0 |
| `0x<first>-0x<last> idem` | every glyph of the range to the codepoint with its own number | 1.5.0 |
| `0x<first>-0x<last> U+<first>-U+<last>` | every glyph of the range to a codepoint, in order; both ranges have the same length | 1.5.0 |

Rules:

- Glyph indices are hex with a `0x` or `0X` prefix, codepoints hex after
  `U+`, each at most 12 digits. A line may list no codepoint at all
  (`psfgettable` prints such lines); it maps nothing.
- Several lines may name the same glyph, and lines may be in any order. Of a
  codepoint or sequence listed more than once, the highest glyph wins.
- A glyph index past the font's last glyph is skipped, not an error (the
  binary path does the same). A range is cut at the last glyph.
- Every codepoint is a Unicode scalar: at most U+10FFFF, no surrogate. That
  holds for each codepoint of a range, so `0x0-0xffff idem` is malformed. Write
  `0x0-0xd7ff idem` and `0xe000-0xffff idem`.
- Blanks (spaces and tabs) are allowed at the start of a line, between items,
  after a comma, after the `-` of a glyph range, and round the `-` of a
  codepoint range. A blank before a comma, or before the `-` of a glyph range,
  is malformed: the kbd tools stop reading the line there.
- After a range there may only be a comment.
- The ranges of one table may cover at most 262,144 glyphs in total, counted
  after the cut at the last glyph. A line of 14 bytes can name 65,536 glyphs,
  so without a limit a small table could ask for any amount of memory. At the
  limit an attach keeps 4 MiB of map, and each further attach as much again.
- Lines end in LF or CRLF (CRLF since 1.3.1; it used to fail the attach).
  One CR directly before the LF, or before the end of the text, belongs to
  the line end. A CR anywhere else outside a comment is malformed.
- **One malformed line makes the whole attach `0 - KASHI_EFORMAT`**, and the
  font keeps the map it had. `psfaddtable` is looser in places: it takes
  decimal and octal glyph numbers, and it ignores what it can't read at the
  end of a line, a codepoint above U+FFFF included. It also glues a codepoint
  that comes after a sequence of the same glyph onto that sequence; kashi maps
  it on its own.

kbd ships 63 `.uni` files. kashi and `psfaddtable` build the same map from 61
of them. Both refuse `cybercafe.uni`, which gives a glyph range one single
codepoint (`0x00-0x1f U+25e6`). `empty.uni` has no entry: `psfaddtable` writes
an empty table, and kashi refuses it, as any table that maps nothing.

```cyrius
var tab = "0x0041   U+0041 U+0391\n0x0042   U+0042\n";
var tab_len = 39;
kashi_attach_unicode_text(id, tab, tab_len);
```

### `kashi_attach_unicode_text_file(font_id, path)`

```cyrius
fn kashi_attach_unicode_text_file(font_id, path);
#   -> KASHI_OK or 0 - <KashiResult>
```

File companion: same file rules as `kashi_attach_unicode_table_file`,
then delegates to `kashi_attach_unicode_text`.

```cyrius
kashi_attach_unicode_text_file(id, "/path/to/font.tab");
```

## Picking a format

| | Binary | Text |
|---|---|---|
| **Bytes per mapping** | 2 (PSF1) or 1–4 (PSF2 UTF-8) | ~10–20 (`0xHHHH<tab>U+HHHH\n`) |
| **Ligature support** | Yes (via `0xFFFE` / `0xFE` separators) | Yes, since 1.5.0 (`U+0041, U+0300`) |
| **Source readability** | Opaque bytes | Plain text |
| **Use when** | Round-tripping inline PSF tables; ligature-bearing fonts | Hand-written mappings; tooling output |

If you have a table that `psfgettable` printed, use the text path. If you've extracted the raw Unicode-table portion from a
PSF file (or are generating mappings programmatically and want
maximum density), use the binary path.

## Stability

- Function signatures and replace semantics are frozen.
- The text format is the one of kbd's `psfaddtable`. A text that attaches
  today will keep attaching, to the same map.
- `KASHI_TAB_FILE_CAP` (256 KiB) will only ever raise, not lower.
