# 0013 — Vecs of known length are allocated once, and zeros are made, not assumed

**Status**: Accepted
**Date**: 2026-12-24

## Context

[ADR-0007](0007-stack-buffers-over-an-arena.md) left one kind of garbage: output vecs filled by
`vec_push` from empty, which leave the buffers they outgrew. It needed a stdlib API. cyrius 6.7.21
has it: `vec_with_capacity` and `vec_from_buf`.

The other half came from cyrius 6.7.19. `alloc_push(al)` sends every `alloc()` in the process to
an allocator the caller chose, until `alloc_pop()`. goonj took it for granted that `alloc` gives
zeroed bytes. The global heap does. An arena that was reset gives back whatever the last step left
there, and the obvious use of a scope is one arena, reset for each step. With an allocator that
fills each block with 0xA5, 2.3.2 gave wrong results from the FDN, `solve_fdtd_2d` and
`solve_dwm_3d`, without any error.

## Decision

**A vec whose length is known is allocated at that length, and memory that has to be zero goes
through `_goonj_zalloc`.** The helpers are in `src/error.cyr`:

- `_goonj_zalloc(size)` clears the block only if a scope served it (`alloc_scope_used()` moved).
  On the global heap it writes nothing, so a long FDN line still costs address space and not
  memory ([ADR-0003](0003-f64-to-saturates-keep-bounding-in-f64.md)).
- `_vec_sized(n)` is an empty vec with room for exactly n. `_vec_zeros(n)` is n zeros, on
  untouched pages like Rust's `vec![0.0; n]`. Both end the process if the memory is refused
  ([ADR-0004](0004-allocation-refusal-ends-the-process.md)).
- A vec whose length depends on the run keeps growing from empty: bounces, contributions, image
  sources, modes, the points of an atmospheric ray.

Public signatures and results do not change. A returned vec can still be pushed to.

## Consequences

- **Positive** — Results keep little more than their own elements. Bytes left behind at 48 kHz for
  1 s, with 2.3.2 at both pins, since 6.7.19 also lets a vec grow in place when it is the last
  block on the heap:

  | Call | Payload | 2.3.2 on 6.7.18 | 2.3.2 on 6.7.24 | 2.4.0 |
  |---|---:|---:|---:|---:|
  | `generate_ir`, no reflections | 3,072,000 | 8,392,456 | 4,200,200 | 3,076,752 |
  | `new_bformat_ir` | 1,536,000 | 4,193,928 | 2,097,288 | 1,536,136 |
  | `generate_binaural_ir`, no reflections | 768,256 | 2,098,576 | 2,098,576 | 769,936 |
  | `octave_band_filter` | 384,000 | 1,048,472 | 524,312 | 384,024 |

  Two vecs filled side by side never grow in place, which is why the binaural pair gained nothing
  from the toolchain.
- **Positive** — goonj can run inside a caller's scope. `tests/allocation.tcyr` runs 12 groups of
  functions in one that fills every block with 0xA5, and compares the bits with an ordinary run.
- **Positive** — A refused output vec ends the process with a message. In 2.3.2
  `fibonacci_sphere` and `new_bformat_ir` faulted instead.
- **Negative** — A consumer needs cyrius ≥ 6.7.21, for `vec_with_capacity`. Below it the build
  stops with an undefined function.
- **Negative** — Inside a scope the grids and FDN lines are cleared, which touches all of them. A
  capped FDN line does not belong in an arena.

## Alternatives considered

- **Clearing always** — rejected. It would touch every page of an idle FDN, 4.6 GiB at the cap,
  which is what `fdn_new` avoids.
- **Closing the caller's scope at each public entry** — rejected. It would take the caller's
  choice away, and put results on a heap the caller meant to keep out of.
- **Growing with `vec_reserve_a`** — not needed. Every length here is known before the vec is.
