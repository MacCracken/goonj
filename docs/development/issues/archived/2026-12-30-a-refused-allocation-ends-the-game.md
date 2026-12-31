# A refused allocation ends the program, so a room that is too large takes the game with it

**Status:** ✅ **FIXED in 2.4.1** (2026-12-30). See [Resolution](#resolution).
**Placement:** unpinned. ADR-0004 decided that a refusal must not reach a store; this asks for an answer in place of the end.
**Discovered:** 2026-12-30, rooms in kiran (phase 7.2).
**Severity:** Low to medium: the size of a room comes from a level file, so a file can end the program.
**Affects:** goonj 2.4.0 (tag `2.4.0`, also `main`): `goonj_alloc_refused`, which writes a line and calls `SYS_EXIT`.
**Needed by:** kiran 2.0.0, whose code has no path that ends the program. It has stand-ins in `src/acoustics.cyr`.

## Summary

Whatever goonj builds asks `goonj_alloc`, and that ends the process when there is nothing to be had. It also keeps what it gave for good, as `alloc` does, and a game builds an echo for every room that somebody walks into.

kiran therefore makes the parts of an `Fdn` itself, in memory that it can give back, and works out by itself what lies between two places, as `is_occluded` takes walls that `wall_new` has built. Both are held to goonj's own by tests, 3,000 ways among them.

## What would do

Constructors that take an Allocator and answer 0 when it refuses, for what a game builds while it runs: `fdn_new` and `wall_new` first. `shabda_convert_a` and hisab's constructors have that form.

## Resolution

Fixed in 2.4.1 in the way asked for. `fdn_config_for_room_a`, `fdn_new_a`, `wall_new_a` and `room_geometry_shoebox_a`
take an `Allocator` first and answer 0 when it refuses, with everything given back that they had by then. A `_free_a`
beside each gives the finished thing back. The decision, and what still ends the process, is in
[ADR-0015](../../../adr/0015-constructors-that-answer-a-refusal.md); the constructors without `_a` keep ADR-0004.

`tests/refusal.tcyr` refuses every request that each of them makes, alone and with all that follow, and compares what is
built with what the others build, bit for bit. `is_occluded` never asked for memory, so walls of `wall_new_a` are all it
needs.
