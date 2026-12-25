# 0012 — Dry air absorbs sound

**Status**: Accepted
**Date**: 2026-12-24

## Context

`atmospheric_absorption` answered 0 for a relative humidity of 0, as Rust 2.1.3 did, which had a
test for it. ISO 9613-1's formula has another value there. The classical and rotational part does
not depend on water vapour, and the relaxation frequencies of oxygen and nitrogen go to 24 p and
9 p √(T₀/T), not to 0. Nothing in it divides by the humidity.

At 20 °C and 1 atm that is 1.530 dB/km at 1 kHz and 11.599 dB/km at 8 kHz. The function gave
1.5299 dB/km at 0.000001 % and 0 at 0 %. Its comment gives 10 to 100 % as the valid range, but
`air_absorption_from_weather` holds what it is given to 0 to 100, so a sensor reading of 0 or
below switched absorption off in all eight bands.

## Decision

**A humidity of 0 is a valid input and takes the formula. Only one below 0 answers 0.**

In `air_absorption_from_weather` a reading below 0 is held to 0, so it gives the dry-air row too.
This departs from Rust 2.1.3.

## Consequences

- **Positive** — The result has no jump at 0. The bridge gives 1.207, 1.327, 1.369, 1.408, 1.530,
  2.010, 3.928 and 11.599 dB/km from 63 Hz to 8 kHz for 0 and for −5 %, at 20 °C. An evaluation of
  the formula apart from this code gives the same.
- **Positive** — No other input moves. In 1,900 calls of the function and 1,900 of the bridge, the
  values that changed were all 0 before, at a humidity of 0 or below.
- **Negative** — A caller that passed 0 to mean "no absorption" now gets some. It should leave the
  term out. No sibling repository calls either function (2026-12-24).
- **Neutral** — The text of ISO 9613-1 was not consulted, and 0 % is outside the range it covers.
  This is the formula's own limit.

## Alternatives considered

- **Keeping 0 and saying so in the comment** — rejected. The caller it would mislead is the one
  behind the bridge, who sees a clamp to 0 to 100 and no hint that 0 means something else.
- **Answering the formula below 0 as well** — rejected. Such a humidity does not exist, and the
  formula can divide by zero there.
