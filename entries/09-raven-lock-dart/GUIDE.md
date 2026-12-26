# Raven Lock-Fold #09

**Author / public credit:** `xiaohuang-6`  
**Family:** `raven` — Tucked-nose triangle-locked A4 dart upgraded with a 6.69° wing-root slope, +16.39 mm keel offset, and -9.96° anhedral for steep-climb gliding.  
**Sheet:** One A4 sheet, 210 × 297 mm, 80 g/m², nominal thickness 110 µm (single connected piece; no tape, glue, or ballast).

![Crease pattern and orthographic views](diagram.svg)

## Credits and adaptations

Adapted from [yuema137/paper-airplane-challenge raven-30.json](https://github.com/yuema137/paper-airplane-challenge/blob/main/docs/inputs/raven-30.json). Retained the nose-down tuck, secondary corner folds, and upward locking triangle; added optimized wing-root slope, hinge offset, anhedral (-9.96°), and launch angles. Uncut single A4 sheet.

## Parameters

| Parameter | Value |
|---|---|
| `wing_root_slope_deg` | `6.6874 deg` |
| `keel_hinge_offset_mm` | `16.394 mm` |
| `dihedral_deg` | `-9.963 deg` |
| `sheet` | `uncut A4 (210 × 297 mm)` |
| Retained sheet area | `623.70 cm²` (uncut full A4 sheet) |
| Mass | `4.9896 g` |
| Folded dimensions (L × W × H) | `169.65 × 56.51 × 80.66 mm` |
| Release speed | `40 m/s` |
| Velocity elevation | `41.491100°` |
| Nose-up pitch | `51.876900°` (roll `0°`, yaw `0°`, zero spin) |
| Release quaternion (`w, x, y, z`) | `[0.8992644478706694, 0.0, -0.43740536438852706, 0.0]` |
| Release height | `1.5 m` above flat ground, still air 25 °C, 101325 Pa |

## Exact folding & cutting sequence

Initial sheet lies flat in `z = 0`, `x ∈ [0, 297] mm` (nose edge at `x = 0`, tail at `x = 297 mm`), `y ∈ [−105, +105] mm` (`sheet/right`: `y ≥ 0`, `sheet/left`: `y ≤ 0`). All rotations follow the right-hand rule about the given unit axis and origin point.

1. **Fold (`center-precrease`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
2. **Fold (`center-unfold`):** rotate all layers of right half (`+y` original side) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
3. **Fold (`right-corner-1`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= 0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
4. **Fold (`left-corner-1`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= 0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
5. **Fold (`right-corner-2`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.3827, 0.9239, 0.0000] · p >= 0.000 mm`) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.92388, 0.38268, 0.00000]` (right-hand rule).
6. **Fold (`left-corner-2`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.3827, -0.9239, 0.0000] · p >= 0.000 mm`) by `-180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[0.92388, -0.38268, 0.00000]` (right-hand rule).
7. **Fold (`nose-down`):** rotate all current layers of both halves together on the `+` side of selection plane (`[-1.0000, 0.0000, 0.0000] · p >= -138.500 mm`) by `180.0000°` about hinge point `(138.500, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
8. **Fold (`right-new-corner`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.7071, 0.7071, 0.0000] · p >= -97.934 mm`) by `180.0000°` about hinge point `(138.500, 0.000, 0.000) mm`, unit axis `[0.70711, 0.70711, 0.00000]` (right-hand rule).
9. **Fold (`left-new-corner`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.7071, -0.7071, 0.0000] · p >= -97.934 mm`) by `-180.0000°` about hinge point `(138.500, 0.000, 0.000) mm`, unit axis `[0.70711, -0.70711, 0.00000]` (right-hand rule).
10. **Fold (`triangle-up`):** rotate all current layers of both halves together on the `+` side of selection plane (`[1.0000, 0.0000, 0.0000] · p >= 207.750 mm`) by `180.0000°` about hinge point `(207.750, 0.000, 0.000) mm`, unit axis `[0.00000, 1.00000, 0.00000]` (right-hand rule).
11. **Fold (`center-close`):** rotate all layers of right half (`+y` original side) by `180.0000°` about hinge point `(0.000, 0.000, 0.000) mm`, unit axis `[1.00000, 0.00000, 0.00000]` (right-hand rule).
12. **Orientation / reference frame (`stand-body`):** rotate whole folded sheet by `-90.0000°` about axis `[1.0000, 0.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, -30.00] mm`).
13. **Fold (`right-wing-open`):** rotate all current layers of right half (`+y` original side) on the `+` side of selection plane (`[-0.1165, 0.0000, 0.9932] · p >= 16.283 mm`) by `-99.9630°` about hinge point `(0.000, 0.000, 16.394) mm`, unit axis `[0.99320, 0.00000, 0.11645]` (right-hand rule).
14. **Fold (`left-wing-open`):** rotate all current layers of left half (`-y` original side) on the `+` side of selection plane (`[-0.1165, 0.0000, 0.9932] · p >= 16.283 mm`) by `99.9630°` about hinge point `(0.000, 0.000, 16.394) mm`, unit axis `[0.99320, 0.00000, 0.11645]` (right-hand rule).
15. **Orientation / reference frame (`level-root`):** rotate whole folded sheet by `6.6874°` about axis `[0.0000, 1.0000, 0.0000]` through `(0.00, 0.00, 0.00) mm` (translation `[0.00, 0.00, 0.00] mm`).

## Verification summary (v1.0 evaluator, kit SHA-256 `b1777a3a64bee1fb2524c79a3bcb10c7d940f6b770976596f3ddc492ab3cae8c`)

- **`design.json` SHA-256:** `eda9e93202607a98ec5c1a350b2a65fb24fda1fe834b6cb7b5f2697e94026ff9`
- **`kit/validate.py`:** exit `0`
- **`tools/shape_guard.py`:** `eligible` (exit `0`, `source_sha256` match: `True`, hull `258.14 cm²`, length `142.81 mm`, width `58.55 mm`, depth `13.70 mm`, w/l `0.40997`, alignment `0.91880`, flags `[]`)
- **`tools/surface_guard.py`:** `coverage-checked` (exit `0`, `source_sha256` match: `True`, all planes ok: `True`)
- **10-draw ranking (`tools/ranking.py evaluate`, seed `openphysics-paper-airplane/ranking-v1`):** status `ranked`, mean **`48.314515 m`**  
  Draws (m): `48.6111, 48.0002, 48.5080, 48.5078, 47.5900, 48.9319, 47.9636, 48.5202, 47.9132, 48.5990`
- **Advisory `model_validity` mean outside fraction:** `0.000000` (0.00 = fully inside thin-wing gliding range throughout flight)
- **5-draw practice (`kit/evaluate.py`, seed `openphysics-paper-airplane/preview-01`):** mean **`48.116176 m`**  
  Draws (m): `48.7341, 47.7645, 48.2019, 48.5098, 47.3705`

All distances are simulation scores from the rigid v1.0 model, not measured physical throws.
