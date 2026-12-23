# The CGA 8×8 high half is not Linux's `font_8x8.c`: 86 of 128 glyphs differ, and box lines don't join — RESOLVED (1.4.0; ARCHIVED — fixed)

**Status:** ✅ **RESOLVED in kashi 1.4.0** (2026-12-23) — see *Resolution* at the end. Found 2026-12-23 while adding the
1.4.0 pictures from the same Linux file. The text above *Resolution* describes the font as it was through 1.3.1.
**Severity:** Low. Wrong pictures, no memory-safety side. Nothing in the stack draws with this font today (checked
2026-12-23: agnos, aethersafha, dhancha, crab, jalwa, puka, thoth all use the 8×16).
**Affects:** `KASHI_FONT_CGA_8X8`, cells `0x80..0xFF`, since 0.5.2 (commit `2e5ecc4`,
[ADR 0007](../../../adr/0007-cga-high-half-from-linux-pd.md)). The other two fonts are right: the 8×16 high half is
Linux's `font_8x16.c` byte for byte, all 128 cells.

## Summary

The 0.5.2 CHANGELOG entry says these 128 glyphs are Linux's `lib/fonts/font_8x8.c` "byte-for-byte". So did ADR 0007
and the comment above the table until 1.4.0. Compared with that file (v6.12), **42 cells match and 86 don't**. The differences are not a style choice:

- **A wrong character.** `0xF3` '≤' is drawn as '≥'. `0x84` 'ä' has the body of an 'e', so it reads 'ë'.
  `0x9A` 'Ü' has no diaeresis: it holds Linux's bytes for 'U'.
- **Box lines don't join.** Linux puts every single line on row 4. kashi has '─' `0xC4`, '┬' `0xC2` and '┐' `0xBF` on
  row 3, '┤' `0xB4` on row 5, and '┌ └ ┘ ├ ┴ ┼' on row 4. So '┌─┐' steps up one pixel at the corner, and '└─┘' does
  the same twice.

```text
         '┌─┐' in kashi's 8×8        '┌─┐' in Linux's
 row 3   ........#############...    ........................
 row 4   ...#####...........##...    ...##################...
 row 5   ...##..............##...    ...##..............##...
```

Where the 86 came from is unknown. Linux's table is the same in v3.10, v5.0, v6.12 and v7.0, so it was not an older
version of the file.

## Why nothing caught it

- `src/test.cyr` checks 5 of the 128 cells (`0xB0`, `0xCD`, `0xDB`, `0xDF`, `0xFF`), and those five are right.
- `tests/kashi.tcyr` pins a checksum of all 224 cells, but the pinned value was taken from kashi's own table at
  1.0.10. It proves the bytes haven't changed, not that they are Linux's.
- The glyph-sheet pin has the same limit.

## The decision

Fixing it means changing glyph bytes, and `docs/api/core.md` (*Stability*) says the bytes of `0x20..0xFF` are frozen.
Either:

1. **Correct the 86 cells** (recommended). The font becomes what its documentation has always said it is. No
   consumer draws it, so nobody's screen changes. It needs a stated exception to the freeze in the CHANGELOG.
2. **Keep the bytes** and correct the documentation instead: ADR 0007, the API page and the source comment would say
   the high half is kashi's own and list what is wrong with it.

## Suggested fix (for 1)

1. In `src/font_data.cyr`, replace the 86 `kashi_fset8` values with the *Linux* column below.
2. Add a test that compares the whole half with an independent copy of the Linux bytes, as the 1.4.0 picture cells
   have, so a typo in one place fails.
3. Update the FNV-1a pin for the 8×8 in `tests/kashi.tcyr` (`0x6BE5DCEF83C5D456`) and the glyph-sheet pin
   `docs/examples/glyph_sheet.sha256`, in the same change.
4. '—' (U+2014, 1.4.0) then has the same picture as '─' in this font, both a full line on row 4. That is harmless, but
   `test_ext_distinct` in `tests/kashi.tcyr` must allow that one pair.
5. Correct the notes in ADR 0007, `docs/api/core.md`, `docs/api/codes.md`, the README, the getting-started guide and the
   comments in `src/font_data.cyr`. Correct every line that says the sheet's first 672 lines still hash to `b68ca4d9…`
   (`docs/examples/glyph_sheet.cyr`, `docs/doc-health.md`, `docs/development/state.md`). Add a status note to ADR 0013,
   since its '—' then equals '─' in this font. Regenerate `dist/`.

## The 86 cells

Eight rows per glyph, top row first, bit 7 leftmost, in the form `kashi_fset8` takes.

| Cell | Character | kashi | Linux |
|---|---|---|---|
| `0x83` | â | `386C7C067EC67F00` | `7C82780C7CCC7600` |
| `0x84` | ä | `C6007CC6FEC07C00` | `C600780C7CCC7600` |
| `0x85` | à | `6030780C7CCC7600` | `3018780C7CCC7600` |
| `0x86` | å | `386C386C7CC67F00` | `3030780C7CCC7600` |
| `0x87` | ç | `00007CC6C07CFB30` | `00007EC0C07E0C38` |
| `0x88` | ê | `10387CC6FEC07C00` | `7C827CC6FEC07C00` |
| `0x89` | ë | `00C67CC6FEC67C00` | `C6007CC6FEC07C00` |
| `0x8A` | è | `60307CC6FEC67C00` | `30187CC6FEC07C00` |
| `0x8B` | ï | `00CC003078306018` | `6600381818183C00` |
| `0x8C` | î | `7CC60030183C7C00` | `7C82381818183C00` |
| `0x8D` | ì | `60300030183C7C00` | `3018003818183C00` |
| `0x8F` | Å | `386C386CFEC6C600` | `386C7CC6FEC6C600` |
| `0x90` | É | `183060FE60607C00` | `1830FEC0F8C0FE00` |
| `0x91` | æ | `0000CC7E0C7ECC7F` | `00007E187ED87E00` |
| `0x92` | Æ | `1E36667EC6C6C700` | `3E6CCCFECCCCCE00` |
| `0x93` | ô | `386C00386CC67C00` | `7C827CC6C6C67C00` |
| `0x94` | ö | `00C6003C66C67C00` | `C6007CC6C6C67C00` |
| `0x95` | ò | `60300038606C3800` | `30187CC6C6C67C00` |
| `0x96` | û | `78CC00CCCCCC7600` | `788400CCCCCC7600` |
| `0x98` | ÿ | `00C600C6C67E067C` | `C600C6C6C67E06FC` |
| `0x9A` | Ü | `C6C6C6C6C6C67C00` | `C600C6C6C6C67C00` |
| `0x9B` | ¢ | `18187E18187E1818` | `18187EC0C07E1818` |
| `0x9C` | £ | `3C66606060E66FC0` | `386C64F06066FC00` |
| `0x9D` | ¥ | `C6386CC66C386C00` | `66663C7E187E1818` |
| `0x9E` | ₧ | `C0C0F8CCCEFCC0E0` | `F8CCCCFAC6CFC6C7` |
| `0x9F` | ƒ | `1818181818181830` | `0E1B183C18D87000` |
| `0xA0` | á | `183060007CC6FE00` | `1830780C7CCC7600` |
| `0xA1` | í | `18306000380F1800` | `0C18003818183C00` |
| `0xA2` | ó | `0C18007CC6C67C00` | `0C187CC6C6C67C00` |
| `0xA3` | ú | `183600CCCCCC7600` | `1830CCCCCCCC7600` |
| `0xA4` | ñ | `76DC00DC666666F0` | `76DC00DC66666600` |
| `0xA5` | Ñ | `76DC00E6F6DECEC6` | `76DC00E6F6DECE00` |
| `0xA6` | ª | `3C6C6C3F00000000` | `3C6C6C3E007E0000` |
| `0xA7` | º | `386C6C3800000000` | `386C6C38007C0000` |
| `0xA8` | ¿ | `18003078306C3800` | `1800181830633E00` |
| `0xA9` | ⌐ | `0000007EC0C00000` | `000000FEC0C00000` |
| `0xAA` | ¬ | `0000007E06060000` | `000000FE06060000` |
| `0xAB` | ½ | `C3C6CCDE3367CF03` | `63E66C7E3366CC0F` |
| `0xAC` | ¼ | `C3C6CCDB3760CF03` | `63E66C7A366ADF06` |
| `0xAD` | ¡ | `1800181818181800` | `180018183C3C1800` |
| `0xAE` | « | `00366CD86C360000` | `003366CC66330000` |
| `0xAF` | » | `00D86C366CD80000` | `00CC663366CC0000` |
| `0xB4` | ┤ | `1818181818F81818` | `18181818F8181818` |
| `0xB6` | ╢ | `6C6C6C6C6CEC6C6C` | `36363636F6363636` |
| `0xB7` | ╖ | `000000FC6C6C6C6C` | `00000000FE363636` |
| `0xB9` | ╣ | `6CEC0CEC6C6C6C6C` | `3636F606F6363636` |
| `0xBA` | ║ | `6C6C6C6C6C6C6C6C` | `3636363636363636` |
| `0xBB` | ╗ | `0000FC0CEC6C6C6C` | `0000FE06F6363636` |
| `0xBC` | ╝ | `6C6C0CFC00000000` | `3636F606FE000000` |
| `0xBD` | ╜ | `6C6C6CFC00000000` | `36363636FE000000` |
| `0xBF` | ┐ | `000000F818181818` | `00000000F8181818` |
| `0xC2` | ┬ | `000000FF18181818` | `00000000FF181818` |
| `0xC4` | ─ | `000000FF00000000` | `00000000FF000000` |
| `0xC6` | ╞ | `181F181F18181818` | `18181F181F181818` |
| `0xC7` | ╟ | `6C6C6C6C6F6C6C6C` | `3636363637363636` |
| `0xC8` | ╚ | `6C6C6F606F000000` | `363637303F000000` |
| `0xCA` | ╩ | `6C6CEF00EF000000` | `3636F700FF000000` |
| `0xCB` | ╦ | `0000FF00EF6C6C6C` | `0000FF00F7363636` |
| `0xCC` | ╠ | `6C6C6F606F6C6C6C` | `3636373037363636` |
| `0xCE` | ╬ | `6C6CEF00EF6C6C6C` | `3636F700F7363636` |
| `0xD0` | ╨ | `6C6C6C6CFF000000` | `36363636FF000000` |
| `0xD2` | ╥ | `000000FF6C6C6C6C` | `00000000FF363636` |
| `0xD3` | ╙ | `6C6C6C6C7C000000` | `363636363F000000` |
| `0xD5` | ╒ | `0000001F18181818` | `00001F181F181818` |
| `0xD6` | ╓ | `0000007C6C6C6C6C` | `000000003F363636` |
| `0xD7` | ╫ | `6C6C6C6CFF6C6C6C` | `36363636FF363636` |
| `0xE1` | ß | `0078CCF8CCF8C0C0` | `78CCCCD8CCC6CC00` |
| `0xE2` | Γ | `00FEC6C0C0C0C000` | `FEC6C0C0C0C0C000` |
| `0xE3` | π | `00FE6C6C6C6C6C00` | `0000FE6C6C6C6C00` |
| `0xE5` | σ | `000000007ED8D870` | `00007ED8D8D87000` |
| `0xE6` | µ | `00006666667C60C0` | `0000666666667CC0` |
| `0xE7` | τ | `000076DC18181800` | `0076DC1818181800` |
| `0xE8` | Φ | `7E183C6666663C18` | `7E183C66663C187E` |
| `0xE9` | Θ | `386CC6FEC6C66C38` | `386CC6FEC66C3800` |
| `0xEA` | Ω | `386CC6C66C6C6CEE` | `386CC6C66C6CEE00` |
| `0xEB` | δ | `1E30187CCCCCCC78` | `0E180C3E66663C00` |
| `0xEC` | ∞ | `0000007EDBDB7E00` | `00007EDBDB7E0000` |
| `0xED` | φ | `06067EDBDB7EC0C0` | `060C7EDBDB7E60C0` |
| `0xEE` | ε | `386060607C606038` | `1E30607E60301E00` |
| `0xEF` | ∩ | `7CC6C6C6C6C6C600` | `007CC6C6C6C6C600` |
| `0xF0` | ≡ | `00FE0000FE0000FE` | `00FE00FE00FE0000` |
| `0xF1` | ± | `18187E18187E0000` | `18187E1818007E00` |
| `0xF2` | ≥ | `60301818306000FC` | `30180C1830007E00` |
| `0xF3` | ≤ | `180C0C18306000FC` | `0C1830180C007E00` |
| `0xF5` | ⌡ | `18181818D8D8D870` | `1818181818D8D870` |
| `0xF6` | ÷ | `18180018187E0000` | `0018007E00180000` |

## Resolution (1.4.0)

The maintainer chose option 1, inside 1.4.0. All 86 cells now hold the *Linux* column above.
- **Source.** The values were taken again from a fresh `font_8x8.c`; v3.10, v6.12 and master agree in all 256 glyphs.
  All 86 also appear, for the same character, in one of kbd's 8×8 console fonts ('æ' `0x91` only in `cp857.08`, which
  has no Unicode table).
- **Tests** (`tests/kashi.tcyr`). "cga 8x8 high half" compares all 128 cells with a second copy taken from the Linux
  file. "box lines join" checks, in all three fonts, that every arm of the 40 box cells leaves its cell where the others
  of its kind do. The old bytes fail both. The checksum of `0x20..0xFF` now takes `0x80..0xFF` from the Linux file.
- **Nothing else moved.** Of the 678 lines of 1.3.1's glyph sheet, exactly these 86 changed.
- **'—' and '─'** share a picture in this font, as step 4 says.
- **The freeze** on the bytes of `0x20..0xFF` stands. This is an exception to it, recorded in the CHANGELOG and in
  ADR 0007's amendment.
