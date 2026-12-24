# kashi — Roadmap

> **Last Updated**: 2026-12-23 (1.5.0)
>
> Forward-facing only. What shipped is in [`CHANGELOG.md`](../../CHANGELOG.md);
> the live state is in [`state.md`](state.md).
>
> **The hardening line is done**: 1.3.0 (audit 2026-10-30) and 1.3.1 (audit
> 2026-12-23). 1.4.0 widened what the built-in fonts can draw, 1.5.0 which
> fonts load. The milestones below each wait for a consumer to need them, or
> for something outside kashi.
>
> The version numbers set an order, not a schedule. If a later milestone's
> trigger arrives first, that milestone ships first and the rest renumber.
> Toolchain pin moves fall in between as patch releases (see *Moving the
> cyrius pin* below).

## 1.6.x — More Unicode coverage (when a consumer names a glyph)

1.4.0 added CP437's pictures, thirteen marks and the aliases
([ADR 0013](../adr/0013-pictures-marks-and-aliases.md)). Further cells are
appended after `KASHI_EXT_LAST` the same way. Candidates:

- **Superscripts and subscripts**: ⁰ ¹ ⁴ – ⁹ ⁺ ⁻ ₀ ₁ ₂ and the rest of the
  two sets. About 29,000 occurrences, counted as in ADR 0013's table
  (2026-12-23), so they are the natural next set.
- **The block elements kii's `--mode blocks` draws** (24 of them: quadrants
  and eighths, U+2581..U+259F).
- **A real heavy line set** (━ ┃ ┏ …), if a consumer needs heavy and light to
  look different. Today they are aliases of the light lines.

**Each cell needs:**
- a drawing in the 8×16 and the 8×8, packed before the 9×16 is derived;
- `KASHI_EXT_LAST` and `KASHI_EXT_COUNT` raised (the packers and accessors
  ignore a cell past the last), and the storage sizes with them (architecture
  note 001);
- a line in `_kashi_ext_from_unicode`;
- a row in the test table of `tests/kashi.tcyr`, with its three totals and two
  map checksums, and the first-cell-past-the-end check in `src/test.cyr`;
- a re-pinned glyph sheet.

**Trigger:** a consumer shows a blank cell, '?' or '�' for a codepoint it
actually draws.

## 1.7.x — Larger fonts (when a consumer has a use for them)

1.5.0 loads 1,869 of the 2,098 real BDF and PCF fonts in
[ADR 0014](../adr/0014-own-boxes-metrics-and-streams.md). 226 of the other 229
have a cell over 32 pixels a side. Two ways to take them, which can be
combined:

- **A 64-pixel cell.** It takes all but six of the PCFs. The caps are in every
  parser, `scratch` buffers grow from 128 to 512 bytes, and so does the
  `dest_size` that callers of the parser functions are told to provide.
- **Cells kept per glyph.** 154 of the 226 have no single glyph over 32
  pixels; only the cell around all of them is. It needs a drawing call that
  returns a glyph's own box, because the frozen accessors promise one stride
  per font.

**Trigger:** a consumer wants to draw a font whose cell is over 32 pixels.

## 1.x.x — Later, gated on something outside kashi

- **A thread-safe library face** (audit L12). Today the contract is
  "serialize registry, load and attach calls" (`docs/api/README.md`,
  *Thread safety*), because kashi has no lock in its dependency set.
  Publishing a font's map and count as one pointer would close the torn-read
  window. **Gate:** a consumer that loads or attaches fonts from more than
  one thread.

- **One call for any font's cell size.** The layout functions of 1.5.0 answer
  for every font id. Width, height and stride come from `kashi_font_*` for a
  built-in and `kashi_rt_font_*` for a runtime font, so each renderer writes
  that branch itself. Three additive functions would end it.
  **Gate:** a consumer that draws built-in and runtime fonts with one renderer.
- **Less memory for a PSF with sequences.** A table of nothing but short
  sequences keeps 28 times its size, a third of it room for a sort that sorted
  tables don't need (audit 2026-12-23, 1.5.0). **Gate:** a consumer that
  loads many such fonts, or untrusted ones.
- **A better baseline for PSF fonts.** They don't state one, so kashi answers
  the cell's bottom edge; in 132 of 136 real PSFs the letters stand higher.
  The bottom row of 'H' would be a good guess for most. **Gate:** a
  consumer that sets PSF text next to another font.
- **A way to learn a font's character set.** kashi takes a BDF's or PCF's
  codes as Unicode, and 728 of the 1,558 PCFs that load have another encoding.
  The font says so (`CHARSET_REGISTRY`), but a consumer cannot ask kashi.
  **Gate:** a consumer that lets users pick any installed font.
- **A fourth built-in font** (id 3, e.g. a denser cell for agnos). It is
  additive in the freestanding core. `KASHI_RT_FONT_BASE` moves 3 → 4, which
  is semver-compatible because consumers reference the constant by name.
  **Gate:** agnos asks for the cell size.
- **6.7 syntax in the core**, e.g. glyph-buffer sizes written as
  `[bytes / 8]` (cyrius 6.7.2). The gate is met: every consumer that
  compiles `src/font_data.cyr` pins 6.7.18 or later since 2026-12
  ([`state.md`](state.md), *Consumers*). Nothing needs it yet, so it waits
  for a change that touches those declarations anyway.
- **Word stores in `kashi_font_init`** (audit 2026-12-23, C3). Packing each
  glyph with 8-byte stores took a call from 16.3 to 6.9 µs with the same
  bytes, measured before 1.4.0's 44 glyphs on a prototype that builds on every
  consumer pin. It
  changes a stated rule: the core uses `load8` / `store8` and arithmetic
  only. **Gate:** the maintainer decides the rule. dhancha, which pays per
  draw, gains more from a `kashi_font_is_ready()` guard.
- **A registry that survives `alloc_reset()`** (audit 2026-12-23, L2). Today
  the rule is documented ([`loading.md`](../api/loading.md#memory-and-the-allocator)).
  The full fix keeps the registry in memory a reset cannot take, or adds a
  public reset call. **Gate:** a consumer of the library face that resets
  its heap, or one whose oldest pin is ≥ 6.7.19 (the stdlib piece it needs).
- **The `fstat` reader on macOS** (audit 2026-12-23, L8), so that a FIFO or
  tty path is refused there too. `O_NOCTTY` is `0x20000` on Darwin, and the
  Linux value means something else there. **Gate:** a Mac to run it on.

## 2.0 candidates (breaking; not booked)

- **Prefix the parser struct constants** (audit L11). `BDF_PH_*`,
  `BDF_CTX_*`, `BG_*`, `PCF_PH_*`, `PCF_CTX_*` and the like are documented
  API, but the published bundle exports them unprefixed, so a consumer's
  same-named global silently rebinds them. 1.3.0 prefixed the internal ones
  (`_kashi_rt_registry`, `_KASHI_RT_*`).

## Any time — reactive patches

- A bounds bug in an accessor or parser → a patch plus an audit entry.
- A CVE against PSF, BDF or PCF → an audit and a targeted fix.
- A consumer of `dist/kashi.cyr` hits a problem the scratch-consumer check
  missed → fix it, and add the case to the CI gate.
- The glyph-sheet pin moves under a toolchain bump with no source change →
  stop (procedure step 5).

## Out of scope — will not be added in 1.x

These are explicit non-goals. Bringing them in would change kashi from a
bitmap-font data provider into something else.

- **Outline / vector fonts.** TrueType / OpenType is a different subsystem
  entirely; kashi is bitmap-only.
- **Text shaping / BiDi / complex scripts.** kashi hands back glyph bitmaps.
  Layout and shaping belong in a separate library, which could use kashi as
  its glyph-data provider.
- **Anti-aliasing / subpixel rendering.** Monochrome, 1 bit per pixel only.
- **Rendering policy** (color, scaling, scrolling). The consumer owns it
  (agnos `fb_console.cyr` does this).

## Where to look for…

- **Release history** → [`../../CHANGELOG.md`](../../CHANGELOG.md).
- **Live state** → [`state.md`](state.md).
- **Public API** → [`../api/`](../api/).
- **Decisions** → [`../adr/`](../adr/).
- **Security posture** → [`../../SECURITY.md`](../../SECURITY.md) +
  [`../audit/`](../audit/).
- **Doc currency** → [`../doc-health.md`](../doc-health.md).

---

## Moving the cyrius pin — the procedure

kashi emits fixed data, so a toolchain bump is unusually checkable: the
built-in glyph tables rendered by the new compiler must be byte-identical to
the old render, and the rest is the normal gate set. A pin move is a patch
release. The exception is a move into a new cyrius language minor, which is
cut as a kashi minor (1.2.0, for 6.6.x → 6.7.x). Each past move is recorded in
its CHANGELOG entry.

1. **Screen the toolchain's consumer notes.**
   - **What to read:** cyrius's `docs/development/ecosystem-migration.md`
     lists, release by release, what changes for code built against it.
     Read every section from the current pin up to the new one.
   - **What to grep:** `src/`, `tests/` and `docs/examples/`, for each
     shape the notes name. Also check every new reserved word and every new
     public stdlib name against kashi's identifiers.
   - **The standing profile:**
     - no `struct`, `impl`, `trait`, generic, closure, `async`, tuple,
       slice, typed `*T`, `bool` or `f64`;
     - no `for` loop, no `!`, no compound assignment;
     - negatives spelled `0 - N`, enum members separated, `include` lines
       bare;
     - the longest string literal under 100 bytes (a single one over 64 KB
       needs a pin ≥ 6.6.4); the glyph tables are separate integer literals.

     A change to a shape outside that profile is not kashi's.
   - **A range thousands of lines long** is a subagent's job. Give it the
     file list, the manifest and CI, then settle each item it marks "needs a
     run" with the gates below.
2. **Bump and re-vendor.**
   - Set `cyrius.cyml [package].cyrius`, then run a **plain** `cyrius
     deps`. It re-vendors `lib/` from the new snapshot and re-locks. Commit
     the rewritten `cyrius.lock`.
   - Check: `cyrius deps --verify` reports 0 failed, and `cyrius deps
     --locked` (6.7.6+) is clean.
   - **Not `cyrius deps --lock`.** With the old `lib/` present, it leaves
     the old pin's lock in place and still exits 0. With no `lib/`, it
     writes an empty lock.
   - **Not `cyrius lib sync --full`.** It vendors the whole ~113-file
     snapshot, and the lock then covers files CI never vendors.
   - If `lib/` holds strays, `rm -rf lib && cyrius deps`. `lib/` is
     generated and ignored.
3. **Gate set**, run the way CI runs it:
   - **Build.** `cyrius build` the library and the `CYRIUS_DCE=1` demo, and
     record both sizes. Also build the library, the demo and the glyph sheet
     with `--aarch64`, `--agnos` and `--win`, each `--strict`.
   - **Test.** `cyrius test` runs every suite; record each assertion
     count. Then `cyrius fuzz tests/kashi.fcyr`. Repeat both under the
     allocator poison mode, `CYRIUS_POISON=1 cyrius test` and `cyrius fuzz
     --poison tests/kashi.fcyr`, as CI does since 1.3.0. Where qemu is
     available, `cyrius test --aarch64` too.
   - **Vet.** `cyrius vet` on the four freestanding files must print "no
     dependencies". It reads `include` lines only, so also build each file
     alone with `--no-deps`: an undefined function there is a stdlib call.
   - **Format and lint.** `cyrius fmt --check` and `cyrius lint
     --exit-with-count --strict-deferrals` on every source file. A bare
     `cyrius lint` exits 0 on warnings.
   - **Bench.** Build the previous tag's `tests/kashi.bcyr` in a scratch
     copy and run nine interleaved rounds against the new one, both
     `CYRIUS_DCE=1`. Append both sets of rows to
     `docs/benchmarks/history.csv`. The host drifts more between sessions
     than the deltas worth reporting.
   - **Guard mutation.** The fset-guard group sees a removed guard only
     while cycc lays globals out in declaration order. In a scratch copy,
     remove each of the four guards in turn and confirm "guard: every core
     byte unchanged" fails.
4. **The bundle.**
   - **Regenerate:** `cyrius distlib`, then commit `dist/kashi.cyr` +
     `dist/kashi.deps`. CI fails on drift (`cyrius distlib --check`), and if
     the sidecar's leaves are not exactly `[deps].stdlib`.
   - **Scratch consumer:** build one against the bundle on the oldest pin a
     consumer uses and on the new pin. It declares `[deps.kashi]` with
     `git`, an existing `tag`, `path` = this checkout, and `modules =
     ["dist/kashi.cyr"]`.
   - **Below cyrius 6.7.6,** the `path` wins on a plain `cyrius deps`.
   - **From 6.7.6,** a plain resolve builds the tag. Set `CYRIUS_LOCAL=1`
     for both `deps` and `build`; it resolves into `build/local-deps/lib/`.
     A path-only entry is refused by `cyrius deps --locked`.
   - **Check** that `head -2` of the vendored bundle names the new version.
   - **All targets:** have the consumer call a `*_file` loader and build it
     with `--aarch64`, `--agnos` and `--win` too. A stdlib call the old pin
     lacks fails only there (found in 1.3.1's review).
5. **The glyph sheet.** `cyrius build docs/examples/glyph_sheet.cyr
   build/glyph_sheet && ./build/glyph_sheet | sha256sum` must equal
   `docs/examples/glyph_sheet.sha256`, which CI checks on every push.
   **If the hash moves, stop:** the compiler changed what the font says.
   Bisect the toolchain and file it upstream. Do not re-pin.
6. **Kernel side and consumer pins.** Consumers compile `src/font_data.cyr`
   with *their* pins, not kashi's. Build it freestanding (`cyrius build
   --no-deps`) and run it on each consumer's pin (`state.md`,
   *Consumers*). The core keeps to syntax the oldest of those pins accepts.
7. **Record.**
   - A CHANGELOG entry: what the screen found, the bench table, sizes,
     assertion counts, and the sheet result.
   - A `state.md` Version entry, and `VERSION`.
