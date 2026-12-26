# Albatross Hem Flying Wing #02

**Author / public credit:** `xiaohuang-6`  
**Family:** `albatross` — Original landscape (297 mm span) trimmed flying wing with a triple-folded leading-edge hem for forward CG balance and a strong 20.03° V-dihedral (no central keel).  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Original A4 design by `xiaohuang-6`. Sheet is rotated to landscape orientation (297 mm span), rear chord trimmed straight to 199.80 mm, leading edge folded under three times (6.36 mm strip width) to shift mass forward, and folded along the spanwise centerline to 20.03° V-dihedral. No tape, glue, or ballast.

## Parameters

| Parameter | Value |
|---|---|
| `trimmed_chord_mm` | `199.7975 mm` |
| `hem_strip_width_mm` | `6.3569 mm (×3 folds)` |
| `centerline_dihedral_deg` | `20.0305 deg` |
| `orientation` | `landscape (297 mm span)` |
| Retained sheet area | `593.40 cm²` (trimmed; discarded 30.30 cm²) |
| Mass | `4.7472 g` |
| Folded dimensions (L × W × H) | `180.73 × 279.03 × 50.86 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `40.660800°` |
| Nose-up pitch | `53.995100°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.8910259362648077, 0.0, -0.4539523993806209, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Orientation / reference frame (`landscape-center`):** rotate whole folded sheet by `-90.0000°` about axis `[0.0000, 0.0000, 1.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 148.50, 0.00] mm`).
2. **Orientation / reference frame (`shift-nose-zero`):** rotate whole folded sheet by `0.0000°` about axis `[0.0000, 0.0000, 1.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[105.00, 0.00, 0.00] mm`).
3. **Straight cut (`chord-trim`):** cut completely through all layers along plane `[1.0000, 0.0000, 0.0000] · p = 199.798 mm`; keep the side `<= 199.798 mm` and discard the offcut (single connected sheet retained, no tape/glue).
4. **Fold (`nose-hem-1`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -6.357 mm`) by `-180.0000°` about hinge point `(6.357, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
5. **Fold (`nose-hem-2`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -12.714 mm`) by `-180.0000°` about hinge point `(12.714, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
6. **Fold (`nose-hem-3`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -19.071 mm`) by `-180.0000°` about hinge point `(19.071, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
7. **Fold (`dihedral-left`):** rotate all current layers of both halves together on the `+` side of selection plane (`[0.0000, 1.0000, 0.0000] · p >= 0.000 mm`) by `20.0305°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
8. **Fold (`dihedral-right`):** rotate all current layers of both halves together on the `+` side of selection plane (`[0.0000, -1.0000, 0.0000] · p >= 0.000 mm`) by `-20.0305°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `e2807659051f7f82e055fb57d92c2166da080f16cf4a532f0d235ad84738893a`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `1182.98 cm²`, length `279.03 mm`, width `193.45 mm`, depth `50.86 mm`, w/l `0.69329`, alignment `0.88268`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`79.636607 m`**  
  Draws (m): `74.0646, 80.5935, 83.8691, 71.7020, 78.2366, 84.1338, 77.6404, 81.0907, 83.2680, 81.7675`
- **Advisory `model_validity` mean outside fraction:** `1.000000` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`75.483441 m`**  
  Draws (m): `82.4280, 69.7867, 79.2273, 72.2927, 73.6825`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
