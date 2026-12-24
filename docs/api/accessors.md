# Accessor API (`src/lib.cyr`)

> **Frozen as of 0.9.0**. Library-face read accessors that span
> built-in (ids 0,1,2) and runtime (ids ≥ `KASHI_RT_FONT_BASE`)
> fonts through one set of entry points. 1.1.0 fixed what a built-in
> font does with the codepoint
> ([ADR 0011](../adr/0011-unicode-to-cp437-and-extension-glyphs.md)).

All accessors are **bounds-safe for the full `i64` input domain**.
Out-of-range inputs return safe sentinels (0 / null), never a wild
deref.

## Unified codepoint-addressed read

These three functions are kashi's main read surface. They route
built-in ids to the freestanding core and runtime ids to the
library-face registry. `cp` is a **Unicode codepoint** for every font:

- **Built-in fonts** map it to a cell with
  [`kashi_cp437_from_unicode`](core.md#kashi_cp437_from_unicodecp) —
  ASCII, the CP437 repertoire (U+00E7 'ç', U+2500 '─', …), U+2302 '⌂',
  the [extension block](core.md#the-extension-block) ('…', '—', '→', '✓' and
  others) and the [aliases](core.md#aliases) resolve; anything else is
  unmapped. ⚠ Through 1.0.10 a built-in read `cp` as the CP437
  **cell**, so U+00E7 'ç' drew cell `0xE7` 'τ' and box-drawing
  codepoints drew nothing — fixed in 1.1.0. If you were passing CP437
  bytes here on purpose, call the core's `kashi_glyph_*` instead: they
  take the cell, unchanged.
- **Runtime fonts** resolve it via the font's own codepoint→glyph map
  (built at load time or by attach), or by identity if the font has no
  Unicode table at all (e.g., raw `kashi_register_font`). kashi's aliases
  don't apply to them: a font with a table answers only what it lists. A font
  that carries a table is addressed by it even if the table maps no single
  codepoint: every codepoint then misses (1.3.0; it used to fall back to
  identity). When a table lists a codepoint for several glyphs, the
  highest glyph index wins ([loading.md, Codepoint maps](loading.md#codepoint-maps)).

An unmapped codepoint is `0` / null for both kinds.

### `kashi_font_ptr(font_id, cp)`

```cyrius
fn kashi_font_ptr(font_id, cp);   # -> ptr or 0 (null)
```

Base pointer to glyph row bytes for codepoint `cp` in `font_id`.
Returns `0` for unknown font, unmapped codepoint, or any other
out-of-range input.

This is the **hot-path resolve** — call once per glyph, then read
rows directly via `load8(ptr + row * stride + byte_idx)`. The height and
stride come from the core for a built-in and from the registry for a
runtime font; the other face's call answers 0. They don't change, so read
them once per font.

```cyrius
var rows = kashi_font_height(id);
var stride = kashi_font_stride(id);
if (id >= KASHI_RT_FONT_BASE) {
    rows = kashi_rt_font_height(id);
    stride = kashi_rt_font_stride(id);
}
var p = kashi_font_ptr(id, codepoint);
if (p != 0) {
    var row = 0;
    while (row < rows) {
        var b = load8(p + row * stride);   # leading byte of the row
        # blit ...
        row = row + 1;
    }
}
```

### `kashi_font_row(font_id, cp, row)`

```cyrius
fn kashi_font_row(font_id, cp, row);   # -> u8 (0..255)
```

One row byte of the glyph at codepoint `cp` in `font_id`. For wide
fonts (stride > 1), returns the **leading byte** (byte 0) of the
row; use `kashi_font_row_byte` for the other bytes.

```cyrius
var bits = kashi_font_row(id, 0x41, 7);   # 'A' row 7
var dots = kashi_font_row(KASHI_FONT_VGA_8X16, 0x2026, 10);   # '…' row 10 = 0xDB
```

Convenient for non-hot-path use; the hot path should resolve once
via `kashi_font_ptr`. It resolves `cp` on every call — for a built-in
that is one `kashi_cp437_from_unicode` per row.

### `kashi_font_row_byte(font_id, cp, row, byte_idx)`

```cyrius
fn kashi_font_row_byte(font_id, cp, row, byte_idx);   # -> u8
```

One byte at column position `byte_idx` within row `row`. `byte_idx
0` is the leftmost 8 px (bit 7 = leftmost pixel); `byte_idx 1` is
pixels 8–15; etc. For stride-1 fonts only `byte_idx 0` is
meaningful — other indices return 0.

Added in 0.5.0 ([ADR 0005](../adr/0005-wide-glyph-and-ligatures.md)).

```cyrius
# Render a wide-glyph row.
var stride = kashi_font_stride(id);                                    # built-in ids
if (id >= KASHI_RT_FONT_BASE) { stride = kashi_rt_font_stride(id); }   # runtime ids
var bi = 0;
while (bi < stride) {
    var b = kashi_font_row_byte(id, cp, row, bi);
    # blit `b` at column (bi * 8) ...
    bi = bi + 1;
}
```

## Laying out text

Since 1.5.0 ([ADR 0014](../adr/0014-own-boxes-metrics-and-streams.md)). All
glyphs of a font share one cell, but they need not fill it, and text need not
step by its width. Six functions say where cells go. They take any font id:

```cyrius
fn kashi_font_origin_x(font_id);           # cell column the pen is on
fn kashi_font_baseline(font_id);           # cell rows above the baseline
fn kashi_font_ascent(font_id);             # the line, above the baseline
fn kashi_font_descent(font_id);            #   and below it
fn kashi_font_advance(font_id, cp);        # how far the pen moves for cp
fn kashi_rt_glyph_advance(font_id, idx);   # the same by glyph index
```

```cyrius
# One line of `n` codepoints, its baseline at base_y.
fn draw_text(id, cps, n, pen_x, base_y) {
    var i = 0;
    while (i < n) {
        var cp = load64(cps + i * 8);
        draw_cell(id, cp, pen_x - kashi_font_origin_x(id), base_y - kashi_font_baseline(id));
        pen_x = pen_x + kashi_font_advance(id, cp);
        i = i + 1;
    }
    return pen_x;
}
# The next line: base_y + kashi_font_ascent(id) + kashi_font_descent(id).
```

`draw_cell` stands for your blit of `kashi_font_ptr(id, cp)`:

- **Set the 1 bits and leave the background alone.** The cells of neighbouring
  glyphs overlap in a proportional or italic font.
- **Clip on all four sides**, on the first line too. A cell can start above the
  line and left of the pen.
- **Take the cell's size** from `kashi_font_width` / `_height` / `_stride` for a
  built-in (`id < KASHI_RT_FONT_BASE`) and from `kashi_rt_font_width` /
  `_height` / `_stride` for a runtime font. Each set answers 0 for the other's
  ids.
- **Choose what to draw for a codepoint without a glyph.** `kashi_font_ptr` is 0
  then, and so is the advance: drawn as above, the character just disappears.

| Font | origin_x | baseline | ascent, descent | advance |
|---|---|---|---|---|
| VGA 8×16, VGA 9×16 | 0 | 12 | 12, 4 | the width |
| CGA 8×8 | 0 | 7 | 7, 1 | the width |
| PSF, `kashi_register_font` | 0 | the height | the height, 0 | the width |
| BDF | −X | H + Y | `FONT_ASCENT`, `FONT_DESCENT` | `DWIDTH` |
| PCF | from the glyphs' boxes | from the boxes | `PCF_ACCELERATORS` | from `PCF_METRICS` |

(`FONTBOUNDINGBOX W H X Y` is the BDF's.)

- **A PSF does not say where its baseline is**, nor does a registered font.
  They stand on the bottom edge of their cell, so next to another font on one
  line they sit too high by the depth of their descenders. A later version may
  find a better baseline for them; `ascent + descent` will stay the height.
- **`origin_x` and `baseline` can be negative**: every glyph then starts right
  of the pen, or lies below the baseline.
- **Advances are 0..255.** 0 is a real answer (a combining mark), and also what
  an unmapped codepoint, a bad index or an unknown font gives. Use
  `kashi_font_ptr` to tell whether a codepoint has a glyph. Check for 0 before
  you divide by an advance or loop until a line is full, a space's advance
  included: 54 of the 1,869 fonts of ADR 0014 have no space.
- **`ascent + descent` is at least 1** for a known font. The cell need not fit
  that line. It starts above the line if `baseline > ascent` (626 of the 1,869)
  and ends below it if `height - baseline > descent` (416).
- **What a file does not say, or says beyond reason, is replaced**: an advance
  that is missing or outside 0..255 by the width; an ascent and descent that
  are missing, outside 0..255 or both 0 by the cell's own; a cell more than
  255 pixels from the pen by one at the pen (origin 0, baseline = height).
- **Attaching a table** changes which glyph a codepoint names, not the metrics.

### Is this font a plain grid?

A terminal that draws cells of width × height side by side needs a font whose
text really is that. Ask once, after loading:

```cyrius
fn is_plain_grid(id) {
    if (id >= 0 && id < KASHI_RT_FONT_BASE) { return 1; }    # the built-ins
    if (kashi_rt_font_count(id) == 0) { return 0; }          # no such font
    var w = kashi_rt_font_width(id);
    if (kashi_font_origin_x(id) != 0) { return 0; }
    if (kashi_font_ascent(id) + kashi_font_descent(id) != kashi_rt_font_height(id)) { return 0; }
    var i = 0;
    while (i < kashi_rt_font_count(id)) {
        if (kashi_rt_glyph_advance(id, i) != w) { return 0; }
        i = i + 1;
    }
    return 1;
}
```

It is 1 for the built-ins and for every PSF and registered font. Of 2,098 real BDF and PCF fonts
(ADR 0014), 1,013 loaded in 1.4.0 and 989 of those are plain grids; of the 856
that load since 1.5.0, 13 are.

A terminal can still use a fixed-pitch font whose cells overlap. Step by
`ascent + descent` and by the advance of glyph 0 if all advances are the same,
or by the smallest advance that is not 0 if the font has narrow and wide
glyphs, and draw the cell where the formula above puts it. (Don't step by the
advance of 'M': some symbol fonts have none.)

## Raw glyph-index access (runtime fonts only)

For tooling, enumeration, table-less fonts, or PCF-style "render
glyph N" access — bypasses the codepoint map.

### `kashi_rt_glyph_ptr(font_id, idx)`

```cyrius
fn kashi_rt_glyph_ptr(font_id, idx);   # -> ptr or 0
```

Base pointer to runtime font `font_id`'s glyph at raw index `idx`
(`0 ≤ idx < kashi_rt_font_count(font_id)`). Returns 0 for unknown
runtime font or out-of-range index.

**Built-in fonts have no separate index space** — call
`kashi_glyph_ptr` (from [`core.md`](core.md)) for those.

### `kashi_rt_glyph_row(font_id, idx, row)`

```cyrius
fn kashi_rt_glyph_row(font_id, idx, row);   # -> u8 (0..255)
```

One row byte of runtime font glyph at raw index `idx`. Leading byte
for wide fonts.

### `kashi_rt_glyph_row_byte(font_id, idx, row, byte_idx)`

```cyrius
fn kashi_rt_glyph_row_byte(font_id, idx, row, byte_idx);   # -> u8
```

One byte at column position `byte_idx` of runtime font glyph `idx`.

## Runtime-font metadata

All return `0` for an unknown `font_id` (incl. when a built-in id
is passed — these are runtime-only). For built-ins use the
`kashi_font_*` accessors in [`core.md`](core.md).

### `kashi_rt_font_width(font_id)`

Pixel width per glyph (1..32).

### `kashi_rt_font_height(font_id)`

Pixel height per glyph = rows (1..32).

### `kashi_rt_font_count(font_id)`

Number of glyphs in the runtime font's store. For BDF-loaded fonts,
this counts only the glyphs kept (post-`ENCODING -1` skipping).

### `kashi_rt_font_stride(font_id)`

Bytes per row = `ceil(width / 8)`. 1 for 8-wide; 2 for 9..16; etc.

## Cross-id helpers

### `kashi_font_total()`

```cyrius
fn kashi_font_total();   # -> total number of known fonts
```

`KASHI_RT_FONT_BASE + len(runtime_registry)`. Built-in count is
currently 3 (ids 0, 1, 2). Use to iterate all fonts:

```cyrius
var total = kashi_font_total();
var id = 0;
while (id < total) {
    # font with id `id` is loaded ...
    id = id + 1;
}
```

### `kashi_set_active_font(font_id)` / `kashi_active_font()`

```cyrius
fn kashi_set_active_font(font_id);   # -> KASHI_OK or 0 - KASHI_EINVAL
fn kashi_active_font();               # -> current active font_id (default 0)
```

Stash the consumer's "current font" selection in kashi rather than
plumbing it through every call site. Purely additive — the
accessors never consult this; the consumer reads it and passes the
id along. Default `0` (the VGA 8×16 built-in).

```cyrius
kashi_set_active_font(id);
# ... later, in a render callback ...
var f = kashi_active_font();
var bits = kashi_font_row(f, cp, row);
```

Bounds-checked: setting a font_id outside `[0, kashi_font_total())`
returns `0 - KASHI_EINVAL`.

## Ligature lookup

### `kashi_font_seq_glyph(font_id, cps_ptr, len)`

```cyrius
fn kashi_font_seq_glyph(font_id, cps_ptr, len);
#   font_id: runtime font (>= KASHI_RT_FONT_BASE)
#   cps_ptr: pointer to a u64-per-codepoint array
#   len: number of codepoints in the array (>= 1)
#   -> glyph_idx (>= 0) on match, 0 - 1 on miss
```

PSF Unicode tables may record multi-codepoint→single-glyph
mappings (e.g., an "fi" ligature: `f, i` → ligature glyph). This
function looks them up. Binary search over the font's sorted sequence
list since 1.3.0 (a linear scan before, ~0.8 ms a call on a hostile
font); a sequence listed twice resolves to its highest glyph.

Returns `0 - 1` for any miss: no match, built-in id, font without
a sequence table (BDF / PCF / raw-registered fonts, unless a table with
sequences was attached, [`attach.md`](attach.md)), null
`cps_ptr`, or non-positive `len`.

Added in 0.5.0 ([ADR 0005](../adr/0005-wide-glyph-and-ligatures.md)).

```cyrius
var cps[16];
store64(&cps + 0, 0x66);    # 'f'
store64(&cps + 8, 0x69);    # 'i'
var g = kashi_font_seq_glyph(id, &cps, 2);
if (g >= 0) {
    # Render glyph index `g` via kashi_rt_glyph_row(id, g, row).
}
```

kashi exposes the *data* for ligature lookup; the *shaping policy*
(when to look up sequences vs render singles) belongs to the
consumer.

## Stability

- All function signatures and return conventions are frozen.
- The codepoint-vs-index distinction is part of the contract:
  built-in fonts and runtime fonts with a map use codepoints;
  raw-registered or table-less fonts use identity-index. A future
  cut may add an explicit "codepoint-or-index" probe API; existing
  semantics won't change. (For built-ins, "codepoint" means Unicode
  since 1.1.0 — what it was always documented to mean; the 1.0.x
  cell-reading was a bug, see above.)
- The "bit 7 = leftmost pixel" convention is frozen across all
  read accessors.

## Performance notes

See [`docs/benchmarks.md`](../benchmarks.md). At a glance (x86_64,
1.3.1 on cyrius 6.7.24):

- Hot path (one pointer fetch per glyph, then `load8` per row): ~37 ns
  for a whole 8×16 glyph of a runtime font with a 512-entry map, against
  ~476 ns by sixteen `kashi_font_row` calls. On a built-in,
  `kashi_glyph_ptr` itself is ~2.5 ns.
- `kashi_font_row` (built-in): ~7.5 ns/call for ASCII, ~19 ns/call for a
  high-half codepoint (the 1.1.0 mapping).
- `kashi_font_row` (runtime, no map): ~16 ns/call.
- `kashi_font_row` (runtime, with codepoint map): ~25 ns/call.
- `kashi_font_advance` (runtime, 256-entry map): ~31 ns/call (1.5.0).

The runtime overhead is the registry lookup + codepoint resolve;
amortize via the hot-path pattern in render loops.
