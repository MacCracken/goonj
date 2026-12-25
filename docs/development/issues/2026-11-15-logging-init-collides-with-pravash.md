# `logging_init` collides with pravash's: in a program with both, one library's logging setup silently replaces the other's

**Status:** 🟡 **OPEN**: API name collision. 2.4.0 adds names of goonj's own; the old ones stay until a major release.
**Filed:** 2026-11-15, from soorat's Cyrius-port probe P11 (`soorat/scripts/probes/bundle/p11_full/`,
`bundle/run.sh p11`; `soorat/docs/development/port-parity.md` §1.4; ledger row L20). The same request is
filed in pravash as `pravash/docs/development/issues/2026-11-15-logging-init-collides-with-goonj.md`.
**Placement:** `src/logging.cyr`, `logging_init` (line 49), and by the same pattern `logging_init_verbose`
(line 62).
**Severity:** **Low to medium.** A warning, not an error, but the losing library's init does the other's work.
**Affects:** goonj 2.3.2 together with pravash 2.0.1 (soorat's `acoustics` + `fluids`).

## Summary

`warning: lib/goonj.cyr:2030:1: duplicate fn 'logging_init' (last definition wins; first defined in lib/pravash.cyr)`

The two functions do different things:
- goonj's sends sakshi output to **stderr** at the level from `GOONJ_LOG` (WARN by default);
- pravash's sends it to **stdout** at the level from `PRAVASH_LOG` (`info` by default), and guards against a
  second init.

The last definition serves both, so one library's environment variable and output stream are ignored without
a diagnostic.

## Suggested fix

Give goonj's init goonj's name: `goonj_logging_init` and `goonj_logging_init_verbose`. A generic
`logging_init` belongs to no single library in a flat namespace. pravash is asked for the same, so that
neither keeps the bare name. If goonj's surface promises `logging_init`, that's a breaking rename; goonj's
call how to version it.

## Measure / close

`sh run.sh p11` in `soorat/scripts/probes/bundle/` reports no `duplicate fn 'logging_init'`.

## Progress

**2026-12-24, 2.4.0 on cyrius 6.7.24.** `goonj_logging_init` and `goonj_logging_init_verbose` exist, and do not go
through the old names. A program with both libraries can now set up goonj's logging and know that it is goonj's:
`tests/namespace.tcyr` defines a second `logging_init` after the bundle and checks it. `logging_try_init` reaches
goonj's own as well. No language release changes this: a flat namespace still has room for one `logging_init`.

The old names stay as aliases, because removing a public function needs a major version. So the compiler still warns,
and a call of the bare name still reaches whichever library was included last. pravash 2.0.1 defines `logging_init` and
has no `logging_init_verbose`, so the first is the only name the two share (`scripts/check-namespace.sh` against
pravash's bundle, 2026-12-24).

**What it waits for:** goonj 3.0.0, which can drop both aliases, or a pravash release that gives up the bare name. Either
one ends the warning.
