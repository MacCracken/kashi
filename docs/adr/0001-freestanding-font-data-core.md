# 0001 — Freestanding font-data core, separate from the stdlib library face

**Status**: Accepted (amended 2026-08-17 for 1.0.6 and 2026-09-21 for 1.0.10 — see *Amendment* below: the library face ships as `dist/kashi.cyr`. The built-in set was extended by ADRs [0004](0004-cp437-glyph-range.md), [0006](0006-vga-9x16-derived-builtin.md), [0007](0007-cga-high-half-from-linux-pd.md), [0011](0011-unicode-to-cp437-and-extension-glyphs.md) and [0013](0013-pictures-marks-and-aliases.md). Buffer sizes are per [architecture note 001](../architecture/001-module-scope-var-array-byte-addressing.md) since 1.1.1. The text below records the decision as made.)
**Date**: 2026-05-27

## Context

kashi is the AGNOS console-font subsystem. Its first and most important
consumer is the **agnos kernel**, which renders glyph text on the
framebuffer console (`kernel/arch/x86_64/fb_console.cyr`). kashi is being
split out of that kernel so the glyph data and font machinery live in one
owned place instead of being inlined in the kernel.

But agnos is a **freestanding kernel**: its `cyrius.cyml` declares
`[deps] stdlib = []` and it vendors its own `klib/`. It physically cannot
link the Cyrius stdlib — no `alloc`, no `io`, no `fmt`, no syscalls beyond
its own inline asm, no sakshi. So agnos cannot consume any kashi surface
that touches the stdlib.

Meanwhile the *other* future consumers — userland TTY/console tooling, the
PSF font-import path, runtime font loading — want the full stdlib (file I/O
to read a `.psf`, heap to hold a loaded font, fmt for diagnostics). Those
two consumer classes have irreconcilable link environments.

A naive single-module library would force one of two bad outcomes: either
the whole library avoids the stdlib forever (crippling the userland face),
or it uses the stdlib and the kernel can't consume it at all (defeating the
extraction).

## Decision

Split kashi into **two faces** with a hard, file-level boundary:

1. **Freestanding font-data core** — `src/font_data.cyr`. Pure Cyrius using
   only the `store8` / `load8` pointer intrinsics and integer arithmetic.
   **No** stdlib includes, **no** heap, **no** syscalls, **no** sakshi. It
   carries the two glyph byte tables (IBM VGA 8x16, hand-drawn CGA 8x8) and
   the no-stdlib accessors (`kashi_font_init`, `kashi_glyph_row`,
   `kashi_glyph_ptr`, the `kashi_font_*` metadata helpers). A freestanding
   kernel `include`s **this file only**, via:

   ```toml
   [deps.kashi]
   path    = "../kashi"
   modules = ["src/font_data.cyr"]
   ```

2. **Full library face** — `src/lib.cyr` and future modules. stdlib-using.
   Re-exports the freestanding core and adds the runtime surface (PSF1/PSF2
   import, runtime font registration, font registries). This is what
   stdlib-linked consumers `include`.

The boundary is enforced by convention and by `cyrius vet`: `font_data.cyr`
must report "no dependencies". `src/lib.cyr` may include `font_data.cyr` but
**never** the reverse.

In scope: the two built-in fonts and their accessors are the 0.1.0
deliverable. Out of scope for this ADR: the contents of the full library
face (PSF import etc.) — that's roadmap M1+ and a separate concern.

## Consequences

- **Positive** — agnos gets a single-file, zero-dep `include` that drops in
  where its inlined font table is today, with identical bytes (verified
  byte-for-byte against the kernel source). The userland face is free to use
  the full stdlib without compromising the kernel consumer.
- **Positive** — the freestanding contract is *testable*: `cyrius vet
  src/font_data.cyr` reporting "no dependencies" is a CI-checkable proof the
  boundary hasn't leaked.
- **Negative** — two surfaces to keep coherent. A new built-in font must be
  added to the freestanding core (not the library face) to be visible to the
  kernel. The roadmap documents which face owns which capability.
- **Negative** — the freestanding core can't use convenient stdlib helpers
  (`fmt`, bounds-checked slices); it open-codes shift/mask packing. This is
  the price of being kernel-consumable and is contained to one file.
- **Neutral** — the core uses module-scope BSS buffers (`var kashi_font16
  [1536]`) populated by an explicit `kashi_font_init()` call, mirroring how
  agnos's `fb_console_init()` already populates `fb_font`. Freestanding code
  has no constructor mechanism, so an explicit init is the idiomatic shape.

## Alternatives considered

- **Single stdlib-using library.** Rejected: agnos literally cannot link it.
  This is the whole reason for the split.
- **Compile-time-constant accessor (giant `if`/`match` over u64 literals,
  no buffer, no init call).** Considered — it would remove the init step.
  Rejected for 0.1.0: 96 glyphs × 2 fonts of branch dispatch is larger and
  slower than a BSS table + indexed load, and it diverges from agnos's
  existing `fset16`-into-buffer model that we want to mirror exactly for a
  clean drop-in. May revisit if the init call ever proves awkward for a
  consumer.
- **Embed the font data in agnos's klib and have kashi depend on agnos.**
  Rejected: inverts the ownership (kashi owns fonts, not the kernel) and
  couples kashi to a freestanding kernel's build, which is backwards.
- **Two separate repos (a `kashi-core` and a `kashi`).** Rejected as
  over-engineering: one repo with a file-level boundary is enough, and the
  monolithic-by-design AGNOS principle says coupling lives at the contract
  (the `modules = [...]` list), not at the repo split.

## Amendment — 2026-08-17 (kashi 1.0.6): the library face was unconsumable

⛔ **The Decision above described a two-face split that only ever had one usable face.** "Full library
face — `src/lib.cyr` … This is what stdlib-linked consumers `include`" could not be done by anyone:
`src/lib.cyr` begins `include "src/font_data.cyr"`, a path relative to kashi's own root. Vendored into
a consumer's `lib/`, that include does not resolve and the build fails with
`cannot open include file: src/font_data.cyr`.

⇒ Every stdlib-linked consumer in the desktop stack — dhancha, crab, puka, aethersafha — took the
**freestanding kernel core** instead. That reads like four projects ignoring this ADR; they were not.
It was the only surface that linked.

**Resolution (1.0.6)**: kashi gains `[lib]` + `cyrius distlib` → `dist/kashi.cyr`, the pattern every
other library in this stack already used. Stdlib consumers that want the runtime surface now declare
`modules = ["dist/kashi.cyr"]` and it works.

⚠ **This does NOT change what the desktop-stack consumers should take.** Measured on dhancha:
freestanding core 364,640 bytes vs full face 548,000 bytes — **+183,360 (+50%)** for PSF/BDF/PCF
import and a runtime registry none of them call, and `CYRIUS_DCE=1` reclaims none of it. They use
`kashi_font_init` and `kashi_glyph_row`, both in the core. Taking the core is now a *measured choice*
rather than a forced one, which is the part that was missing.

⚠ The freestanding contract is unchanged: `src/font_data.cyr` stays stdlib-free and `cyrius vet` still
reports `no dependencies` for it.

**Addendum — 2026-09-21 (kashi 1.0.10): the bundle was not actually published until now.** `dist/`
was gitignored and not attached to releases, so from 1.0.6 through 1.0.9 the tagged clones a consumer's
`cyrius deps` fetches carried **no `dist/` at all** — `modules = ["dist/kashi.cyr"]` could resolve only
through a sibling `path` checkout after a local `cyrius distlib`. Checked against the cached 1.0.6 /
1.0.7 / 1.0.8 clones. 1.0.10 tracks `dist/kashi.cyr` + `dist/kashi.deps` in git (the convention every
other bundle-publishing library in the stack already follows), attaches them to releases, and gates
both in CI: the bundle must be tracked and must match a fresh `cyrius distlib`, and the release refuses
to ship a bundle whose version stamp is not the tag. A scratch consumer resolving `git` + `tag` +
`modules = ["dist/kashi.cyr"]` against a tagged clone vendored `lib/kashi.cyr`, pulled the sidecar's
eight stdlib leaves, linked, and read glyphs through both the built-in and the registry paths.
