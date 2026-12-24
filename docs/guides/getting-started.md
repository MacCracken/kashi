# Getting started with kashi

> **Last Updated**: 2026-12-23 (1.5.0 — `tag` lines, six stdlib modules, the suites; 1.4.0 — the extension block's new cells and the aliases; 1.3.1 — the pin at cyrius 6.7.24, `[test]` modules, the installer, the suites, `tag` lines; 1.3.0 — `tag` lines, the test suites; 1.2.2 — `tag` lines; 1.2.1 — the pin at cyrius 6.7.18, `tag`
> lines bumped, the consumer-`path` description matches the stack; 1.2.0 —
> the 6.7.6 local-`path` rule; 1.1.1 — glyph buffers right-sized, a
> bare `cyrius test` runs both suites; 1.1.0 — Unicode
> text: `kashi_cp437_from_unicode` and the extension glyphs; rewritten for the
> frozen 1.0 surface at 1.0.9)

kashi is the AGNOS console-font subsystem: three built-in CP437 bitmap fonts
that a framebuffer console paints straight from static tables, plus runtime loading of
PSF / BDF / PCF fonts for userland. The public API has been **frozen since
1.0.0** (1.1.0 added to it, changing nothing) — the reference is
[`../api/`](../api/), and nothing in this guide goes beyond it.

kashi has **two faces** with a hard, file-level boundary. If you read one
thing first, read [ADR 0001](../adr/0001-freestanding-font-data-core.md):
it explains why the glyph tables live in a file that links nothing, and why
that file is the one the kernel takes.

## Prerequisites

- The Cyrius toolchain at the version pinned in `cyrius.cyml`
  (`[package].cyrius`). The `cyrius` shim re-execs the pinned version when
  run inside the repo, so `cyrius --version` here reports the pin, not
  whatever `~/.cyrius/current` says. CI installs exactly that pin:

  ```sh
  CYRIUS_VERSION="$(grep '^cyrius = ' cyrius.cyml | sed 's/cyrius = "\(.*\)"/\1/')"
  curl -fsSL "https://github.com/MacCracken/cyrius/releases/download/$CYRIUS_VERSION/install.sh" | CYRIUS_VERSION="$CYRIUS_VERSION" sh
  ```

- Nothing else. kashi has no git-deps. Its only dependencies are stdlib
  modules, which `cyrius deps` vendors into the (gitignored) `lib/`
  directory: six that the library face calls (`cyrius.cyml [deps].stdlib`)
  and three that only the tests, benchmarks and fuzz harness get
  (`[test].stdlib`).

## Build, test, verify

```sh
cyrius deps                              # vendor the stdlib leaves into lib/
cyrius build src/lib.cyr build/kashi     # the library face
cyrius run   src/main.cyr                # demo: 'A' in both 8-wide built-ins, then '…' and '�', as ASCII art
cyrius test                              # unit (src/test.cyr) + integration (tests/*.tcyr)
cyrius vet   src/font_data.cyr           # no includes: MUST print "no dependencies" — the freestanding boundary
cyrius build --no-deps src/font_data.cyr build/core   # ...and no outside calls: MUST print no "undefined function"
cyrius fuzz  tests/kashi.fcyr            # parser fuzz, round-trip oracles, accessor bounds contract
cyrius bench tests/kashi.bcyr            # hot-path timings (CI runs it with CYRIUS_DCE=1)
cyrius fmt   src/lib.cyr --check         # per file; CI checks src/, tests/ and docs/examples/
cyrius lint  src/lib.cyr                 # per file; expected: 0 warnings, 0 untracked deferrals
cyrius distlib                           # regenerate dist/kashi.cyr + dist/kashi.deps (tracked; CI fails on drift)
cyrius build docs/examples/glyph_sheet.cyr build/glyph_sheet && ./build/glyph_sheet | sha256sum
                                         # must equal docs/examples/glyph_sheet.sha256 (CI checks)
```

On the pinned cyrius (6.7.24) a bare `cyrius test` runs every suite. First
comes the `[test].files` entry, `src/test.cyr` (~490 assertions, including
the byte-fidelity pins for the built-in tables and the storage-sizing
checks). Then comes every `tests/*.tcyr`:
- `tests/kashi.tcyr`, ~180: structural invariants for all three built-ins,
  the Unicode → cell map, file round-trips;
- since 1.3.0, the hardening suites `maps`, `parsers`, `pcf_formats` and
  `files`: ~810 more;
- since 1.3.1, `psf_rules`, `bdf_rules`, `pcf_rules` and `api_rules`, ~470:
  what each parser and the registry must refuse, one rule at a time;
- since 1.5.0, `own_box`, `streams` and `text_tables`, ~930: proportional fonts
  read back pixel by pixel, loads from a read function, ranges and sequences.

Each file must end in an "N passed, 0 failed" summary. `cyrius test
src/test.cyr` or `cyrius test tests/maps.tcyr` runs one alone. CI also runs
everything under `CYRIUS_POISON=1`.
(Below 6.6.17 a bare run skipped the unit suite — kashi's pin was 6.6.6
through 1.1.0.)

`.github/workflows/ci.yml` runs these — build smoke (library + DCE'd demo +
the glyph-sheet pin), `cyrius test`, fmt/lint/vet + the dist drift gate,
bench, fuzz. It adds what [`CONTRIBUTING.md`](../../CONTRIBUTING.md) lists:
the freestanding files built alone, the other targets compiled, and the
suites under qemu-aarch64.
`cyrius deps` checks every vendored file against the tracked `cyrius.lock`
(since 1.1.1) and refuses one the toolchain's snapshot carries differently.

## Layout

| Path | Face | What it is |
|---|---|---|
| `src/font_data.cyr` | **Freestanding core** | The three built-in glyph tables (CP437 + the extension glyphs), the 11 accessors, and the Unicode → cell map `kashi_cp437_from_unicode`. NO stdlib, NO heap, NO syscalls — `store8`/`load8` + arithmetic only. The agnos kernel `include`s this file directly. |
| `src/font_psf.cyr`, `src/font_bdf.cyr`, `src/font_pcf.cyr` | Library (parsers) | Heapless format parsers — also dependency-free (`load8` + arithmetic), but they serve the library face. |
| `src/lib.cyr` | **Library face** root (`[build].entry`) | Runtime font registry, `kashi_load_*` / `kashi_register_font` / `kashi_attach_unicode_*`, and the unified `kashi_font_*` accessors. Uses the stdlib (allocation, file I/O). `include`s the core and the parsers — never the reverse. |
| `src/main.cyr` | demo | Renders `'A'` in the two 8-wide built-ins, then '…' and '�' through `kashi_cp437_from_unicode`. |
| `src/test.cyr` | tests | Unit suite (`[test].files`). |
| `tests/*.tcyr`, `tests/kashi.bcyr` / `.fcyr` | tests | Integration suites, benchmarks, fuzz harness. |
| `dist/kashi.cyr`, `dist/kashi.deps` | Library face, bundled | Output of `cyrius distlib` from the `[lib]` module list — the single-file, vendorable form of the library face, plus a sidecar naming the stdlib leaves it needs. Tracked; CI fails if it drifts from `src/`. |
| `docs/examples/glyph_sheet.cyr` (+ `.sha256`) | example / gate | Renders every built-in glyph (CP437, then the extension cells) as hex. CI pins the output's sha256 — the whole-table fidelity check and the toolchain-bump verification tool. |
| `docs/api/` | reference | The frozen surface: [`core.md`](../api/core.md) for kernels, [`loading.md`](../api/loading.md) / [`accessors.md`](../api/accessors.md) / [`attach.md`](../api/attach.md) for userland, [`parsers.md`](../api/parsers.md), [`codes.md`](../api/codes.md). |
| `docs/adr/`, `docs/architecture/`, `docs/guides/` | docs | Decisions, non-obvious invariants, how-tos. |

## Pick a face

| You want… | Take | Because |
|---|---|---|
| Glyph bytes for a console, splash, or BBS-style art — including in a freestanding kernel | **Freestanding core** (`src/font_data.cyr`) | It is the whole built-in font set with no link cost beyond its own tables (16.2 KB of storage since 1.4.0, 13.7 KB from 1.1.1 to 1.3.1; memory only from cyrius 6.7.20) and accessors. Every current consumer takes this: the agnos kernel, dhancha, crab, puka, aethersafha, jalwa, thoth. |
| To **load fonts at runtime** (PSF / BDF / PCF / raw tables) or attach Unicode sidecar tables | **Library face** (`dist/kashi.cyr`, or `src/lib.cyr` in-repo) | The loaders, the registry, and the codepoint-addressed accessors live here. |

The library face is a measured cost, not a free upgrade. One dhancha program
(its UTF-8 text test, cyrius 6.7.18, kashi 1.4.0) is 65,224 bytes (9 %)
larger with the full face than with the core, or 11,976 bytes (5 %) when both
are built with `CYRIUS_DCE=1`. (At 1.0.6 the difference was 183,360 bytes and
DCE reclaimed none of it: ADR 0001, amendment.) Wanting glyph bytes is not a
reason to take it.

## The freestanding core

### Consume it

Declare the core as a single-module dep. Six of the seven consumers do this
(agnos uses `path` only; the others carry `git` + `tag`, and a `path` to a
sibling checkout is an optional dev override that most keep commented out):

```toml
[deps.kashi]
git     = "https://github.com/MacCracken/kashi.git"
tag     = "1.5.0"
path    = "../kashi"                  # optional; on cyrius >= 6.7.6, only under --local
modules = ["src/font_data.cyr"]       # vendored as lib/kashi_font_data.cyr
```

Below cyrius 6.7.6 a live `path` wins over the tag. From 6.7.6 a `path` beside
`git` / `tag` is a dev override: a default build builds the tag, and the
sibling is used only in local mode (`--local` / `CYRIUS_LOCAL=1`). An entry
with only a `path` still resolves in your own manifest, but only on a machine
that has the sibling: `cyrius deps --locked` refuses it, and so does any
project that depends on yours by tag.

The seventh consumer, thoth, copies the file into its own tree with a script
instead.

`cyrius deps` vendors it as `lib/kashi_font_data.cyr` (named deps are
namespaced `lib/<dep>_<basename>`). Then, in your source:

```cyrius
include "lib/kashi_font_data.cyr"
```

That is the only line a `[deps] stdlib = []` kernel needs; the file has no
dependencies, and `cyrius vet lib/kashi_font_data.cyr` on your side will
say so.

### Render a glyph

Populate the tables once, then read rows. The tables are zero-filled until
`kashi_font_init()` runs, so an early access renders blank rather than
crashing; `kashi_font_is_ready()` tells you which state you are in.

```cyrius
kashi_font_init();                                    # once, before the first render

# Hot path: resolve the glyph base once, then read rows with load8.
var p = kashi_glyph_ptr(KASHI_FONT_VGA_8X16, 0x41);   # 'A'; 0 (null) if out of range
if (p != 0) {
    var h = kashi_font_height(KASHI_FONT_VGA_8X16);   # 16
    var row = 0;
    while (row < h) {
        var bits = load8(p + row);                     # bit 7 = leftmost pixel
        # blit `bits` at (x, y + row) ...
        row = row + 1;
    }
}

# Or, per row, bounds-checked every time:
var bits7 = kashi_glyph_row(KASHI_FONT_VGA_8X16, 0x41, 7);   # one byte; 0 if out of range
```

The built-ins:

| id | Constant | Cell | Bytes / row | Source |
|---|---|---|---|---|
| 0 | `KASHI_FONT_VGA_8X16` | 8×16 | 1 | VGA-style, the glyphs of Linux's `font_8x16.c` — the table agnos's `fb_console.cyr` renders |
| 1 | `KASHI_FONT_CGA_8X8` | 8×8 | 1 | Hand-drawn AGNOS ASCII low half + Linux's `font_8x8.c` high half |
| 2 | `KASHI_FONT_VGA_9X16` | 9×16 | 2 | Derived at init from font 0 + the VGA col-9 rule (ADR 0006) |

All three cover `0x20..0xFF` (full CP437, `KASHI_GLYPH_COUNT = 224`) plus
the extension cells after it (`KASHI_EXT_FIRST..KASHI_EXT_LAST`: '…', '�',
and since 1.4.0 CP437's pictures ☺ … ▼ and marks such as '—', '×', '✓').
Metadata comes from `kashi_font_width` / `_height` / `_first` /
`_count` / `_stride(font_id)` (`_first` / `_count` describe the CP437 range);
`kashi_glyph_encoded(ch)` is the caller-facing range gate.

### Draw Unicode text

The accessors above take a **cell**, and cells `0x80..0xFF` are CP437, not
Latin-1 — cell `0xE7` is 'τ'. Passing UTF-8 bytes (or decoded codepoints)
straight to `kashi_glyph_row` draws mojibake: "Ä" (`C3 84`) comes out as `├ä`.
Decode the UTF-8 yourself, then map each scalar to its cell once per glyph:

```cyrius
var cell = kashi_cp437_from_unicode(u);    # u: one decoded Unicode scalar
if (cell == 0) {                           # no built-in glyph for u
    cell = kashi_cp437_from_unicode(0xFFFD);   # draw '�' (or skip — 0 renders blank)
}
var p = kashi_glyph_ptr(KASHI_FONT_VGA_8X16, cell);
# ... load8(p + row) per row ...

# A truncated title gets a real ellipsis:
var ell = kashi_cp437_from_unicode(0x2026);   # U+2026 '…'
```

ASCII maps to itself, the 128 CP437 high-half characters to their cells
(U+00E7 'ç' → `0x87`, U+2500 '─' → `0xC4`), U+2302 '⌂' to `0x7F`, 46 more
('…', '—', '→', '✓' …) to the extension cells, and 91 aliases to a cell that
draws the same thing ('━' as '─', 'μ' as 'µ'); everything else — controls included, U+007F
DELETE among them — is `0`. Call `kashi_font_init()` first: the CP437 half of
the map is built there. Raw CP437 **bytes** (art files, BBS screens) are
already cells: pass them straight to `kashi_glyph_*` as before. Full table in
[`../api/core.md`](../api/core.md#kashi_cp437_from_unicodecp); the reasoning
in [ADR 0011](../adr/0011-unicode-to-cp437-and-extension-glyphs.md) and
[ADR 0013](../adr/0013-pictures-marks-and-aliases.md).

**Wide glyphs.** `kashi_font_stride(id)` is the bytes per row — `1` for the
8-wide fonts, `2` for the 9×16. `kashi_glyph_row` returns the *leading*
byte only; for stride 2 read the second byte with
`kashi_glyph_row_byte(id, ch, row, 1)`, or walk `load8(p + row * stride + b)`
from the pointer. For the 9×16, byte 1 holds column 8 in its bit 7.

**Bounds.** Every accessor is safe for the full `i64` input domain:
out-of-range `font_id` / `ch` / `row` / `byte_idx` returns the sentinel
(`0` row byte, `0` null pointer), never a wild dereference. A kernel renders
whatever comes back, so this is the trust boundary — see `SECURITY.md`.

## The library face (userland)

### Consume it

`cyrius distlib` folds the `[lib]` module list into a single file,
`dist/kashi.cyr`, and writes `dist/kashi.deps` beside it naming the six
stdlib leaves the fold needs (`syscalls`, `vec`, `alloc`, `string`, `io`,
`fnptr`). That bundle is what a consumer declares —
**not** `src/lib.cyr`, whose `include "src/font_data.cyr"` is a path
relative to kashi's own root and cannot resolve once vendored (ADR 0001,
amendment):

```toml
[deps.kashi]
git     = "https://github.com/MacCracken/kashi.git"
tag     = "1.5.0"
path    = "../kashi"
modules = ["dist/kashi.cyr"]          # vendored as lib/kashi.cyr
```

`cyrius deps` copies the bundle to `lib/kashi.cyr`, reads the sidecar next
to it and pulls those stdlib leaves into your `lib/`. You don't have to list
them in your own `[deps].stdlib`; one that you do list is taken once. Then:

```cyrius
include "lib/kashi.cyr"
```

The bundle is tracked in git and attached to every release since 1.0.10
(before that `dist/` was gitignored, so the `git` + `tag` form could not
resolve it — ADR 0001, addendum). CI regenerates it and fails on drift, so
the bundle at a tag is exactly what `src/` at that tag folds to.

Inside this repo — the demo, the tests, the benchmarks — `include
"src/lib.cyr"` is the right spelling; that is the one place the
repo-relative include resolves.

### Load a font and read it

```cyrius
include "lib/kashi.cyr"       # or "src/lib.cyr" inside this repo

fn main() {
    alloc_init();                 # the library face allocates glyph stores
    kashi_font_init();            # built-ins are still there, ids 0..2

    var id = kashi_load_psf_file("default8x16.psfu");
    if (id < 0) { return 1; }     # 0 - KASHI_EFORMAT / 0 - KASHI_EINVAL

    # Unified accessors work for built-in AND runtime ids, addressed by Unicode
    # codepoint (a built-in maps it through kashi_cp437_from_unicode, 1.1.0):
    var h = kashi_rt_font_height(id);               # a built-in's is kashi_font_height
    var bits = kashi_font_row(id, 0x41, 7);         # one row byte; 0 if out of range
    var ccedil = kashi_font_row(KASHI_FONT_VGA_8X16, 0xE7, 12);   # 'ç' — CP437 cell 0x87

    # Hot path, same shape as the core:
    var p = kashi_font_ptr(id, 0x41);
    return 0;
}

var r = main();
syscall(SYS_EXIT, r);
```

kbd installs that font compressed, so decompress it first:
`gunzip -c /usr/share/kbd/consolefonts/default8x16.psfu.gz > default8x16.psfu`.

Runtime fonts get ids `≥ KASHI_RT_FONT_BASE` (`3`), in load order. Every
loader — `kashi_load_psf` / `_bdf` / `_pcf`, their `_file` and `_stream`
variants, and `kashi_register_font` — returns a font id on success or a **negative**
`0 - <KashiResult>` on failure, so `if (id < 0)` is the whole error check.

Format specifics, accepted subsets, and caps are in the per-format guides:
[PSF](loading-psf-fonts.md) (incl. Unicode sidecar tables),
[BDF](loading-bdf-fonts.md), [PCF](loading-pcf-fonts.md). The full
signatures are in [`../api/loading.md`](../api/loading.md) and
[`../api/accessors.md`](../api/accessors.md).

## Adding a built-in font

A new built-in goes in the **freestanding core** so the kernel sees it. The
9×16 (0.5.1, ADR 0006) and the CGA high half (0.5.2, ADR 0007) are the
precedents; follow their shape.

1. **Id.** Add the next `KashiFontId` member (`3`), and bump
   `KASHI_RT_FONT_BASE` in `src/lib.cyr` from `3` to `4` — runtime ids start
   above the built-ins, and the library reads the constant everywhere, so
   this is semver-compatible. One test counts the built-ins by number and
   fails until you raise it: the `3` in `src/test.cyr`'s "library surface"
   group.
2. **Buffer.** Add a module-scope buffer for the 224 CP437 cells **plus**
   the `KASHI_EXT_COUNT` extension cells, sized in **u64 slots**: module-scope
   `var X[N]` reserves 8N bytes, so N = `(224 + 46) * rows * stride / 8`.
   That is whole only when rows × stride is a multiple of 4. Otherwise round
   up (an 8×14 font needs 472.5, so 473), and let the two checks that expect
   slots × 8 to equal the bytes used accept the spare 4 bytes:
   `src/test.cyr`'s "storage" group and `fuzz_core_geometry` in
   `tests/kashi.fcyr`. Add
   the size to `_KashiFontStore` and declare `var kashi_fontX[_KASHI_FONTX_SLOTS];`
   (the existing three are 540 / 270 / 1,080 slots = 4,320 / 2,160 / 8,640 bytes),
   then add the buffer to `src/test.cyr`'s "storage" group (slots × 8 ==
   bytes used, and its span in the pairwise-disjoint check) and to
   `_t_core_fnv`. Writing the byte count as N reserves 8× — kashi did that
   until 1.1.1 — see
   [`../architecture/001-*`](../architecture/001-module-scope-var-array-byte-addressing.md).
3. **Table.** Add a packer in the shape of `kashi_fset16` / `kashi_fset8`,
   **keeping the `[KASHI_GLYPH_FIRST, KASHI_EXT_LAST]` guard** (audit
   2026-05-27, F1 — it costs nothing at init and stops a table typo from
   corrupting the neighbouring buffer, which sits flush against this one),
   then the literal wall in
   `kashi_font_init()` — including the 46 extension cells, drawn in the
   new font's weight (ADR 0011 and ADR 0013 show the existing ones).
   `kashi_cp437_from_unicode` needs no change: it names cells, and every
   font has every cell. A derived font (like the 9×16) computes its rows
   there instead of shipping a table.
4. **Accessors.** Wire the new id into every metadata accessor —
   `kashi_font_width` / `_height` / `_first` / `_count` / `_stride` — and
   `kashi_glyph_ptr`. `kashi_glyph_row` is written flat for speed (1.3.1) and
   carries its own copy of each font's row bound, buffer and stride: add a
   branch there, and one in `kashi_glyph_row_byte` if your stride is above 1.
   A branch missed in `kashi_glyph_ptr`, `_row` or `_row_byte` fails the fuzz
   harness's core contract; one missed in a metadata accessor fails
   `src/test.cyr`'s "rows match the metadata" group. In `src/lib.cyr`, add the
   id to `_kashi_font_met`: the font's baseline and ascent (equal for a
   built-in) and its descent, together the cell's height. Without that
   `kashi_font_baseline`, `_ascent` and `_descent` answer 0 for it, and
   `tests/own_box.tcyr` fails.
5. **Fidelity.** Pin the bytes in `src/test.cyr` the way the VGA `'A'` rows
   are pinned — byte-for-byte against the source table. The built-in tables
   are load-bearing; a glyph that drifts from what agnos renders is a bug
   even if every test still "passes". Add a structural group for the new id
   to `tests/kashi.tcyr` (the 9×16 one is the template), and give
   the fuzz harness the font's geometry in `tests/kashi.fcyr`: a line each in
   `_fz_core_h`, `_fz_core_stride` (if the stride is above 1), `_fz_core_base`
   and `_fz_core_bytes`. Until then it stops at once with `FAIL core
   (code 9)`. Then extend `docs/examples/glyph_sheet.cyr`'s
   `main` to dump the new font (a `dump_font` and a `dump_ext` line) and
   re-pin `docs/examples/glyph_sheet.sha256` (the old fonts' lines must be
   unchanged in the new sheet).
6. **Toolchain caveat.** Keep the table as u64 number literals, like the
   existing ones. A font shipped as one string instead would need a pin
   `≥ 6.6.4` once that string passes **64 KB** (older read-back defect: the
   table silently reads from its second byte with `rc=0`). The longest string
   in kashi today is 84 bytes. Recorded in the roadmap's pin-bump section.
7. **Boundary.** `cyrius vet src/font_data.cyr` must still print
   `no dependencies`, and `cyrius build --no-deps src/font_data.cyr
   build/core` must print no `undefined function`. Then `cyrius distlib` so
   the library-face bundle carries the font too.
8. **Docs.** `docs/api/core.md` (the id and the cell), `docs/api/codes.md`
   (`KashiFontId`, `KASHI_RT_FONT_BASE`), the built-in tables in the README,
   this guide and the PSF guide, `CHANGELOG.md`, `docs/development/state.md`,
   and an ADR — a new font is a decision, not a detail.

## Adding a runtime format

Runtime *loading* goes in the **library face**: a heapless parser module
`src/font_<fmt>.cyr` that uses nothing outside itself (`cyrius vet` says
"no dependencies", and `cyrius build --no-deps` on it prints no `undefined
function`), an `include` for it in `src/lib.cyr` beside the other parsers, a
`kashi_load_<fmt>` / `_file` pair there that registers through the existing
runtime registry, and the module added to `cyrius.cyml`'s `[lib] modules`
list before `src/lib.cyr`, so `cyrius distlib` folds it. Add the file to the
freestanding-files loop in `.github/workflows/ci.yml` and `release.yml`: both
name their files one by one. Add a fuzz loop for the parser in
`tests/kashi.fcyr`, a guide beside this one, and an ADR — [0008 (BDF)](../adr/0008-bdf-import.md) and
[0009 (PCF)](../adr/0009-pcf-import.md) show the expected shape and depth.

## Moving the toolchain pin

kashi emits fixed data, which makes a toolchain bump unusually easy to
verify: bump `[package].cyrius`, `cyrius deps`, build, test, `cyrius
distlib`, and let the glyph-sheet pin do the comparison — CI renders every
glyph of every built-in with the new toolchain and compares the sheet's
sha256 against `docs/examples/glyph_sheet.sha256`. A moved hash means
codegen changed what the font says — stop there. The full procedure is in
[`../development/roadmap.md`](../development/roadmap.md).

## When a change earns an ADR

A new storage model, any change at the freestanding boundary, a new
built-in font, a new format, or anything that touches the frozen surface.
Use [`../adr/template.md`](../adr/template.md); the index in
[`../adr/README.md`](../adr/README.md) lists the fourteen so far.

## Where to go next

- [`../api/README.md`](../api/README.md) — the audience guide: which
  reference file to read for which job, and the stability promise.
- [`../adr/0001`](../adr/0001-freestanding-font-data-core.md) — why the
  two faces exist, and the 1.0.6 amendment on consuming the library one.
- [`../benchmarks.md`](../benchmarks.md) — what the accessors cost.
- [`../../SECURITY.md`](../../SECURITY.md) and [`../audit/`](../audit/) —
  the bounds contract and the seven audits behind it.
- [`../../CONTRIBUTING.md`](../../CONTRIBUTING.md) — the rules of the road.
