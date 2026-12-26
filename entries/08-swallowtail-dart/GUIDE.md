# Swallowtail Trimmed Dart #08

**Author / public credit:** `xiaohuang-6`  
**Family:** `swallowdart` — Original tail-trimmed variant of the classic two-stage A4 dart (rear chord cut to 268.72 mm) with raised +24.43 mm wing hinge and 11.21° dihedral.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Adapted from [yuema137/paper-airplane-challenge basic-30.json](https://github.com/yuema137/paper-airplane-challenge/blob/main/docs/inputs/basic-30.json) with a new straight rear-edge trim at 268.72 mm (discarding 28.28 mm of tail strip to lighten the aft section and move CG forward), plus optimized root slope (17.22°), keel offset (+24.43 mm), dihedral (11.21°), and launch.

## Parameters

| Parameter | Value |
|---|---|
| `wing_root_slope_deg` | `17.2154 deg` |
| `keel_hinge_offset_mm` | `24.4254 mm` |
| `dihedral_deg` | `11.2061 deg` |
| `rear_cut_length_mm` | `268.7187 mm` |
| Retained sheet area | `564.31 cm²` (trimmed; discarded 59.39 cm²) |
| Mass | `4.5145 g` |
| Folded dimensions (L × W × H) | `287.76 × 3.81 × 103.24 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `31.973200°` |
| Nose-up pitch | `27.896400°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.9705140465860163, 0.0, -0.24104457135400478, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Straight cut (`tail-trim`):** cut completely through all layers along plane `[1.0000, 0.0000, 0.0000] · p = 268.719 mm`; keep the side `<= 268.719 mm` and discard the offcut (single connected sheet retained, no tape/glue).
2. **Fold (`center-precrease`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
3. **Fold (`center-unfold`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
4. **Fold (`right-corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= 0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
5. **Fold (`left-corner-1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= 0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
6. **Fold (`right-corner-2`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.3827, 0.9239, 0.0000] · p >= 0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.92388, 0.38268, 0.00000]` (right-hand rule).
7. **Fold (`left-corner-2`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.3827, -0.9239, 0.0000] · p >= 0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.92388, -0.38268, 0.00000]` (right-hand rule).
8. **Fold (`center-close`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
9. **Orientation / reference frame (`stand-body`):** rotate whole folded sheet by `-90.0000°` about axis `[1.0000, 0.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).
10. **Fold (`right-wing-open`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.2960, 0.0000, 0.9552] · p >= 23.331 mm`) by `-78.7939°` about hinge point `(0.000, 0.000, 24.425) mm`, unit axis `[0.95520, 0.00000, 0.29597]` (right-hand rule).
11. **Fold (`left-wing-open`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.2960, 0.0000, 0.9552] · p >= 23.331 mm`) by `78.7939°` about hinge point `(0.000, 0.000, 24.425) mm`, unit axis `[0.95520, 0.00000, 0.29597]` (right-hand rule).
12. **Orientation / reference frame (`align-wing-reference`):** rotate whole folded sheet by `17.2154°` about axis `[0.0000, 1.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `f1281c27f386c5a8def6aa85e12f537dc7fa8536ca2c9d139558072c2b128520`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `300.78 cm²`, length `239.83 mm`, width `65.73 mm`, depth `0.11 mm`, w/l `0.27407`, alignment `0.99853`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`65.093798 m`**  
  Draws (m): `65.1505, 65.3856, 65.2871, 65.3020, 65.4436, 63.7208, 64.8293, 65.0001, 65.6290, 65.1899`
- **Advisory `model_validity` mean outside fraction:** `0.122757` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`64.986179 m`**  
  Draws (m): `64.0022, 65.5115, 64.9662, 65.1484, 65.3026`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
