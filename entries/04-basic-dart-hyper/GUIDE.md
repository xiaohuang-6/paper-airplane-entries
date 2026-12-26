# Basic Dart Hyper #04

**Author / public credit:** `xiaohuang-6`  
**Family:** `basicdart` — Classic uncut A4 two-stage corner-fold dart tuned with a steeper 14.18° wing-root slope and optimized high-speed nose-up release.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Adapted from [yuema137/paper-airplane-challenge basic-30.json](https://github.com/yuema137/paper-airplane-challenge/blob/main/docs/inputs/basic-30.json) and the prior joint Basic Dart fold vector documented in the [Physics Commons maintainers audit gist](https://gist.github.com/Schuture/c0d42abecb21d8449e9fd6088159f61f). Re-optimized launch elevation (35.82°) and nose-up pitch (39.80°). Uncut single A4 sheet.

## Parameters

| Parameter | Value |
|---|---|
| `wing_root_slope_deg` | `14.1829 deg` |
| `keel_hinge_offset_mm` | `0.0103 mm` |
| `dihedral_deg` | `0.0 deg` |
| `sheet` | `uncut A4 (210 × 297 mm)` |
| Retained sheet area | `623.70 cm²` (uncut full A4 sheet) |
| Mass | `4.9896 g` |
| Folded dimensions (L × W × H) | `313.67 × 79.36 × 72.78 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `35.823700°` |
| Nose-up pitch | `39.800200°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.940287532934601, 0.0, -0.340381191324905, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Fold (`center-precrease`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
2. **Fold (`center-unfold`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
3. **Fold (`right-corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= 0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
4. **Fold (`left-corner-1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= 0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
5. **Fold (`right-corner-2`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.3827, 0.9239, 0.0000] · p >= 0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.92388, 0.38268, 0.00000]` (right-hand rule).
6. **Fold (`left-corner-2`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.3827, -0.9239, 0.0000] · p >= 0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.92388, -0.38268, 0.00000]` (right-hand rule).
7. **Fold (`center-close`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
8. **Orientation / reference frame (`stand-body`):** rotate whole folded sheet by `-90.0000°` about axis `[1.0000, 0.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).
9. **Fold (`right-wing-open`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.2450, 0.0000, 0.9695] · p >= 0.010 mm`) by `-90.0000°` about hinge point `(0.000, 0.000, 0.010) mm`, unit axis `[0.96952, 0.00000, 0.24502]` (right-hand rule).
10. **Fold (`left-wing-open`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.2450, 0.0000, 0.9695] · p >= 0.010 mm`) by `90.0000°` about hinge point `(0.000, 0.000, 0.010) mm`, unit axis `[0.96952, 0.00000, 0.24502]` (right-hand rule).
11. **Orientation / reference frame (`align-wing-reference`):** rotate whole folded sheet by `14.1829°` about axis `[0.0000, 1.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `7e43ad2133aa4c839cdefcc43101fd74da7a766f96de50ad9e1c58c176897687`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `424.22 cm²`, length `267.97 mm`, width `50.39 mm`, depth `34.72 mm`, w/l `0.18806`, alignment `0.59322`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`76.752318 m`**  
  Draws (m): `76.3960, 78.0812, 74.4128, 76.2028, 79.7244, 72.5489, 78.4958, 77.2440, 76.9238, 77.4934`
- **Advisory `model_validity` mean outside fraction:** `0.000000` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`67.454374 m`**  
  Draws (m): `67.2477, 40.1235, 78.8421, 75.1168, 75.9417`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
