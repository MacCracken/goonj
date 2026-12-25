# goonj — Roadmap

> **Forward plan only.** Shipped work leaves this file: release history is in
> [`../../CHANGELOG.md`](../../CHANGELOG.md), live state in [`state.md`](state.md),
> per-module parity in [`port-audit.md`](port-audit.md), and the reasons behind
> decisions in [`../adr/`](../adr/).
>
> This file is the sequencing: what ships next, in what order, and what each step
> waits on.

## 2.3.x — Number types

2.3.0 took SIMD as far as it goes without moving a result
([ADR-0008](../adr/0008-row-kernels-for-grid-solvers.md)), and 2.3.2 put the grid solvers
in f32, where they give Rust's bits ([ADR-0010](../adr/0010-f32-grids-match-rust.md)).
What is left is the ray paths.

- **f32 on the ray paths.** hisab 3.6.0, on goonj's pin, has an f32 vector (`HVec3f` and
  its `hvec3f_*` functions), which this item waited for. Its rays, planes, boxes and BVH are
  still f64, so the wall and tree tests would need f32 forms in hisab, or stay f64 behind a
  conversion. It moves the result of every ray, so it comes after ray cases in
  `scripts/rust-parity/`, which today checks only the grids against `rust-old` at tag 2.1.3.

## 2.x.x — Unscheduled

### The unprefixed logging names

`logging_init` and `logging_init_verbose` are aliases of the `goonj_` names since 2.4.0.
Dropping them needs a major version. pravash defines a `logging_init` of its own, so until
then a unit with both gets a duplicate warning
([issue](issues/2026-11-15-logging-init-collides-with-pravash.md)).

### New acoustics features

None scoped. Anything beyond the Rust surface waits for the sweeps above.

## Out of scope

- Re-architecting module boundaries. Refactor only when the code demands it
  (third-instance rule).
