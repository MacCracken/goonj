# `atmospheric_absorption` answers 0 for a relative humidity of 0, where its own formula gives 1.53 dB/km at 1 kHz

**Status:** ✅ **FIXED in 2.4.0** (2026-12-24). See [Resolution](#resolution).
**Filed:** 2026-12-24, from badal's bridge study (`badal_atmosphere_to_absorption_db_km` beside goonj's).
**Placement:** `src/propagation.cyr:80`, `atmospheric_absorption`; reached through `src/bridge.cyr:67-79`,
`air_absorption_from_weather`.
**Severity:** **Low**. 0 % is below the 10 to 100 % that the function's comment states as valid, and outdoor air is never
that dry. But the bridge makes a 0 of every reading below 0, and then no band absorbs anything.
**Affects:** goonj 2.3.2, and Rust 2.1.3, which has the same guard.

## Summary

At 20 °C and 1 atm, in dB/km (the function's dB/m × 1000):

| Relative humidity | 1 kHz | 8 kHz |
|---|---|---|
| 1 % | 6.6717 | 16.8320 |
| 0.01 % | 1.5562 | 11.6258 |
| 0.000001 % | 1.5299 | 11.5994 |
| 0 % | **0.0000** | **0.0000** |

Dry air still absorbs sound: the classical and rotational part does not depend on the water vapour, and the relaxation
frequencies of oxygen and nitrogen go to 24 p and 9 p √(T₀/T), not to 0. Nothing in the formula divides by the
humidity, so its value at 0 is the limit the table runs towards. badal's own evaluation of ISO 9613-1's formula gives
1.529858 and 11.599402 dB/km there.

Through the bridge, all eight bands at 20 °C (63 Hz to 8 kHz, dB/km):

```
air_absorption_from_weather( 0.001, 20)   1.209 1.330 1.371 1.410 1.532 2.012 3.931 11.602
air_absorption_from_weather( 0, 20)       0.000 0.000 0.000 0.000 0.000 0.000 0.000  0.000
air_absorption_from_weather(-5, 20)       0.000 0.000 0.000 0.000 0.000 0.000 0.000  0.000
```

The bridge holds the humidity to [0, 100], so it takes 0 for a valid value, and its comment states no narrower range.

## Is it deliberate?

The guard is Rust's, and Rust has a test for it (`atmospheric_absorption_zero_humidity`, "zero humidity should return
0"). `tests/propagation.tcyr:75` lists it as a guard beside the negative frequency. No comment on either function, and
no ADR, says that 0 % means no absorption, or why. A guard makes sense for a humidity below 0, which does not exist.

## Suggested fix

Refuse only what is below 0:

```cyrius
    if (f64_lt(humidity_percent, 0) == 1) { return 0; }
```

Tried on a copy of the 2.3.2 bundle: 0 % then gives 1.5299 and 11.5994 dB/km, the bridge gives the full row
`1.207 1.327 1.369 1.408 1.530 2.010 3.928 11.599` for 0 and for -5, and the other rows of the table do not move. A NaN
takes the path it takes today.

- `tests/propagation.tcyr` (44) and `tests/bridge.tcyr` (29) pass unchanged. The first one's assertion at line 76 passes
  because it truncates dB/m to an integer, so it holds for any absorption below 1 dB/m; with the fix it should become a
  value.
- It departs from Rust 2.1.3, so by this repository's rule it needs an ADR.
- If parity is to stay instead, one sentence on both functions would do: that 0 % answers 0, and that a caller with dry
  air passes a small positive humidity.

## Measure / close

`atmospheric_absorption(1000, 0, 20, 1)` is 1.5299e-3 dB/m and agrees with the value at 0.000001 %, with a test for it;
or both comments say that 0 % answers 0.

Measured on x86_64 Linux with cyrius 6.7.24, on the 2.3.2 bundle outside this repository. aarch64 and PE were not run.
The text of ISO 9613-1 was not opened for this issue; what is shown is that goonj's own formula has another value at 0.

## Resolution

Fixed in 2.4.0 with the guard suggested above: only a humidity below 0 answers 0. The decision is in
[ADR-0012](../../../adr/0012-dry-air-absorbs.md), and the comments on both functions say what 0 % gives.

`atmospheric_absorption(1000, 0, 20, 1)` is 1.529858e-3 dB/m, within 3e-9 of the value at 0.000001 %. The bridge gives
`1.207 1.327 1.369 1.408 1.530 2.010 3.928 11.599` dB/km for 0 and for -5. `tests/propagation.tcyr` and
`tests/bridge.tcyr` hold both, against values computed apart from goonj, and fail against 2.3.2. The old assertion at
line 76, which truncated to an integer, is gone.
