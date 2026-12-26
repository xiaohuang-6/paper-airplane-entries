# Albatross Fin Flying Wing #05

**Author / public credit:** `xiaohuang-6`  
**Family:** `albatross_winglet` — Original landscape (297 mm span) trimmed triple-hem flying wing with gentle 1.73° V-dihedral and symmetric upturned wingtip fins at ±131.66 mm.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Original A4 design by `xiaohuang-6`. Landscape orientation (297 mm span), rear chord trimmed straight to 183.20 mm, triple-folded leading-edge hem (7.02 mm strip width), 1.73° centerline dihedral, and symmetric 12.15° upturned tip fins at ±131.66 mm from centerline.

## Parameters

| Parameter | Value |
|---|---|
| `trimmed_chord_mm` | `183.2046 mm` |
| `hem_strip_width_mm` | `7.016 mm (×3 folds)` |
| `centerline_dihedral_deg` | `1.7261 deg` |
| `winglet_span_offset_mm` | `131.6594 mm` |
| `winglet_upturn_deg` | `12.1493 deg` |
| Retained sheet area | `544.12 cm²` (trimmed; discarded 79.58 cm²) |
| Mass | `4.3529 g` |
| Folded dimensions (L × W × H) | `162.16 × 295.90 × 8.00 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `57.528100°` |
| Nose-up pitch | `78.342200°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.7752631857876501, 0.0, -0.6316383401618236, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Orientation / reference frame (`landscape-center`):** rotate whole folded sheet by `-90.0000°` about axis `[0.0000, 0.0000, 1.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 148.50, 0.00] mm`).
2. **Orientation / reference frame (`shift-nose-zero`):** rotate whole folded sheet by `0.0000°` about axis `[0.0000, 0.0000, 1.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[105.00, 0.00, 0.00] mm`).
3. **Straight cut (`chord-trim`):** cut completely through all layers along plane `[1.0000, 0.0000, 0.0000] · p = 183.205 mm`; keep the side `<= 183.205 mm` and discard the offcut (single connected sheet retained, no tape/glue).
4. **Fold (`nose-hem-1`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -7.016 mm`) by `-180.0000°` about hinge point `(7.016, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
5. **Fold (`nose-hem-2`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -14.032 mm`) by `-180.0000°` about hinge point `(14.032, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
6. **Fold (`nose-hem-3`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -21.048 mm`) by `-180.0000°` about hinge point `(21.048, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
7. **Fold (`dihedral-left`):** rotate all current layers of both halves together on the `+` side of selection plane (`[0.0000, 1.0000, 0.0000] · p >= 0.000 mm`) by `1.7261°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
8. **Fold (`dihedral-right`):** rotate all current layers of both halves together on the `+` side of selection plane (`[0.0000, -1.0000, 0.0000] · p >= 0.000 mm`) by `-1.7261°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
9. **Fold (`winglet-left`):** rotate all current layers of both halves together on the `+` side of selection plane (`[0.0000, 0.9995, 0.0301] · p >= 131.659 mm`) by `12.1493°` about hinge point `(0.000, 131.600, 3.966) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
10. **Fold (`winglet-right`):** rotate all current layers of both halves together on the `+` side of selection plane (`[0.0000, -0.9995, 0.0301] · p >= 131.659 mm`) by `-12.1493°` about hinge point `(0.000, -131.600, 3.966) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `1c84c491a86533943300e58a7eb7aeebafc2c0c4db7bb9d85bec43d5e413322e`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `994.44 cm²`, length `296.71 mm`, width `174.99 mm`, depth `5.93 mm`, w/l `0.58978`, alignment `0.99267`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`69.695872 m`**  
  Draws (m): `73.0588, 74.8243, 75.5345, 75.2714, 74.6912, 58.1244, 67.3960, 74.1263, 51.3358, 72.5959`
- **Advisory `model_validity` mean outside fraction:** `0.914972` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`66.770492 m`**  
  Draws (m): `65.9188, 73.4707, 50.2403, 69.3698, 74.8529`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
