# 0015 — Constructors that take an Allocator answer a refusal

**Status**: Accepted
**Date**: 2026-12-30

## Context

[ADR-0004](0004-allocation-refusal-ends-the-process.md) decided that a refused allocation ends the
process, as in Rust. For a tool that makes an impulse response that is right. For a game it means
that a room too large for memory, whose size comes from a level file, takes the game with it. And
what goonj builds is from the global heap, which gives nothing back: each room that somebody walks
into leaves its echo behind, 132 KB of delay lines for one of 10 × 8 × 3 m at 48 kHz.

kiran has no path that ends the program, so it built the parts of an `Fdn` by itself, field by
field. The stdlib has the form for this: `vec_with_capacity_a`, `alloc_via` and `free_via` take an
`Allocator` first and answer 0 when it refuses. cyrius 6.7.19's `alloc_push` does not help. It
changes where goonj's memory comes from, and a refusal there still ends the process.

## Decision

**What a game builds while it runs has a constructor with `_a` at the end of its name. It takes an
`Allocator` first, answers 0 when that refuses, and gives back whatever it had by then. For each
there is one that gives the finished thing back.**

| Builds | Gives back |
|---|---|
| `fdn_config_for_room_a(al, length, width, height, rt60, sample_rate)` | `fdn_config_free_a(al, config)` |
| `fdn_new_a(al, config)` | `fdn_free_a(al, fdn)` |
| `wall_new_a(al, vertices, material, normal)` | `wall_free_a(al, wall)`, with its corners and normal |
| `room_geometry_shoebox_a(al, length, width, height, material)` | `room_geometry_free_a(al, geom)` |

- **0 in, 0 out.** A config, a list of corners or a normal of 0 is what an earlier refusal left, and
  gives 0. So calls can be chained and the last answer looked at. The `_free_a` calls take 0 as well.
- **The 0 has one meaning here**, which is what ADR-0004 asks of a 0: these have no other way to
  fail.
- **The constructors without `_a` keep ADR-0004**, their results and their memory.
- **Zeros are always written.** An allocator that takes memory back hands it out used
  ([ADR-0013](0013-known-lengths-and-zeroed-memory.md)). So a line of `fdn_new_a` is memory from the
  start, where one of `fdn_new` is address space until it is used
  ([ADR-0003](0003-f64-to-saturates-keep-bounding-in-f64.md)).
- **What works on these keeps no memory**: `fdn_process_sample`, `fdn_reset`, `is_occluded`,
  `wall_area`, `room_geometry_surface_area`, `room_geometry_total_absorption`, and
  `room_geometry_volume` up to 128 walls. With them a game has a room's echo, its time and what stands
  between two places without a step that can end it.

## Consequences

- **Positive** — A level can ask for more than there is, and the game goes on without that echo.
- **Positive** — A room's echo can be given back when nobody is in it any more.
- **Positive** — `tests/refusal.tcyr` refuses every request of each constructor, alone and with all
  that follow, and counts what is out.
- **Negative** — Two ways to build the same thing. The lengths, gains and corners are worked out in
  one place for the FDN; the shoebox's corners are written down twice, and a test holds them together.
- **Negative** — A capped line, 115.2 million samples, is 921 MB that `fdn_new_a` writes. An
  allocator with a limit refuses it.
- **Neutral** — Materials are made once and kept, so they have no such constructor.
  `acoustic_material_new` answers 0 for a bad coefficient, and a refusal would be a second meaning.
- **Neutral** — The rest still ends the process: impulse responses, the grid solvers, the BVH (which
  hisab builds) and with it `accelerated_room_new` and the occlusion engine, and the small answers of
  portals and directivities.

## Alternatives considered

- **A mode in which `goonj_alloc` answers 0** — rejected. Some 140 places store to what they get
  without looking, which is why ADR-0004 ends the process there.
- **An allocator argument for every function** — rejected. It doubles the surface for functions that
  run in tools and at loading time, and none of them has been asked for.
- **Leaving it to the caller to put the parts together**, as kiran did — rejected. It ties a consumer
  to the fields of `Fdn`, and one of them was added in 2.1.3.
