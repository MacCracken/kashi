# kashi

> **kashi** (काशि, "shining") — the AGNOS console-font subsystem.

kashi owns AGNOS's **bitmap console fonts**: the glyph byte tables a
framebuffer console paints, plus the machinery to load and query
fonts at runtime. Written in
[Cyrius](https://github.com/MacCracken/cyrius). Part of the
[AGNOS](https://github.com/MacCracken/agnosticos) ecosystem.

**Status**: 1.x — public API frozen since 1.0.0 (the current
version is in [`VERSION`](VERSION); 1.0.x releases are toolchain
bumps, test, packaging and docs work; 1.1.0 added the Unicode → CP437
mapping and two extension glyphs, changing nothing that existed; 1.1.1
cut the core's glyph storage from 101 KB to 12.7 KB — 88 KB off every
binary that links it — with no glyph, symbol or result changed; 1.2.0
moved to the cyrius 6.7 language line, changing no source; 1.2.1 is a
toolchain bump plus a documentation sweep; 1.2.2 fixed a PCF parser
lookup that wrapped codepoints above U+FFFF; 1.3.0 is the P(-1) hardening
pass — bounded load cost, safe file reading, stricter BDF, deterministic
duplicate codepoints, 1,389 test assertions; 1.3.1 is a second hardening
pass over that code, on cyrius 6.7.24, with faster accessors and loads;
1.4.0 draws 135 more codepoints: CP437's pictures ☺ … ▼, marks such as '—',
'×' and '✓', and aliases for other box-line styles, and corrects 86 glyphs of
the 8×8 font; 1.5.0 loads proportional BDF and PCF fonts, says where their
glyphs go on a line, and loads from streams). The
full surface is documented in [`docs/api/`](docs/api/); stability
promise is in [`docs/api/README.md`](docs/api/README.md).

## The two faces

kashi exposes **two surfaces** with a hard, file-level boundary
([ADR 0001](docs/adr/0001-freestanding-font-data-core.md)):

| Face | File | Links stdlib? | Consumer |
|------|------|---------------|----------|
| **Freestanding font-data core** | `src/font_data.cyr` | **No** — `store8`/`load8` + arithmetic only | agnos kernel (freestanding, `[deps] stdlib = []`) |
| **Full library** | `src/lib.cyr` + parser modules | Yes | userland TTY/console tooling, font-import paths |

The freestanding core is the load-bearing piece: a freestanding kernel
cannot link the Cyrius stdlib, so kashi gives it a pure, single-file
`include` with no heap, no syscalls, and no sakshi. The agnos kernel
consumes only that file (integrated at agnos 1.37.5, 2026-05).

Each parser module (`src/font_psf.cyr`, `src/font_bdf.cyr`,
`src/font_pcf.cyr`) is *also* dependency-free — `cyrius vet` reports
"no dependencies" for each. The boundary covers them too.

Outside this repo the library face is consumed as one file,
`dist/kashi.cyr` — the `cyrius distlib` bundle of the `[lib]` modules,
tracked in git and attached to every release (1.0.10). `src/lib.cyr`
itself only resolves inside this repo.

## Built-in fonts

All cover the CP437 cells `0x20..0xFF` (224 glyphs) plus 46
extension cells after them (1.1.0, 1.4.0):

| id | Constant | Cell | Source |
|----|----------|------|--------|
| 0 | `KASHI_FONT_VGA_8X16` | 8×16 | VGA-style; the glyphs of Linux's `font_8x16.c`, byte for byte |
| 1 | `KASHI_FONT_CGA_8X8` | 8×8 | Hand-drawn AGNOS-original ASCII low half + Linux's `font_8x8.c` high half |
| 2 | `KASHI_FONT_VGA_9X16` | 9×16 | Derived at init from VGA 8×16 + the VGA col-9 replication rule (ADR 0006) |

Each glyph row is one byte for the 8-wide fonts (two bytes for 9×16);
bit 7 of each byte is the leftmost pixel.

### Unicode text

The core's accessors take a **cell**: `0x20..0xFF` is CP437 (cell `0xE7`
is 'τ', not 'ç'), and the extension block `KASHI_EXT_FIRST..KASHI_EXT_LAST`
holds glyphs no printable CP437 byte draws: … � ☺ ☻ ♥ ♦ ♣ ♠ • ◘ ○ ◙ ♂ ♀ ♪ ♫
☼ ► ◄ ↕ ‼ ¶ § ▬ ↨ ↑ ↓ → ← ∟ ↔ ▲ ▼ — – − × ‘ ’ “ ” ● ✓ ✗ ⚠ ³. Unicode text maps to cells through the freestanding core:

| API | |
|-----|---|
| `kashi_cp437_from_unicode(cp)` | Cell for codepoint `cp`, or `0` (no built-in glyph): ASCII → itself, the 128 CP437 high-half characters → `0x80..0xFF` (U+00E7 'ç' → `0x87`), U+2302 '⌂' → `0x7F`, the 46 above → the extension cells, 91 aliases → a cell that draws the same thing ('━' as '─', '╭' as '┌', 'μ' as 'µ'); everything else (controls, U+007F DELETE included) → `0`. Allocation-free; call after `kashi_font_init`. |
| `KASHI_EXT_FIRST` / `KASHI_EXT_LAST` / `KASHI_EXT_COUNT` | The extension block's bounds (`0x100` / `0x12D` / `46`; the last two can rise). `KASHI_GLYPH_*` and `kashi_font_first` / `_count` still describe the CP437 range only. |

The library face's `kashi_font_row` / `_ptr` / `_row_byte` do this mapping
for you on built-in ids (through 1.0.10 they took the raw cell, so 'ç'
drew 'τ'). Byte-indexed consumers see no change from the map.
Every byte of `0x20..0xFF` is what 1.0.x shipped, except 86 glyphs of the 8×8's
high half, corrected in 1.4.0
([ADR 0007](docs/adr/0007-cga-high-half-from-linux-pd.md)). See
[ADR 0011](docs/adr/0011-unicode-to-cp437-and-extension-glyphs.md) and
[ADR 0013](docs/adr/0013-pictures-marks-and-aliases.md).

Runtime-loaded fonts get ids `≥ KASHI_RT_FONT_BASE` (= 3 as of 1.0.0),
assigned in load order.

## Loading runtime fonts

| Format | API | File cap |
|--------|-----|----------|
| **PSF1 / PSF2** (Linux console) | `kashi_load_psf(buf, len)` / `kashi_load_psf_file(path)` | 256 KiB |
| **BDF** (X11 source) | `kashi_load_bdf(buf, len)` / `kashi_load_bdf_file(path)` | 4 MiB |
| **PCF** (X11 compiled) | `kashi_load_pcf(buf, len)` / `kashi_load_pcf_file(path)` | 4 MiB |
| **Any of them, from a stream** (1.5.0) | `kashi_load_psf_stream` / `_bdf_stream` / `_pcf_stream(read_fn, ctx)` | 32 MiB (PSF: 256 KiB) |
| **Raw byte tables** | `kashi_register_font(w, h, bytes, count)` | — |
| **Sidecar Unicode tables** (psfaddtable convention) | `kashi_attach_unicode_table*` (binary) / `kashi_attach_unicode_text*` (text) | 256 KiB |

All loaders return a `font_id ≥ KASHI_RT_FONT_BASE` on success or
`0 - <KashiResult>` on failure (negative). See
[`docs/api/loading.md`](docs/api/loading.md).

A font's cell is at most 32 × 32 pixels. Since 1.5.0 BDF and PCF fonts may be
proportional; `kashi_font_advance`, `kashi_font_origin_x`,
`kashi_font_baseline`, `kashi_font_ascent` and `kashi_font_descent` say where
the cells go ([Laying out text](docs/api/accessors.md#laying-out-text)).

## Quick start (freestanding core)

```cyrius
include "src/font_data.cyr"

kashi_font_init();   # populate the three built-in tables (once at boot)

# Hot-path render: resolve once, read rows directly.
var p = kashi_glyph_ptr(KASHI_FONT_VGA_8X16, 0x41);   # 'A'
if (p != 0) {
    var row = 0;
    while (row < 16) {
        var bits = load8(p + row);   # bit 7 = leftmost pixel
        # blit `bits` at (col, row + base_y) ...
        row = row + 1;
    }
}
```

For **Unicode** text, map each decoded scalar to its cell first —
`kashi_glyph_ptr(KASHI_FONT_VGA_8X16, kashi_cp437_from_unicode(u))` — and
draw a truncated title's '…' with `kashi_cp437_from_unicode(0x2026)`.

All accessors are **bounds-safe** for the full `i64` input domain
— out-of-range inputs return safe sentinels (`0` row byte, `0`/null
ptr), never a wild dereference. Fuzzed (`tests/kashi.fcyr`) over the
full integer range of each argument.

## Quick start (userland — load a PSF font)

Declare the bundle as a dep and `cyrius deps` vendors it as
`lib/kashi.cyr`, pulling the six stdlib leaves its sidecar names
(`syscalls`, `vec`, `alloc`, `string`, `io`, `fnptr` — `syscalls` since 1.3.0,
for the file reader's `fstat`, and `fnptr` since 1.5.0, for a stream's read
function; since 1.1.1 the bundle also opens with
the matching `include "lib/…"` lines, cyrius 6.6.18's requires block):

```toml
[deps.kashi]
git     = "https://github.com/MacCracken/kashi.git"
tag     = "1.5.0"
modules = ["dist/kashi.cyr"]
```

```cyrius
include "lib/kashi.cyr"       # "src/lib.cyr" inside this repo

fn main() {
    alloc_init();                 # the library face allocates glyph stores
    kashi_font_init();

    var id = kashi_load_psf_file("default8x16.psfu");
    if (id < 0) { return 1; }     # 0 - KASHI_EFORMAT / 0 - KASHI_EINVAL

    # Render 'A' at row 7:
    var bits = kashi_font_row(id, 0x41, 7);

    # Hot path: resolve once via kashi_font_ptr, then load8 in a tight loop.
    var p = kashi_font_ptr(id, 0x41);
    # ... see docs/api/accessors.md ...
    return 0;
}

var r = main();
syscall(SYS_EXIT, r);
```

The font is kbd's, decompressed first:
`gunzip -c /usr/share/kbd/consolefonts/default8x16.psfu.gz > default8x16.psfu`.

## How agnos consumes the freestanding core

agnos's kernel integrated kashi at agnos 1.37.5 (2026-05-28). Its
`cyrius.cyml`:

```toml
[deps.kashi]
path    = "../kashi"
modules = ["src/font_data.cyr"]
```

That block documents the contract. agnos's own `scripts/build.sh` pulls the
file in, from the sibling checkout or from a clone of its pinned tag. A
consumer that others or CI must resolve needs `git` + `tag` instead: a
path-only entry works only where the sibling checkout exists, and `cyrius
deps --locked` refuses it (see the getting-started guide).

Only `src/font_data.cyr` is `include`d — the entire library face
(parsers, allocations, file I/O) is invisible to the kernel link.
`kashi_font_init()` runs at console init; the per-glyph render loop
uses `kashi_glyph_ptr` + `load8`.

## Build & test

```sh
cyrius deps                                # resolve stdlib deps
cyrius build src/lib.cyr build/kashi       # build the library
cyrius run   src/main.cyr                  # demo: 'A' in both 8-wide built-ins, then '…' and '�'
cyrius test                                # unit (src/test.cyr) + integration (tests/*.tcyr)
cyrius fuzz  tests/kashi.fcyr              # parser fuzz, round-trip oracles, the accessor bounds contract
cyrius bench tests/kashi.bcyr              # accessor benchmarks
cyrius vet   src/font_data.cyr             # freestanding core: no includes
cyrius build --no-deps src/font_data.cyr build/core   # ...and no outside calls: must print no "undefined function"
cyrius distlib                             # regenerate dist/kashi.cyr (tracked; CI fails on drift)
```

`docs/examples/glyph_sheet.cyr` renders every built-in glyph as hex; CI
pins its output's sha256 (`docs/examples/glyph_sheet.sha256`), so a glyph
change — or a toolchain whose codegen changes what the font says — cannot
land unnoticed. See [`docs/guides/getting-started.md`](docs/guides/getting-started.md).

## Documentation

- **[`docs/api/`](docs/api/)** — public API reference (frozen 1.0,
  extended additively in 1.1 and 1.5). 6 files covering all 53 public functions
  and 21 enum groups, with signature, params, return convention, code
  example, stability note per symbol.
- [`docs/guides/`](docs/guides/) — task-oriented how-tos: getting
  started, loading [PSF](docs/guides/loading-psf-fonts.md),
  [BDF](docs/guides/loading-bdf-fonts.md),
  [PCF](docs/guides/loading-pcf-fonts.md).
- [`docs/adr/`](docs/adr/) — 14 architecture decisions, *why* each
  major choice (the freestanding split, codepoint addressing,
  wide-glyph rows, BDF / PCF / PSF u-variant scope, the Unicode → CP437
  map, the extension glyphs and the aliases, how maps are built and files
  read, how proportional glyphs share a cell and streams are read).
- [`docs/architecture/`](docs/architecture/) — non-obvious invariants
  (module-scope `var X[N]` is N u64 slots: the glyph buffers are
  byte-addressed and sized bytes ÷ 8).
- [`docs/examples/`](docs/examples/) — runnable examples against the
  freestanding core (`glyph_sheet.cyr`, also the toolchain-bump
  verification tool).
- [`docs/benchmarks.md`](docs/benchmarks.md) — hot-path numbers and
  the version-over-version trend.
- [`docs/audit/`](docs/audit/) — seven security audits, the latest
  2026-12-23 (1.5.0); summaries in [`SECURITY.md`](SECURITY.md).
- [`docs/development/state.md`](docs/development/state.md) — live
  state snapshot.
- [`CHANGELOG.md`](CHANGELOG.md) — full release history.

## Stability

- **API frozen** as of 0.9.0; locked-in at 1.0.0.
- Within the 1.x line: no signature changes, no removals, no
  semantic changes to documented behavior. New functions and new
  enum members are additive (1.1.0: `kashi_cp437_from_unicode`,
  `KashiExtRange`).
- Anything prefixed with `_kashi_` is internal and may change at
  any time.
- See [`docs/api/README.md`](docs/api/README.md) for the full
  stability promise.

## License

GPL-3.0-only.

The 8×16 font, the high half of the 8×8 and CP437's pictures are bitmaps from
Linux's `lib/fonts/font_8x16.c` and `font_8x8.c`, which carry GPL-2.0. kashi
takes the bitmaps, not the files' code. What that rests on is in
[ADR 0004's amendment](docs/adr/0004-cp437-glyph-range.md).
