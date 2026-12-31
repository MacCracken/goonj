# Changelog

## [Unreleased]

## [2.4.1] - 2026-12-30

A room echoes as long as its own volume says, whatever its shape, and a game can build a room and
its echo without a step that ends it when memory runs out. **46 suites / 4131 assertions**, all
green, `cyrius audit` exits 0, and the fuzz passes under `--poison`.

⚠ **Results change for closed rooms that aren't boxes, and depart from Rust 2.1.3 there.**
`generate_ir`, `generate_dhvani_ir`, `coupled_room_decay`, `suggest_absorption_placement` and
`generate_diffuse_rain` (with a radius that it chooses) took the volume of the box around the room.
Nothing else moves: 325,324 values from 300 boxes and 123,140 from 120 rooms that aren't closed are
2.4.0's, bit for bit. The two consumers that call any of the five, dhvani and naad, build only boxes
(grep, 2026-12-30).

### Added

- **`room_geometry_volume(geom)`**: the volume that a room's walls enclose, by the divergence theorem.
  The room may have any shape, stand anywhere and have its walls listed either way round, and a long
  edge may meet several short ones, as where a door stands in a wall. A room that isn't closed has the
  volume of its box ([ADR-0014](docs/adr/0014-the-volume-that-the-walls-enclose.md)).
- **`room_geometry_is_closed(geom)`**: 1 when every stretch of every edge belongs to exactly two walls,
  and all walls hang together.
- **Constructors that take an `Allocator` and answer 0 when it refuses**, with nothing kept, and calls
  that give back what they built
  ([ADR-0015](docs/adr/0015-constructors-that-answer-a-refusal.md)):
  - `fdn_config_for_room_a(al, length, width, height, rt60, sample_rate)`, `fdn_config_free_a(al, config)`
  - `fdn_new_a(al, config)`, `fdn_free_a(al, fdn)`
  - `wall_new_a(al, vertices, material, normal)`, `wall_free_a(al, wall)`
  - `room_geometry_shoebox_a(al, length, width, height, material)`, `room_geometry_free_a(al, geom)`

  The constructors without `_a` still end the process, as
  [ADR-0004](docs/adr/0004-allocation-refusal-ends-the-process.md) decided.

### Fixed

- **A room that isn't a box echoed too long, by the ratio of its box to its volume**
  ([issue](docs/development/issues/archived/2026-12-30-the-volume-of-any-closed-room.md)). In concrete, an
  attic of 10 × 8 m and 3 m high at its ridge echoes for 4.735 s in `generate_ir`, as Sabine's formula
  has it for 120 m³. 2.4.0 gave it 9.471 s, for the 240 m³ of its box.
- **A refused allocation could only end the program**
  ([issue](docs/development/issues/archived/2026-12-30-a-refused-allocation-ends-the-game.md)), so a level
  with a room too large took the game with it.
- **`room_geometry_volume_shoebox` kept 1,224 bytes for each call** in a room of six walls. It keeps
  none now, and answers the same.

### Performance

- **The volume costs a little more where it is taken.** x86_64, the smallest of three to five runs, at a
  load of 9:

  | Call | 2.4.0 | 2.4.1 |
  |---|---:|---:|
  | `room_geometry_volume_shoebox`, six walls | 1.56 µs | 1.02 µs |
  | `room_geometry_volume`, a box | | 2.3 µs |
  | `room_geometry_volume`, six walls that aren't a box | | 71 µs |
  | `room_geometry_volume`, 102 walls | | 2.5 ms |
  | `suggest_absorption_placement`, a box | 3.99 µs | 4.58 µs |
  | `coupled_room_decay`, two boxes | 5.18 µs | 6.66 µs |

  Bytes that the last two keep: 1,568 and 2,480 in 2.4.0, 344 and 32 now.
- New `tests/room.bcyr`.

### Tests

- **New `tests/room_volume.tcyr` (50).** Rooms whose volume is known from geometry: boxes, attics, a
  tetrahedron, a house with a door, an L, passages, and 200 rooms with crumpled ceilings. Far from the
  origin, slanted and rounded to f32, with any of the walls listed the other way round, without any one
  of them, and with corners at NaN. Then the five functions that depend on it.
- **New `tests/refusal.tcyr` (112).** An allocator refuses each request of each new constructor in turn,
  alone and with all that follow, and counts what is out. What is built sounds like what the others
  build, bit for bit.
- `tests/goonj.fcyr` asks for the volume of its hostile rooms, too.
- 45 of the 46 suites also pass on aarch64 under qemu and on Windows under wine. The other,
  `tests/hardening.tcyr`, starts processes with `fork` and builds for x86_64 Linux only, as before.

### Documentation

- New ADR-0014 and ADR-0015. ADR-0004 has a note that points to the second.
- Both issues move to `docs/development/issues/archived/`. The README's and the example's volume is
  `room_geometry_volume`.

## [2.4.0] - 2026-12-24

goonj moves to cyrius 6.7.24 and hisab 3.6.0. Atmospheric rays that turn come back down, dry
air absorbs sound, results keep little more than their own elements, and goonj works inside a
caller's allocator scope. **44 suites / 3969 assertions**, all green, `cyrius audit` exits 0,
and the fuzz passes under `--poison`.

⚠ **Two results change, and both depart from Rust 2.1.3.** `refract_ray_step` and
`trace_ray_atmospheric`, for a ray that is level, turns within a step or is reflected, and
`atmospheric_absorption` and `air_absorption_from_weather`, at a humidity of 0 (and for the
second, below 0). Nothing else moves: of 235,400 values from 46 functions and six rooms, the
rest are 2.3.2's, except the sign bit of 274 NaNs. None of the nine consumers calls any of the
four (grep, 2026-12-24).

⚠ **A consumer needs cyrius ≥ 6.7.21, and ≥ 6.7.23 with hisab 3.6.0.** Below 6.7.23 hisab 3.6.0
does not compile. With 3.5.0, below 6.7.21, a program that reaches `vec_with_capacity` does not
build; one that does not reach it builds with a warning. The floor was 6.7.2. Take hisab 3.6.0
with it: from 6.7.21 on, hisab 3.5.0 lets a ray meet a box with a NaN corner (hisab's changelog).

### Added

- **`goonj_logging_init` and `goonj_logging_init_verbose`.** pravash defines `logging_init`
  too, and in a unit with both a call reaches whichever library was included last. The new names
  are goonj's alone. The old ones stay, as aliases, so the compiler still warns about the
  duplicate ([issue](docs/development/issues/2026-11-15-logging-init-collides-with-pravash.md)).

### Fixed

- **An atmospheric ray that turned over never came back down**
  ([issue](docs/development/issues/archived/2026-12-24-a-turning-ray-never-comes-back-down.md),
  [ADR-0011](docs/adr/0011-a-turning-ray-follows-the-curvature.md)). It was laid flat at its
  turning height and stayed there, and a ray launched level stayed level unless a rounding sent it
  up. A ray 5° up from 1 m, at +0.1 °C/m, lands at x = 1003.88 m at a step of 1 m and 1003.07 m at
  0.01 m, where the exact arc lands at 1003.07 m. 2.3.2 carried it to 2999 m, still 22.65 m up.
- **A ray that met a layer too fast to enter flew on level inside it** (ADR-0011). Only
  `refract_ray_step` can meet one, with a speed function that jumps. Snell's law reflects the
  ray, and now goonj does. A ray 10° up from 1 m, in air at 343 m/s with 400 m/s above 50 m,
  lands at x = 562.09 m at a step of 1 m, where the exact path lands at 561.46 m. In a step that
  is level, turns or reflects, the speed function is asked twice more, for one step above and one
  step below the new height.
- **Dry air absorbed nothing**
  ([issue](docs/development/issues/archived/2026-12-24-dry-air-absorbs-nothing.md),
  [ADR-0012](docs/adr/0012-dry-air-absorbs.md)). ISO 9613-1's formula gives 1.530 dB/km at
  1 kHz and 11.599 dB/km at 8 kHz at 20 °C. A sensor reading of 0 % or below gave
  `air_absorption_from_weather` eight zero bands.
- **The FDN and the FDTD and DWM solvers gave wrong results in an allocator scope.** cyrius
  6.7.19's `alloc_push` sends every allocation to an allocator the caller chose, and a reused
  arena does not give zeroed memory, which these took for granted. They now clear what a scope
  gives them ([ADR-0013](docs/adr/0013-known-lengths-and-zeroed-memory.md)).
- **`fibonacci_sphere` and `new_bformat_ir` faulted when memory ran out.** They now stop with
  `goonj: allocation refused`, as the rest of goonj does.
- **The comments on `TemperatureProfile` and `temperature_profile_new` had the sign the wrong
  way round** ([issue](docs/development/issues/archived/2026-12-24-lapse-rate-comments-give-the-opposite-sign.md)).
  A negative `lapse_rate` is air that cools with height, a positive one an inversion. The code
  was right, and has not changed.

### Changed

- **`goonj_fmin` and `goonj_fmax` call the stdlib's `f64_min` and `f64_max`,** which ignore a
  NaN on either side from cyrius 6.7.21. Same results.

### Dependencies

- **cyrius 6.7.18 → 6.7.24, hisab 3.5.0 → 3.6.0**, which pins the same cyrius, and with them
  sakshi 2.5.10 → 2.7.1. The two moves alone, on 2.3.2's source, change no value of the 235,400
  but the 274 NaN signs. `lib/` gains `alloc_scope`, `cpuid` and `mmap`, and `dist/goonj.deps`
  still names four leaves.

### Performance

- **Results keep little more than their own elements**
  ([ADR-0013](docs/adr/0013-known-lengths-and-zeroed-memory.md)). A vec whose length is known is
  allocated once, where it grew from empty and left its old buffers behind. Bytes left by one
  call, at 48 kHz for 1 s:

  | Call | Payload | 2.3.2 | 2.4.0 |
  |---|---:|---:|---:|
  | `generate_ir`, no reflections | 3,072,000 | 8,392,456 | **3,076,752** |
  | `new_hoa_ir`, third order | 6,144,000 | 16,775,728 | **6,144,560** |
  | `generate_binaural_ir`, no reflections | 768,256 | 2,098,576 | **769,936** |
  | `octave_band_filter` | 384,000 | 1,048,472 | **384,024** |
  | `solve_dwm_3d`, 10×10×10, 8 receivers | 3,080,000 | 8,503,616 | **3,179,712** |

- **And the suites run faster, mostly from the toolchain.** The middle column is 2.3.2's source
  on the new pins:

  | Benchmark | 2.3.2 | 2.3.2 on 6.7.24 | 2.4.0 |
  |---|---:|---:|---:|
  | `binaural/generate_ir_shoebox` | 324 µs | 225 µs | **53 µs** |
  | `dvn/synthesize_2s_2khz_density` | 3.80 ms | 2.28 ms | **1.73 ms** |
  | `impulse/energy_decay_curve` | 3.70 ms | 2.58 ms | **2.12 ms** |
  | `impulse/generate_ir_shoebox` | 26.7 ms | 18.1 ms | **17.7 ms** |
  | `propagation/atmospheric_ray_1000_steps` | 125 µs | 96 µs | **94 µs** |
  | `analysis/sti` | 64.3 ms | 34.0 ms | **37.3 ms** |
  | `ray/trace_bvh_100_walls` | 604 µs | 403 µs | **389 µs** |
  | `solve_dwm_3d_30x25x20_50ms` | 125 ms | 100 ms | **99 ms** |
  | `fdtd/solve_40x40_50ms` | 2.64 ms | 2.32 ms | **2.36 ms** |

  Smallest of 7 to 27 interleaved rounds on one core of a busy machine, so compare the columns
  and not the figures with other releases'. `analysis/sti` runs the same code in the last two
  columns: in the rounds that measured it alone they were 0.5% apart. All but one row are at
  least 10% faster than 2.3.2. `dwm/dispersion_correct_22kHz_1s` read 21% slower in its suite,
  and level when timed alone: 14.2, 13.7 and 14.0 µs, the best over eight placements of its
  buffer.

### Tests

- **New `tests/allocation.tcyr` (64).** It runs 12 groups of functions in a scope whose memory
  is full of 0xA5 and compares the bits with an ordinary run, and holds every known-length
  result to its byte budget. 13 fail on 2.3.2's source.
- **`tests/propagation.tcyr`: 44 → 97.** Rays that turn over, turn up and start level, against
  the exact arc, at two steps, and level ones at 40 temperatures. Rays that meet a layer they
  cannot enter, from below, from above and at the critical angle, and 81 that keep cos θ / c
  through five layers. A logarithmic profile and dry air, each against values computed apart from
  goonj. The assertion that dry air gives 0 became one of the formula's value. 42 fail on 2.3.2's
  source.
- **`tests/bridge.tcyr`: 29 → 37**, the dry-air bands. 8 fail on 2.3.2's source.
- **`tests/namespace.tcyr`: 11 → 18, `tests/logging.tcyr`: 20 → 24.** The new logging names,
  beside a second `logging_init`. The build of the first prints one duplicate warning, for the
  name it defines twice on purpose.
- **`tests/hardening.tcyr`: 170 → 172.** The two refused allocations above.
- The propagation, bridge, allocation, namespace and logging suites also pass on aarch64 under
  qemu.

### Documentation

- New ADR-0011, ADR-0012 and ADR-0013. ADR-0002, ADR-0005, ADR-0007, ADR-0009 and ADR-0010
  point to them or carry a note.
- **Four issues are closed**, and the closed ones move to `docs/development/issues/archived/`:
  the three fixed above, and 2.3.2's `DH_SIZE` collision.
- **Roadmap: the output vectors are done, and leave it.** f32 on the ray paths no longer waits
  for a vector, which hisab 3.6.0 has. Its rays, planes and BVH are still f64.
- The README, the overview and `state.md` list the nine repositories that declare goonj. The
  first two still said that nobody did. `cyrius fmt --check` reports a dirty file on 6.7.24, so
  the warnings against it are gone.

## [2.3.2] - 2026-11-15

The grid solvers move to f32 and give Rust 2.1.3's bits, two name collisions with other
libraries are fixed, hisab goes 3.4.1 → 3.5.0, and the BVH query stops leaving garbage.
**Every FDTD, DWM and diffusion result moves, to Rust's. Nothing else moves.** **43 suites /
3831 assertions**, all green, `cyrius audit` exits 0, and the fuzz passes under `--poison`.

⚠ **Grid results change.** `solve_fdtd_2d`, `solve_dwm_3d` and `solve_diffusion_2d` now
compute in f32, as Rust did, so their values change at f32 precision. Where `duration / dt`
sits near a whole number the step count can differ from 2.3.1's by one, and a configuration
at the CFL or dx limit can be accepted or refused differently. In each case it now does what
Rust did. None of the six consumers calls these solvers (grep, 2026-11-15).

⚠ **A consumer needs hisab ≥ 3.4.2.** The BVH query calls `hisab_alloc_scope`, which
hisab 3.4.2 added, and a unit has one hisab. Against 3.4.1 the build stops with an
undefined function. All six consumers pin 3.4.1 today. hisab 3.5.0 retires 16 names, and
none of the six calls one (hisab's grep, 2026-11-14).

### Fixed

- **`generate_dhvani_ir` wrote 64 bytes past its allocation in dhvani's unit**
  ([issue](docs/development/issues/archived/2026-11-08-dh-size-collides-with-yukti-heap-overrun.md)).
  goonj's `DH_SIZE = 88` and yukti's `DH_SIZE = 24` share one namespace, and the last
  definition wins at every use. dhvani includes yukti after goonj, so each `DhvaniIr` got
  24 bytes and its eight rt60 values landed in the next allocation. Measured with the real
  yukti: the next block started 24 bytes on, and 88 now. `DhvaniLayout`'s members are
  `DHVANI_IR_*`, with the same values.
- **`logging_init_verbose()` set fatal-only in any unit that includes stdlib `log` after
  goonj.** goonj's levels run `LOG_FATAL = 0` to `LOG_TRACE = 5`, as sakshi's do, and `log`
  defines the same six names the other way round. Verbose init set sakshi to 0, and
  `GOONJ_LOG` parsed backwards. Found by scanning every goonj name against the 6.7.18
  stdlib while fixing the issue above.

### Changed

- **The grid solvers run in f32, as Rust's did**
  ([ADR-0010](docs/adr/0010-f32-grids-match-rust.md)). The inputs Rust typed `f32` are
  rounded to f32 on the way in: config fields, source samples, the diffusion fields and the
  wall materials' absorption. The fields are f32, and every operation is one f32 operation
  in Rust's order. Results keep their types, f64 vecs of f32 values. DWM's six-way sum and
  diffusion's four-way sum go back to Rust's left-to-right order, which the f64 code had
  regrouped. `BoundaryFilter`'s `b0` and `a1` are f32 values, and so are a result's `dt` and
  `dx`. `band_energies` and the dispersion helpers stay f64.
- **These solvers now give Rust 2.1.3's bits.** A harness ran 24 generated case sets
  (1,248 cases, 951,482 values) through `rust-old` at tag 2.1.3 and through this release, on
  the 128-bit and 256-bit paths as well as the default. Every value matches, except in 2
  cases where Rust's `expf` (glibc) is not correctly rounded on a Gaussian source sample
  and goonj's is. 2.3.1, rounded to f32, differed in 33,319 of 40,224 values on the first
  set. The harness is `scripts/rust-parity/`.
- **The logging levels are `GOONJ_LOG_FATAL` to `GOONJ_LOG_TRACE`, in `enum
  GoonjLogLevel`.** This is a public rename, with the values unchanged. None of the six
  consumers names a level (grep, 2026-11-15). sakshi and `log` each define their own
  `LogLevel`, so the enum is renamed too.
- **`ERR_NONE` keeps its name.** shravan, which dhvani links, also defines it, with the same
  value 0. naad's suite reads goonj's `ERR_*` codes by name.

### Dependencies

- **hisab 3.4.1 → 3.5.0**, its newest tag, which also pins cyrius 6.7.18. goonj reaches 17
  hisab functions by name. Their call tree is 40 functions in 3.4.1 and 43 in 3.5.0, where
  the three new ones route allocations. The 16 that changed differ only in where they
  allocate and in what a 0 handle answers. A probe hashed 2,400 ray traces (linear
  and BVH), early reflections, an 8 kHz multiband IR, dhvani's rt60 and occlusion in three
  rooms, and every hash matched 3.4.1's.
- **sakshi is a stdlib leaf in goonj's manifest.** It came through hisab's `[deps.sakshi]`
  until hisab 3.4.2 dropped that package. The bytes are the same (2.5.10, sha256
  `8a819554…`). `dist/goonj.deps` now names `sakshi`, so a consumer gets it from goonj's
  sidecar, and `cyrius.lock` drops sakshi's commit row.
- A clean re-resolve changed only `lib/hisab.cyr`, and `cyrius deps --locked` agrees.

### Performance

- **The grid solvers are 1.5–3× faster**, and DWM is 1.15× behind Rust where it was 2.2×.
  f32 doubles the lanes, and each interior runs as spans of whole rows, about 1,024 elements
  a chunk, where it ran a row at a time. A span's stray wall cells are fixed up as Rust's
  walls are (ADR-0010):

  | Benchmark | 2.3.1 | 2.3.2 | Rust |
  |---|---:|---:|---:|
  | `solve_dwm_3d_30x25x20_50ms` | 162.3 ms | **85.5 ms** | 74.2 ms |
  | `solve_dwm_3d_24cubed_0.01s` | 34.9 ms | **19.4 ms** | |
  | `solve_dwm_3d_16cubed_0.01s` | 13.1 ms | **8.85 ms** | |
  | `fdtd/solve_40x40_50ms` | 7.52 ms | **2.48 ms** | 1.17 ms |
  | diffusion, 40×40, 0.05 s (scratch benchmark) | 7.60 ms | **2.96 ms** | |

- **And they keep less.** DWM, 30×25×20: 1,852,552 → 1,102,152 bytes. FDTD and diffusion,
  200×150: 1,247,864 → 904,696 and 1,291,576 → 904,224.
- **A BVH trace keeps what a linear trace keeps**
  ([ADR-0009](docs/adr/0009-bvh-query-scratch-through-hisabs-scope.md)). hisab
  allocated the query's ray, its unit direction and the candidate vec on every bounce, 192
  bytes and 4 of the 6 allocations, never reclaimed. They now go to a 4 KB buffer in the
  query's own frame, through hisab 3.4.2's allocation scope:

  | `trace_ray_bvh`, bytes kept | 2.3.1 | 2.3.2 | Linear trace |
  |---|---:|---:|---:|
  | Concrete shoebox, 36 bounces | 12,424 | **5,320** | 5,320 |
  | 100-wall room, 50 bounces | 21,464 | **7,000** | 7,000 |

  A caller's own scope is saved and restored around the query. A query with more than about
  128 candidates spills the rest to the heap, as before.
- **Cost:** `ray/trace_bvh_100_walls` goes from 583 to 595 µs, about 2%. hisab zeroes
  memory issued under a scope, where fresh heap comes zeroed, and each allocation takes two
  more indirect calls.

### Tests

- **New `tests/namespace.tcyr` (11).** It includes the bundle, then yukti's
  `DeviceHealthField` and `log`'s `LogLevel` copied from the 6.7.18 snapshot. It checks
  the `DhvaniIr`'s 88 bytes and sakshi's levels. Against 2.3.1's bundle, 5 of the 11 fail.
- **`tests/hardening.tcyr`: 156 → 170.** A BVH trace keeps the linear trace's bytes, a
  caller's scope comes back and holds none of the query, and a 300-candidate query spills
  and still finds the nearest wall. The two budget assertions fail against 2.3.1. The f32
  row kernels write exactly `n` elements with the scalar bits, at every length to 80, on
  each path. A kernel that rounds its length up fails that test, where FDTD's and
  diffusion's hashes don't notice.
- **The DWM, FDTD and diffusion golden hashes are Rust's.** The same three sweeps, run
  through `rust-old` at tag 2.1.3, give `0xA15E6524AF82700A`, `0xDAE67638A29BC1E2` and
  `0x22A078267019BBBB`, and so does goonj on every path, and on aarch64 under qemu.
- **New `scripts/check-namespace.sh`, run in CI.** It fails if a top-level name in
  `dist/goonj.cyr` is also defined in the pinned stdlib. It reports 9 names on the 2.3.1
  bundle and none now. Given a consumer's `lib/`, it checks those bundles too.

### Documentation

- New [ADR-0009](docs/adr/0009-bvh-query-scratch-through-hisabs-scope.md). ADR-0007 points
  to it.
- New [ADR-0010](docs/adr/0010-f32-grids-match-rust.md). ADR-0001 and ADR-0008 point to it.
- **Consumer-green is met, and leaves the roadmap.** All six consumers' newest tags pin
  goonj 2.3.1, hisab 3.4.1 and cyrius 6.7.18. dhvani 2.3.1 passes 65 of 65 suites on those
  pins, in a scratch clone, with `DH_SIZE` warned in every unit. On goonj 2.3.2 and
  hisab 3.5.0 it passes 65 of 65 and the warning is gone. The other five were not run.
- Roadmap: the BVH query leaves *Remaining allocation*, and f32 grids leave *Number types*.
  The f32 ray paths are what is left there, still waiting on hisab.

## [2.3.1] - 2026-11-06

The first look at goonj's consumers, which found a regression of goonj's own. **No result
moves.** **42 suites / 3806 assertions**, all green, and `cyrius audit` exits 0.

### Fixed

- **`Fdn_delay_lines` returns a vec of vecs again, as it did through 2.1.2.** 2.1.3 made
  each line a bare buffer behind the same accessor, because "nothing in the repo reads this
  one". naad's suite does. `vec_len` read a line's second sample as its length and `vec_get`
  read its first as a pointer, so a read faulted or saw an empty line, and naad's check
  that a reset clears the lines passed on length 0. Each line is a vec over the same
  untouched zeroed storage now, so a capped line still costs only address space.

### Removed

- **`Fdn_delay_lens` and `Fdn_set_delay_lens`**, added in 2.1.3. A line's `vec_len` is its
  length. No consumer has moved past 2.0.5, so none can be using them.

### Performance

- **`fdn_process_sample` is 14% faster**, 415 to 355 ns per sample on 8 lines, with the same
  output. Reading each line through its header drops two calls per line per sample.

### Documentation

- **The Consumer-green gate is rewritten from a measurement.** It waited on dhvani being
  ported, which has happened. What blocks it now is naad moving to hisab 3, because every
  other repo links naad. See [`state.md`](docs/development/state.md#consumers).

## [2.3.0] - 2026-11-06

SIMD on the grid solvers, and the wave solvers stop being the bottleneck. **No result
moves, and no public signature changes.** **42 suites / 3801 assertions**, all green, and
`cyrius audit` exits 0.

### Performance

- **Grid solvers run a row at a time through the `f64v_*` builtins**
  ([ADR-0008](docs/adr/0008-row-kernels-for-grid-solvers.md)). They compile to plain SSE2,
  or NEON on aarch64, and rows of 64 or more use the 256-bit kernels when the CPU has AVX2.

  | Benchmark | 2.2.1 | 2.3.0 | Rust |
  |-----------|------:|------:|-----:|
  | `solve_dwm_3d_30x25x20_50ms` | 1.128 s | **154.8 ms** | 74.2 ms |
  | `solve_dwm_3d_24cubed_0.01s` | 205.7 ms | **34.62 ms** | |
  | `solve_dwm_3d_16cubed_0.01s` | 60.59 ms | **12.62 ms** | |
  | `fdtd/solve_40x40_50ms` | 19.40 ms | **6.99 ms** | 1.17 ms |
  | `dwm/dispersion_correct_22kHz_1s` | 327.8 µs | **10.98 µs** | 11.4 µs |

  The DWM solver goes from about 15× behind Rust to about 2×, in f64 against Rust's f32.
  These benchmark grids have short rows. Grids with 66 to 500 cells per row gain another
  15–34% on AVX2.
  `solve_diffusion_2d` gets the same kernels, with no benchmark to show for it.
- **Ray traversal:** `_nearest_wall` skips the polygon test for a plane that can't beat the
  best hit, and `point_in_convex_polygon` is spelled out as scalar expressions.
  `ray/trace_linear_100_walls` goes from 673 to 355 µs, `ray/trace_bvh_100_walls` from 867
  to 561 µs, `diffuse/1000_rays_shoebox` from 27.2 to 20.8 ms, and
  `impulse/generate_ir_shoebox` from 30.3 to 23.2 ms. SIMD itself didn't help here.

### Changed

- **DWM's outgoing waves are one array per port**, not six values per node, so a row is a run
  of memory. Internal only.
- **New `_row_add`, `_row_sub`, `_row_mul`, `_row_scale`:** exact-length wrappers over the
  builtins. `f64v_*` and `f64v256_*` step 2 or 4 lanes with no scalar tail, so any other length
  rounds up and writes past the end.
- **`simd` joins the stdlib list**, for the AVX2 check. Consumers get it through
  `dist/goonj.deps` when they run `cyrius deps`.
- **New `_vec_data`,** for reaching a vec's storage. It relies on the layout `lib/vec.cyr`
  documents, and a test trips if that moves.

### Dropped

- **Narrower integers for grid indices.** The roadmap asked whether they would help if
  measured. Nothing in goonj stores indices in bulk, so there is nothing to narrow.

### Tests

- **Bits are tested, not values.** The first version of the kernels overran odd rows by one
  element and every suite passed, because they compare within a tolerance. It was caught by
  comparing hashes against 2.2.1.
- **`tests/hardening.tcyr`: 134 → 151 assertions.** Golden hashes from 2.2.1 for DWM, FDTD,
  diffusion and dispersion, over odd and even rows and every source class, run on each SIMD
  path, and the row ops writing exactly `n` elements at every length to 80.
- **172,180 compared outputs are unchanged from 2.2.1**, hostile and realistic, NaN results
  included. A further 6,498-case grid sweep hashes identically.
- **The golden hashes also match on aarch64**, run under qemu.

### Documentation

- New [ADR-0008](docs/adr/0008-row-kernels-for-grid-solvers.md).
- [`benchmarks-rust-vs-cyrius.md`](docs/benchmarks-rust-vs-cyrius.md) is rewritten around
  v2.3.0: it had described the unoptimized first pass.
- Roadmap: SIMD removed, and only f32 remains in 2.3.x.

## [2.2.1] - 2026-11-06

The allocation strategy: hot paths stop leaving garbage behind. **No result moves, and no
public signature changes.** **42 suites / 3784 assertions**, all green, and
`cyrius audit` exits 0.

### Fixed

- **Hot paths leaked memory for the life of the process.** hisab's vector ops allocate
  their results and the allocator never frees, so a long-lived consumer lost about 3.6 MB
  per 1 s impulse response. Nearly all of that is gone:

  | Operation | Allocations | Bytes left behind |
  |---|---:|---:|
  | `ray_wall_intersection` | 15 → **0** | 360 → **0** |
  | `trace_ray`, 36 bounces | 1,808 → **77** | 49,824 → **5,320** |
  | `is_occluded`, shoebox | 50 → **2** | 1,216 → **48** |
  | `compute_early_reflections`, order 5 | 1,224 → **526** | 73,960 → **40,424** |
  | `generate_diffuse_rain`, 100 rays | 142,722 → **383** | 3,925,040 → **21,016** |
  | `generate_ir`, 8 kHz, 1 s | 92,834 → **1,104** | 3,645,024 → **1,115,672** |

  What `generate_ir` keeps now is nearly all the IR itself.
- **`solve_radiosity` could run out of memory where Rust completes.** Its form factor
  leaked on every pair and iteration, and no longer allocates at all.

### Changed

- **Hot paths work in stack buffers**
  ([ADR-0007](docs/adr/0007-stack-buffers-over-an-arena.md)), in `ray`, `diffuse`,
  `image_source`, `radiosity`, `beam`, `propagation`, `diffraction` and `wall_area`.
  New out-param helpers `_v3_add`, `_v3_sub`, `_v3_scale`, `_v3_neg` and `_v3_cross` use the
  same operations as hisab's, so they give the same bits. An arena was the roadmap's other
  option, but hisab calls `alloc` directly, so it could not have caught this garbage.
- **`trace_ray`, `trace_ray_bvh` and `generate_diffuse_rain` share one walk**, replacing
  two copies of the bounce loop.

### Performance

- Ray paths are about 35% faster: `ray/wall_intersection` 158 → 106 ns,
  `ray/trace_linear_100_walls` 1.022 ms → 673 µs, `diffuse/1000_rays_shoebox` 42.2 → 27.2 ms,
  and `impulse/generate_ir_shoebox` 44.6 → 30.3 ms.
- Compared with Rust, the ray rows move from ~16–23× to ~11–15×.

### Tests

- **All 172,180 cases of the comparison built for 2.1.3 and 2.2.0 are unchanged from
  2.2.0**, hostile and realistic, NaN results included. The exceptions are radiosity cases
  that used to run out of memory, which now agree with Rust's recorded output where it has
  one. The 7 whole pipelines hash identically too.
- **`tests/hardening.tcyr`: 105 → 134 assertions.** Stack buffers bring one new way to go
  wrong, a result keeping a pointer into a dead frame, so results are read back after
  further calls have reused the stack. Allocation budgets are pinned, and fail against 2.2.0.

### Documentation

- New [ADR-0007](docs/adr/0007-stack-buffers-over-an-arena.md).
- `results.md` is refreshed on 2.2.1, and the Rust comparison points at it.
- Roadmap: allocation strategy removed. What is left needs a hisab or stdlib API, so it is
  listed under Unscheduled with its gates, and 2.3.x is next.

## [2.2.0] - 2026-11-06

Retires `rust-old/`. **No library code changed**, so results are the same as 2.1.3 and
consumers have nothing to do. **42 suites / 3755 assertions**, all green, and
`cyrius audit` exits 0. See
[ADR-0006](docs/adr/0006-retire-rust-old-keep-its-bar.md).

### Removed

- **`rust-old/`**: 49 tracked files and 3.5 GB of ignored build output. The source stays
  readable at tag `2.1.3`, with `git show 2.1.3:rust-old/src/<module>.rs`, and the
  `rust-old/src/x.rs` citations in `src/` and `tests/` resolve there. It still builds
  from the tag: all 518 unit and 6 integration tests pass.

### Added

- **`tests/integration.tcyr`**: the six cross-module tests from
  `rust-old/tests/integration.rs`. The Rust crate kept them outside `src/`, so the
  module-by-module port never picked them up.

### Verified before deleting

- **Every gate in a clean tree without the oracle:** build, all suites, `cyrius audit`,
  `distlib --check`, fuzz and the example.
- **A last comparison on valid input.** 2.1.3 fed the solvers mostly hostile values, so
  their maths on valid input had barely been compared. 26 realistic scenes with 4
  configurations each all agree with Rust to within 1e-4, near zero to within 1e-5. The one
  exception is analysis of three impulse responses, where 6 of 16,000 samples differ:
  each is a reflection that rounds to the adjacent sample in f32.

### Changed

- **The parity rules no longer point at a directory.** `CLAUDE.md`, `CONTRIBUTING.md`,
  the README and the guides name tag `2.1.3`, and the rule against modifying `rust-old/`
  is gone with the tree. The bar is unchanged: match what Rust did, and diverge only with
  an ADR.
- **`.gitignore`** drops the Rust-era entries, and `scripts/bench-history.sh` no longer
  names the tree.

### Documentation

- New ADR-0006, with the recipe for restoring and running the oracle.
- Roadmap: retirement removed, and allocation strategy is next.
- `state.md`: the suite and assertion counts, stale since before 2.1.3.

## [2.1.3] - 2026-11-06

The P(-1) audit, hardening and optimization sweep. **Upgrade if a consumer forwards
indices or geometry from less-trusted input**: public accessors read and wrote out of
bounds on a bad index, and have since 2.0.0. **41 suites / 3746 assertions**, all green,
and `cyrius audit` exits 0.

Results on valid input do not move: seven whole pipelines hash identically to 2.1.2.
Results on NaN, `Inf` and out-of-range input do, toward Rust, and
[ADR-0005](docs/adr/0005-hostile-input-parity-and-recorded-gaps.md) lists what stays
different.

### How it was audited

- **Differential against `rust-old/`**: 172,076 hostile cases over 108 entry points,
  run on both sides in forked children, comparing outcome class and value. What remains
  is f32 versus f64 range and precision, and the gaps ADR-0005 records.
- **Line-by-line read** of all 37 modules against their Rust files.
- **Fuzzing**: `tests/goonj.fcyr` was a stub. It now drives the public API across 13
  target groups, under `--poison`.
- **Fault injection**: allocations across 16 pipelines refused, singly and persistently,
  at up to about 430 sampled points per pipeline.
- **All-zero sweep**: 350 public functions called with 0 for every argument. Each
  returns or faults at the null page, with no hang.

### Security

- **21 public accessors read or wrote out of bounds.** `mbr_set_energy_band` was a wild
  write. The others, including `am_absorption_band`, `multiband_ir_band`,
  `soorat_pressure_map_dimension` and `kiran_occlusion_result_band`, leaked a pointer or
  faulted. An out-of-range index now reads 0 and writes nothing, as
  `absorption_at_band` always did.
- **`fdn_new`'s 9.3 GiB limit is closed to an address-space requirement.** `+Inf` through
  it took about 8 s and 9.3 GiB resident. It now takes under 25 ms and 18 MiB resident,
  with about 5.5 GiB of address space, because a delay line is zeroed memory that costs
  nothing until it is used. Under a tighter limit it stops with
  `goonj: allocation refused`. Hand-built configs get the same cap. `fdn_reset` clears
  only what was written, so it no longer touches every page of a capped line.

### Fixed

- **A refused BVH build silently removed every wall.** hisab's 0 means both "empty" and
  "refused", so every ray escaped, with no error
  ([ADR-0004](docs/adr/0004-allocation-refusal-ends-the-process.md)).
- **Process aborts on hostile input:**
  - `axial_modes` and `all_axial_modes` on any NaN or `+Inf` argument, and on a finite
    argument past 2²⁸ modes. Now capped at 1,000,000 per dimension, and NaN gives none.
  - `compute_image_sources_general` on a wall with no vertices.
- **`iacc` ran about 1e12 lags at a 1e15 rate.** It now stops at the signal length.
- **`f64_min` and `f64_max` kept a NaN in the second position**, which Rust ignores, at
  eight sites. Normalizing `[5, NaN, 1]` lost its peak and divided by 1. New
  `goonj_fmin` and `goonj_fmax` replace room.cyr's private pair.
- **Ten guards sent NaN the wrong way**, by negating Rust's comparison: nearest-wall
  search, `trace_beam`, early reflections, radiosity form factors, binaural amplitude,
  `trace_ray_atmospheric`, `refract_ray_step`, `ocean_speed_at_depth` and the scattering
  basis. A NaN direction traced 100 NaN points where Rust returns the source.
- **Rust's `u32` floor, lost on rates and counts:** a negative rate gave plausible results
  from `band_energies`, `required_dx` and `dispersion_factor`. Negative `num_rays` and
  `max_iterations` were echoed back. A negative `peak_step` gave a silent source, and a
  negative HOA order built 16 silent channels. A negative delay in a hand-built FDN
  config gave a gain of 1000.
- **The WAV writers accepted any rate.** -48000 wrote 4294919296 Hz, and 2³² + 48000
  wrote a clean-looking 48 kHz header. Both now return `ERR_COMPUTATION`.
- **`find_nearest_wall_bvh` rejected directions too late.** It used |d| < 1.19e-7 where
  hisab's `Ray::new` uses len² < 1e-7, so a direction of 1e-5 hit a wall at 1e5 times the
  distance.
- **`octave_band_filter` dropped the `b1` and `b3` terms**, which are 0 but turn `Inf` into
  NaN in Rust.

### Changed

- **A refused allocation ends the process** (ADR-0004). Sizes that depend on input go
  through the new `goonj_alloc`, which stops with `goonj: allocation refused`.
- **`apply_axis_attenuation` is now `_apply_axis_attenuation`.** It is private in Rust, and
  its indices and exponent were unchecked.
- **`Fdn_delay_lines` holds raw buffers**, with lengths in the new `Fdn_delay_lens`. Rust's
  fields are private, and nothing in the repo reads this one.
- **`dist/goonj.deps` lists `syscalls`**, which `goonj_alloc_refused` needs.

### Performance

Every change here keeps results bit-identical on valid input.

- **New `goonj_sort_by_key`, a stable merge sort,** replaces four quadratic insertion
  sorts. `image_source/shoebox_order_5` goes from 438 to 161 µs, and a long
  `generate_diffuse_rain` or `all_axial_modes` no longer goes quadratic.
- **`fdn_process_sample` and the FDTD and DWM grids** use `alloc`'s zeroed memory directly.
- **`[build] dce = true`:** the smoke binary goes from 2.14 MB to 306 KB.
- **Baselines refreshed.** The three slower rows from 2.0.6 are stdlib accuracy, with
  `f64_pow` doubled by its move to within 1 ulp. See
  [`results.md`](docs/benchmarks/results.md).

### Tests

- **`tests/hardening.tcyr`: 44 → 105 assertions.** Each new group was run against 2.1.2,
  where all of them fail, abort or fault.
- **`tests/goonj.fcyr` is real:** 2,000 cases, 13 groups, about 15 s under `--poison`.
  A batch over 2 GiB resident fails the run, because a hosted runner has far less memory
  than a dev machine and dies without saying why. A clean run peaks near 0.6 GiB.
- **CI now gates `cyrius audit` and `cyrius fuzz --poison`.**

### Documentation

- New [ADR-0004](docs/adr/0004-allocation-refusal-ends-the-process.md) and
  [ADR-0005](docs/adr/0005-hostile-input-parity-and-recorded-gaps.md). ADR-0002 and
  ADR-0003 carry notes.
- `SECURITY.md`: per-release rows, the allocation and 0-handle contracts, and a **Known
  limits** section.
- Roadmap: 2.1.3 removed, and `rust-old/` retirement is next.

## [2.1.2] - 2026-11-06

Clears the quick roadmap items and schedules the 2.1.3 sweep. **`cyrius audit` exits
0 for the first time.** Comments and formatting only: with comments and whitespace
stripped, every source and test file and the bundle are identical to 2.1.1.
**41 suites / 3685 assertions**, all green.

### Changed

- **`cyrius audit` passes.** It has failed at every release since 2.0.0, on any lint
  warning or undocumented public fn, so a non-zero exit is now a real signal.
  - **217 public fns documented**: 135 in `src/`, 80 in the suites and benches, and 2
    in `tests/goonj.fcyr`. Wording comes from the Rust `///` docs and the struct
    comments wherever those exist.
  - **29 line-length warnings wrapped**, in `tests/ray.tcyr` and
    `tests/propagation.tcyr`.
- **Roadmap rewritten as a forward plan.** Shipped work is gone, and the remaining
  work is sequenced into 2.1.3, 2.2.x, 2.3.x and 2.x.x.
  - **2.1.3 is scheduled as a P(-1) audit, hardening and optimization sweep**, with
    audit surfaces, known repairs and exit criteria.
  - **Retiring `rust-old/` moves to 2.2.0.** It was marked ready, but the sweep still
    needs the oracle, and it settled a NaN question as recently as 2.0.6.
  - **The number-type and SIMD gate is restated.** `lib/simd.cyr` ships and hisab
    uses `f64v_*`, so only f32 work stays gated, on hisab's f64-only `HVec3`.

### Found

- **`tests/goonj.fcyr` is a scaffold stub.** `cyrius fuzz` passes without running any
  goonj code. Now said plainly in the file and in `state.md`, and real harnesses are
  in the 2.1.3 scope.

### Documentation

- `state.md`: the gates table and the audit note, and its `Next` section no longer
  repeats release history.
- Links into removed roadmap sections repointed, in `state.md` and
  `docs/benchmarks-rust-vs-cyrius.md`.

## [2.1.1] - 2026-11-06

Moves to the newest cyrius and dependency releases. **No goonj source or public API
change**, no computed result moved, and the consumer floor stays cyrius 6.7.2.
**41 suites / 3685 assertions**, all green.

### Changed

- **Toolchain `6.7.9` → `6.7.18`, hisab `3.4.0` → `3.4.1`, sakshi `2.5.8` →
  `2.5.10`**; ganita stays 1.2.15. Each is its project's newest tag, and they agree:
  hisab 3.4.1 pins exactly 6.7.18 and declares sakshi 2.5.10, the copy 6.7.18 folds.
- **hisab 3.4.1 carries 118 fixes and keeps all 703 public names.** None of the 19
  hisab functions goonj calls changed in body.
- **`vec_get`, `vec_set` and `vec_push` moved their aborts into `_vec_abort`.** Both
  bounds checks stay, so the fail-fast layer ADR-0002 relies on is unchanged.
- **Size**: `dist/hisab.cyr` grows 2.64 → 3.66 MB and the smoke binary 1.63 → 2.14 MB.
  Compile time and run time do not suffer for it.

### Verified — no result moved

Checked at value level, 6.7.9 against 6.7.18, as for 2.1.0:

- **Primitives**: the same 5,808 probes over 31 of the 32 `f64_*` primitives goonj
  uses. None changed.
- **Vectors**: 23,625 probes over nine `hvec3_*` operations, on edge-value components.
  None changed. New this release.
- **Test values**: all 824 `approx` and `assert_eq` values are bit-identical.
- **Whole pipelines**: FNV hashes of every output sample are identical for
  `generate_ir`, `compute_early_reflections`, `synthesize_dvn_ir`, the FDTD and DWM
  receiver traces, 40 `trace_ray` paths and `solve_gfpe`. The five that 2.1.0 also
  hashed have not moved across 6.6.20, 6.7.9 and 6.7.18.
- **The language changes do not reach goonj's source.** The re-scan of 96 files finds
  no construct whose meaning moved, and the 6.7.x float-typing rules need a `: f64`
  annotation somewhere: goonj has none, and calls no lib fn that does.
- **Consumer floor re-measured**, on 13 pins from 6.6.3 to 6.7.18: still 6.7.2, with
  the same `const` failure below it.
- **Gates and timings match 2.1.0**: 29 lint warnings, 135 undocumented in `src/`, no
  new compiler warning, median benchmark ratio 0.974, and no row past +5%.

## [2.1.0] - 2026-11-06

Moves to the cyrius 6.7.x language minor. **No goonj source or public API change**,
and no computed result moves, but **consumers now need cyrius ≥ 6.7.2**.
**41 suites / 3685 assertions**, all green.

### Changed

- **Toolchain `6.6.20` → `6.7.9`, hisab `3.3.7` → `3.4.0`, sakshi `2.5.7` →
  `2.5.8`** (ganita 1.2.14 → 1.2.15, from the stdlib snapshot). 3.4.0 is the hisab
  release pinned to exactly 6.7.9; 3.4.1 needs 6.7.18. sakshi 2.5.8 is what hisab
  declares and what 6.7.9 folds. 2.5.9 and 2.5.10 also pin 6.7.9, but hisab found
  2.5.10 warns on every compile that `lib/` shadows the toolchain's copy.
- ⚠ **A consumer's cyrius floor is now 6.7.2.** sakshi 2.5.8 declares its syscall
  numbers `const`, which needs that release, and goonj's `logging` pulls sakshi in.
  Measured by building a consumer on 6.6.3, 6.6.10, 6.6.20, 6.7.0, 6.7.1, 6.7.2,
  6.7.5 and 6.7.9: every pin below 6.7.2 fails at compile time with
  `undefined variable '_SK_SYS_OPEN'`, and every pin from 6.7.2 builds and runs.
  The failure is loud, not silent. All six repos that declare `[deps.goonj]` pin
  below it today.
- **hisab 3.4.0 retires 27 public names** and changes others under the same name.
  Neither reaches goonj: it calls none of them, and none of the 19 hisab functions
  it does call returns a `Result`. Ten of those 19 changed in body, all benign:
  refused-allocation guards, plus `hvec3_distance` computing on the stack.
- **`bvh_query_ray` can now return 0 on a refused allocation**, where it used to
  abort. In `ray.cyr` that makes a clean out-of-memory exit a null read. Left alone:
  it is reachable only once allocation fails, and goonj already faults on a refused
  `hvec3_new` the same way.
- **Size**: `dist/hisab.cyr` grows 2.10 → 2.64 MB, and the smoke binary 1.30 → 1.63 MB.

### Verified — no result moved

2.0.6 showed a green suite proves little across a pin bump, so this one was checked
at value level, 6.6.20 against 6.7.9:

- **Primitives**: 5,808 probes over 31 of the 32 `f64_*` primitives goonj uses, on a
  grid of edge values (NaN, ±Inf, ±0, subnormals, values past `i64`). None changed.
  Only `f64_from`, which takes an integer, is not in the grid.
- **Test values**: all 824 `approx` and `assert_eq` values, across the 40 suites that
  have any, are bit-identical.
- **Whole pipelines**: FNV hashes of every output sample are identical for
  `generate_ir` (384,000 samples), `compute_early_reflections` (129),
  `synthesize_dvn_ir` (96,000), and the FDTD (1,102) and DWM (441) receiver traces.
- **The language changes do not reach goonj's source.** Outside strings and comments
  it has no lone `!` (a no-op until 6.7.3, so a real one would have flipped), no
  `~`, no unary `-` on a constant before an operator, and no reserved word as a name.
- **Gates and timings match 2.0.6**: 29 lint warnings, 135 undocumented in `src/`,
  no new compiler warning, median benchmark ratio 1.006, and no row past +10%.

### Documentation

- `state.md` gains the consumer floor and a shorter bump procedure. A clean resolve
  needed no `--relock` this time, and `cyrius deps --locked` now checks the result.

## [2.0.6] - 2026-11-06

Toolchain and dependency refresh, plus a memory-exhaustion regression that the
toolchain move would have introduced, and a NaN regression from the hisab move.
**41 suites / 3685 assertions**, all green.

### Fixed

- **Three public entry points ran out of memory on `+Inf` or overflowing input
  once built by cyrius ≥ 6.6.8.** That release made `f64_to` saturate: `+Inf` and
  values past `i64` went from `INT64_MIN` to `INT64_MAX`, and `NaN` to 0.
  `fdtd_source_gaussian_pulse`, `dwm_source_gaussian_pulse` and `fdn_new` (through
  `fdn_config_for_room`) wrote only a floor, `if (n < 1) { n = 1; }`, so the old
  sentinel landed on it harmlessly and the new one drove a `vec_push` loop until
  the process died with `vec: alloc failed`. **All 3667 assertions stayed green
  throughout**; only a value-level probe of the new toolchain found it. All three
  now bound the value in f64, per ADR-0002 rule 2:
  - Gaussian pulses cap at the solver's step limit, which no solver can read past.
  - FDN delay lines cap at the new `FDN_MAX_DELAY_SAMPLES` (115,200,000, the oracle's
    `MAX_IR_SAMPLES`). **This is a deliberate divergence from the Rust oracle**, which
    saturates at `u32::MAX`, for dimensions past about 412 km at 48 kHz.
    **The FDN case is bounded, not closed:** a non-finite dimension through `fdn_new`
    still takes about 8 s and 9.3 GiB, and aborts with `vec: alloc failed` where that
    memory is unavailable. Consumers forwarding untrusted room dimensions must reject
    non-finite values first.
  Recorded in [ADR-0003](docs/adr/0003-f64-to-saturates-keep-bounding-in-f64.md).
  Any consumer building an older goonj on cyrius ≥ 6.6.8 has this path live.
- **A NaN wall vertex no longer wipes out a room's reflections.** Rust takes bounds
  with glam's `Vec3::min` / `max`, which ignore NaN. hisab's `hvec3_min` /
  `hvec3_max` propagate it, so on hisab 3.3.7 one NaN vertex made
  `room_geometry_volume_shoebox` NaN and took `compute_early_reflections` from 25
  results to 1, again with every test green. Bounds now go through new
  `room_vec_min` / `room_vec_max`, which match Rust at every vertex slot. That also
  fixes the old behaviour, where `f64_min`'s asymmetry let a NaN in and let the next
  vertex drop the bound so far.

### Changed

- **Toolchain `6.6.2` → `6.6.20`, hisab `2.22.1` → `3.3.7`, sakshi `2.5.1` →
  `2.5.7`** (ganita 1.2.14, from the stdlib snapshot). 3.3.7 is the last hisab on
  6.6.x: it pins exactly 6.6.20, and 3.4.0 onward needs cyrius 6.7.x.
- **hisab 3.x needed no call-site migration.** Its 48-function `Result` change and
  its `private` bundle both miss goonj: none of the 21 hisab functions goonj calls
  returns a `Result`, and it reaches no private name.
- **`dist/goonj.deps` shrinks from 14 leaves to 1 (`io`)**, and `dist/goonj.cyr`
  gains a `# Requires` block. Both are `cyrius distlib` ≥ 6.6.18 behaviour: the
  sidecar now names only what the compile-verify proves, and the rest arrives
  through hisab's and sakshi's own blocks. A from-scratch consumer declaring only
  `hisab` and `goonj` was built and run to confirm it.
- **`lib/` now equals a clean resolve at the pin**, 31 files. `boxed`, `callback`
  and `tagged` are gone: they only ever arrived through hisab's old 16-leaf
  sidecar and nothing includes them. `alloc_cx` and `poison` are new. `lib/` is
  byte-identical to the cyrius 6.6.20 snapshot plus the hisab and sakshi bundles
  at their tags.
- **Numeric results move only at the ulp level.** Of 504 test values dumped from
  both trees, 497 are bit-identical and 6 moved by under 64 ulps, four of them by 1
  (`f64_tan` moved from hisab to ganita; `f64_pow` is 1 ulp different). The seventh is
  `cos(π/2)`, now exactly libm's `6.123233995736766e-17`. `f64_le`, `f64_ge` and
  `f64_trunc` became compiler builtins with identical results, NaN included.
- **Closer to Rust at no cost:** a `NaN` reflection delay lands at index 0 as
  `NaN as usize` does, and `f64_neg(0)` is −0.
- Benchmarks: median unchanged (1.008×). `propagation/ground_reflection` is the
  one notable mover, 186 → 262 ns; `dvn/synthesize` +15%, `gfpe/solve` +11%.

### Documentation

- **New [ADR-0003](docs/adr/0003-f64-to-saturates-keep-bounding-in-f64.md).**
  ADR-0002's rules all stand, with a pointer added at the fact that moved. Source
  comments that stated the old `f64_to` behaviour in the present tense are
  corrected; the guards they explain are unchanged.
- **Stale claims corrected.** `state.md` said no consumer uses the Cyrius port, but
  six repos declare `[deps.goonj]`. It also called lint clean with 55 undocumented
  fns; the gate reads 29 line-length warnings in `tests/`, unchanged from the old
  tree, and 135 undocumented in `src/` because 6.6.20's `cyrdoc` is stricter (it
  reports 135 on the unchanged 2.0.5 source too). README's version and pin and
  `SECURITY.md`'s table had also gone stale.

## [2.0.5] - 2026-09-11

### Changed

- **Toolchain `6.5.35` → `6.6.2`**, and hisab `2.11.2` → `2.22.1`. No source change:
  goonj constructs no `Result` / `Option` / `Either`, and its error convention is
  raw negative i64 codes (`ERR_NONE=0` … `ERR_COMPUTATION=-5`) tested with `< 0` on
  functions returning a plain i64 — those were never Result tags, so the value form
  does not reach them. **3667 assertions** pass unchanged.


### Documentation
Documentation-only sweep — no source or test changes. Every doc was cross-checked
against the measured repo state at 2.0.4.

- **`docs/development/roadmap.md` rewritten forward.** It was still "the
  milestone plan to 2.0.0", ~85% completed history, and had not moved across
  four releases. Completed work is now compressed into a `Shipped` section
  (nothing falsified — the M0–M6 facts, dates and the 291-assertion L2 batch all
  survive) and the file leads with the three genuinely open gates:
  consumer-green, retiring `rust-old/`, and the 55 undocumented public fns that
  are the sole reason `cyrius audit` exits 1.
- **New [ADR-0002](docs/adr/0002-signed-index-and-float-conversion-hazards.md)** —
  records the hazard class behind 13 of the 18 defects fixed in 2.0.2 and 2.0.4:
  Rust's `usize` guarantee is lost in signed `i64` so a single upper-bound test
  is only half a bound, and `f64_to` does not saturate the way Rust's `as` casts
  do. Written down now because `rust-old/`, the oracle that made it
  discoverable, is being retired. ADR-0001 had deferred three decisions to
  "per-occurrence ADRs" that were never written; the index claimed *No ADRs yet*
  while 0001 sat beside it.
- **`SECURITY.md` rewritten.** Its supported-versions table said only "2.0.x:
  Yes", which is materially misleading now that 2.0.0/2.0.1 carry 11 defects
  reachable through the public API and 2.0.2 carries a memory-exhaustion
  regression. Now per-release, with the upgrade guidance and attack surface
  stated explicitly.
- **A durable rule that had gone false**: CLAUDE.md and
  `docs/guides/getting-started.md` both stated `cyrius test` has *no
  auto-discovery* and each suite must be run by name. Bare `cyrius test` in fact
  discovers and runs all 41 suites — which is what CI has been relying on.
- **Stale counts corrected** in README, CONTRIBUTING, state.md, port-audit.md,
  getting-started.md and the comparison doc: `3585 assertions / 36 suites` →
  **3624 / 37** parity (41 / 3667 repo-wide). `state.md`, the designated state
  authority, had been contradicting itself — its gates table said 39 suites and
  its port-progress line 3585/36 while its own Tests section said 37/3624.
- **`port-audit.md` relabelled** a refreshed port record rather than a living
  dashboard — its "update the relevant row" directive had gone unhonoured for
  four releases, which is what let the numbers drift. Its closing fmt advice
  (`cyrius fmt <file>` "writes canonical to stdout") is dangerous on the current
  pin — it rewrites in place — and is now corrected there and in
  getting-started.md.
- **README**: version stamp two releases stale; claimed **BTM** edge diffraction,
  which is not implemented (the two models are UTD half-plane and
  Kouyoumjian-Pathak wedge); missing a link to the getting-started guide.
- Version numbers de-inlined from CONTRIBUTING.md and
  `docs/architecture/overview.md` — they restale on every bump, and `VERSION` is
  the single source of truth.
- Removed the empty `docs/examples/.gitkeep` placeholder, superseded by the real
  `examples/basic.cyr`; indexed `overview.md` in the architecture README.

## [2.0.4] - 2026-08-23

Closes out the `rust-old/` parity sweep — the last audit run while the Rust
oracle was still in the working tree. Seven behavioural divergences fixed, six
vacuous tests made falsifiable, three dropped tests restored, and the `error`
module finally given a suite. **41 suites / 3667 assertions** (parity: 37 suites
/ 3624), all green.

### Fixed — behaviour divergence from the oracle
- **`dark_velvet_noise` pulse positions were wrong for every canonical config.**
  Rust takes `(r as usize) % cell_len` — an *unsigned* modulo on a `u64` draw.
  The port applied C truncated modulo to the same bits as a signed `i64` and
  added `cell_len` back when negative, which computes `(r - 2^64) mod cell_len`
  — equal to the unsigned result only when `cell_len` is a power of two. The
  canonical densities give `cell_len` 24 and 12 (`2^64 mod 24 = 16`,
  `mod 12 = 4`), so **every draw with the top bit set landed on the wrong pulse
  position**. Now splits the draw into two 32-bit halves and recombines;
  verified against a rustc reference for both cell lengths, seed 42.
- **`radiosity` results aliased the live patches.** Rust returns
  `patches.to_vec()` at every return site — a snapshot. The port stored the
  caller's vec pointer while mutating those same patches in place, so a second
  `solve_radiosity` retroactively rewrote the first call's result. Now deep-
  copies via a new `_patch_clone`, one allocation per solve.
- **`fdtd` / `dwm` / `diffusion`: an enormous duration ran ZERO steps.** Rust's
  `as u32` saturates, so a huge quotient pins to the 1,000,000-step cap and the
  solver runs. `f64_to` overflows to `INT64_MIN`, which is neither `> MAX` nor
  `== 0`, so the step loop never executed and `diffusion` additionally reported
  a *negative* `time_steps`. All three now clamp in f64 before converting.
- **`gfpe` returned a plausible-looking grid for input Rust rejected.** An
  absurd `max_height/height_step` overflowed `f64_to` to `INT64_MIN`, which the
  `< 2` floor laundered back into a legal `2` — so the `MAX_GRID_CELLS` cap
  passed and the solver ran a degenerate 2-row slice. Now bails in f64.
- **`gfpe_result_at` aborted the process** on a negative index where Rust
  returned `INFINITY` (`GfpeResult::at` took `usize`). Same class as the v2.0.2
  fdtd/dwm sweep, which had missed gfpe.
- **`logging` silently dropped `GOONJ_LOG`.** Rust read the level from the
  environment and fell back to `warn`; the port hardcoded WARN. Restored with
  the same level vocabulary and fallback.

### Fixed — tests that could not fail
Six assertions wrapped their value in `f64_to`, which **truncates**. Since every
quantity involved lives in `[0, 1)`, `f64_to(x) == 0` was true for *every
possible input* — the guards under test could have been deleted outright and
these still passed. Now compare raw f64 bits (a Cyrius f64 *is* an `i64` bit
pattern, and `+0.0` is `0`), matching Rust's `assert_eq!(w, 0.0)`:
`bridge` wind-attenuation clamp ×2 and piezo zero-field, `vibroacoustics` empty
radiated/modal power ×2, `portal` zero-size transmission.

### Added — restored test coverage
- **`tests/error.tcyr`** (27) — `error` was the only module of 37 without a
  suite, because its Rust tests covered just the `Display` impl and `Result`
  alias, both dropped by design. Pins what the codebase actually leans on:
  codes negative and distinct, `goonj_err_name` total, and — load-bearing —
  `goonj_is_err(0) == 0`, since `0` doubles as `ERR_NONE` *and* the null
  sentinel returned by failing constructors.
- **`tests/dwm_modal.tcyr`** (4) — ports `first_axial_mode_in_response`, the
  solver's only physics-correctness check, in its own suite so the fast dwm
  suite stays fast (~15 s). Asserts the stronger `dominant == 0` where Rust
  asserted `dominant <= 3`.
- **`dwm` per-face wall materials** — the only test in either language giving
  the six faces different materials. Note it does *not* pin face→filter
  ordering: a y_neg/y_pos transposition still passes, because the source sits
  at the y-centre and the two are mirror-symmetric.
- **`ray` empty-room BVH** — the suite built `accel_empty` from a *real*
  shoebox and never used it. Now builds a genuinely wall-less room and also
  asserts `AcceleratedRoom_bvh == 0`, the documented-but-untested half of that
  contract.

### Changed — benchmark method
`ray/trace_single_shoebox` built its ray *inside* the timed closure, charging an
allocation per iteration that Rust never paid; `dwm` allocated a fresh receivers
vec per iteration. Both are now pre-built, matching the oracle's harness.
Measured delta is ≤0.6% with a sign that flips between runs — pure noise — so
**no published number changes**. The `dwm/solve_30x25x20_50ms` "identical
config" claim is corrected: the grid and step count match, but Rust ran f32 with
one receiver where this runs f64 with none.

### Not changed (examined, found correct)
`generate_binaural_ir` skips NaN-amplitude reflections where Rust processed them
and poisoned the output — the Cyrius behaviour is strictly safer and is kept
deliberately. `absorption_increases_receiver_decay` and
`carpet_material_more_absorbing_than_concrete` were left unported: both are
already pinned by strictly stronger existing assertions.

## [2.0.3] - 2026-08-23

**Fixes a regression introduced by 2.0.2.** 2.0.2's hardening of `generate_ir`
mapped the `f64_to` sentinel to `max_samples` instead of to zero, so a negative
or NaN `max_time_seconds` — which Rust turns into an **empty IR** — allocated
eight bands of 115,200,000 samples, about **7.4 GB**. This was strictly worse
than 2.0.1, where the negative count simply skipped the fill loop and happened
to match Rust. Found by the `rust-old/` parity sweep.

### Fixed
- **`impulse.generate_ir`** — the sample count is now clamped in f64 *before*
  `f64_to`, reproducing Rust's saturating `as usize` exactly: NaN and negatives
  to 0, overflow and `+Inf` to the 10-minutes-at-192kHz cap. Reached
  transitively from `dhvani.generate_dhvani_ir`, so that path is fixed too.
- **`binaural.generate_binaural_ir`** — the same unsaturated conversion, which
  additionally had no cap at all. Now shares the `generate_ir` contract.

### Added
- Three assertions in `tests/hardening.tcyr` covering the sample-count contract
  (negative -> 0, NaN -> 0, 0.05 s @ 48 kHz -> 2400), so the mapping cannot
  silently flip again in either direction.

## [2.0.2] - 2026-08-23

**Security / hardening release.** A P-1 audit of all 37 modules against the
frozen Rust oracle found **11 reachable defects** — four crash the process
(SIGSEGV), three abort it — all reachable through the public API with no unsafe
usage on the caller's part. Every one is fixed and pinned by a new regression
suite. No behavioural change for valid input: all 3585 parity assertions are
unchanged and green.

### The root cause

Nine of the eleven are one systematic port hazard. The Rust original typed every
grid extent, array index and sample rate as `usize`/`u32`, and relies on `as`
casts that **saturate** (`NaN` -> 0, overflow -> `MAX`). The Cyrius port carries
all of them as signed `i64`, and `f64_to` does **not** saturate — it yields
`INT64_MIN` for `NaN`, `+/-Inf` and anything outside `i64`. So every guard Rust
wrote as a single upper-bound test (`ix >= nx`, `idx < len`) silently lost its
lower half, and negative indices reached raw `load64`/`store64`.

### Fixed — memory safety (out-of-bounds access, SIGSEGV)
- **`fdtd`** — a negative `FdtdSource.ix/iy` passed the `>= nx` guard and
  **stored out of bounds** into the pressure grid; a negative `FdtdReceiver.ix/iy`
  passed the `< nx` test and **read out of bounds**, leaking heap into the
  returned trace. (`rust-old/src/fdtd.rs:77-79,112-114` — both `usize`.)
- **`dwm`** — the identical defect on `DwmSource`/`DwmReceiver` `ix/iy/iz`.
- **`fdtd` / `dwm` cell caps** — `nx * ny` (and `nx * ny * nz`) were plain signed
  multiplies where Rust used `saturating_mul`. `nx=4, ny=2^62+1` wraps to `4`,
  slips `MAX_GRID_CELLS`, and the solver then sweeps the true dimensions over a
  tiny allocation. Each extent is now bounded before the product is formed.

### Fixed — process aborts on valid-looking input
- **`analysis`** — `clarity_c50`/`c80` with a negative `sample_rate` computed a
  negative vec index and killed the host process. Guard widened to `rate <= 0`.
- **`metamaterial`** — `_mm_lookup_absorption` read row index 1 before checking
  the pair count, so an odd-length lookup table aborted. It now guards the pair
  count, matching `piecewise_db_value` in `dark_velvet_noise`.
- **`ambisonics` / `radiosity`** — negative `delay_samples` / `source_patch`
  passed upper-bound-only guards and aborted inside `vec_set`/`vec_get`.

### Fixed — silently wrong results
- **`material`** — `acoustic_material_new` **accepted NaN** absorption and
  scattering coefficients. Rust rejects via `!(0.0..=1.0).contains(&a)`, which is
  true for NaN; negating that into two one-sided rejections inverted it, since
  `f64_lt`/`f64_gt` are both false for NaN. Now uses the NaN-correct
  `f64_ge`/`f64_le`. This was the one validation gate the metamaterial pipeline
  relies on.
- **`propagation`** — `trace_ray_atmospheric` with a huge or infinite
  `max_distance` produced `max_iter = INT64_MIN`, which slipped the `> 1000000`
  clamp and made the **first** loop test fail, returning a one-point path where
  Rust traced 1,000,000 steps. It now clamps in f64 before converting; `NaN`
  still yields a source-only path, matching Rust's `NaN as u32 == 0`.
- **`impulse` / `binaural`** — the early-reflection and diffuse-contribution
  sample indices came from an unsaturated `f64_to` behind an upper-bound-only
  test, so a non-finite delay aborted IR generation.

### Added
- **`tests/hardening.tcyr`** — 23 assertions, one per defect above, written
  against the shipped `dist/goonj.cyr` bundle so it also proves the repairs
  reached the artifact consumers actually get. Verified to **fail against
  2.0.1**: SIGSEGV for the `fdtd` and `dwm` groups, `vec:` aborts for
  `analysis`, `metamaterial` and `ambisonics`/`radiosity`, assertion failures
  for `material` and `propagation`.

### Changed
- `alloc()` failure is now checked in `write_wav_mono`/`write_wav_stereo` —
  it returns 0 on failure, and the header emitters would have stored through
  the null page.

### Not changed (examined, found correct)
The wav 32-bit header guard is unreachable (`VEC_CAP_MAX` caps a vec at 268M
entries, so `data_size` cannot reach 2^32); `portal`'s degenerate-aperture guard
and `room_geometry_volume_shoebox`'s NaN handling are exact parity with the
oracle; `diffraction`'s `f64_round` mode cannot change any result. These are
recorded so the next audit does not re-litigate them.

### Fixed — tooling
- **`scripts/bench-history.sh` rewritten as a Cyrius bench recorder.** It still
  ran `cargo bench --bench benchmarks`, so it had been broken since the
  Rust→Cyrius port — there is no root `Cargo.toml` (the Rust tree is frozen at
  `rust-old/` as a parity oracle), it exited 101, and because it piped through
  `tee -a` it left a 0-byte `bench-history.csv` behind on every run. Unrelated
  to the 2.0.1 toolchain bump; found during that verification sweep and held
  back to avoid bundling. It now runs `cyrius bench tests/<suite>.bcyr` over
  every `tests/*.bcyr` suite (16 today, globbed rather than hardcoded) and
  appends one CSV row per benchmark — a ~48 s sweep producing 37 rows. This is
  the mechanism `docs/benchmarks/results.md` had listed as future work, and the
  one `lib/hisab.cyr`'s `[measured: bench-history.csv …]` citations assume.

  Result rows are selected with the exact glob `lib/bench.cyr:456` promises the
  script uses (`*": "*" avg"*`), so the `[timer floor …]` line — which
  deliberately omits `" avg"` — still cannot land in the CSV as a fake
  benchmark. Times are stored as integer nanoseconds; the parser forces base 10,
  since `_fmt_pad3`'s zero-padded fraction otherwise reads as octal (`052` → 42)
  or as an outright syntax error (`098`), which is the same class of silent
  corruption as PF-01. Each row carries the `floor_ns` measured by **its own
  suite's process** (the floor is printed once per process), plus `boot_id` and
  a `cmp` flag: `boot` when `min_ns` < 10 µs, `global` otherwise — making the
  "not comparable across boots" caveat a filterable column instead of a comment
  someone has to remember. A run that parses no rows now writes no file at all.

## [2.0.1] - 2026-08-22

Maintenance release: toolchain and dependency refresh on top of the completed
2.0.0 port. **No behavioural source changes** — all 3585 parity assertions across
36 suites stay green, and `dist/goonj.cyr` is unchanged apart from its version
stamp and formatting whitespace.

### Changed
- Toolchain pin **6.3.14 → 6.5.35** (`cyrius.cyml [package].cyrius`), moved
  deliberately (the pin is still a decision, not a chase of `cycc` wrapper drift).
  The 25 vendored stdlib files were re-synced from the 6.5.35 snapshot via
  `cyrius lib sync`.
- **hisab 2.6.7 → 2.11.2** (`[deps.hisab].tag`) — a five-minor-version jump —
  and transitive **sakshi 2.4.2 → 2.4.11**, re-resolved by `cyrius deps`.
  `lib/callback.cyr` and `lib/tagged.cyr` arrive as new stdlib leaves, taking
  `cyrius.lock` from 29 entries to 31.
- **Tree re-canonicalised for the 6.5.35 formatter**, which indents continuation
  lines deeper than 6.3.x did: 23 `src/` files + 28 `tests/` files, 267 lines,
  **whitespace-only** (verified per file with `diff -w -B`). Restores a green
  `cyrius audit` fmt gate. Tooling gotchas worth recording, all verified on
  6.5.35: `cyrius fmt <file>` **rewrites in place** while printing nothing (it
  is not a dry run), and both `--check` and `--dry` report a non-canonical file
  as clean, so neither can gate. `cyrfmt <file>` is the read-only variant —
  it prints canonical output to stdout and never modifies the file — so
  `diff <(cyrfmt f) f` is the per-file check, and `cyrius audit`'s fmt section
  is the project-wide one.

### Added
- **`dist/goonj.deps`** — dependency sidecar emitted by `cyrius distlib` under
  6.5.35, naming the 13 stdlib leaves the bundle needs in scope. `cyrius deps`
  consumes it downstream, so it ships alongside `dist/goonj.cyr`.

## [2.0.0] - 2026-06-30

Major break: goonj is rewritten from Rust to **Cyrius** (sovereign systems
language, compiled by `cycc`). The 1.4.3 Rust source is frozen at `rust-old/`
as the parity oracle. **All 37 modules are ported** — 3585 parity assertions
across 36 suites, all green — and ship as the single `dist/goonj.cyr` distlib
bundle. Parity detail: [`docs/development/port-audit.md`](docs/development/port-audit.md).

### Added — release infrastructure
- **`dist/goonj.cyr` distlib bundle** — all 37 modules concatenated in
  dependency order via `cyrius distlib` (`[lib]` in `cyrius.cyml`), ready for
  consumers to pull the single file (hisab + stdlib + sakshi resolved consumer-
  side). Validated end-to-end by `tests/bundle.tcyr` (cross-layer smoke).
- **Cross-module collision audit** — resolved the only two flat-namespace
  clashes surfaced by concatenating all 37 modules: `gfpe` `MAX_GRID_CELLS`
  (10M) → `GFPE_MAX_GRID_CELLS` (distinct from `fdtd`'s 4M), and
  `vibroacoustics` `RHO_AIR` (1.21) → `VIBRO_RHO_AIR` (distinct from `bridge`'s
  1.225). Zero remaining global collisions.
- **Diagnostics wired** — the two Rust `tracing::warn!` sites (both in `dwm`'s
  dx-tolerance guard) now emit via `goonj_log_warn`, surfaced by the sakshi
  verbose mode (`logging_init_verbose`).

### Added — modules
- **Cyrius scaffold** — `cyrius port` layout: `src/main.cyr` smoke binary,
  per-module library sources, `cyrius.cyml` manifest (toolchain pin 6.3.12,
  stdlib + `math`/`ganita`, hisab 2.6.7 distlib dep), `cyrius.lock`.
- **error** — `src/error.cyr`. Integer error codes replace the `GoonjError`
  enum (`ERR_*` + `goonj_is_err`/`goonj_err_name`); shared `GOONJ_EPSILON`
  and `F64_NEG_INF`.
- **propagation** — `src/propagation.cyr`. Scalar core (speed of sound,
  inverse-square law, SPL↔pressure, ISO 9613-1 atmospheric absorption,
  Doppler, Miki 1990 ground reflection), the `HVec3` wind/temperature
  profiles (`refracted_speed`, `speed_at_height`), and the Snell-law
  atmospheric ray tracers (`refract_ray_step`, `trace_ray_atmospheric`).
  44 parity assertions in `tests/propagation.tcyr`, all green. Establishes
  the closure → fn-pointer + context-pointer idiom (`fncall2` + `TraceCtx`,
  stdlib `fnptr`) and the tuple→struct return (`RayStep`).
- **material** — `src/material.cyr`. `AcousticMaterial` (7 named tables,
  validated constructor, average/per-band absorption), `WallConstruction`
  (mass-law transmission loss + coefficient), and the `JcalMaterial` JCAL
  porous-absorber model. 65 parity assertions in `tests/material.tcyr`, all
  green. Establishes the manual-struct-layout (inline arrays) and string-
  field idioms for the rest of the port.
- **resonance** — `src/resonance.cyr`. `room_mode`, `axial_modes`/
  `all_axial_modes` (mode lists via stdlib `vec` + f64 insertion sort),
  `schroeder_frequency`, `modal_density`. 15 parity assertions in
  `tests/resonance.tcyr`, all green. Establishes the `Vec<T>` dynamic-array
  idiom for the rest of the port.
- **L2 spine (13 modules)** — `hybrid`, `directivity`, `metamaterial`, `room`,
  `fdn`, `gfpe`, `diffusion`, `outdoor`, `portal`, `udfa`, `underwater`,
  `vibroacoustics`, `bridge`. Ported in a single 13-agent parallel workflow
  (each in an isolated git worktree), then integrated and independently
  re-verified in main: **291 parity assertions across 13 suites, all green**;
  fmt + lint clean. No new language patterns required. Added `fnptr` to the
  stdlib deps (closure→callback).
- **Wave 2 (6 modules)** — `ambisonics` (real spherical harmonics, ACN/SN3D),
  `scattering` (cosine-hemisphere sampling; randoms are caller params),
  `dark_velvet_noise` (self-contained **xorshift64** PRNG via bit ops),
  `fdtd` (completing L2 14/14), `radiosity`, `image_source`. Second parallel
  workflow: **325 assertions across 6 suites, all green**; zero integration
  cleanup (the canonical-fmt-diff self-check was baked into the agent brief).
  Confirmed RNG needs no stdlib `random` dependency.

- **ray** — `src/ray.cyr`. Single-band (`AcousticRay`) + multiband
  (`MultibandRay`) rays, planar wall intersection, specular/scattering
  reflection, and linear + **BVH-accelerated** path tracing (via hisab
  `geo_ray_new`/`bvh_query_ray` + `room`'s `Wall`/`AcceleratedRoom`). Ported
  solo (hot path): 275 parity assertions in `tests/ray.tcyr` + a benchmark
  `tests/ray.bcyr` (results in `docs/benchmarks/results.md`). Added `bench` to
  the stdlib deps. Tuple returns → `RayHit`/`NearestWall` structs;
  `Option<f32>` → negative sentinel.

- **dwm** — `src/dwm.cyr`. 3D rectilinear Digital Waveguide Mesh (Smith / Van
  Duyne). `WallMaterials`, `DwmConfig`, `BoundaryFilter` (1-pole IIR reflection
  filter fitted to 63 Hz/8 kHz absorption), `DwmSource`/`DwmReceiver`/`DwmResult`,
  `required_dx`, `mesh_frequency`, `dispersion_factor`, `DispersionCorrection`,
  and the **`solve_dwm_3d`** 3D grid solver (junction-pressure scattering,
  per-face IIR boundary reflection, double-buffered outgoing waves; raw
  `load64`/`store64` hot loop). 53 parity assertions in `tests/dwm.tcyr` + a
  solver benchmark `tests/dwm.bcyr` (near-linear cell scaling). Ported solo in
  two sub-bites. `DWM_`-prefixed constants + `dwm_band_energies` avoid
  flat-namespace clashes with the co-compiled `fdtd`. (Rust's 37³
  first-axial-mode test omitted for routine-suite runtime.)

- **L4 batch (diffuse + diffraction)** — `diffuse` (stochastic diffuse-rain ray
  tracing: fibonacci_sphere, inline `_diffuse_`-prefixed xorshift64, per-band
  late-reverb collection via the `ray` API; **2306** loop-expanded assertions)
  and `diffraction` (UTD/BTM edge diffraction; 17 assertions). Third parallel
  workflow (2 worktree-isolated agents), integrated + independently re-verified
  in main; fmt + lint clean, zero cleanup. `beam` (L4) is now unblocked.

- **impulse + beam** — `impulse` (RT60 estimators — Sabine/Eyring/shoebox/
  Fitzroy/Kuttruff; `ImpulseResponse` with Schroeder energy-decay curve;
  `MultibandIr`; `generate_ir` combining image-source early reflections with
  diffuse-rain late reverb; 30 assertions) and `beam` (volumetric beam tracing;
  43 assertions). Fourth parallel workflow (2 worktree-isolated agents),
  integrated + independently re-verified in main; fmt + lint clean, zero cleanup.
  `impulse` is the first module to co-compile `image_source` + `diffuse`
  (verified collision-free beforehand). Unblocks `analysis`, `coupled`, `wav`.

- **analysis + coupled + wav** — `analysis` (room-acoustics metrics: C50/C80,
  D50, EDT, G, ts, LF, IACC, STI per ISO 3382-1 + IEC 60268-16; 48 assertions),
  `coupled` (multi-room energy exchange / double-slope decay; 7), `wav` (16-bit
  PCM RIFF/WAVE export built in an **in-memory byte buffer** via `store8` +
  little-endian encoding — no file-I/O syscalls; 16). Fifth parallel workflow
  (3 worktree-isolated agents), integrated + independently re-verified; fmt +
  lint clean, zero cleanup. `binaural` is now unblocked.
- **logging** — `src/logging.cyr`. Real **sakshi-backed** diagnostic logging
  (not a stub): `logging_init` (WARN) / `logging_init_verbose` (TRACE) /
  `logging_set_level`, and `goonj_log_{fatal,error,warn,info,debug,trace}`.
  Verbose mode for error-locating diagnosis; runtime level gating verified. 11
  assertions.

- **binaural + integration (dhvani, kiran, soorat)** — the final module batch.
  `binaural` (HRTF spatialization: nearest-pair direction lookup, per-reflection
  spatialized stereo IR, stereo WAV export; 12), and the three consumer
  integration APIs `dhvani` (convolution-reverb IR handoff; 5), `kiran`
  (occlusion queries; 6), `soorat` (visualization data; 16). Sixth parallel
  workflow (4 worktree-isolated agents), integrated + independently re-verified;
  fmt + lint clean, zero cleanup. **This completes the Rust → Cyrius port: all
  37 modules, 3585 parity assertions across 36 suites, all green.**

### Changed
- Toolchain pin **6.3.12 → 6.3.14** (`cyrius.cyml`); stdlib re-vendored. No
  source changes required — all 3585 assertions stay green. **Pin held at
  6.3.14** deliberately even though the `cycc` wrapper has since drifted to
  6.3.16 (drift warning is benign; builds work).

### Changed — port-wide conventions
- **f32 → f64** throughout — hisab's `HVec3` is f64-only.
- **Rust enums with String payloads → integer error codes**.
- **`hisab::Vec3` → hisab `HVec3`** (consumed via the `dist/hisab.cyr` bundle).

### Breaking
- Entire public API moves from Rust to Cyrius. Rust consumers stay on the
  1.4.x line; Cyrius consumers target 2.0.0. The port itself is complete; what
  remains is per-consumer migration as each Cyrius consumer ports up the stack —
  see the port audit.

## [1.4.3] - 2026-05-01

Third rung of the v1.4.x ladder: dispersion characterization and a
first-order correction for the 3D rectilinear DWM. Public additions
only — the solver itself is untouched. After this rung the only
remaining ladder item is consumer-demand-gated (triangular meshes).

### Added
- **dwm: dispersion characterization + first-order correction** —
  three new public items in `goonj::dwm`:
  - `mesh_frequency(&DwmConfig) -> f32` — the `c/(2·Δx)` upper-limit
    frequency above which the 3D rectilinear lattice can't resolve waves.
  - `dispersion_factor(&DwmConfig, frequency_hz) -> f32` — returns
    `f_sim / f_true` for axis-aligned propagation by inverting the
    dispersion relation `sin(ω_sim·Δt/2) = sin(ω_true·Δt·√3/2) / √3`;
    `1.0` at DC, drops monotonically toward the mesh frequency, `0.0`
    above it.
  - `DispersionCorrection { b0, b1 }` — a 2-tap FIR
    `y[n] = b0·x[n] + b1·x[n−1]` calibrated to keep DC gain at 1.0 and
    boost magnitude by a target factor at the half-mesh frequency.
    Constructors `for_config(&DwmConfig)` (default 5% boost),
    `calibrated(&DwmConfig, boost)` (custom), and `passthrough()`
    (identity). `apply(&self, &mut [f32])` runs the FIR in-place,
    iterating backwards so `x[i−1]` isn't clobbered by the
    just-written `y[i]`.

  Documented as a *first-order* correction: it boosts magnitudes at the
  upper octaves to compensate the dominant low-pass tilt of DWM
  dispersion. A paper-faithful Savioja IDWM all-pass phase equalizer is
  out of scope for v1.4.3 — `dispersion_factor` is provided so callers
  who need finer correction can design their own filter.

  Tests: mesh-frequency endpoint, dispersion factor at DC / mid-mesh /
  above-mesh, FIR DC gain unity, FIR boosts target frequency by the
  calibrated amount (≤5% error), passthrough identity, empty / single-
  sample signals, serde roundtrip. Benchmark
  `dwm/dispersion_correct_22kHz_1s`: 11.2 μs for a 22050-sample buffer
  (~2 GFLOPS effective).

### Stats
- 34 modules, 34 benchmarks (+1: `dwm/dispersion_correct_22kHz_1s`),
  **525 tests** passing (518 unit + 6 integration + 1 doc) — up from
  513 at v1.4.2
- DWM solver bench unchanged at ~72 ms — the correction is a separate
  post-process and doesn't touch the inner loop
- All six gates clean: `cargo fmt --check`,
  `cargo clippy --all-features --all-targets -- -D warnings`,
  `cargo test --all-features`, `cargo audit`, `cargo deny check`,
  `RUSTDOCFLAGS="-D warnings" cargo doc --all-features --no-deps`

## [1.4.2] - 2026-05-01

Second rung of the v1.4.x ladder: per-band IIR boundary filters in DWM.
Behavioural upgrade only — the public API surface is unchanged from
v1.4.1, but boundary reflections now carry frequency dependence
fitted from `AcousticMaterial.absorption[band]` instead of collapsing
to a single average. The DWM-over-FDTD design dividend.

### Changed
- **dwm: per-band frequency-dependent impedance walls** — DWM boundary
  reflection upgrades from a scalar `R = √(1 − ᾱ)` to a per-face 1-pole
  IIR filter `H(z) = b0 / (1 − a1·z⁻¹)` fitted so that |H(0)| matches
  the material's reflection at 63 Hz and |H(π)| matches it at 8 kHz:
  `a1 = (R_low − R_high) / (R_low + R_high)`, `b0 = R_low · (1 − a1)`,
  with `a1` clamped to `(−0.99, 0.99)` for stability. Intermediate
  octave bands are interpolated by the IIR's natural frequency
  response — not least-squares-fit across all 8, but the 2-parameter
  fit captures the dominant low-vs-high tilt and is robust at endpoints
  (rigid → identity, fully-absorbing → zero).

  Carpet-like materials (high α at high freq, low α at low freq) yield
  `a1 > 0` (low-pass: high-freq content absorbed, low-freq content
  reflected). Glass-like materials (high α at low freq, low α at high
  freq) yield `a1 < 0` (high-pass: low-freq content absorbed). Tests
  `boundary_filter_carpet_attenuates_high_freq_more` and
  `boundary_filter_glass_attenuates_low_freq_more` validate both cases.

  Per-cell filter state is allocated per face (`ny·nz`, `nx·nz`, or
  `nx·ny` f32 values per face); ~15 KB total for a 30×25×20 grid,
  negligible. Source-side `DwmConfig` API is unchanged — same
  `wall_materials: WallMaterials` field, same builders. The behavioural
  upgrade is opt-in by virtue of using a material with non-flat
  band absorption.

  No regressions on the existing modal-frequency or asymmetric-walls
  tests. Bench `dwm/solve_30x25x20_50ms`: 72.9 ms (was 68.8 ms in
  v1.4.1; the per-cell IIR is one extra multiply-add per boundary cell
  per step, ~6% added cost for full per-band physics).

### Stats
- 34 modules, 33 benchmarks, **513 tests** passing (506 unit + 6
  integration + 1 doc) — up from 507 at v1.4.1
- Per-band filter validated: rigid → identity, fully-absorbing → zero,
  carpet → low-pass IIR (`a1 > 0`), glass → high-pass IIR (`a1 < 0`),
  all preset materials yield poles within the stable `(−0.99, 0.99)` range
- All six gates clean: `cargo fmt --check`,
  `cargo clippy --all-features --all-targets -- -D warnings`,
  `cargo test --all-features`, `cargo audit`, `cargo deny check`,
  `RUSTDOCFLAGS="-D warnings" cargo doc --all-features --no-deps`

## [1.4.1] - 2026-05-01

First rung of the v1.4.x ladder. Per-wall material assignment lands as a
single-bite breaking change to `DwmConfig`. No new modules, no algorithm
changes — just the shape of the boundary input. Migration path
documented inline below.

### Changed
- **dwm: per-wall material assignment (BREAKING)** — `DwmConfig` field
  `wall_absorption: f32` is replaced by `wall_materials: WallMaterials`,
  a new struct with one `AcousticMaterial` per face (`x_neg`, `x_pos`,
  `y_neg`, `y_pos`, `z_neg`, `z_pos`). Each face's reflection amplitude
  is `R = √(1 − ᾱ)` where ᾱ is that face's `average_absorption()`,
  clamped to `[0, 1]`. The solver precomputes the six reflection
  coefficients before the time loop, so the inner loop cost is
  unchanged (one multiply per boundary cell, same as v1.4.0).

  `WallMaterials::uniform(material)` clones a single material to all
  six faces. `WallMaterials::rigid()` constructs zero-absorption walls
  (the new `Default`). Builder helpers: `with_acoustic_material(&mat)`
  routes through `WallMaterials::uniform`; new
  `with_wall_materials(walls)` accepts a fully-populated struct.

  Tests `asymmetric_walls_drain_more_than_all_concrete` and
  `boundary_reflection_endpoints` (R=1 at α=0, R=0 at α=1) confirm
  per-face routing and the energy-correct convention. Out-of-range
  absorption (e.g. direct field-construct an `AcousticMaterial` with
  α > 1, bypassing `AcousticMaterial::new` validation) is clamped
  silently inside `boundary_reflection`.

  Bench `dwm/solve_30x25x20_50ms`: 68.8 ms (was 76 ms in v1.4.0;
  precomputing the six reflection coefficients is marginally cheaper
  than the old single-coef-with-branches path).

  Migration: replace `wall_absorption: 0.0` with
  `wall_materials: WallMaterials::rigid()`. Replace `wall_absorption: α`
  with `wall_materials: WallMaterials::uniform(material_with_alpha)` or
  build a `WallMaterials` directly. The `with_acoustic_material(&mat)`
  helper signature is unchanged.

### Stats
- 34 modules, 33 benchmarks, **507 tests** passing (500 unit + 6
  integration + 1 doc) — up from 503 at v1.4.0
- All formulas validated against Smith CCRMA, Van Duyne & Smith 1993,
  Wayverb (reuk)
- All six gates clean: `cargo fmt --check`,
  `cargo clippy --all-features --all-targets -- -D warnings`,
  `cargo test --all-features`, `cargo audit`, `cargo deny check`,
  `RUSTDOCFLAGS="-D warnings" cargo doc --all-features --no-deps`
- DWM bench `dwm/solve_30x25x20_50ms`: 68.8 ms (was 76 ms at v1.4.0;
  precomputing six reflection coefficients trims the inner-loop
  branches the v1.4.0 single-coef path had)

## [1.4.0] - 2026-05-01

3D wave-based room acoustics via Digital Waveguide Mesh. Single new
module (`dwm`) shipped across two bites — core solver with rigid walls,
then scalar absorbing walls + `AcousticMaterial` bridge. Carved out from
v1.3.0 because DWM is the largest of the wave-based items and warranted
its own release cycle. Per-wall material assignment, per-band impedance
walls, and dispersion correction are planned as the v1.4.x ladder (see
`docs/development/roadmap.md`); the user will green-light each rung
explicitly, none are committed in advance.

### Added
- **dwm: scalar absorbing walls** — `DwmConfig` gains a `wall_absorption: f32`
  field (`0.0` = rigid Neumann, `1.0` = fully absorbing) applied uniformly
  at every face. Boundary update now scales the reflected outgoing wave
  by `R = √(1 − α)` so reflected-energy fraction equals `1 − α` per the
  standard acoustics convention. New builder helper
  `DwmConfig::with_acoustic_material(&AcousticMaterial)` pulls
  `material.average_absorption()` (mean of the 8 ISO octave-band
  coefficients) and clamps to `[0, 1]`. Out-of-range `wall_absorption`
  values are clamped silently. Tests confirm absorbing walls reduce
  field energy vs. rigid (carpet < concrete < rigid by RT60-ordering).
  No bench regression — boundary scaling is one multiply per boundary
  cell, ~5% of nodes. (Bite 2 of v1.4.0; v1.4.1 will replace the scalar
  with `[AcousticMaterial; 6]` for per-wall material assignment.)

- **dwm** — 3D rectilinear Digital Waveguide Mesh per Smith / Van Duyne &
  Smith. New module exposes `DwmConfig`, `DwmSource` (with `gaussian_pulse`
  constructor), `DwmReceiver`, `DwmResult`, `solve_dwm_3d`, and
  `required_dx(sample_rate, c)` helper. Each grid node is a `K = 6`-port
  scattering junction (±x ±y ±z); outgoing-wave buffers are rotated each
  step in a `node × K` flat layout. Pressure `p = (2/K)·Σ incoming`,
  outgoing `out_i = p − in_i`. Rigid Neumann walls implemented by
  reflecting a node's own outgoing wave back as the incoming wave at
  boundary faces.

  The 3D rectilinear lattice imposes `Δx = c · Δt · √3`. The solver
  validates the user's `dx` against this — `tracing::warn` if deviation
  exceeds 1%, empty result if it exceeds 10%. Source is transparent
  (additive into junction pressure); a hybrid-crossover convenience
  `dwm::band_energies` re-exports `fdtd::band_energies` so DWM plugs into
  `hybrid::blend_results` exactly like FDTD does.

  Modal-frequency validation: a 1 m³ rigid box's first axial mode at
  c/(2L) ≈ 171.5 Hz lands in the 63–500 Hz octave bands as expected
  (test uses a band-limited Gaussian to avoid pumping the lossless
  mesh-frequency dispersion modes). Memory bounded by
  `MAX_GRID_CELLS = 4·10⁶`. Benchmark `dwm/solve_30x25x20_50ms`: 76 ms
  for a 15 000-node grid × 1102 time steps at 22.05 kHz (~11 GFLOPS
  effective). References: Smith (Stanford CCRMA), Van Duyne & Smith
  ICMC 1993, Wayverb (reuk).

### Stats
- 34 modules (1 new: `dwm`), 33 benchmarks (1 new: `dwm/solve_30x25x20_50ms`),
  **503 tests** passing (496 unit + 6 integration + 1 doc) — up from
  479 at v1.3.0
- All formulas validated against peer-reviewed references (Smith CCRMA
  online, Van Duyne & Smith 1993, Wayverb)
- All six gates clean: `cargo fmt --check`,
  `cargo clippy --all-features --all-targets -- -D warnings`,
  `cargo test --all-features`, `cargo audit`, `cargo deny check`,
  `RUSTDOCFLAGS="-D warnings" cargo doc --all-features --no-deps`
- No regressions on existing benches — DWM bench held at ~77 ms across
  bites 1 and 2 (boundary scaling cost negligible)

## [1.3.0] - 2026-05-01

Wave-based methods + emerging algorithms. Four new modules — Dark Velvet
Noise reverb, acoustic metamaterials, GFPE outdoor terrain propagation,
and a 2D FDTD modal solver — each landed as its own commit through the
work loop. Digital Waveguide Mesh was carved out into v1.4.0.

### Added
- **fdtd** — 2D explicit finite-difference time-domain solver per
  Botteldooren 1995. New types: `FdtdConfig`, `FdtdSource` (with
  `gaussian_pulse(...)` constructor), `FdtdReceiver`, `FdtdResult`
  (per-receiver pressure traces + final pressure-field snapshot).
  Standard 5-point Laplacian + leapfrog update, rigid (Neumann) walls
  via single-row mirror. CFL `c·Δt/Δx ≤ 1/√2` enforced — solver
  early-returns empty on violation rather than diverging silently.
  Memory bounded by `MAX_GRID_CELLS = 4·10⁶` and `MAX_TIME_STEPS = 10⁶`.
  Plugs into `hybrid::blend_results` via the new `band_energies(signal,
  sample_rate)` helper, which evaluates Goertzel at each ISO octave
  centre to yield a `[f32; NUM_BANDS]` energy vector. Modal-frequency
  validation: a 2 m × 2 m rigid box's first axial mode (c/(2L) ≈ 86 Hz)
  lands in the 63–250 Hz bands as expected. Benchmark
  `fdtd/solve_40x40_50ms`: 1.13 ms (40×40 grid × 1102 time steps at
  22.05 kHz). Reference: Botteldooren, JASA 98(6), 1995.
- **gfpe** — Green's Function Parabolic Equation outdoor solver per Gilbert
  & Di 1993. Marches range by Δr in a 2D vertical (range × height) slice
  using direct (O(N²)) convolution against the parabolic-equation
  Green's function plus an image-source ground term. New types: `GfpeConfig`,
  `GfpeAtmosphere`, `GfpeTerrain` (range vs. ground-elevation polyline,
  linearly interpolated), `GfpeResult` (excess-attenuation field as
  row-major `Vec<f32>`). Inputs: source frequency / height, max range,
  max height, range/height steps, `propagation::GroundImpedance` (Miki
  complex form computed inline at a representative grazing angle), and
  a linear sound-speed gradient. Terrain handled as a staircase that
  zeros the field below the local ground elevation each range step —
  simple but captures the dominant "shadow behind hill" effect (test
  `hill_blocks_field_below_crest` asserts +∞ excess attenuation in the
  shadow column). Output is excess attenuation (dB) relative to 2D
  cylindrical free-field reference. Memory bounded by `MAX_GRID_CELLS`
  (10 M cells). Benchmark `gfpe/solve_100m_30m_500hz`: 374 μs for a
  21-range × 30-height grid. Reference: Gilbert & Di, JASA 94(4), 1993.
- **metamaterial** — engineered acoustic materials with frequency-dependent
  effective parameters. Three analytical models — `NegativeStiffness`,
  `NegativeDensity`, `DoublyNegative` — driven by a Drude–Lorentz
  `LorentzianResonance` (centre, plasma, damping, background_value) plus
  a `LookupTable` form for manufacturer absorption datasheets. Each
  variant produces an 8-band absorption profile via a bulk-impedance
  approximation `α = 1 − |R|²` with `R = (Z_eff − Z₀)/(Z_eff + Z₀)` and
  `Z_eff = √(ρ_eff·K_eff)` against air at Z₀ ≈ 413 rayls. Convenience
  constructor `LorentzianResonance::with_dc_value` lets callers specify
  the DC value directly instead of the canonical Drude–Lorentz
  background. Outputs convert to `AcousticMaterial` via
  `to_acoustic_material(name, scattering)` so a metamaterial panel
  plugs into the existing ray / IR pipeline as a wall. Benchmark
  `metamaterial/absorption_bands_negstiff`: 211 ns. References:
  Liu 2000, Fang 2006, Yang 2008, Lee 2010.
- **dark_velvet_noise** — Fagerström et al. 2024 reverb synthesis from
  sparse stochastic pulse sequences. New module exposes `DvnConfig`,
  `DecayEnvelope::{Exponential, PiecewiseDb}`, and
  `synthesize_dvn_ir(&config) -> Vec<f32>`. Supports non-exponential
  decay shapes (e.g. coupled-room double-slope) via piecewise-linear-dB
  breakpoints and "dark" tail coloration via a time-varying 1-pole
  low-pass interpolated from `coloration_initial_cutoff_hz` to
  `coloration_final_cutoff_hz`. RT60 recovery within the paper's 4%
  budget (regression test asserts `< 4%`). Benchmark
  `dvn/synthesize_2s_2khz_density`: 165 μs for a 2-second 48 kHz IR
  (~290× real-time, ~15× faster than `impulse::generate_ir`).

### Stats
- 33 modules (4 new), 32 benchmarks (4 new), **479 tests** passing
  (472 unit + 6 integration + 1 doc) — up from 427 at v1.2.1
- All formulas validated against peer-reviewed references (Botteldooren
  1995, Gilbert & Di 1993, Liu 2000 / Fang 2006 / Yang 2008 / Lee 2010,
  Fagerström 2024)
- All six gates clean: `cargo fmt --check`,
  `cargo clippy --all-features --all-targets -- -D warnings`,
  `cargo test --all-features`, `cargo audit`, `cargo deny check`,
  `RUSTDOCFLAGS="-D warnings" cargo doc --all-features --no-deps`
- No regressions on existing benches — STI 3.62 ms, image-source/diffuse
  rain / IR generation all within noise of v1.2.1

## [1.2.1] - 2026-05-01

Dependency bump release. Picks up the **hisab v1.0** stable line (we had
been running on the pre-v1 `0.24` series since project inception) and
brings the rest of the supply chain to current. Added supply-chain
checks to the cleanliness gates.

### Changed
- **deps** — `hisab 0.24 → 1.4` (first stable major). No goonj-side API
  changes required: every `hisab::Vec3`, `hisab::geo::Bvh`, and
  `hisab::geo::Ray` call site recompiles unchanged against v1.4.
- **deps** — `criterion 0.5 → 0.8`. Replaced the now-deprecated
  `criterion::black_box` import with `std::hint::black_box` in
  `benches/benchmarks.rs` (criterion 0.8 removes the re-export).
- **deps** — pinned minimum patch versions: `serde 1.0.228`,
  `thiserror 2.0.18`, `tracing 0.1.44`, `tracing-subscriber 0.3.23`,
  `serde_json 1.0.149`. No behaviour change; tightens the floor so
  `cargo audit` runs against a known-good baseline.

### Added
- **CI/dev gates** — `cargo audit` and `cargo deny check` are now part
  of the documented P(-1) and Working-Loop cleanliness sweeps. Both run
  clean on the new lockfile (91 transitive crates, 0 advisories,
  licenses ok, bans ok, sources ok). The existing `deny.toml` allowlist
  (GPL-3.0-only, MIT, Apache-2.0, Unicode-3.0) covers the v1.4 hisab
  tree without modification.

### Stats
- 411 tests passing (404 unit + 6 integration + 1 doc), 28 benchmarks
- All benchmarks hold within noise vs. v1.2.0 (e.g. `analysis/sti`
  3,624,973 ns → 3,621,627 ns) — no regression from the dep bump
- All six gates clean: `cargo fmt --check`,
  `cargo clippy --all-features --all-targets -- -D warnings`,
  `cargo test --all-features`, `cargo audit`, `cargo deny check`,
  `RUSTDOCFLAGS="-D warnings" cargo doc --all-features --no-deps`

## [1.2.0] - 2026-05-01

Final P(-1) scaffold-hardening pass before opening v1.3 feature work. No
new public API; all changes are internal correctness / performance fixes.

### Performance
- **analysis** — `sti_estimate`: hoisted the broadband MTI computation out
  of the per-band loop. The same broadband IR was being reduced 7× with
  identical inputs and outputs; the result is now computed once and
  broadcast to `band_mti`. Benchmark: `analysis/sti` 28,751,483 ns →
  3,624,973 ns (−87%, **~7.9× faster**). Formula identity preserved:
  `Σαₖ·MTI − Σβₖ·√(MTIₖ·MTIₖ₊₁)` collapses to `(Σαₖ − Σβₖ)·MTI` when
  all bands share a value, exactly as before.

### Fixed
- **diffusion** — `solve_diffusion_2d` now also early-returns when
  `speed_of_sound <= 0.0`. Previously a zero/negative speed propagated
  into `d_coeff = c · mfp / 3`, leaving `dt_max = dx² / 0` to flow
  through `min(config.dt)` and producing a degenerate-but-running
  simulation. Added a regression test.
- **integration/dhvani** — removed dead `_surface_area` binding in
  `generate_dhvani_ir`; per-band Sabine RT60 already pulls absorption
  area directly from `wall.area()`.
- **scripts/bench-history.sh** — pass `--all-features` so feature-gated
  benchmarks (`wav/export_48k_2s`, `binaural/generate_ir_shoebox`)
  actually compile. The script silently failed on these benches after
  those features were added in v0.2.0 / v1.1.0.

### Stats
- 411 tests passing (404 unit + 6 integration + 1 doc), 28 benchmarks, 30 modules
- New regression test: `diffusion::tests::diffusion_zero_speed_of_sound_returns_empty`
- All formulas remain verified against ISO/IEC and peer-reviewed sources
- `cargo fmt`, `cargo clippy --all-features --all-targets -- -D warnings`,
  `RUSTDOCFLAGS="-D warnings" cargo doc --all-features --no-deps` all clean

## [1.1.1] - 2026-03-29

### Changed
- **license** — GPL-3.0 → GPL-3.0-only across Cargo.toml, README, CLAUDE.md, deny.toml

## [1.1.0]

### Added
- **bridge** — cross-crate primitive-value bridges for pavan (wind attenuation, Doppler, effective speed of sound), badal (air absorption from weather, speed of sound, pressure conversion), ushma (absorption temperature scaling, sound speed gradient), bijli (EM resonance coupling, piezoelectric acoustic power)
- **underwater** (feature-gated) — Mackenzie ocean sound speed, Francois-Garrison seawater absorption, Hamilton seabed sediment model (sand/silt/clay/rock), Rayleigh bottom reflection, Eckart sea surface scattering

### Tier 1–3 Accuracy & Standards
- **8 octave bands** (63–8000 Hz), full ISO 9613-1 atmospheric absorption, Miki ground impedance
- **IEC 60268-16:2020 STI** with correct α_k/β_k redundancy weights
- **ISO 3382-1**: EDT, G, ts, LF, IACC, octave-band filtering
- **Fitzroy RT60** + Kuttruff correction, full UTD wedge diffraction (K-P 1974)

### Tier 2 Features
- Wall transmission (mass law + Davy), source directivity, portal propagation
- 1st/3rd-order Ambisonics (SN3D/ACN), coupled rooms, vector scattering
- FDN reverb (zero-allocation Householder), JCAL porous materials

### Tier 3 Features
- Beam tracing, acoustic radiosity, 2D diffusion equation solver
- ISO 9613-2 outdoor (barrier, foliage, meteorological, ground)
- Hybrid frequency crossover, UDFA filter-based diffraction

### Correctness (P(-1) hardening)
- Ambisonics ACN 10/14 SN3D factor: `sqrt(15/2)/2` → `sqrt(15)/2`
- Coupled rooms: amplitude rate (6.908) → energy rate (13.816) for gamma
- STI: correct IEC 60268-16:2020 formula `STI = Σ(α_k×MTI_k) − Σ(β_k×√(MTI_k×MTI_{k+1}))`
- C_met: `h_avg` → `h_s + h_r`, removed spurious squared factor
- UTD Fresnel argument: fixed N± computation per K-P 1974
- Miki model: corrected coefficients to 0.0699 / -0.1071
- FDN: zero-allocation `process_sample` (pre-allocated scratch buffer)
- Portal: two-stage inverse square `A/(4π×d₁²×d₂²)`

### Security
- Capped image-source max_order (20 shoebox / 6 general)
- Capped diffusion grid (2000×2000), radiosity patches (100/wall)
- Overflow-safe WAV data size, IR generation capped at 10min@192kHz

### Stats
- 378 tests, 28 benchmarks, 29 modules
- All formulas verified against references (ISO 9613-1, IEC 60268-16:2020, Miki 1990, K-P 1974, Mackenzie 1981, Francois-Garrison 1982, Hamilton 1980)

## [1.0.0] - 2026-03-25

Security hardening, correctness fixes, and documentation pass for v1.0.0 freeze.

### Security
- Capped `max_order` to 20 (shoebox) / 6 (general) to prevent O(n³) / O(W^N) DoS
- Added overflow-safe WAV data size calculation (`checked_mul` + `try_from`)
- Capped IR generation to 10min @ 192kHz max to prevent OOM
- Capped atmospheric trace to 1M iterations to prevent infinite loops

### Correctness
- Fixed `eyring_rt60` at absorption=1.0 → returns 0 (anechoic), not infinity
- Added module-level docs on `ray.rs`
- Documented shoebox normal convention (outward-facing)
- Added capacity hints for image source, atmospheric trace Vecs

### Documentation
- Zero `missing_docs` warnings — all public types, functions, fields documented
- Architecture overview updated with data flow diagram and feature flag table
- Roadmap expanded with 30 research-backed future items across 4 tiers

### Stats
- 240 tests, 28 benchmarks, 97.58% coverage
- All v1.0.0 criteria met

## [0.2.0] - 2026-03-25

Full roadmap implementation: frequency-dependent ray tracing, IR generation, room analysis, and downstream integration.

### New Modules
- **image_source** — Allen & Berkeley image-source method for exact early specular reflections (shoebox + general rooms)
- **diffuse** — Stochastic ray tracing (diffuse rain) for late reverb tails with Fibonacci sphere distribution
- **analysis** — Room acoustics metrics: C50, C80, D50, STI estimation, absorption placement suggestions
- **wav** (feature-gated) — 16-bit PCM WAV export for mono and stereo impulse responses
- **binaural** (feature-gated) — Binaural IR generation with user-provided HRTF datasets
- **integration/dhvani** (feature-gated) — IR handoff for convolution reverb
- **integration/kiran** (feature-gated) — Real-time occlusion queries with BVH acceleration
- **integration/soorat** (feature-gated) — Visualization data structures (ray paths, pressure maps, mode patterns)

### Enhanced Modules
- **ray** — MultibandRay with per-band energy [f32; 6], RayBounce, RayPath, trace_ray scene tracer, BVH-accelerated trace_ray_bvh
- **room** — Wall::aabb(), RoomGeometry::build_bvh(), AcceleratedRoom with cached BVH
- **impulse** — IrConfig, MultibandIr, generate_ir() combining image-source + diffuse rain
- **propagation** — WindProfile, TemperatureProfile, GroundImpedance, atmospheric ray tracing with Snell's law refraction, Delany-Bazley ground reflection

### Audit Hardening
- Removed all `unwrap()` from library code (replaced with `is_none_or`)
- Added `#[inline]` on hot-path functions: ray intersection, reflection, PRNG — 9–18% speedup
- Eliminated 384KB allocation in STI estimation (compute h² on-the-fly)
- Added Vec pre-allocation with capacity hints
- Added edge-case guards: zero rays, zero speed_of_sound, empty geometry
- Fixed `suggest_absorption_placement` to use `target_rt60` parameter

### Stats
- 216 tests (209 unit + 6 integration + 1 doc)
- 21 criterion benchmarks with history tracking
- All cleanliness checks passing (fmt, clippy, audit, deny)

## [0.1.0] - 2026-03-24

Initial scaffold with real physics implementations.

### Modules
- **error** — GoonjError with 5 non-exhaustive variants
- **material** — AcousticMaterial with frequency-dependent absorption, 7 presets
- **propagation** — speed_of_sound, inverse_square_law, atmospheric_absorption, doppler_shift, dB SPL conversion
- **room** — Wall, RoomGeometry, AcousticRoom, shoebox constructor
- **impulse** — ImpulseResponse, sabine_rt60, eyring_rt60, energy_decay_curve
- **ray** — AcousticRay, RayHit, ray_wall_intersection, reflect_ray
- **diffraction** — edge_diffraction_loss, is_occluded, diffraction_path_extra
- **resonance** — room_mode, axial_modes, all_axial_modes, schroeder_frequency, modal_density
