# Stable Lock-Fold #10

**Author / public credit:** `xiaohuang-6`  
**Family:** `stable` — Inward-corner locking A4 glider re-tuned for high-speed distance with 11.38° wing-root slope, +19.75 mm keel offset, and 9.69° dihedral.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Adapted from [Fold 'N Fly #2 / yuema137 public-2-gentle.json](https://github.com/yuema137/paper-airplane-challenge/blob/main/docs/inputs/public-2-gentle.json). Retained the nose-down fold, inward corner locks, and nose lock tab; re-optimized wing-root slope, hinge offset, dihedral (9.69°), and launch angles for 40 m/s gliding flight. Uncut single A4 sheet.

## Parameters

| Parameter | Value |
|---|---|
| `wing_root_slope_deg` | `11.3845 deg` |
| `keel_hinge_offset_mm` | `19.7478 mm` |
| `dihedral_deg` | `9.6942 deg` |
| `sheet` | `uncut A4 (210 × 297 mm)` |
| Retained sheet area | `623.70 cm²` (uncut full A4 sheet) |
| Mass | `4.9896 g` |
| Folded dimensions (L × W × H) | `208.95 × 4.22 × 117.56 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `26.773600°` |
| Nose-up pitch | `19.138200°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.9860858331857442, 0.0, -0.16623696818210065, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Fold (`center-precrease`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
2. **Fold (`center-unfold`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
3. **Fold (`right-corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= 0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
4. **Fold (`left-corner-1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= 0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
5. **Fold (`nose-down`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -105.000 mm`) by `180.0000°` about hinge point `(105.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
6. **Fold (`inward-corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.6060, 0.7954, 0.0000] · p >= -46.116 mm`) by `180.0000°` about hinge point `(145.000, 52.500, 0.000) mm`, unit axis `[0.79543, 0.60604, 0.00000]` (right-hand rule).
7. **Fold (`inward-corner--1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.6060, -0.7954, 0.0000] · p >= -46.116 mm`) by `-180.0000°` about hinge point `(145.000, -52.500, 0.000) mm`, unit axis `[0.79543, -0.60604, 0.00000]` (right-hand rule).
8. **Fold (`nose-lock`):** rotate all current layers of both halves together on the `+` side of selection plane (`[1.0000, 0.0000, 0.0000] · p >= 185.000 mm`) by `180.0000°` about hinge point `(185.000, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
9. **Fold (`center-close`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
10. **Orientation / reference frame (`stand-body`):** rotate whole folded sheet by `-90.0000°` about axis `[1.0000, 0.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, -40.00] mm`).
11. **Fold (`right-wing-open`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.1974, 0.0000, 0.9803] · p >= 19.359 mm`) by `-80.3058°` about hinge point `(0.000, 0.000, 19.748) mm`, unit axis `[0.98032, 0.00000, 0.19739]` (right-hand rule).
12. **Fold (`left-wing-open`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.1974, 0.0000, 0.9803] · p >= 19.359 mm`) by `80.3058°` about hinge point `(0.000, 0.000, 19.748) mm`, unit axis `[0.98032, 0.00000, 0.19739]` (right-hand rule).
13. **Orientation / reference frame (`level-root`):** rotate whole folded sheet by `11.3845°` about axis `[0.0000, 1.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `14636fc42c7a48da8f2c0a3fd34ce0a3a54f1c8d2ecc06e9640c61edda35ac19`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `315.06 cm²`, length `179.23 mm`, width `77.68 mm`, depth `0.07 mm`, w/l `0.43343`, alignment `0.99939`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`46.446806 m`**  
  Draws (m): `46.5815, 47.2869, 46.4216, 46.8463, 48.2553, 44.1848, 43.9628, 45.9206, 48.3627, 46.6454`
- **Advisory `model_validity` mean outside fraction:** `0.497813` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`46.421372 m`**  
  Draws (m): `42.9829, 48.1827, 46.6848, 45.8164, 48.4401`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
