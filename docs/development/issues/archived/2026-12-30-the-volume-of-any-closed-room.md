# The volume of any closed room, not that of the box around it

**Status:** ✅ **FIXED in 2.4.1** (2026-12-30). See [Resolution](#resolution).
**Placement:** unpinned.
**Discovered:** 2026-12-23, planning kiran's port (its conflict C3), and built in kiran on 2026-12-30 (phase 7.2).
**Severity:** Medium: the reverberation of every room that isn't a box is wrong by the ratio of the two volumes.
**Affects:** goonj 2.4.0 (tag `2.4.0`, also `main`): `room_geometry_volume_shoebox`, the only volume of a room that there is.
**Needed by:** nobody urgently: kiran works it out itself (`src/acoustics.cyr`, `kiran_room_update`).

## Summary

`room_geometry_volume_shoebox` answers with the box around the walls. Sabine's and Eyring's formulas take the volume that the walls enclose. For an attic with a sloping roof the box around it has twice that, so it echoes twice as long as it should.

## What would do

The divergence theorem: each wall is cut into triangles (a, b, c) and adds a · (b × c) / 6, with the walls turned the same way. The sum is the volume of any closed room, whatever its shape and wherever it stands. kiran turns each wall by its neighbours, looks whether the room is closed (each edge belongs to two walls), and falls back to the box when it isn't. It adds up without error, which goonj may not need.

## Resolution

Fixed in 2.4.1 with `room_geometry_volume`, and `room_geometry_is_closed` beside it. Each wall is turned by its
neighbours, and a room is closed when each stretch of each edge belongs to exactly two walls, so that a long edge may
meet several short ones. A room that isn't closed has the volume of its box, as before.

The reverberation functions use it at once: they work the volume out themselves, so a new call alone would have repaired
none of them. That departs from Rust 2.1.3 for closed rooms that aren't boxes, and
[ADR-0014](../../../adr/0014-the-volume-that-the-walls-enclose.md) says why. No box moves, to the last bit. An attic of
10 x 8 x 3 m in concrete echoes for 4.735 s in `generate_ir`, where 2.4.0 gave it 9.471 s.

`tests/room_volume.tcyr` has boxes, attics, a tetrahedron, a house with a door, an L, passages and 200 rooms with crumpled
ceilings: far from the origin, slanted, rounded to f32, with every wall listed the other way round, and with each wall
missing.
