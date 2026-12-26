# V-Wing Upturned Winglets #01

**Author / public credit:** `xiaohuang-6`  
**Family:** `vwing_winglet` — Square-cut nose-folded V-Wing glider enhanced with symmetric upturned outer wingtip winglets (±80.05 mm, 11.06°) for passive lateral/roll damping through the climb apex.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Adapted from [Fold 'N Fly V-Wing](https://www.foldnfly.com/39.html) and [yuema137/paper-airplane-challenge v-25.json](https://github.com/yuema137/paper-airplane-challenge/blob/main/docs/inputs/v-25.json). Retained the rear square cut and double-folded nose, tuned root slope, keel offset, dihedral, length, and nose line, and added two new symmetric outer wingtip winglet creases before leveling the wing root.

## Parameters

| Parameter | Value |
|---|---|
| `wing_root_slope_deg` | `6.5748 deg` |
| `keel_hinge_offset_mm` | `0.5243 mm` |
| `dihedral_deg` | `0.4857 deg` |
| `rear_cut_length_mm` | `207.7876 mm` |
| `nose_fold_line_mm` | `52.7711 mm` |
| `winglet_span_offset_mm` | `80.0473 mm` |
| `winglet_upturn_deg` | `11.0562 deg` |
| Retained sheet area | `436.35 cm²` (trimmed; discarded 187.35 cm²) |
| Mass | `3.4908 g` |
| Folded dimensions (L × W × H) | `166.02 × 183.05 × 21.29 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `26.358900°` |
| Nose-up pitch | `31.500800°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.9624533414183636, 0.0, -0.271447169063571, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Straight cut (`square-cut`):** cut completely through all layers along plane `[1.0000, 0.0000, 0.0000] · p = 207.788 mm`; keep the side `<= 207.788 mm` and discard the offcut (single connected sheet retained, no tape/glue).
2. **Fold (`precrease`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
3. **Fold (`unfold`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
4. **Fold (`corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= -0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
5. **Fold (`corner--1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= -0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
6. **Fold (`nose-down`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -52.771 mm`) by `180.0000°` about hinge point `(52.771, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
7. **Fold (`second-corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= -37.315 mm`) by `180.0000°` about hinge point `(52.771, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
8. **Fold (`second-corner--1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= -37.315 mm`) by `-180.0000°` about hinge point `(52.771, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
9. **Fold (`center-close`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
10. **Orientation / reference frame (`stand`):** rotate whole folded sheet by `-90.0000°` about axis `[1.0000, 0.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).
11. **Fold (`wing-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.1145, 0.0000, 0.9934] · p >= -5.521 mm`) by `-89.5143°` about hinge point `(52.771, 0.000, 0.524) mm`, unit axis `[0.99342, 0.00000, 0.11450]` (right-hand rule).
12. **Fold (`wing--1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.1145, 0.0000, 0.9934] · p >= -5.521 mm`) by `89.5143°` about hinge point `(52.771, 0.000, 0.524) mm`, unit axis `[0.99342, 0.00000, 0.11450]` (right-hand rule).
13. **Fold (`winglet-right`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.0010, 1.0000, 0.0084] · p >= 80.000 mm`) by `11.0562°` about hinge point `(52.693, 80.044, 1.198) mm`, unit axis `[0.99342, 0.00000, 0.11450]` (right-hand rule).
14. **Fold (`winglet-left`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.0010, -1.0000, 0.0084] · p >= 80.000 mm`) by `-11.0562°` about hinge point `(52.693, -80.044, 1.198) mm`, unit axis `[0.99342, 0.00000, 0.11450]` (right-hand rule).
15. **Orientation / reference frame (`level-root`):** rotate whole folded sheet by `6.5748°` about axis `[0.0000, 1.0000, 0.0000]` through `(52.77, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `077c8789e58fbdd3336ab6b2e06010a8ac43bef49eec43ed48ca6ba7774965a9`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `406.53 cm²`, length `145.58 mm`, width `122.35 mm`, depth `7.12 mm`, w/l `0.84042`, alignment `0.87281`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`101.608720 m`**  
  Draws (m): `102.0701, 101.6744, 102.2098, 102.3655, 101.7881, 100.8457, 101.4966, 100.8904, 101.0036, 101.7429`
- **Advisory `model_validity` mean outside fraction:** `0.000000` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`101.391913 m`**  
  Draws (m): `100.8790, 101.7859, 101.6990, 101.5896, 101.0061`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
