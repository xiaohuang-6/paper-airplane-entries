# Wide Dart Glide #07

**Author / public credit:** `xiaohuang-6`  
**Family:** `widedart` — Classic uncut A4 wide-span dart re-engineered with a high-offset (+31.65 mm) wing hinge, 13.76° root slope, and slight -4.95° anhedral.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Adapted from [yuema137/paper-airplane-challenge wide-dart-10.json](https://github.com/yuema137/paper-airplane-challenge/blob/main/docs/inputs/wide-dart-10.json). Retained the two-stage corner fold sequence, shifted the wing-root hinge upward by +31.65 mm, set root slope to 13.76° and anhedral to -4.95°, and optimized high-speed launch. Uncut single A4 sheet.

## Parameters

| Parameter | Value |
|---|---|
| `wing_root_slope_deg` | `13.7574 deg` |
| `keel_hinge_offset_mm` | `31.6457 mm` |
| `dihedral_deg` | `-4.9472 deg` |
| `sheet` | `uncut A4 (210 × 297 mm)` |
| Retained sheet area | `623.70 cm²` (uncut full A4 sheet) |
| Mass | `4.9896 g` |
| Folded dimensions (L × W × H) | `313.45 × 2.50 × 111.08 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `33.913400°` |
| Nose-up pitch | `63.736800°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.8492630049419626, 0.0, -0.5279700260781364, 0.0]` |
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
8. **Orientation / reference frame (`stand-body`):** rotate whole folded sheet by `-90.0000°` about axis `[1.0000, 0.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, -10.00] mm`).
9. **Fold (`right-wing-open`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.2378, 0.0000, 0.9713] · p >= 30.738 mm`) by `-94.9472°` about hinge point `(0.000, 0.000, 31.646) mm`, unit axis `[0.97131, 0.00000, 0.23781]` (right-hand rule).
10. **Fold (`left-wing-open`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.2378, 0.0000, 0.9713] · p >= 30.738 mm`) by `94.9472°` about hinge point `(0.000, 0.000, 31.646) mm`, unit axis `[0.97131, 0.00000, 0.23781]` (right-hand rule).
11. **Orientation / reference frame (`level-root`):** rotate whole folded sheet by `13.7574°` about axis `[0.0000, 1.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `68d02f018a5f75910e4b396b1442d834638c2a334821cd3b10c36f4dbcd188c2`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `359.05 cm²`, length `267.57 mm`, width `70.99 mm`, depth `0.03 mm`, w/l `0.26532`, alignment `0.99961`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`66.466917 m`**  
  Draws (m): `67.6563, 64.8793, 67.5777, 67.6220, 61.2368, 67.6734, 67.6275, 65.8961, 67.2314, 67.2688`
- **Advisory `model_validity` mean outside fraction:** `0.394884` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`64.765786 m`**  
  Draws (m): `67.5306, 61.8973, 66.6333, 67.7438, 60.0239`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
