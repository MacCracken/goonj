# 0011 — A level or turning ray follows the curvature

**Status**: Accepted
**Date**: 2026-12-24

## Context

`refract_ray_step` and `trace_ray_atmospheric` apply Snell's law: cos θ / c is constant along
the ray, θ being its angle to the horizontal. That gives the size of the vertical part of the
direction and not its sign. The port took the sign from the direction before the step, as Rust
2.1.3 did, and where the ray turns within the step (`sin ≥ 1`) it laid the direction flat.

Flat, a ray steps to the same height, meets the same speed of sound, and stays flat. So a ray
that should have come back to the ground ran on at its turning height, and a ray launched level
stayed level. It left only where the division and the product rounded just below 1: there the sign
rule sent the ray up at 1.5e-8, whichever way the air bends it.

With a linear temperature profile and no wind the path is an arc of a circle, so the right
answer is known. A ray 5° up from 1 m, at +0.1 °C/m, turns at 22.65 m and lands at x = 1003.07 m.
2.3.2 ended at x = 2999.37 m, still 22.65 m up.

The speed function of `refract_ray_step` is the caller's, and it need not be smooth. In a layered
profile the speed jumps from one height to the next. A ray that Snell's law does not let into a
faster layer is reflected there, as steeply as it came. 2.3.2 laid it flat just inside that layer.

## Decision

**Where the sine cannot tell the direction, the curvature of the ray does.** For a nearly level
ray the vertical part of the direction changes by −(dc/dh)/c for each metre. In that branch only,
`_refract_into` asks the speed function twice more, one step above and one step below the new
height, and turns the direction by the gradient that both sides agree on.

- The branch opens at 1 − 2⁻⁵¹ and not at 1. Above that the sine cannot tell a level ray from one
  3e-8 off level, and what is left in it is rounding.
- The two sides agree on the smaller of their gradients, and on none if the signs differ. In a
  linear profile they are the same. Next to a layer one side sees the jump and the other does
  not, so the jump bends nothing: a level ray under a faster layer stays level.
- An estimate that isn't finite has no say. Where neither is, the ray goes on as it was.
- **A layer the ray cannot enter reflects it.** Along the ray the agreed gradient raises the speed
  by a known amount. If the speed rose by more than twice that in the step, it jumped. The
  vertical part of the direction changes its sign, and the ray moves on by the step's x and z at
  the height it had. It has to stay out of the layer: the next step takes cos θ / c from where the
  ray is, and with the layer's speed it would come out at another angle.
- Every other step is unchanged, to the bit.

This departs from Rust 2.1.3, which has the same fault.

## Consequences

- **Positive** — Rays come down. Measured against the exact arc:

  | Ray | Exact | 2.3.2 | 2.4.0 |
  |---|---|---|---|
  | 5° up from 1 m, +0.1 °C/m, step 1 m: lands at | 1003.07 m | never | 1003.88 m |
  | the same, step 0.1 m | 1003.07 m | never | 1003.16 m |
  | the same, step 0.01 m | 1003.07 m | never | 1003.07 m |
  | 10° up from 1 m, +0.2 °C/m, step 1 m: lands at | 1005.24 m | never | 1005.69 m |
  | level from 10 m, +0.1 °C/m, step 0.1 m: lands at | 336.81 m | never | 337.21 m |
  | level from 10 m, −0.1 °C/m, step 1 m: height after 1000 m | 98.16 m | 10.00 m | 97.55 m |
  | 10° up from 1 m, 343 m/s, and 400 m/s above 50 m, step 1 m: lands at | 561.46 m | never | 562.09 m |
  | the same, step 0.1 m | 561.46 m | never | 561.40 m |

- **Positive** — In layers cos θ / c stays the same along the ray, as Snell's law has it. Of 20,000
  random rays through random stacks of 2 to 17 layers, each thicker than two steps, none lost it
  by more than 2e-15 in 300 steps. In 2.3.2 4,221 did.
- **Positive** — Speeds that are not linear in height come out right too, against the ray equations
  integrated apart from this code. At 340 + 2 ln(1 + 10h) m/s a ray 5° up from 1 m lands at
  60.72 m; it lands at 60.92 m with a step of 0.1 m and at 60.74 m with 0.01 m.
- **Positive** — A ray going down in cooling air turns up. Of 18 such rays from 50 m (1, 2 and 3°
  down; −0.05, −0.1 and −0.2 °C/m; steps of 1 and 0.5 m), 2.3.2 brought 5 back above 50 m and
  2.4.0 all 18.
- **Positive** — Level rays no longer depend on the rounding of 1/c · c. Without a gradient they
  stay level to the bit. At 4 of 40 temperatures 2.3.2 let them climb 15 µm in 1000 m.
- **Negative** — A caller that relied on a ray staying at its turning height gets another path.
  No sibling repository calls either function (2026-12-24).
- **Negative** — The speed function is asked four times and not twice in a step that turns, and
  for two heights the ray does not visit. The lower one can be below the ground.
- **Neutral** — The accuracy is that of the step: the error falls from 0.81 m to 0.09 m when the
  step goes from 1 m to 0.1 m. A reflected ray turns up to one step away from the layer, and
  layers thinner than two steps can look like a gradient. Wind was not compared with an exact path.
- **Neutral** — There is one case where a ray misses its bend for good and the error grows with the
  square of the path: a level ray so near a height where the speed is greatest that the air one
  step beyond that height is slower than at the ray. The gradients above and below then differ in
  sign, so neither counts, and it stays level however far it goes. At 343 + 0.06 h m/s up to 60 m,
  falling at the same rate above, a level ray from 59.6 m is still at 59.60 m after 400 m with a
  step of 1 m. With 0.1 m it is at 45.78 m, and the exact path is at 45.76 m. Only a caller's own
  speed function can have such a height. 2.3.2 kept this ray level at steps of 1, 0.1 and 0.01 m.

## Alternatives considered

- **Changing the sign of y at the turning point** — rejected. It is shorter, but it leaves a level
  ray level for ever.
- **Following the curvature in every step** — rejected. It would replace Snell's law, which is
  exact between two heights, by a first-order step, and move the result of every ray.
- **The gradient one step above alone** — rejected. It is one call less, and right in a linear
  profile. In a layered one it sent the ray through a layer it cannot enter, and turned a level
  ray down that only passed under one.
- **Looking for the height of the jump** — rejected. It means halving the step until the jump is
  found, a call each time, to be rid of an error no larger than the step's own.
- **Keeping Rust's answer and documenting it** — rejected. The path is wrong in kind, not in its
  last digits, wherever sound bends down.
