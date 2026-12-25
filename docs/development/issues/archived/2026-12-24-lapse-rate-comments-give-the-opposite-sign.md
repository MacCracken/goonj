# `TemperatureProfile`'s comments give `lapse_rate` the opposite sign to the one `speed_at_height` uses

**Status:** ✅ **FIXED in 2.4.0** (2026-12-24). See [Resolution](#resolution).
**Filed:** 2026-12-24, from badal's bridge study (a temperature profile for goonj).
**Placement:** `src/propagation.cyr:203-204` (`TemperatureProfile`) and `:218` (`temperature_profile_new`), and so
`dist/goonj.cyr:1109-1110` and `:1124`.
**Severity:** **Low**. Nothing computes wrongly, but a caller who does what the comment says gets the atmosphere upside
down, and sound bent the wrong way, without a sign of it.
**Affects:** goonj 2.3.2. The comment is Rust 2.1.3's, where the tests contradict it too.

## Summary

Both comments say that a negative `lapse_rate` is an inversion:

```cyrius
# Temperature profile: ground temperature in °C, lapse rate in °C/m
# (negative = inversion).
...
# Ground temperature in °C plus lapse rate in °C/m (negative = inversion).
```

`speed_at_height` (`:239-243`) adds `lapse_rate × height` to the ground temperature. A negative value is therefore air
that cools with height, the ordinary case, and an inversion is positive.

```cyrius
speed_at_height(temperature_profile_new(20.0, -0.1), 100.0)    # 337.36 m/s
speed_at_height(temperature_profile_new(20.0, 0.1), 100.0)     # 349.48 m/s
```

An inversion of 0.1 °C/m has 30 °C at 100 m and so 331.3 + 0.606 × 30 = 349.48 m/s. By the comment, a caller asks for
it with -0.1 and gets the air at 10 °C.

The rest of goonj has the sign as the code does: `tests/propagation.tcyr:17` calls -0.0065 the standard atmosphere's
lapse rate, `:138-143` uses a positive value for the inversion, and `sound_speed_gradient` in `src/bridge.cyr` and its
tests do the same.

The likely source of the mix-up is the name. Meteorology counts a lapse rate as the *decrease* with height: the US
National Weather Service defines the environmental lapse rate as "The rate of decrease of air temperature with height,
usually measured with a radiosonde" (<https://forecast.weather.gov/glossary.php?word=environmental+lapse+rate>). In that
sense a negative one is an inversion, but it is not the sense of this field. badal's `BADAL_LAPSE_RATE` is +0.0065 K/m
in the meteorological sense, and handed over as it is, it makes the standard atmosphere warm with height.

## Suggested fix

The comments only. Changing the sign in `speed_at_height` would break Rust's behaviour, the tests and every caller who
went by them.

```cyrius
# Temperature profile: ground temperature in °C, and the change of temperature with height in °C/m. Negative is air that
# cools with height (-0.0065 in the standard atmosphere), positive an inversion. This is the opposite sign to
# meteorology's lapse rate, which counts the decrease.
```

And the same in one line at `temperature_profile_new`. The field's name can stay; a rename would be a breaking change
for a comment's worth of gain.

## Measure / close

No comment in `src/propagation.cyr` calls a negative value an inversion, and `dist/goonj.cyr` is regenerated.

Measured on x86_64 Linux with cyrius 6.7.24, on the 2.3.2 bundle outside this repository. The two values do not depend
on the target beyond their last bits; aarch64 and PE were not run.

## Resolution

Fixed in 2.4.0, in the comments only. The one on `TemperatureProfile` says that a negative value cools with height, that
a positive one is an inversion, and that meteorology counts the other way. The one on `temperature_profile_new` says
"positive = inversion". `dist/goonj.cyr` is regenerated, and no result depends on it.
