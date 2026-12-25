# `trace_ray_atmospheric` never brings a ray back down: past its turning point, or launched level, it runs on horizontally

**Status:** ✅ **FIXED in 2.4.0** (2026-12-24). See [Resolution](#resolution).
**Filed:** 2026-12-24, from badal's bridge study (temperature and wind profiles for goonj).
**Placement:** `src/propagation.cyr:286-294`, `_refract_into`, which `refract_ray_step` (line 311) and
`trace_ray_atmospheric` (line 333) share.
**Severity:** **Medium**. Where sound bends down (an inversion, or downwind) the traced path is wrong in kind, not in
the last digits. No caller was found in the sibling repositories, so nothing is known to be broken today.
**Affects:** goonj 2.3.2, and Rust 2.1.3, which has the same two branches. The comment in the branch says "ray turns
horizontal"; no comment, ADR or document says that it then stays so.

## Summary

A ray that rises through air in which sound gets faster with height turns over and comes back to the ground. goonj's
ray reaches the right height, is laid horizontal there, and stays at that height to the end of the trace. A ray
launched horizontally is never bent at all, in either direction.

```cyrius
include "lib/hisab.cyr"
include "lib/sakshi.cyr"
include "dist/goonj.cyr"
alloc_init();
var a: f64 = 5.0 * 3.141592653589793 / 180.0;
var w = wind_profile_new(hvec3_unit_x(), 0.0, 0.0);
var t = temperature_profile_new(20.0, 0.1);           # 0.1 °C warmer each metre: an inversion
var p = trace_ray_atmospheric(hvec3_new(0.0, 1.0, 0.0), hvec3_new(f64_cos(a), f64_sin(a), 0.0), w, t, 3000.0, 1.0);
var last = vec_get(p, vec_len(p) - 1);
fmt_float(HVec3_x(last), 2); print(" ", 1); fmt_float(HVec3_y(last), 2); println("");
```

It prints `2999.37 22.65`. The ray should be on the ground at x = 1003.07.

## Expected against actual

What to expect follows from Snell's law, which the function applies. goonj's speed of sound is linear in the
temperature, so with a linear profile and no wind c grows linearly with height, at g = 0.606 × 0.1 = 0.0606 (m/s)/m
here. cos θ / c is constant along the ray, θ being its angle to the horizontal. The ray is then an arc of a circle: it
turns where c = c₀ / cos θ₀, and is back at its first height at x = 2 c₀ tan θ₀ / g.

Rays of 3000 m from a source at 1 m, in steps of 1 m:

| Launch | Gradient | Turns at (exact, goonj) | Back at 1 m, exact | goonj |
|---|---|---|---|---|
| 1° up | +0.1 °C/m | 1.8634, 1.8634 m | x = 197.87 m | never; ends at 1.86 m |
| 5° up | +0.1 °C/m | 22.6508, 22.6509 m | 991.77 m | never; ends at 22.65 m |
| 10° up | +0.2 °C/m | 44.7267, 44.7268 m | 999.60 m | never; ends at 44.73 m |

- A step of 0.1 m does not help: the 5° ray ends at 22.6508 m.
- Downwind it is the same: 5° up in air of one temperature, with 5 m/s and 0.1 (m/s)/m of wind behind it, ends at
  14.34 m.
- **Level rays.** From 10 m, over 1000 m of path: at +0.1 °C/m the ray should reach the ground at x = 336.81 m, and at
  -0.1 °C/m it should end at 98.16 m. goonj ends at 10.0000 m in both.
- **Rays that go down in cooling air** should turn up in the same way. 1° down from 10 m at -0.1 °C/m should turn at
  9.1383 m and be back at 10 m at x = 197.49. At steps of 0.5 and 0.1 m goonj's ray stays at 9.1383 m to the end; at a
  step of 1 m it gets away through a rounding, as below, and is back at 10 m at 200.68. From 50 m, of 18 runs (1, 2 and
  3° down; -0.05, -0.1 and -0.2 °C/m; steps of 1 and 0.5 m; 1500 m of path) 13 stayed at the turning height and 5 got
  away.

## Cause

```cyrius
    if (f64_ge(new_sin, F64_ONE) == 1) {
        # Total internal reflection — ray turns horizontal.
        return _v3_scale(out_dir, &horizontal, f64_div(F64_ONE, h_len));
    }
    ...
    var vert_sign = F64_ONE;
    if (f64_ge(HVec3_y(direction), 0) == 0) { vert_sign = f64_neg(F64_ONE); }
```

1. At the turning point the direction becomes (x, 0, z), and the sign of its vertical part, which has to change there,
   is lost.
2. From then on the step goes to the same height, so `c_new = c_current` and `new_sin` is 1 again. The comparison of two
   speeds one step apart cannot see a gradient for a ray that does not climb.
3. Where the division and the product round `new_sin` to just under 1, `new_cos` is about 1.5e-8 and `y >= 0` makes it
   point up. In cooling air that is the right way, and the ray gets away, sooner or later or not at all, as the
   rounding falls. In an inversion it is the wrong way, and the next step lays it flat again.

`tests/propagation.tcyr` does not see it: its level ray flies in air without a gradient, and the test of an extreme
speed ratio asks only that the direction is longer than 0.5.

## Suggested fix

Snell's law fixes the cosine of the angle and leaves the sign open. What decides the sign is the curvature of the ray:
for a nearly level ray, the vertical part of the direction changes by -(dc/dh)/c for each metre. So use that in this one
branch, with the gradient taken over one step's height. The step length cancels:

```cyrius
    if (f64_ge(new_sin, F64_ONE) == 1) {
        # Level, or turning within this step: Snell's law leaves the sign open, and the curvature decides it.
        var above = fncall2(speed_fn, ctx, f64_add(new_height, step_size));
        var ny = f64_sub(HVec3_y(direction), f64_div(f64_sub(above, c_new), c_new));
        if (f64_eq(ny, ny) == 0) { ny = 0; }    # an infinite speed: horizontal, as today
        ny = f64_clamp(ny, f64_neg(F64_ONE), F64_ONE);
        var level = f64_div(f64_sqrt(f64_sub(F64_ONE, f64_mul(ny, ny))), h_len);
        return _v3_set(out_dir, f64_mul(HVec3_x(direction), level), ny, f64_mul(HVec3_z(direction), level));
    }
```

Tried on a copy of the 2.3.2 bundle:

| Ray | Exact | 2.3.2 | With the change |
|---|---|---|---|
| 5° up, +0.1 °C/m, step 1 m: back at 1 m | 991.77 | never | 992.57 |
| the same, step 0.1 m | 991.77 | never | 991.86 |
| the same, on the ground (step 1 m; 0.1 m) | 1003.07 | never | 1003.88; 1003.16 |
| 10° up, +0.2 °C/m: back at 1 m | 999.60 | never | 1000.05 |
| level from 10 m, +0.1 °C/m: on the ground | 336.81 | never | 339.71 |
| level from 10 m, -0.1 °C/m: height after 1000 m | 98.16 | 10.00 | 97.55 |
| 1° down from 10 m, -0.1 °C/m, step 0.5 m: back at 10 m | 197.49 | never | 197.79 |

- A ray that never enters the branch keeps its bits, since nothing else changes. A level ray in air without a gradient
  stays level.
- `tests/propagation.tcyr` (44) and `tests/hardening.tcyr` (170) pass with it.
- The callback is asked once more, only in this branch, for a height one step above the new one. Where it gives an
  infinite speed, ny is a NaN without the guard line, and the direction with it; today the direction stays finite there.
- Turning the ray over by changing the sign of y would be shorter, but it leaves level rays as they are.
- It departs from Rust 2.1.3, so by this repository's rule it needs an ADR.

## Measure / close

- The 5° ray above ends on the ground within 1 m of x = 1003.07 at a step of 1 m, and nearer at 0.1 m.
- A level ray from 10 m goes down at +0.1 °C/m, up at -0.1 °C/m and straight on at 0.
- A test holds each of these.

Measured on x86_64 Linux with cyrius 6.7.24, on the 2.3.2 bundle outside this repository. aarch64 and PE were not run.
Speeds that are not linear in height, and the accuracy of the trace with wind, were not checked against an exact path.

## Resolution

Fixed in 2.4.0 as suggested above, with two changes. The decision and what it costs are in
[ADR-0011](../../../adr/0011-a-turning-ray-follows-the-curvature.md).

- The branch opens at 1 − 2⁻⁵¹ and not at 1. With it at 1, a level ray took the branch or missed it by the rounding of
  1/c · c: at 4 of 40 temperatures a ray without a gradient still climbed 15 µm in 1000 m, and at 3 of 40 one in the
  standard atmosphere missed its arc by more than a tenth.
- The gradient comes from both sides of the new height and not only from above it, and where the speed jumps in the step
  by more than that gradient the ray is reflected. The fix as suggested is right in a linear profile. With a speed
  function that jumps, as in layered air, it let a ray through a layer it cannot enter: 10° up from 1 m, with 343 m/s
  up to 50 m and 400 m/s above, it was at 105 m after 600 m of path. The exact path lands at x = 561.46 m, and 2.4.0's
  at 562.09 m at a step of 1 m.

Each close criterion, on the 2.4.0 bundle with cyrius 6.7.24 and hisab 3.6.0:

- The 5° ray lands at x = 1003.88 m at a step of 1 m, 1003.16 m at 0.1 m and 1003.07 m at 0.01 m. Exact is 1003.07.
- A level ray from 10 m lands at x = 339.71 m at +0.1 °C/m (337.21 at a step of 0.1 m; exact 336.81). At −0.1 °C/m it
  is at 97.55 m after 1000 m of path (exact 98.16). Without a gradient it ends at 10 m, to the bit.
- `tests/propagation.tcyr` holds each of these in the group "a level or turning ray follows the gradient". It fails
  against 2.3.2. Two more groups hold the layers and a logarithmic profile.

The suite also passes on aarch64 under qemu. PE was not run. Wind is still not checked against an exact path.
