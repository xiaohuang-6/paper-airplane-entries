# V-Wing Apex #03

**Author / public credit:** `xiaohuang-6`  
**Family:** `vwing` — Pure square-cut nose-folded V-Wing with jointly tuned fold geometry and optimized release angles for flat high-efficiency glide.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Adapted from [Fold 'N Fly V-Wing](https://www.foldnfly.com/39.html), [yuema137/paper-airplane-challenge v-25.json](https://github.com/yuema137/paper-airplane-challenge/blob/main/docs/inputs/v-25.json), and the fold-vector seed documented in the [Physics Commons maintainers audit gist](https://gist.github.com/Schuture/c0d42abecb21d8449e9fd6088159f61f), with newly optimized launch elevation and pitch angles.

## Parameters

| Parameter | Value |
|---|---|
| `wing_root_slope_deg` | `7.1465 deg` |
| `keel_hinge_offset_mm` | `0.1032 mm` |
| `dihedral_deg` | `0.1779 deg` |
| `rear_cut_length_mm` | `210.3524 mm` |
| `nose_fold_line_mm` | `52.3986 mm` |
| Retained sheet area | `441.74 cm²` (trimmed; discarded 181.96 cm²) |
| Mass | `3.5339 g` |
| Folded dimensions (L × W × H) | `169.79 × 182.04 × 20.04 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `23.379200°` |
| Nose-up pitch | `30.448800°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.9649047509973251, 0.0, -0.2626001171035344, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Straight cut (`square-cut`):** cut completely through all layers along plane `[1.0000, 0.0000, 0.0000] · p = 210.352 mm`; keep the side `<= 210.352 mm` and discard the offcut (single connected sheet retained, no tape/glue).
2. **Fold (`precrease`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
3. **Fold (`unfold`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
4. **Fold (`corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= -0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
5. **Fold (`corner--1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= -0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
6. **Fold (`nose-down`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -52.399 mm`) by `180.0000°` about hinge point `(52.399, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
7. **Fold (`second-corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= -37.051 mm`) by `180.0000°` about hinge point `(52.399, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
8. **Fold (`second-corner--1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= -37.051 mm`) by `-180.0000°` about hinge point `(52.399, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
9. **Fold (`center-close`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
10. **Orientation / reference frame (`stand`):** rotate whole folded sheet by `-90.0000°` about axis `[1.0000, 0.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).
11. **Fold (`wing-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.1244, 0.0000, 0.9922] · p >= -6.416 mm`) by `-89.8221°` about hinge point `(52.399, 0.000, 0.103) mm`, unit axis `[0.99223, 0.00000, 0.12441]` (right-hand rule).
12. **Fold (`wing--1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.1244, 0.0000, 0.9922] · p >= -6.416 mm`) by `89.8221°` about hinge point `(52.399, 0.000, 0.103) mm`, unit axis `[0.99223, 0.00000, 0.12441]` (right-hand rule).
13. **Orientation / reference frame (`level-root`):** rotate whole folded sheet by `7.1465°` about axis `[0.0000, 1.0000, 0.0000]` through `(52.40, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `1c1f87e6fed7cf2f1160f72d7322da779089fbf291fe8b8ff4f3fbdadff423a7`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `411.30 cm²`, length `149.07 mm`, width `121.60 mm`, depth `7.53 mm`, w/l `0.81571`, alignment `0.87339`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`78.298129 m`**  
  Draws (m): `89.7685, 81.6456, 69.4772, 78.9539, 88.2258, 83.9248, 33.3777, 88.0824, 81.6551, 87.8703`
- **Advisory `model_validity` mean outside fraction:** `0.000000` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`60.637252 m`**  
  Draws (m): `22.5735, 90.5002, 21.5509, 77.0007, 91.5608`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
