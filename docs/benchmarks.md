# kashi — Benchmarks

> **Baseline captured**: 2026-05-27 (0.1.0). Raw data:
> [`benchmarks/history.csv`](benchmarks/history.csv) — one row per
> `(version, benchmark)`, appended each release for version-over-version
> comparison. This file is the human-readable view; the CSV is the source
> of truth.

## What's measured

The freestanding core is the hot path of any framebuffer console:
`kashi_glyph_row` runs once per pixel-row per glyph during text render, so
its cost is the per-character render floor. The suite (`tests/kashi.bcyr`)
measures the accessors in isolation:

| Benchmark | What it measures |
|---|---|
| `glyph_row` | One `kashi_glyph_row(font, ch, row)` — the per-pixel-row accessor (a few branches + one `load8`). |
| `glyph_ptr` | One `kashi_glyph_ptr(font, ch)` — base-pointer fetch (branches + pointer arithmetic, no load). |
| `scan_vga_8x16` | A full 224-glyph × 16-row sweep of the VGA font — a full-screen-repaint proxy. (Was 96 glyphs pre-0.4.0; see workload note below.) |
| `font_row_builtin` | `kashi_font_row` against a built-in id (the unified dispatcher's fast path). |
| `font_row_runtime` | `kashi_font_row` against a runtime-loaded font without a Unicode map (identity-index fallback). |
| `font_row_runtime_cp` | `kashi_font_row` against a runtime font WITH a Unicode map — binary search through the codepoint→glyph table. |
| `cp437_from_unicode_ascii` | `kashi_cp437_from_unicode(0x41)` — the Unicode → cell map's ASCII fast path (1.1.0, ADR 0011). |
| `cp437_from_unicode_high` | `kashi_cp437_from_unicode(0xE7)` — a CP437 high-half codepoint: binary search of the 128-entry reverse index. |
| `cp437_from_unicode_ext` | `kashi_cp437_from_unicode(0x2014)`: '—', an extension cell in U+2000..U+203F, which skips the binary search (1.4.0, ADR 0013). |
| `cp437_from_unicode_alias` | `kashi_cp437_from_unicode(0x256D)`: '╭', an alias. The search misses, then the compares for its range answer '┌' (1.4.0). |
| `cp437_from_unicode_none` | `kashi_cp437_from_unicode(0x0101)`: a codepoint below U+25A1 with no glyph. The search misses, then the compares for its range (1.4.0). |
| `font_row_builtin_cp` | `kashi_font_row(VGA, 0xE7, row)` — the library face on a built-in with a non-ASCII codepoint: map + core row fetch, per call. |
| `font_init` | One `kashi_font_init()`: packing the 8×16 and 8×8 tables (270 glyphs each since 1.4.0), deriving the 9×16 from the 8×16, and filling the Unicode index (1.1.0). Init-time work, but not a one-off everywhere: dhancha calls it on every bitmap-text draw. |
| `load_psf2_512`, `load_psf2_rev_4096`, `load_bdf_256`, `load_pcf_256` | One whole load of a font the bench builds in memory (1.3.0); described under *1.3.0* below. |
| `glyph_draw_ptr_rt` | One 8×16 glyph of a 512-glyph runtime font with a map: `kashi_font_ptr` once, then `load8` for each of its 16 rows (1.3.1). |
| `glyph_draw_row_rt` | The same glyph by 16 `kashi_font_row` calls, each looking the codepoint up again (1.3.1). |
| `seq_glyph_512` | One `kashi_font_seq_glyph` on a two-codepoint sequence among 512 (1.3.1). |
| `load_pcf_bmp` | Loading the `load_pcf_256` font behind an encodings table that spans U+0000 – U+FFFF, nearly all of it empty (1.3.1). |
| `load_bdf_prop_256` | One whole load of a BDF of 256 glyphs with boxes and advances of their own (1.5.0). |
| `load_bdf_stream_256` | The `load_bdf_256` font through `kashi_load_bdf_stream`, read from memory, so without the cost of a system call (1.5.0). |
| `load_pcf_prop_256` | One whole load of a PCF of 256 glyphs with boxes and advances of their own (1.5.0). |
| `font_advance_rt` | One `kashi_font_advance` on a runtime font with a map of 256 codepoints (1.5.0). |

## How to run

```sh
CYRIUS_DCE=1 cyrius bench tests/kashi.bcyr
```

`CYRIUS_DCE=1` matches the release/CI build (dead-code-eliminated). Run a
few times and take the steady-state figure; sub-microsecond ops use a
≥1e6-iteration batch to amortize `clock_gettime` overhead (see the
`tests/kashi.bcyr` header).

## Current — 1.5.0 (2026-12-23, cyrius 6.7.24)

Host: AMD Ryzen 7 5800H, x86_64 Linux, 81 % idle (load average 3.4 to 3.5,
three other single-threaded programs running). Two binaries, both built
`CYRIUS_DCE=1` on 6.7.24: **1.4.0**, the tag with its own `tests/kashi.bcyr`,
and **1.5.0**, whose bench file adds four rows. Nine interleaved rounds; the
table gives the median of the per-op means. 1.4.0's own figures came out up to
7 % above the ones recorded for it below.

| Benchmark | 1.4.0 | 1.5.0 | Δ | iters |
|---|---|---|---|---|
| `glyph_row` | 4.0 ns | **4.0 ns** | 0 % | 1,000,000 |
| `glyph_ptr` | 3.2 ns | **2.9 ns** | −9 % | 1,000,000 |
| `scan_vga_8x16` | 14.4 µs | **13.8 µs** | −4 % | 10,000 |
| `font_row_builtin` | 8.4 ns | **8.4 ns** | 0 % | 1,000,000 |
| `font_row_runtime` | 18.3 ns | **17.6 ns** | −4 % | 1,000,000 |
| `font_row_runtime_cp` | 28.4 ns | **27.6 ns** | −3 % | 1,000,000 |
| `cp437_from_unicode_ascii` | 3.4 ns | **3.4 ns** | 0 % | 1,000,000 |
| `cp437_from_unicode_high` | 16.3 ns | **16.1 ns** | −1 % | 1,000,000 |
| `cp437_from_unicode_ext` | 4.9 ns | **4.7 ns** | −4 % | 1,000,000 |
| `cp437_from_unicode_alias` | 21.3 ns | **21.1 ns** | −1 % | 1,000,000 |
| `cp437_from_unicode_none` | 21.7 ns | **21.8 ns** | +1 % | 1,000,000 |
| `font_row_builtin_cp` | 20.8 ns | **20.7 ns** | −1 % | 1,000,000 |
| `font_init` | 17.7 µs | **17.7 µs** | 0 % | 10,000 |
| `load_psf2_512` | 30.9 µs | **31.8 µs** | +3 % | 500 |
| `load_psf2_rev_4096` | 374 µs | **383 µs** | +2 % | 20 |
| `load_bdf_256` | 159 µs | **165 µs** | +4 % | 200 |
| `load_pcf_256` | 23.6 µs | **27.4 µs** | +16 % | 500 |
| `glyph_draw_ptr_rt` | 40.7 ns | **39.0 ns** | −4 % | 200,000 |
| `glyph_draw_row_rt` | 530.0 ns | **506.0 ns** | −5 % | 50,000 |
| `seq_glyph_512` | 97.7 ns | **95.9 ns** | −2 % | 200,000 |
| `load_pcf_bmp` | 234 µs | **237 µs** | +1 % | 100 |
| `load_bdf_prop_256` | – | **217 µs** | new | 200 |
| `load_bdf_stream_256` | – | **172 µs** | new | 200 |
| `load_pcf_prop_256` | – | **85.0 µs** | new | 500 |
| `font_advance_rt` | – | **31.2 ns** | new | 1,000,000 |

- **Loading checks and stores more.** Each glyph has a box to place in the cell
  and an advance to keep, and every byte comes through the layer that also
  serves streams. That is 1 to 4 % of most loads. It shows most where a load
  was cheapest: `load_pcf_256` takes 3.8 µs more for 256 glyphs, 15 ns each.
- **Glyphs with boxes of their own** cost more than full cells: each row is
  assembled, shifted to its columns and checked against the cell, where
  a full cell's rows are only copied (PCF) or decoded (BDF).
- **From a stream**, `load_bdf_256` takes 4 % longer than from memory.
- **Drawing, mapping and `font_init`**: the core did not change, and the
  accessors only read a registry record that has grown. Differences of up to
  9 % both ways are code placement.

**Sizes** (x86_64, cyrius 6.7.24):

| Binary | 1.4.0 | 1.5.0 |
|---|---|---|
| library, `build/kashi` | 145,376 B | **161,792 B** |
| demo, DCE | 37,560 B | **37,560 B** |

## Previous — 1.4.0 (2026-12-23, cyrius 6.7.24)

Host: AMD Ryzen 7 5800H, x86_64 Linux (load average 3.0 to 2.8, falling). Two
binaries, both built `CYRIUS_DCE=1` on 6.7.24 from the 1.4.0
`tests/kashi.bcyr`: **1.3.1** (the tag's source) and **1.4.0**. Nine
interleaved rounds; the table gives the median of the per-op means. 1.3.1's own
figures came out up to 8 % above the ones recorded for it below.

| Benchmark | 1.3.1 | 1.4.0 | Δ | iters |
|---|---|---|---|---|
| `glyph_row` | 3.9 ns | **3.8 ns** | −3 % | 1,000,000 |
| `glyph_ptr` | 2.7 ns | **3.0 ns** | +9 % | 1,000,000 |
| `scan_vga_8x16` | 13.3 µs | **13.8 µs** | +4 % | 10,000 |
| `font_row_builtin` | 8.0 ns | **8.0 ns** | 0 % | 1,000,000 |
| `font_row_runtime` | 17.3 ns | **17.4 ns** | +1 % | 1,000,000 |
| `font_row_runtime_cp` | 26.9 ns | **27.3 ns** | +2 % | 1,000,000 |
| `cp437_from_unicode_ascii` | 3.2 ns | **3.2 ns** | 0 % | 1,000,000 |
| `cp437_from_unicode_high` | 15.5 ns | **15.7 ns** | +1 % | 1,000,000 |
| `cp437_from_unicode_ext` | 17.7 ns | **4.7 ns** | −73 % | 1,000,000 |
| `cp437_from_unicode_alias` | 16.7 ns | **20.5 ns** | +22 % | 1,000,000 |
| `cp437_from_unicode_none` | 16.7 ns | **20.9 ns** | +25 % | 1,000,000 |
| `font_row_builtin_cp` | 20.1 ns | **19.8 ns** | −1 % | 1,000,000 |
| `font_init` | 15.1 µs | **17.2 µs** | +14 % | 10,000 |
| `load_psf2_512` | 30.6 µs | **30.0 µs** | −2 % | 500 |
| `load_psf2_rev_4096` | 366 µs | **362 µs** | −1 % | 20 |
| `load_bdf_256` | 151 µs | **152 µs** | +1 % | 200 |
| `load_pcf_256` | 22.5 µs | **22.6 µs** | +1 % | 500 |
| `glyph_draw_ptr_rt` | 39.5 ns | **39.0 ns** | −1 % | 200,000 |
| `glyph_draw_row_rt` | 505.0 ns | **506.0 ns** | 0 % | 50,000 |
| `seq_glyph_512` | 94.2 ns | **94.0 ns** | 0 % | 200,000 |
| `load_pcf_bmp` | 222 µs | **222 µs** | 0 % | 100 |

- **`font_init` +2.1 µs (+14 %).** 88 more glyphs to pack, 44 in each 8-wide
  font, and 44 more to derive for the 9×16.
- **'—' is faster than it was as a miss** (17.7 → 4.7 ns): its range skips the
  search. In 1.3.1 it answered `0`, so that row compares a glyph with no glyph.
- **An alias, or a codepoint below U+25A1 with no glyph, costs ~4 ns more**: the
  search misses first, as before, and the new compares follow.
- **ASCII and the CP437 high half** cost what they did.
- **`glyph_ptr` +0.3 ns and `scan_vga_8x16` +4 %.** The accessors' source did not
  change but for the value of one bound, so this is most likely code placement.
- **Loading** did not change: every row is within 2 %.

**Sizes** (x86_64, cyrius 6.7.24):

| Binary | 1.3.1 | 1.4.0 |
|---|---|---|
| library, `build/kashi` | 137,184 B | **145,376 B** |
| demo, DCE | 33,464 B | **37,560 B** |

## Earlier — 1.3.1 (2026-12-23, cyrius 6.7.24)

Host: AMD Ryzen 7 5800H, x86_64 Linux (load average falling from 3.0 to 2.3,
no other heavy process). Three binaries, all built `CYRIUS_DCE=1` from the
1.3.1 `tests/kashi.bcyr`: **1.3.0** on its own cyrius 6.7.18, **1.3.0's
source on 6.7.24**, and **1.3.1** on 6.7.24. So the toolchain's share and
kashi's can be told apart.

Nine interleaved rounds; the table gives the median of the per-op means.
1.3.0's own figures came out within 6 % of the ones recorded for it below
(`cp437_from_unicode_ascii`: 4.0 ns against 3.5).

| Benchmark | 1.3.0 (6.7.18) | 1.3.0 on 6.7.24 | 1.3.1 (6.7.24) | toolchain alone | kashi alone | both | iters |
|---|---|---|---|---|---|---|---|
| `glyph_row` | 18.1 ns | 10.0 ns | **3.7 ns** | −45 % | −63 % | **−80 %** | 1,000,000 |
| `glyph_ptr` | 7.4 ns | 3.5 ns | **2.5 ns** | −53 % | −27 % | **−66 %** | 1,000,000 |
| `scan_vga_8x16` | 59.0 µs | 34.5 µs | **12.6 µs** | −42 % | −64 % | **−79 %** | 10,000 |
| `font_row_builtin` | 23.0 ns | 13.0 ns | **7.5 ns** | −43 % | −42 % | **−67 %** | 1,000,000 |
| `font_row_runtime` | 44.9 ns | 27.3 ns | **16.4 ns** | −39 % | −40 % | **−64 %** | 1,000,000 |
| `font_row_runtime_cp` | 60.1 ns | 42.5 ns | **25.3 ns** | −29 % | −40 % | **−58 %** | 1,000,000 |
| `cp437_from_unicode_ascii` | 4.0 ns | 3.1 ns | **3.1 ns** | −23 % | 0 % | **−24 %** | 1,000,000 |
| `cp437_from_unicode_high` | 25.6 ns | 17.1 ns | **14.6 ns** | −33 % | −14 % | **−43 %** | 1,000,000 |
| `font_row_builtin_cp` | 41.4 ns | 27.1 ns | **19.0 ns** | −34 % | −30 % | **−54 %** | 1,000,000 |
| `font_init` | 20.9 µs | 14.2 µs | **15.1 µs** | −32 % | +6 % | **−28 %** | 10,000 |
| `load_psf2_512` | 63.6 µs | 33.7 µs | **28.9 µs** | −47 % | −14 % | **−55 %** | 500 |
| `load_psf2_rev_4096` | 1.11 ms | 765 µs | **344 µs** | −31 % | −55 % | **−69 %** | 20 |
| `load_bdf_256` | 259 µs | 163 µs | **143 µs** | −37 % | −12 % | **−45 %** | 200 |
| `load_pcf_256` | 42.5 µs | 33.9 µs | **21.2 µs** | −20 % | −38 % | **−50 %** | 500 |
| `glyph_draw_ptr_rt` | 76.9 ns | 53.7 ns | **37.1 ns** | −30 % | −31 % | **−52 %** | 200,000 |
| `glyph_draw_row_rt` | 1.14 µs | 847.0 ns | **476.0 ns** | −26 % | −44 % | **−58 %** | 50,000 |
| `seq_glyph_512` | 112.0 ns | 84.6 ns | **88.5 ns** | −24 % | +5 % | **−21 %** | 200,000 |
| `load_pcf_bmp` | 1.15 ms | 781 µs | **211 µs** | −32 % | −73 % | **−82 %** | 100 |

- **Rendering: 52 – 80 % less time per call.** Roughly half is the
  toolchain. kashi's half: a built-in row is one bounds check and one load
  from its font's own table, and a runtime accessor looks its font up once
  and checks its bounds in one place.
- **Loading: 45 – 82 % less.** Maps are sorted as single packed keys, and
  a PCF map is sized to the cells that map a glyph (`load_pcf_bmp`).
- **Slightly slower from kashi's side:** `font_init` by 6 % and
  `seq_glyph_512` by 5 %. With the toolchain's gain both are faster than
  1.3.0 as released.
- **The worst PSF load inside the 256 KiB cap** went from ~1.4 s to ~12 ms
  (`docs/audit/2026-12-23-audit.md`, P1). `tests/psf_rules.tcyr` keeps it
  there.

**Sizes** (x86_64):

| Binary | 1.3.0 (6.7.18) | 1.3.0 on 6.7.24 | 1.3.1 (6.7.24) |
|---|---|---|---|
| library, `build/kashi` | 204,088 B | 162,496 B | **137,184 B** |
| demo, DCE | 56,840 B | 33,456 B | **33,464 B** |

## Earlier — 1.3.0 (2026-10-30, cyrius 6.7.18)

Host: AMD Ryzen 7 5800H, x86_64 Linux (load average ~0.2). Two binaries,
both built `CYRIUS_DCE=1` on 6.7.18 from the same 1.3.0 `tests/kashi.bcyr`:
**1.2.2** (the tag, rebuilt in a scratch copy) and **1.3.0**. Nine
interleaved rounds; the table gives the median of the per-op means.

1.3.0 adds four **load-path** benches, the first since 0.1.0, booked by
the roadmap and called for by the 2026-10-30 audit. Each is fed an
in-memory font built by the bench itself:
- `load_psf2_512`: 512 glyphs 8×16 with one codepoint each;
- `load_psf2_rev_4096`: 4,096 table entries in reverse codepoint order,
  the old insertion sort's worst case at a size 1.2.2 still finishes;
- `load_bdf_256`: 256 glyphs 8×16;
- `load_pcf_256`: 256 glyphs 8×16, compressed metrics.

| Benchmark | 1.3.0 | 1.2.2 | Δ | iters |
|---|---|---|---|---|
| `glyph_row` | 17.5 ns | 17.7 ns | −1.0 % | 1,000,000 |
| `glyph_ptr` | 7.0 ns | 6.9 ns | +0.5 % | 1,000,000 |
| `scan_vga_8x16` | 57.7 µs | 58.1 µs | −0.7 % | 10,000 |
| `font_row_builtin` | 22.4 ns | 22.6 ns | −0.7 % | 1,000,000 |
| `font_row_runtime` | 43.9 ns | 44.0 ns | −0.3 % | 1,000,000 |
| `font_row_runtime_cp` | 58.9 ns | 59.0 ns | −0.1 % | 1,000,000 |
| `cp437_from_unicode_ascii` | 3.5 ns | 3.5 ns | +0.3 % | 1,000,000 |
| `cp437_from_unicode_high` | 25.2 ns | 24.6 ns | +2.4 % | 1,000,000 |
| `font_row_builtin_cp` | 41.0 ns | 40.3 ns | +1.7 % | 1,000,000 |
| `font_init` | 20.9 µs | 20.9 µs | 0.0 % | 10,000 |
| `load_psf2_512` | 63.2 µs | 60.7 µs | +4.0 % | 500 |
| `load_psf2_rev_4096` | **1.10 ms** | 44.2 ms | **−97.5 %** | 20 |
| `load_bdf_256` | 270 µs | 252 µs | +6.8 % | 200 |
| `load_pcf_256` | 42.3 µs | 41.8 µs | +1.3 % | 500 |

- **Hot accessors: flat.** `cp437_from_unicode_high` +2.4 % is the C1
  clamp's extra compare.
- **Typical loads: 1 – 7 % slower.** That is the cost of:
  - the already-sorted check that keeps them off the heapsort;
  - building maps before registering;
  - BDF's stricter parsing (field-boundary checks, the `ENDFONT` scan).
- **The reverse-ordered table: 40× faster.** It is quadratic in 1.2.2.
  At the 256 KiB cap the audit measured 204 s → 69 ms
  (`docs/audit/2026-10-30-audit.md`, L1).

## Earlier — 1.2.2 (2026-10-29, cyrius 6.7.18)

Host: AMD Ryzen 7 5800H, x86_64 Linux (load average ~0.3). Two binaries,
both built `CYRIUS_DCE=1` on 6.7.18: **1.2.1** (the tag, rebuilt in a
scratch copy) and **1.2.2**. Nine interleaved rounds; the table gives the
median of the per-op means. 1.2.2's one code change is a guard in
`kashi_pcf_cp_to_idx`, which no benchmark calls.

| Benchmark | 1.2.2 | 1.2.1 | Δ | iters |
|---|---|---|---|---|
| `glyph_row` | 17.7 ns | 17.8 ns | −0.6 % | 1,000,000 |
| `glyph_ptr` | 6.9 ns | 7.1 ns | −2.6 % | 1,000,000 |
| `scan_vga_8x16` | 59.0 µs | 59.0 µs | 0.0 % | 10,000 |
| `font_row_builtin` | 22.7 ns | 22.7 ns | −0.3 % | 1,000,000 |
| `font_row_runtime` | 44.4 ns | 45.2 ns | −1.8 % | 1,000,000 |
| `font_row_runtime_cp` | 60.0 ns | 59.3 ns | +1.1 % | 1,000,000 |
| `cp437_from_unicode_ascii` | 3.5 ns | 3.5 ns | 0.0 % | 1,000,000 |
| `cp437_from_unicode_high` | 25.0 ns | 25.1 ns | −0.4 % | 1,000,000 |
| `font_row_builtin_cp` | 40.9 ns | 40.7 ns | +0.6 % | 1,000,000 |
| `font_init` | 21.1 µs | 21.1 µs | +0.1 % | 10,000 |

**Flat**: mixed signs; the largest, `glyph_ptr` −0.2 ns, is in code that
did not change.

## Earlier — 1.2.1 (2026-10-29, cyrius 6.7.18)

Host: AMD Ryzen 7 5800H, x86_64 Linux (load average ~1.0). Two binaries,
both built `CYRIUS_DCE=1` from the same source: **1.2.0 on 6.7.9** (the
previous release, rebuilt in a scratch copy) and **1.2.1 on 6.7.18**. Nine
interleaved rounds; the table gives the median of the per-op means. 1.2.1
changes only the toolchain, so this table isolates cyrius 6.7.9 → 6.7.18.

| Benchmark | 1.2.1 / 6.7.18 | 1.2.0 / 6.7.9 | Δ | iters |
|---|---|---|---|---|
| `glyph_row` | 17.8 ns | 17.8 ns | −0.4 % | 1,000,000 |
| `glyph_ptr` | 7.1 ns | 7.1 ns | +0.4 % | 1,000,000 |
| `scan_vga_8x16` | 59.3 µs | 59.9 µs | −0.9 % | 10,000 |
| `font_row_builtin` | 22.8 ns | 22.7 ns | +0.2 % | 1,000,000 |
| `font_row_runtime` | 44.7 ns | 45.0 ns | −0.6 % | 1,000,000 |
| `font_row_runtime_cp` | 59.9 ns | 59.9 ns | 0.0 % | 1,000,000 |
| `cp437_from_unicode_ascii` | 3.6 ns | 3.6 ns | +0.2 % | 1,000,000 |
| `cp437_from_unicode_high` | 25.2 ns | 25.3 ns | −0.5 % | 1,000,000 |
| `font_row_builtin_cp` | 41.0 ns | 41.3 ns | −0.8 % | 1,000,000 |
| `font_init` | 21.2 µs | 21.1 µs | +0.2 % | 10,000 |

**Flat**: every row is within ±0.9 %, with mixed signs. The binaries are
the same size as 6.7.9's but not byte-identical (codegen and stdlib
offsets moved), and none of that shows up in an accessor.

## Earlier — 1.2.0 (2026-10-29, cyrius 6.7.9)

Host: AMD Ryzen 7 5800H, x86_64 Linux (load average ~1.4 at the start).
Two binaries, both built `CYRIUS_DCE=1` from the same source: **1.1.1 on
6.6.20** (the previous release, rebuilt in a scratch copy) and **1.2.0 on
6.7.9**. Nine interleaved rounds; the table gives the median of the per-op
means. 1.2.0 changes only the toolchain, so this table isolates cyrius
6.6.20 → 6.7.9.

| Benchmark | 1.2.0 / 6.7.9 | 1.1.1 / 6.6.20 | Δ | iters |
|---|---|---|---|---|
| `glyph_row` | 17.8 ns | 17.9 ns | −0.6 % | 1,000,000 |
| `glyph_ptr` | 7.5 ns | 7.4 ns | +0.9 % | 1,000,000 |
| `scan_vga_8x16` | 61.8 µs | 61.9 µs | −0.2 % | 10,000 |
| `font_row_builtin` | 23.3 ns | 23.7 ns | −1.6 % | 1,000,000 |
| `font_row_runtime` | 46.1 ns | 46.5 ns | −0.9 % | 1,000,000 |
| `font_row_runtime_cp` | 61.3 ns | 61.3 ns | +0.1 % | 1,000,000 |
| `cp437_from_unicode_ascii` | 3.8 ns | 3.7 ns | +1.4 % | 1,000,000 |
| `cp437_from_unicode_high` | 26.1 ns | 25.8 ns | +1.3 % | 1,000,000 |
| `font_row_builtin_cp` | 42.2 ns | 42.2 ns | 0.0 % | 1,000,000 |
| `font_init` | 21.7 µs | 22.1 µs | −1.5 % | 10,000 |

**Flat**: every row is within ±1.6 %, and the signs are mixed, so the
toolchain moved nothing measurable. Absolute figures sit 1–3.5 % below the
2026-10-13 session on the same host, for both binaries alike. That is
session-to-session drift, which is why the old pin is re-measured in the
same session.

## Earlier — 1.1.1 (2026-10-13, cyrius 6.6.20)

Host: AMD Ryzen 7 5800H, x86_64 Linux (load not recorded; only a read-only
file search ran alongside). Three binaries, built `CYRIUS_DCE=1` and run
interleaved, nine rounds; medians of the per-op means. **1.1.0 on 6.6.6**
is this session's baseline; **1.1.0 on 6.6.20** isolates the toolchain;
**1.1.1 on 6.6.20** adds the storage fix.

| Benchmark | 1.1.1 / 6.6.20 | 1.1.0 / 6.6.20 | 1.1.0 / 6.6.6 | iters |
|---|---|---|---|---|
| `glyph_row` | 18.1 ns | 18.2 ns | 17.8 ns | 1,000,000 |
| `glyph_ptr` | 7.5 ns | 7.5 ns | 7.6 ns | 1,000,000 |
| `scan_vga_8x16` | 63.0 µs | 62.9 µs | 63.3 µs | 10,000 |
| `font_row_builtin` | 24.0 ns | 24.0 ns | 23.9 ns | 1,000,000 |
| `font_row_runtime` | 47.0 ns | 47.1 ns | 46.9 ns | 1,000,000 |
| `font_row_runtime_cp` | 63.2 ns | 62.8 ns | 63.1 ns | 1,000,000 |
| `cp437_from_unicode_ascii` | 3.8 ns | 3.8 ns | 3.8 ns | 1,000,000 |
| `cp437_from_unicode_high` | 26.7 ns | 26.6 ns | 26.6 ns | 1,000,000 |
| `font_row_builtin_cp` | 43.5 ns | 43.2 ns | 43.3 ns | 1,000,000 |
| `font_init` | 22.5 µs | 22.3 µs | 22.4 µs | 10,000 |

**Flat**: every row is within ±2 % across the three — neither the
fourteen toolchain releases nor the storage fix moved an accessor. The fix
changes only how much storage is reserved; every access is the same
`&buffer + offset` load or store, and the bytes used were already
contiguous at the front of each buffer. What it does move is size —
−88,576 B per binary (`docs/development/state.md`, *Build & size*).

## Earlier — 1.1.0 (2026-10-09, cyrius 6.6.6)

Host: AMD Ryzen 7 5800H, x86_64 Linux, quiet (load average < 1).
Indicative single-host numbers, not a cross-machine guarantee. Absolute
figures sat ~5–8 % above the 2026-09-21 record on the same host, so the
**1.0.10 binary was re-measured in the same session** (the same
`font_init` bench appended to its suite) — that column is the one to
compare against. Medians of 9 interleaved runs (`CYRIUS_DCE=1`); a second,
loaded-host session (load average 3–6) gave the same deltas.

| Benchmark | 1.1.0 | 1.0.10, same session | iters |
|---|---|---|---|
| `glyph_row` | 17.7 ns | 17.2 ns | 1,000,000 |
| `glyph_ptr` | 7.4 ns | 7.4 ns | 1,000,000 |
| `scan_vga_8x16` | 62.1 µs | 60.3 µs | 10,000 |
| `font_row_builtin` | 23.7 ns | 20.7 ns | 1,000,000 |
| `font_row_runtime` | 46.5 ns | 46.6 ns | 1,000,000 |
| `font_row_runtime_cp` | 62.3 ns | 62.2 ns | 1,000,000 |
| `cp437_from_unicode_ascii` | 3.9 ns | — | 1,000,000 |
| `cp437_from_unicode_high` | 26.3 ns | — | 1,000,000 |
| `font_row_builtin_cp` | 42.6 ns | — | 1,000,000 |
| `font_init` | 22.0 µs | 20.8 µs | 10,000 |

What moved, and why:

- **`font_row_builtin` +3 ns** — the library face now maps a built-in's
  codepoint through `kashi_cp437_from_unicode` (the 1.1.0 fix), and
  `kashi_font_row` resolves on every call, i.e. per row. ASCII takes the
  4 ns fast path; a high-half codepoint costs ~26 ns (`font_row_builtin_cp`
  = 43 ns). Resolve once per glyph with `kashi_font_ptr` (or
  `kashi_cp437_from_unicode` + `kashi_glyph_ptr`) and the mapping is paid
  once, not 16 times.
- **`font_init` +1.2 µs (+6 %)** — about 0.2 µs for the two extension
  glyphs in each font and their 9×16 derivation, about 1.0 µs for filling
  the 128-entry Unicode index (measured by building the same tree without
  the fill). The index source is listed already sorted by codepoint and
  written with straight stores — no sort runs at init (ADR 0011 records
  why: sorting at init doubled the function). A consumer that calls
  `kashi_font_init()` per draw (dhancha) pays the 1.2 µs per draw;
  guarding the call with `kashi_font_is_ready()` makes it once.
- **`scan_vga_8x16` +3 %** — code placement, not work. The scan's only
  source change is `kashi_glyph_encoded`'s upper-bound constant
  (`0xFF` → `0x101`); a 1.1.0 build with that constant put back at `0xFF`
  measured the same (63.0 µs against 63.2 µs, 1.0.10 61.4 µs, in a
  separate 7-run session), so it follows the moved code, not the compare.
- **`glyph_row`** 17.2 → 17.7 ns here and 18.1 → 18.0 ns in the loaded
  session: flat within noise. Its only source change is the same bound.

`scan_vga_8x16` at ~62 µs over 3,584 row reads (224 glyphs × 16 rows)
≈ 17 ns/row, consistent with the standalone `glyph_row` figure — the
whole-font sweep carries no per-glyph overhead beyond the accessor itself.

## Trend

Numbers from `benchmarks/history.csv`. All times in ns. Same host
(AMD Ryzen 7 5800H, x86_64 Linux). Empty cells indicate the benchmark
didn't exist yet at that version. Variation within ±2 ns is system
noise — only structural shifts are called out below.

| Version | `glyph_row` | `glyph_ptr` | `scan_vga_8x16` | `font_row_builtin` | `font_row_runtime` | `font_row_runtime_cp` |
|---|---|---|---|---|---|---|
| **0.1.0** | 17 | 7 | 27,000 | — | — | — |
| **0.2.0** | 18 | 7 | 27,000 | 19 | 28 | — |
| **0.3.0** | 18 | 6 | 26,000 | 19 | 43 | 61 |
| **0.4.0** | 16 | 6 | 60,000 | 19 | 42 | 61 |
| **0.5.0** | 17 | 6 | 61,000 | 19 | 42 | 63 |
| **0.5.1** | 18 | 7 | 62,000 | 19 | 42 | 64 |
| **0.5.2** | 17 | 6 | 62,000 | 19 | 43 | 61 |
| **0.6.0** | 18 | 7 | 62,000 | 19 | 43 | 62 |
| **0.8.0** | 18 | 7 | 63,000 | 20 | 43 | 65 |
| **1.0.0** | 17 | 7 | 64,000 | 19 | 43 | 66 |
| **1.0.9** | 16 | 7 | 56,193 | 19 | 43 | 58 |
| **1.0.10** | 17 | 7 | 55,900 | 19 | 43 | 58 |
| 1.0.10 (re-run 2026-10-09) | 17 | 7 | 60,277 | 21 | 47 | 62 |
| **1.1.0** (2026-10-09) | 18 | 7 | 62,147 | 24 | 46 | 62 |
| 1.1.0 (re-run 2026-10-13, 6.6.6) | 18 | 8 | 63,253 | 24 | 47 | 63 |
| 1.1.0 on 6.6.20 (2026-10-13) | 18 | 8 | 62,884 | 24 | 47 | 63 |
| **1.1.1** (2026-10-13, 6.6.20) | 18 | 8 | 62,962 | 24 | 47 | 63 |
| 1.1.1 on 6.6.20 (re-run 2026-10-29) | 18 | 7 | 61,881 | 24 | 46 | 61 |
| **1.2.0** (2026-10-29, 6.7.9) | 18 | 8 | 61,787 | 23 | 46 | 61 |
| 1.2.0 on 6.7.9 (re-run 2026-10-29) | 18 | 7 | 59,858 | 23 | 45 | 60 |
| **1.2.1** (2026-10-29, 6.7.18) | 18 | 7 | 59,314 | 23 | 45 | 60 |
| 1.2.1 (re-run 2026-10-29) | 18 | 7 | 59,015 | 23 | 45 | 59 |
| **1.2.2** (2026-10-29, 6.7.18) | 18 | 7 | 59,025 | 23 | 44 | 60 |
| 1.2.2 (re-run 2026-10-30) | 18 | 7 | 58,134 | 23 | 44 | 59 |
| **1.3.0** (2026-10-30, 6.7.18) | 18 | 7 | 57,709 | 22 | 44 | 59 |
| 1.3.0 (re-run 2026-12-23) | 18 | 7 | 59,038 | 23 | 45 | 60 |
| 1.3.0 on 6.7.24 (2026-12-23) | 10 | 3 | 34,531 | 13 | 27 | 42 |
| **1.3.1** (2026-12-23, 6.7.24) | 4 | 3 | 12,561 | 8 | 16 | 25 |
| 1.3.1 (re-run 2026-12-23) | 4 | 3 | 13,280 | 8 | 17 | 27 |
| **1.4.0** (2026-12-23, 6.7.24) | 4 | 3 | 13,833 | 8 | 17 | 27 |
| 1.4.0 (re-run 2026-12-23) | 4 | 3 | 14,449 | 8 | 18 | 28 |
| **1.5.0** (2026-12-23, 6.7.24) | 4 | 3 | 13,830 | 8 | 18 | 28 |

> The 0.7.x cuts (BDF, PCF, sidecar tables) added parsers / load paths
> but **did not touch the hot accessors**, so they aren't separately
> measured — figures would be identical-within-noise to 0.6.0.
> Similarly the 0.8.0 audit fixes are all on parse-time error paths;
> the small rise vs 0.6.0 is sample variance, not a regression.
> 1.0.1–1.0.8 were toolchain bumps with no source change and were not
> separately recorded; 1.0.9 (the 6.6.4 → 6.6.6 bump) and 1.0.10 (test
> and packaging changes only) are. For the 1.1.0 row the 1.0.10 binary was
> re-measured in the same session (the `1.0.10-rerun` rows in the CSV),
> because the host's absolute numbers had drifted ~5–8 % above the
> 2026-09-21 record: compare 1.1.0 with that row, not with the 2026-09-21
> one. 1.1.0's four new benchmarks (`cp437_from_unicode_*`,
> `font_row_builtin_cp`, `font_init`) are in the Current table and the CSV;
> `font_init` has a `1.0.10-rerun` row too. The three 2026-10-13 rows are
> one interleaved session (CSV versions `1.1.0-rerun`, `1.1.0-on-6.6.20`,
> `1.1.1`, all ten benchmarks): compare them with each other.
> `glyph_ptr` reads 8 there against 7 before — 7.5–7.6 ns rounding up,
> the same in all three. The 2026-10-29 rows are three interleaved
> sessions: `1.1.1-on-6.6.20` with `1.2.0`, then `1.2.0-on-6.7.9` with
> `1.2.1`, then `1.2.1-rerun` with `1.2.2`. Compare within a pair; the
> later pairs ran ~3 % lower across the board. The first three 2026-12-23
> rows are one interleaved session too (CSV versions `1.3.0-rerun`,
> `1.3.0-on-6.7.24`, `1.3.1`); the next two are another (`1.3.1-rerun`,
> `1.4.0`), and the last two a third (`1.4.0-rerun`, `1.5.0`).

## Structural shifts called out

These are the only non-noise transitions in the table above:

- **0.2.0 → 0.3.0 (`font_row_runtime` 28 → 43 ns)**: M2's codepoint-
  addressing change (ADR 0003) added a resolve step. Before 0.3.0 the
  runtime accessor was a raw glyph-index lookup; after, it resolves
  the codepoint via the per-font map (or identity fallback if no map).
  Amortize with the `kashi_font_ptr`-once pattern in render hot paths.
- **0.3.0 → 0.4.0 (`scan_vga_8x16` 26,000 → 60,000)**: workload change,
  not a regression. The CP437 widening (ADR 0004) made the sweep
  iterate 224 glyphs instead of 96 — ≈ 2.3×, matching the
  glyph-count ratio. Per-row cost is unchanged.
- **0.4.0 → 0.5.0 (`glyph_row` 16 → 17 ns)**: the stride-aware
  accessor (`row * stride` vs `row * 1`) added 1 ns. For stride-1
  fonts (every built-in except `KASHI_FONT_VGA_9X16` in 0.5.1) the
  multiplication is by 1 — but Cyrius's optimizer doesn't currently
  collapse it. Acceptable; the new wide-glyph contract (ADR 0005) is
  more valuable than 1 ns/row.
- **1.0.10 → 1.1.0 (`font_row_builtin` 21 → 24 ns, same session)**: the
  built-in path now maps the codepoint (ADR 0011) — a real, intended cost,
  per row on the convenience accessor; see "Hot-path render pattern" below
  for how to pay it once per glyph. `font_init` +1.2 µs (+6 %) is the extension glyphs plus the
  Unicode index fill; `scan_vga_8x16` +3 % is code placement (both shown
  above).
- **1.0.0 → 1.0.9 (`scan_vga_8x16` 64,000 → 56,193; `font_row_runtime_cp`
  66 → 58 ns)**: toolchain, not source. Nothing in `src/` changed between
  these rows; the pin moved 6.0.3 → 6.6.6 across 1.0.1–1.0.9, and the
  compiler's codegen got ~12 % faster on the sweep and the codepoint
  binary search. The glyph output is byte-identical across the bump (the
  glyph-sheet pin, `docs/examples/glyph_sheet.sha256`, is the proof), so
  this is a free improvement rather than a behaviour change.

- **1.3.0 → 1.3.1 (`glyph_row` 18 → 4 ns, same session)**: both sides moved. The
  6.7.24 compiler alone takes 1.3.0's source to 10 ns; the rewritten
  accessors do the rest. Every accessor and every load gained.

Everything else is within ±2 ns / ±1,000 ns of the preceding row —
sample variance on a single host. The hot path was **stable within noise
from 0.4.0 to 1.3.0**, source-side; 1.3.1 is the first release to rewrite
it.

## Hot-path render pattern

For a console rendering bytes at the per-row floor (kashi's intended
shape), resolve once, read rows. Height and stride are per font, and each
face answers only for its own ids:

```cyrius
var h = kashi_font_height(id);
var stride = kashi_font_stride(id);
if (id >= KASHI_RT_FONT_BASE) {
    h = kashi_rt_font_height(id);
    stride = kashi_rt_font_stride(id);
}
var p = kashi_font_ptr(id, codepoint);     # one lookup per glyph
if (p != 0) {
    var row = 0;
    while (row < h) {
        var bits = load8(p + row * stride);   # the row's leading byte
        # ... blit bits; bytes 1 .. stride - 1 follow it ...
        row = row + 1;
    }
}
```

(Until 1.3.1 this example took the height from the core for every id and
ignored the stride, so it drew nothing for a runtime font and wrong rows
for the 9×16.)

This skirts the `kashi_font_row` overhead per row and is what
agnos's framebuffer console does. For a built-in font it also pays the
Unicode → cell mapping (1.1.0) once per glyph instead of once per row.

## Updating

Each release (or whenever an accessor's cost changes), append rows
to `benchmarks/history.csv` for the new version and refresh the
"Current" + "Trend" tables above. A pure toolchain bump is still a
release: record it, because until 1.3.1 the toolchain was the one thing that had
moved these numbers since 0.4.0 (1.1.0's mapping cost aside). Measure the
old and new binaries in one interleaved session — the host's absolute
figures drift by more than the deltas worth reporting. `scan_vga_8x16` is recorded
in ns in the CSV (27 µs → 27,000) so all columns share a unit; the
table renders the natural unit.

## Notes

- The audit fixes (`docs/audit/2026-05-27-audit.md`,
  `2026-05-28-audit.md`, `2026-05-28-audit-0.8.0.md`) touch only
  one-time init and error paths — never the hot accessors. The
  baseline is unchanged across them.
- `kashi_pcf_decode_glyph` (one-shot per glyph at load time) is not
  benched — it's amortized over the font lifetime, not per-render.
  The load paths are benched since 1.3.0 (`load_*`, see Current); the
  per-glyph PCF decode is inside `load_pcf_256`.
