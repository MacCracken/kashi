# 0007 — CGA 8×8 high half from Linux's `font_8x8.c`

**Status**: Accepted (since 1.1.0 the CGA font also carries the extension cells, [ADR 0011](0011-unicode-to-cp437-and-extension-glyphs.md) and [ADR 0013](0013-pictures-marks-and-aliases.md). Its storage is described in [architecture note 001](../architecture/001-module-scope-var-array-byte-addressing.md). **The bytes shipped were not what this ADR decided until 1.4.0**, and no source shows that they are IBM's or in the public domain, as the text says: see the *Amendment* at the end.)
**Date**: 2026-05-28
**Refines / extends**: [ADR 0004](0004-cp437-glyph-range.md) (CP437 range
widening was done for VGA 8×16; the CGA high half stayed blank then) and
[ADR 0001](0001-freestanding-font-data-core.md) (CGA 8×8 was originally
"hand-drawn AGNOS original").

## Context

0.4.0 widened the freestanding-core addressing range to full CP437
(`0x20..0xFF`, 224 glyphs) and populated the VGA 8×16 high half from
Linux's PD `lib/fonts/font_8x16.c`. The CGA 8×8 high half stayed
intentionally blank: it was hand-drawn AGNOS original, and authoring 128
more 8×8 glyphs at that aesthetic was deferred. Until 0.5.1 ran out of
remaining M2 deliverables, the CGA high half had to either get filled or
keep documenting the blank.

The Linux kernel ships an `lib/fonts/font_8x8.c` — the same PD IBM CGA 8×8
ROM bytes, GPL-2.0 file wrapping the PD data — which provides all 256
glyphs (the CP437 high half being mostly geometric: line/box drawing,
block shading, plus a long tail of accented letters / Greek / math).

## Decision

**Fill the CGA 8×8 high half (0x80..0xFF) with bytes from Linux's
`lib/fonts/font_8x8.c`.** kashi's CGA font becomes **dual-sourced**:
- Low half (`0x20..0x7F`) — hand-drawn AGNOS original (unchanged since
  0.1.0).
- High half (`0x80..0xFF`) — public-domain IBM CGA 8×8 from Linux PD
  (added 0.5.2).

Mechanically generated from the fetched source (one `awk` pass packing
8 bytes per glyph into the kashi `fset8` u64 form), then spot-fidelity
asserts in `src/test.cyr` lock the transcription against the source.

**License posture** is the same as the 0.4.0 VGA CP437 extension: the
byte values are facts about the IBM CGA ROM font (PD); the Linux file
wrapping them is GPL-2.0, but we're not copying the C wrapper — we're
re-expressing the same PD byte data in Cyrius `fset8` form. kashi's
license stays GPL-3.0-only.

## Consequences

- **Positive** — the CGA 8×8 built-in now covers full CP437 like the VGA
  8×16 does, so kashi-consuming kernels picking the CGA font get
  box-drawing, dithering, accented letters out of the box. No more
  "renders blank" caveat for the high half.
- **Positive** — boundary intact: vet still "no dependencies"; the new
  bytes are static `fset8` calls in the existing init path. BSS sizing
  was already provisioned (`var kashi_font8[1792]` covers all 224 slots
  since 0.4.0); just filling previously-zero memory.
- **Style mismatch** — the hand-drawn AGNOS ASCII half doesn't perfectly
  match the IBM PD high half in line weight or curve style. For the
  box-drawing range `0xB0..0xDF` the difference is invisible (these
  glyphs are purely geometric: lines, blocks, shading). For accented
  letters (`0x80..0xAF`, `0xE0..0xFF`) the high-half characters may look
  slightly different in stroke style from the ASCII ones. Acceptable;
  documented in the `font_data.cyr` comment above the CGA high-half
  block. Coverage beats blank.
- **No behavior change for ASCII consumers** — the low half is byte-for-
  byte unchanged; existing CGA `0x20..0x7F` fidelity asserts still hold.

## Alternatives considered

- **Hand-roll the 128 high-half glyphs in the AGNOS style.** Faithful to
  the original aesthetic but ~7 KB of careful art for a font whose
  primary value is being available, not visually unique. Rejected:
  authoring effort vs. payoff is poor when a known-good PD source exists.
- **Add a separate `KASHI_FONT_IBM_CGA_8X8 = 3` built-in** using Linux
  bytes for the full range, leaving the existing hand-drawn CGA as
  ASCII-only. Cleaner aesthetic separation, but adds another `font_id`,
  bumps `KASHI_RT_FONT_BASE` again (to 4), and gives consumers two
  fonts to pick between for what is essentially one CGA-style 8×8 — not
  worth the API surface for the slight aesthetic gain.
- **Replace the low half too with Linux bytes** — single style across
  the font. Rejected: the existing hand-drawn ASCII bytes are
  asserted in fidelity tests (would break them), and the AGNOS original
  is part of the project's history.

## Amendment (2026-12-23, 1.4.0) — the bytes are Linux's now

From 0.5.2 to 1.3.1, 86 of the 128 high-half cells were not the bytes this
ADR chose. Some were wrong characters ('≤' drawn as '≥'), and the box lines
didn't line up: the single ones sat on three different rows
([issue](../development/issues/archived/2026-12-23-cga-8x8-high-half-is-not-font-8x8.md)).
Where they came from is unknown. The five cells `src/test.cyr` checked were
right, and the checksum over the rest had been computed from kashi itself.

The decision above stands, and 1.4.0 carries it out: all 128 cells are
`font_8x8.c`'s.

- **It changes frozen bytes.** `docs/api/core.md` freezes the glyphs of
  `0x20..0xFF`. This is an exception, for two reasons: the font was never what
  its documentation said, and none of the repositories that use kashi draws
  with it. The freeze stands for everything else.
- **Rejected: keep the bytes and correct the documents.** It would freeze a
  '≤' that reads '≥' and boxes whose lines don't line up.
- **What keeps it right**: `tests/kashi.tcyr` compares every cell with a second
  copy taken from the Linux file, and checks in every font that box lines meet.
- **'—' (U+2014, [ADR 0013](0013-pictures-marks-and-aliases.md)) looks the same
  as '─'** in this font: both are a full line on row 4.
- **Origin.** The text above calls these bytes IBM's CGA ROM font, in the public
  domain. Linux's file says neither, and 58 of the 128 glyphs differ from the
  8×8 font in the PC BIOS we could compare. [ADR 0004](0004-cp437-glyph-range.md)'s
  amendment says what the *License posture* above rests on without that claim.
