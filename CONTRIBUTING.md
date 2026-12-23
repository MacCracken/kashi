# Contributing to kashi

kashi is the AGNOS console-font subsystem. Read the genesis repo's
[`CLAUDE.md`](https://github.com/MacCracken/agnosticos/blob/main/CLAUDE.md)
and this repo's [`CLAUDE.md`](CLAUDE.md) before making changes.

## Development Process

1. Install the Cyrius toolchain at the pinned version (see `cyrius.cyml`
   `[package].cyrius`).
2. Resolve deps: `cyrius deps`
3. Build the library: `cyrius build src/lib.cyr build/kashi`
4. Run tests: `cyrius test` (the unit suite `src/test.cyr`, then every
   integration suite `tests/*.tcyr` — a bare run covers both from cyrius
   6.6.17; kashi pins 6.7.24), then `cyrius fuzz tests/kashi.fcyr`. CI
   repeats both under the allocator poison mode (`CYRIUS_POISON=1 cyrius
   test`, `cyrius fuzz --poison tests/kashi.fcyr`); run them before a PR
   that touches a loader
5. Run the demo: `cyrius run src/main.cyr`
6. Prove the boundary: `cyrius vet src/font_data.cyr` says "no dependencies"
   (includes), and `cyrius build --no-deps src/font_data.cyr build/core`
   prints no "undefined function" (calls; it exits 0 either way)
7. If you touched any `[lib]` module (`src/font_*.cyr`, `src/lib.cyr`):
   `cyrius distlib` and commit `dist/kashi.cyr` + `dist/kashi.deps` — they
   are the published library face and CI fails on drift.
8. If you changed glyph bytes: rebuild the glyph sheet and update the pin
   (`docs/examples/glyph_sheet.sha256`) deliberately — see the Rules.

The CI workflow runs this set, plus:
- `cyrius fmt --check` and `cyrius lint --exit-with-count
  --strict-deferrals` (any warning or untracked deferral fails) on every
  source file (`src/`, `tests/`, `docs/examples/`);
- each of the four freestanding files built alone with `--no-deps`, because
  `cyrius vet` sees an `include` but not a call;
- the library, demo and glyph sheet compiled for aarch64, agnos and Windows,
  and the suites and the glyph-sheet pin run under qemu-aarch64 (the fuzz
  harness runs on x86_64 only);
- the benchmarks, and a check that `CHANGELOG.md` has a heading for the
  version in `VERSION`.

A module only the tests use goes in `cyrius.cyml [test].stdlib`, not in
`[deps].stdlib`. `[deps]` is what the library face calls, and CI fails if it
differs from `dist/kashi.deps`.

`cyrius.lock` is tracked (1.1.1): it pins the sha256 of every stdlib file
`cyrius deps` vendors, and `cyrius deps` refuses a file that differs. It
moves only with the toolchain pin or the `stdlib` lists, and CI refuses a
stale one (`cyrius deps --locked`). Regenerate it with `cyrius deps` on a
tree whose `lib/` holds only what `cyrius deps` vendors (a
`cyrius lib sync --full` snapshot would lock 113 files CI never vendors).

## The two faces — know which one you're touching

kashi has a **hard, file-level boundary** (see
[`docs/adr/0001`](docs/adr/0001-freestanding-font-data-core.md)):

- **`src/font_data.cyr`** — the FREESTANDING core. NO stdlib, NO heap, NO
  syscalls, NO sakshi — only `store8`/`load8` intrinsics + arithmetic. The
  agnos kernel `include`s this file directly. **Never add an `include` or a
  stdlib call here.** `cyrius vet src/font_data.cyr` must report "no
  dependencies" (it dispatches to `cyaudit vet`; older docs use that name).
- **`src/lib.cyr`** plus the parser modules (`src/font_psf.cyr`,
  `src/font_bdf.cyr`, `src/font_pcf.cyr`) — the library face. The parser
  modules are *also* dependency-free (heapless, load8 + arithmetic only);
  only `lib.cyr` uses the stdlib (for allocation + file I/O). Each may
  `include "src/font_data.cyr"`, never the reverse.

A change that adds a built-in font goes in the freestanding core (so the
kernel can see it). A change that adds runtime loading / PSF import goes in
the library face.

## Rules

- **Bound every accessor.** For any `(font_id, ch, row)` the accessors must
  return safe sentinels (row `0`, ptr `0`) rather than wild-deref. The fuzz
  harness (`tests/kashi.fcyr`) enforces this.
- **Glyph bytes are load-bearing.** The built-in tables must stay
  byte-for-byte identical to what the agnos kernel renders. If you change a
  glyph, update the corresponding fidelity assertions in `src/test.cyr` and
  the second copies and checksums in `tests/kashi.tcyr`, AND the whole-table pin: `cyrius build docs/examples/glyph_sheet.cyr
  build/glyph_sheet && ./build/glyph_sheet | sha256sum` →
  `docs/examples/glyph_sheet.sha256`, in the same change, with the reason in
  `CHANGELOG.md`. CI compares the sheet against the pin on every push.
- Test after every change, not after the feature is "done".
- ONE change at a time — never bundle unrelated changes.
- Library code never panics — errors flow through return codes: parsers
  return 0 or a positive code of their own enum (`KASHI_E*` for PSF,
  `KASHI_BDF_E*` and `KASHI_PCF_E*` for the other two, with different
  values); load and register
  functions return a `font_id ≥ KASHI_RT_FONT_BASE` or `0 - <code>` so
  callers can branch with `if (id < 0)`. See `docs/api/codes.md`.

## Code Style

- Functions / variables: `snake_case`; enum constants: `UPPER_CASE`.
- Comments explain the *contract* (packing order, the freestanding
  boundary, the u64-slot unit of module-scope arrays), not the obvious.
- Formatting is enforced by `cyrius fmt --check`. Run `cyrius fmt <file>
  --check` on every source file before pushing.
- Enum values must be plain non-negative integer literals (Cyrius grammar);
  no negative literals (`0 - N`, not `-N`); no arithmetic in enum bodies.

## License

All contributions are licensed under GPL-3.0-only.
