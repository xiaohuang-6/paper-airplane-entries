# Rapier High-Dihedral #06

**Author / public credit:** `xiaohuang-6`  
**Family:** `rapier` — Eleven-step rolled heavy-nose dart re-tuned with a steep 23.52° wing-root slope, +3.78 mm keel offset, and 20.95° wing dihedral.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Adapted from [yuema137/paper-airplane-challenge rapier-5deg.json](https://github.com/yuema137/paper-airplane-challenge/blob/main/docs/inputs/rapier-5deg.json). Retained the 11-step rolled leading-edge nose and corner folds, and re-optimized wing-root angle, hinge offset, dihedral (20.95°), and release orientation. Uncut single A4 sheet.

## Parameters

| Parameter | Value |
|---|---|
| `wing_root_slope_deg` | `23.5214 deg` |
| `keel_hinge_offset_mm` | `3.7777 mm` |
| `dihedral_deg` | `20.9541 deg` |
| `nose_rolls` | `11 × 10 mm leading-edge rolls` |
| Retained sheet area | `623.70 cm²` (uncut full A4 sheet) |
| Mass | `4.9896 g` |
| Folded dimensions (L × W × H) | `213.37 × 69.79 × 105.00 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `17.772100°` |
| Nose-up pitch | `28.027200°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.9702382752052086, 0.0, -0.24215220281224373, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Fold (`center-precrease`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
2. **Fold (`center-unfold`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
3. **Fold (`nose-roll-1`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -10.000 mm`) by `180.0000°` about hinge point `(10.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
4. **Fold (`nose-roll-2`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -20.000 mm`) by `180.0000°` about hinge point `(20.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
5. **Fold (`nose-roll-3`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -30.000 mm`) by `180.0000°` about hinge point `(30.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
6. **Fold (`nose-roll-4`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -40.000 mm`) by `180.0000°` about hinge point `(40.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
7. **Fold (`nose-roll-5`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -50.000 mm`) by `180.0000°` about hinge point `(50.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
8. **Fold (`nose-roll-6`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -60.000 mm`) by `180.0000°` about hinge point `(60.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
9. **Fold (`nose-roll-7`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -70.000 mm`) by `180.0000°` about hinge point `(70.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
10. **Fold (`nose-roll-8`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -80.000 mm`) by `180.0000°` about hinge point `(80.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
11. **Fold (`nose-roll-9`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -90.000 mm`) by `180.0000°` about hinge point `(90.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
12. **Fold (`nose-roll-10`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -100.000 mm`) by `180.0000°` about hinge point `(100.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
13. **Fold (`nose-roll-11`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -110.000 mm`) by `180.0000°` about hinge point `(110.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
14. **Fold (`corner-2`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= -77.782 mm`) by `180.0000°` about hinge point `(110.000, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
15. **Fold (`corner-3`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= -77.782 mm`) by `-180.0000°` about hinge point `(110.000, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
16. **Fold (`center-close`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
17. **Orientation / reference frame (`stand-body`):** rotate whole folded sheet by `-90.0000°` about axis `[1.0000, 0.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).
18. **Fold (`wing-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.3991, 0.0000, 0.9169] · p >= -26.897 mm`) by `-69.0459°` about hinge point `(145.000, 0.000, 33.778) mm`, unit axis `[0.91691, 0.00000, 0.39909]` (right-hand rule).
19. **Fold (`wing--1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.3991, 0.0000, 0.9169] · p >= -26.897 mm`) by `69.0459°` about hinge point `(145.000, 0.000, 33.778) mm`, unit axis `[0.91691, 0.00000, 0.39909]` (right-hand rule).
20. **Orientation / reference frame (`flight-pose`):** rotate whole folded sheet by `23.5214°` about axis `[0.0000, 1.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `ae339b9b35d544b590eb21109c47feec76ae82efd39af78bb00735036b5092f9`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `337.05 cm²`, length `174.77 mm`, width `70.60 mm`, depth `19.46 mm`, w/l `0.40397`, alignment `0.86522`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`67.635112 m`**  
  Draws (m): `70.3958, 63.0980, 70.1591, 70.1213, 59.8161, 67.5602, 66.9798, 69.5493, 68.0532, 70.6183`
- **Advisory `model_validity` mean outside fraction:** `0.000000` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`65.640519 m`**  
  Draws (m): `69.0683, 60.6202, 68.9925, 70.4337, 59.0879`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
