# Paper Airplane Challenge Entries (`xiaohuang-6`)

Ten distinct, rule-compliant, A4 single-sheet paper airplane designs optimized and verified under the pinned **v1.0** evaluator (`yuema137/paper-airplane-challenge`, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`).

Every entry:
- Uses one 210 × 297 mm sheet of 80 g/m² paper (110 µm nominal thickness); no tape, glue, or ballast; one connected piece retained.
- Passes `kit/validate.py`, `tools/shape_guard.py` (`eligible`, exit `0`), `tools/surface_guard.py`, and `tools/ranking.py evaluate` (all 10 ranking draws reach confirmed first contact).
- Includes exact byte-identical `design.json`, step-by-step reproducible `GUIDE.md`, vector crease/3-view `diagram.svg`, and full verification outputs.

## Summary Table

| # | Aircraft | Family | 10-draw Ranking Mean | 5-draw Practice Mean | Speed · Elev / Pitch | Shape Check | Surface Guard | Advisory Outside Validity |
|---:|---|---|---:|---:|---|---|---|---|
| #01 | [V-Wing Upturned Winglets](entries/01-albatross-vwing-winglets/GUIDE.md) | `vwing_winglet` | **101.609 m** | 101.392 m | `40 m/s · 26.36° / 31.50°` | `eligible` | `coverage-checked` | `0.000` |
| #02 | [Albatross Hem Flying Wing](entries/02-albatross-hem-wing/GUIDE.md) | `albatross` | **79.637 m** | 75.483 m | `40 m/s · 40.66° / 54.00°` | `eligible` | `coverage-checked` | `1.000` |
| #03 | [V-Wing Apex](entries/03-vwing-apex/GUIDE.md) | `vwing` | **78.298 m** | 60.637 m | `40 m/s · 23.38° / 30.45°` | `eligible` | `coverage-checked` | `0.000` |
| #04 | [Basic Dart Hyper](entries/04-basic-dart-hyper/GUIDE.md) | `basicdart` | **76.752 m** | 67.454 m | `40 m/s · 35.82° / 39.80°` | `eligible` | `coverage-checked` | `0.000` |
| #05 | [Albatross Fin Flying Wing](entries/05-albatross-fin-wing/GUIDE.md) | `albatross_winglet` | **69.696 m** | 66.770 m | `40 m/s · 57.53° / 78.34°` | `eligible` | `coverage-checked` | `0.915` |
| #06 | [Rapier High-Dihedral](entries/06-rapier-dihedral/GUIDE.md) | `rapier` | **67.635 m** | 65.641 m | `40 m/s · 17.77° / 28.03°` | `eligible` | `coverage-checked` | `0.000` |
| #07 | [Wide Dart Glide](entries/07-wide-dart-glide/GUIDE.md) | `widedart` | **66.467 m** | 64.766 m | `40 m/s · 33.91° / 63.74°` | `eligible` | `coverage-checked` | `0.395` |
| #08 | [Swallowtail Trimmed Dart](entries/08-swallowtail-dart/GUIDE.md) | `swallowdart` | **65.094 m** | 64.986 m | `40 m/s · 31.97° / 27.90°` | `eligible` | `coverage-checked` | `0.123` |
| #09 | [Raven Lock-Fold](entries/09-raven-lock-dart/GUIDE.md) | `raven` | **48.315 m** | 48.116 m | `40 m/s · 41.49° / 51.88°` | `eligible` | `coverage-checked` | `0.000` |
| #10 | [Stable Lock-Fold](entries/10-stable-lock-dart/GUIDE.md) | `stable` | **46.447 m** | 46.421 m | `40 m/s · 26.77° / 19.14°` | `eligible` | `coverage-checked` | `0.498` |

All distances are simulation scores from the v1.0 rigid-paper model, not physical flight measurements.
