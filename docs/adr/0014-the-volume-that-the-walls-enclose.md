# 0014 — A room's volume is what its walls enclose

**Status**: Accepted
**Date**: 2026-12-30

## Context

goonj knew one volume, `room_geometry_volume_shoebox`: that of the axis-aligned box around all
corners. Rust 2.1.3 has the same, with the comment "only accurate for rectangular (shoebox)
rooms". But goonj gives every room to it. Sabine's and Eyring's formulas take the volume that the
walls enclose, so a room that isn't a box echoed too long by the ratio of the two. An attic of
10 × 8 m, 3 m high at its ridge, encloses 120 m³ in a box of 240 m³: in concrete `generate_ir` gave
it 9.471 s where Sabine gives 4.735 s.

Five functions work the volume out inside: `generate_ir`, `generate_dhvani_ir`,
`coupled_room_decay`, `suggest_absorption_placement` and, for its collection radius,
`generate_diffuse_rain`. No caller can hand them another one.

The bar is Rust's behaviour, and a departure from it needs an ADR
([ADR-0006](0006-retire-rust-old-keep-its-bar.md)). kiran has had the enclosed volume since its
phase 7.2 and asked for it here.

## Decision

**`room_geometry_volume` answers with the volume of any closed room, and the five functions use it.
It departs from Rust 2.1.3 for closed rooms that aren't boxes, and for no others.**

- **The volume** is the divergence theorem's sum over triangles, a · (b × c) / 6, taken from a
  corner of the room, so that one far from the origin loses no digits.
- **Each wall is turned by its neighbours.** Two walls that meet in an edge pass it in opposite
  directions when both are listed the same way round, so a walk over the edges turns them all,
  whichever way round they came. A wall's `normal` isn't asked.
- **The same walk tells whether the room is closed**, which `room_geometry_is_closed` answers by
  itself: each stretch of each edge belongs to exactly two walls, no wall has to go both ways
  round, and all walls hang together. One long edge may meet several short ones, as where a door
  stands in a wall.
- **Corners count as one within 1e-6 of the room's longest side and 2⁻²² of its farthest
  coordinate**, a thousandth of that side at most. The second part is two steps of an f32, which is
  what a game's corners are rounded to.
- **A room that isn't closed has the volume of its box**, as before. There is no other answer that
  every caller would find right.
- **A room that fills its box is the box, to the last bit.** Where every wall lies on a side of the
  box nothing else is worked out.
- **`room_geometry_volume_shoebox` stays** what it was, for whoever means the box.

## Consequences

- **Positive** — Rooms with sloping roofs, L-shaped rooms and rooms that stand at an angle echo as
  long as Sabine says.
- **Positive** — No box moves. 325,324 values from 300 random boxes are those of 2.4.0 bit for bit,
  and so are 123,140 from 120 rooms that aren't closed: impulse responses, decay times, coupled
  rooms, suggestions, diffuse rain and FDNs. The two consumers that call the five functions, dhvani
  and naad, build only boxes (grep, 2026-12-30).
- **Positive** — Asking keeps no memory, up to 128 walls. `room_geometry_volume_shoebox` kept 1,224
  bytes for each call in a room of six.
- **Negative** — A closed room that isn't a box sounds different from 2.4.0 and from Rust. This is
  the point of it, and it is audible.
- **Negative** — The walk looks at every pair of walls. A box takes 2.3 µs, where
  `room_geometry_volume_shoebox` takes 1.0; six walls that aren't one take 71 µs, 102 walls 2.5 ms and
  1,002 about 55 ms (`tests/room.bcyr` has the first four, smallest of three runs at a load of 9; the
  last was timed apart). It is made once for each of the five calls, not for each ray. Above 128 walls
  it takes 24 bytes a wall from the heap.
- **Neutral** — Furniture that touches no wall, and a wall that stands free in the room, make it
  "not closed", and it has the volume of its box. What they take away from the air could be worked
  out, but which body is inside which is a question of its own.
- **Neutral** — `wall_area` is still that of a convex polygon, as in Rust. The volume takes any flat
  polygon.

## Alternatives considered

- **Only a new function, for callers to use** — rejected. The five functions work the volume out
  themselves, so nothing a caller does would repair them.
- **Changing `room_geometry_volume_shoebox` itself** — rejected. Its name says what it is, and
  consumers read it.
- **Turning each wall by its `normal`** — rejected. A normal that faces the wrong way would silently
  count a wall against the room, and nothing else in goonj minds which way it faces.
- **Calling a room closed when the areas of its walls, as vectors, add up to nothing** — rejected.
  They do in a corridor that is open at both ends, too.
