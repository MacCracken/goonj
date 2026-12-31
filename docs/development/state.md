# goonj — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures
> (durable); this file is **state** (volatile).

## Version

**2.4.1** — two repairs that kiran asked for. A room's volume is what its walls enclose, and the
reverberation functions use it, which departs from Rust 2.1.3 for closed rooms that aren't boxes
([ADR-0014](../adr/0014-the-volume-that-the-walls-enclose.md)). What a game builds while it runs has
constructors that take an `Allocator` and answer 0 when it refuses
([ADR-0015](../adr/0015-constructors-that-answer-a-refusal.md)). No result moves for a box or an open
room. Same pins, and the same floors for consumers.

**2.4.0** — toolchain 6.7.18 → **6.7.24**, hisab 3.5.0 → **3.6.0**, sakshi 2.5.10 →
**2.7.1**. Two results change, and both depart from Rust 2.1.3. A level or turning
atmospheric ray follows the curvature of the air, so it comes back down, and a layer too
fast to enter reflects it
([ADR-0011](../adr/0011-a-turning-ray-follows-the-curvature.md)). Dry air absorbs
([ADR-0012](../adr/0012-dry-air-absorbs.md)). Vecs of known length are allocated once, and
goonj gives the same results inside a caller's allocator scope
([ADR-0013](../adr/0013-known-lengths-and-zeroed-memory.md)). New `goonj_logging_init` and
`goonj_logging_init_verbose`. Consumers now need cyrius ≥ 6.7.21.

**2.3.2** — the grid solvers run in f32 and give Rust 2.1.3's bits, 1.5–3× faster
([ADR-0010](../adr/0010-f32-grids-match-rust.md)). Two name collisions fixed: `DH_SIZE`
against yukti's, which overran every `DhvaniIr` in dhvani's unit, and `LOG_*` against stdlib
`log`'s. hisab moves to **3.5.0**, sakshi becomes a stdlib leaf, and the BVH query keeps
nothing ([ADR-0009](../adr/0009-bvh-query-scratch-through-hisabs-scope.md)). Every FDTD,
DWM and diffusion result moves, to Rust's; nothing else does. Consumers now need
hisab ≥ 3.4.2.

**2.3.1** — first look at the consumers. `Fdn_delay_lines` is a vec of vecs again, after
naad's suite showed that 2.1.3 had changed what it returns, and `fdn_process_sample` gets
14% faster. No result moves.

**2.3.0** — SIMD on the grid solvers: the DWM solver goes from about 15× behind Rust to
about 2×, FDTD from about 17× to 6×, and ray traversal gets faster too. No result moves
([ADR-0008](../adr/0008-row-kernels-for-grid-solvers.md)).

**2.2.1** — the allocation strategy: hot paths work in stack buffers, so a 1 s impulse
response leaves 1.1 MB behind where it left 3.6 MB, and ray paths run about 35% faster.
No result moves, across 172,180 compared cases
([ADR-0007](../adr/0007-stack-buffers-over-an-arena.md)).

**2.2.0** — retires `rust-old/`. No library code changed. A last comparison on valid
input agreed with Rust, six integration tests that were never ported joined the suites,
and every gate was proven in a tree without the oracle before it was deleted.

**2.1.3** — the P(-1) sweep: 172,076 hostile cases differenced against `rust-old/`, all
37 modules read against it, real fuzz targets, allocation fault injection. Fixes 21
out-of-bounds public accessors, a refused BVH build that silently removed every wall,
process aborts on non-finite input, and NaN and negative-count parity. `fdn_new`'s
9.3 GiB limit is down to an address-space requirement. Results on valid input do not
move. See [ADR-0004](../adr/0004-allocation-refusal-ends-the-process.md) and
[ADR-0005](../adr/0005-hostile-input-parity-and-recorded-gaps.md).

**2.1.2** — `cyrius audit` exits 0 for the first time: 217 public fns documented and
29 long lines wrapped, with no code change. The roadmap is rewritten forward.

**2.1.1** — toolchain 6.7.9 → **6.7.18**, hisab 3.4.0 → **3.4.1**, sakshi 2.5.8 →
**2.5.10**, each its project's newest tag. No source or API change, and no result
moved at value level. The consumer floor stays cyrius 6.7.2.

**2.1.0** — toolchain 6.6.20 → **6.7.9**, hisab 3.3.7 → **3.4.0**, sakshi 2.5.7 →
**2.5.8**. No source or API change, and no result moved at value level (5,808
primitive probes and five whole pipelines are bit-identical). It is a minor because
consumers now need **cyrius ≥ 6.7.2**.

**2.0.6** — toolchain 6.6.2 → **6.6.20**, hisab 2.22.1 → **3.3.7**, sakshi 2.5.1 →
**2.5.7**. Fixes the memory exhaustion that `f64_to` saturating at cyrius 6.6.8
opened in the FDTD/DWM gaussian pulses and bounds it in the FDN, with every
assertion green throughout
([ADR-0003](../adr/0003-f64-to-saturates-keep-bounding-in-f64.md)). A non-finite room
dimension through `fdn_new` cost about 9.3 GiB until 2.1.3; the 11.52M alternative is
measured there.

**2.0.5** — toolchain 6.5.35 → 6.6.2, hisab 2.11.2 → 2.22.1; documentation sweep.

**2.0.4** — closes out the `rust-old/` parity sweep: 7 behavioural divergences
fixed (DVN unsigned modulo, radiosity result aliasing, saturating step counts in
fdtd/dwm/diffusion, gfpe cap + negative index, `GOONJ_LOG`), 6 vacuous tests made
falsifiable, 3 dropped tests restored, and `error` given a suite.

**2.0.3** — fixes a regression 2.0.2 introduced in `generate_ir` (a negative or
NaN `max_time_seconds` allocated ~7.4 GB where Rust yields an empty IR). Found
by the `rust-old/` parity sweep, not by the hardening sweep that caused it.

**2.0.2** — **security / hardening**: 11 reachable P-1 defects fixed (4 SIGSEGV,
3 process aborts, 4 silently-wrong results), pinned by `tests/hardening.tcyr`.

**2.0.1** — toolchain + dependency refresh (pin 6.3.14 → 6.5.35, hisab → 2.11.2).

**2.0.0** (2026-06-30) was the port itself — goonj's Rust line shipped through
1.4.3 and the Cyrius rewrite is a major break.

### The Rust oracle

`rust-old/` (14,630 lines, 37 modules) served as the parity oracle through the port and
four follow-up sweeps, and left the tree at 2.2.0
([ADR-0006](../adr/0006-retire-rust-old-keep-its-bar.md)). The source stays readable at
tag `2.1.3`: `git show 2.1.3:rust-old/src/<module>.rs`. The `rust-old/src/x.rs`
citations in `src/` and `tests/` are deliberately kept and resolve at that tag.

Its other artifacts moved first:

- `rust-old/bench-history.csv` → [`../benchmarks/rust-bench-history.csv`](../benchmarks/rust-bench-history.csv),
  the frozen Rust baseline behind every Rust figure in the comparison doc.
- `rust-old/examples/basic.rs` → [`../../examples/basic.cyr`](../../examples/basic.cyr),
  the port's only runnable demo.
- `rust-old/tests/integration.rs` → [`../../tests/integration.tcyr`](../../tests/integration.tcyr).

## Toolchain

- **Cyrius pin**: `6.7.24` (in `cyrius.cyml [package].cyrius`) — moved
  deliberately at 2.4.0 (was `6.7.18`). The pin is still set on purpose: bump it
  as a decision, don't auto-chase `cycc` wrapper drift. hisab 3.6.0 pins 6.7.24 too,
  and 6.7.24 folds sakshi 2.7.1.
- **A toolchain bump can change results with the suite still green.** 2.0.6 is the
  worked case: run a value-level probe of the primitives on both pins, not only
  the tests. `tests/hardening.tcyr` now trips if `f64_to` moves again.
- **Bumping the pin needs a clean re-resolve.** `cyrius lib sync` re-locks at the
  new pin but skips undeclared leaves, so `cyrius deps` then refuses `lib/atomic.cyr`
  and `lib/result.cyr` as DISAGREE. It also leaves old commit rows in the lock, and
  `cyrius deps --verify` checks `lib/` against the lock, not against the pin. Delete
  `cyrius.lock` and any leaf a clean resolve drops, re-run `cyrius deps`, and diff
  `lib/` against `~/.cyrius/versions/<pin>/lib`. At 2.1.0 and 2.1.1 that was just
  `rm lib/*.cyr cyrius.lock; cyrius deps`, with no refusal and no `--relock`, and
  `cyrius deps --locked` (6.7.6) then confirmed `lib/` and the lock are what the tags
  resolve. The same at 2.4.0, which adds three leaves to `lib/`: `alloc_scope`, `cpuid`
  and `mmap`.
- **Read `docs/development/ecosystem-migration.md` at the new tag before bumping.**
  It lists what changes meaning at a pin. Dep guides list consumer-visible changes
  too, but check their floors against what goonj pulls in: hisab 3.4.x states 6.6.3
  for its own consumers, which never need sakshi, while goonj's real floor is 6.7.21, or 6.7.23 with hisab 3.6.0.
- **Formatting:** `cyrius fmt <file> --check` exits 1 on a file that is not canonical and
  names its first line. `--dry` does too. `cyrius fmt <file>` without a flag **rewrites the
  file in place**. (Measured on 6.7.24. On 6.5.35 both flags passed dirty files.)
  Project-wide, `cyrius audit`'s fmt section is the gate.
- Build: `cyrius build src/main.cyr build/goonj`
- Test: `cyrius test tests/<suite>.tcyr`

### Quality gates (`cyrius audit`)

| Gate | Status |
|------|--------|
| fmt   | ✅ clean (was FAIL / 23 files before the 2.0.1 re-canonicalisation) |
| lint  | ✅ clean (was 29 line-length warnings in `tests/` before 2.1.2) |
| docs  | ✅ complete (was 217 undocumented before 2.1.2) |
| tests | ✅ 46 suites green (37 parity + hardening + allocation + refusal + room_volume + integration + dwm_modal + namespace + 2 smoke) |
| namespace | ✅ no top-level goonj name is defined in the pinned stdlib (`scripts/check-namespace.sh`, 2.3.2) |
| bench | ✅ 17 suites green |

`cyrius audit` **exits 0** as of 2.1.2, for the first time. It fails on any lint
warning or undocumented public fn, so a non-zero exit is now a real signal. Note
that `tests/goonj.fcyr` counts toward the docs gate, so a glob over `.tcyr` and
`.bcyr` alone misses it. (Note the exit code is easy to lose: `cyrius audit > log; echo $?`
in a compound command reports the `echo`, not the audit.)

## Source

- Rust reference: 14,630 lines across 37 modules, readable at tag `2.1.3`.
- Cyrius port: `src/main.cyr` (smoke) + per-module `src/*.cyr` (library,
  validated via `tests/*.tcyr`, not included by the smoke binary — same
  layout hisab uses).

## Port progress

Per-module parity is tracked in [`port-audit.md`](port-audit.md). Summary:

**37 / 37 modules ported — PORT COMPLETE · 3689 parity assertions green across 37 suites.**

| Layer | Modules (✅) |
|-------|-------------|
| L0    | error (27), propagation (full, 97), resonance (15), ambisonics (20), scattering (211), dark_velvet_noise (18), logging (24, real sakshi + `GOONJ_LOG`) |
| L1    | material (65) |
| L2    | hybrid (20), directivity (19), metamaterial (51), room (10), fdn (14), gfpe (23), diffusion (7), fdtd (39), outdoor (28), portal (14), udfa (15), underwater (36), vibroacoustics (25), bridge (37) |
| L3    | radiosity (7), image_source (30), ray (277, +bench), dwm (54, +bench, +`dwm_modal`) — **L3 complete** |
| L4    | diffuse (2306), diffraction (17), beam (43), analysis (48) — **L4 complete** |
| L5    | impulse (30), coupled (7) — **L5 complete** |
| L6    | wav (16), binaural (12), integration: dhvani (5), kiran (6), soorat (16) — **L6 complete** |
| pending | none — all 37 modules ported |

Per-module detail in [`port-audit.md`](port-audit.md). Benchmarks in
[`../benchmarks/results.md`](../benchmarks/results.md). Toolchain: cyrius **6.7.24**.

## Tests

One `tests/<module>.tcyr` suite per ported module — including `error` as of
2.0.4, whose Rust tests had covered only the `Display` impl and the `Result`
alias (both dropped by design), leaving it the one module without a suite. Each
suite is ported one-for-one from its module's Rust `#[test]` blocks, minus serde
round-trips (no serde in Cyrius). **37 suites, 3689 assertions, all green.** Run
one with `cyrius test tests/<module>.tcyr`.

Nine suites sit outside that per-module set, bringing the totals to
**46 suites / 4131 assertions**:

- **`hardening.tcyr`** (172) — every P-1 defect from the 2.0.2 sweep, the 2.0.3 IR
  sample-count contract, the 2.0.6 `f64_to` and NaN-vertex cases, the 2.1.3 sweep, the
  2.2.1 stack-escape checks and allocation budgets, the golden hashes (Rust 2.1.3's for the
  grids from 2.3.2), the 2.3.1 FDN line shape, the 2.3.2 BVH query scratch, and the f32
  row kernels.
  Runs against the shipped `dist/goonj.cyr`, so it also proves each repair reached the
  bundle. A real regression suite: it SIGSEGVs or aborts against 2.0.1 and 2.1.2.
- **`allocation.tcyr`** (64) — ADR-0013's two halves. Each of 12 groups of functions gives
  the same bits inside an allocator scope whose memory is full of 0xA5 as outside one, and
  every vec of known length leaves no more behind than its own elements. 13 fail against
  2.3.2 on the same toolchain.
- **`refusal.tcyr`** (112) — ADR-0015's constructors, with an allocator that refuses each request in
  turn, alone and with all that follow. They answer 0 and keep nothing, and unrefused they build what
  the constructors without `_a` do, bit for bit, though every block arrives full of 0xA5.
- **`room_volume.tcyr`** (50) — ADR-0014's volumes, against rooms whose volume is known from geometry,
  and the five functions that depend on it.
- **`integration.tcyr`** (9) — the six cross-module tests from `rust-old/tests/integration.rs`,
  run against the shipped bundle.
- **`dwm_modal.tcyr`** (4) — the DWM solver's only physics-correctness check
  (first axial mode dominates). Split out because it runs ~15 s.
- **`namespace.tcyr`** (18) — the bundle in a unit that also defines yukti's
  `DeviceHealthField`, stdlib `log`'s `LogLevel` and pravash's `logging_init`, after it, as
  a consumer's does. The `DhvaniIr` keeps its 88 bytes, logging keeps sakshi's levels, and
  `goonj_logging_init` stays goonj's. The build prints one duplicate warning, for the name
  the suite defines twice on purpose. 5 of the first 11 fail against 2.3.1.
- **`bundle.tcyr`**, **`goonj.tcyr`** — cross-layer and smoke.

For 2.4.1 every suite but `hardening.tcyr` was also run on aarch64 under qemu and on Windows under
wine: 45 passed on each. `hardening.tcyr` starts processes with `fork`, and builds for x86_64 Linux
only.

- **`tests/goonj.fcyr`** — 2,000 hostile cases across 13 target groups, with a fixed seed.
  It checks survival, not results, and fails any batch over 2 GiB resident. Run it with
  `--poison`, as CI does: about 15 s, peaking near 0.6 GiB.

The differential and fault-injection harnesses from 2.1.3 needed the Rust oracle and a
patched `alloc`, so they were not kept. ADR-0004 and ADR-0005 record what they found.

**`scripts/rust-parity/`** (2.3.2) compares the three grid solvers with `rust-old` at tag
2.1.3, value by value. It extracts the oracle from the tag into `build/` and needs cargo,
so it is not in CI; the golden hashes it produced are.

Six parallel workflows landed 30 of the 37 modules; the rest were ported solo.
Each batch was independently re-verified in main (tests + canonical-fmt diff +
lint) — that integration gate is the real one, not the agents' self-checks.
`logging` is real sakshi-backed logging, honouring `GOONJ_LOG` as the Rust
original did. `ray` and `dwm` carry hot-path benchmarks; 17 `.bcyr` suites exist
in total, recorded by `scripts/bench-history.sh`.

## Dependencies

Direct (declared in `cyrius.cyml`, locked in `cyrius.lock`):

- **stdlib** — syscalls, string, alloc, str, fmt, vec, io, args, assert,
  **math** (F64_* constants, clamp/min/max, exp/ln polyfills),
  **ganita** (transcendentals: pow/exp/ln/sin/cos/sqrt/acos/…), **fnptr**
  (`fncallN` indirect calls for the closure→callback pattern), **bench**
  (`bench_new`/`bench_run`/`bench_report` for `.bcyr` benchmarks), **simd**
  (`simd_has_avx2`, for the row kernels' 256-bit path), **sakshi** (2.7.1, for
  `logging`). sakshi came through hisab's `[deps.sakshi]` until hisab 3.4.2 dropped
  it, so from 2.3.2 goonj names the leaf itself.
- **hisab** 3.6.0 — math/geometry; consumed as the single `dist/hisab.cyr`
  bundle (HVec3 and friends). goonj calls 19 hisab functions, none of them
  `Result`-returning, and from 2.3.2 `hisab_alloc_scope` (ADR-0009), which needs
  hisab ≥ 3.4.2. The moves to 3.6.0 and to cyrius 6.7.24 changed no result: on 235,400
  values from 46 functions and six rooms, only the sign bit of 274 NaNs differs.

`cyrius.lock` holds hisab's commit row and the 35 vendored `lib/` hashes. sakshi's
commit row left at 2.3.2 when it became a leaf. `boxed`, `callback` and `tagged`
left at 2.0.6 with hisab's old 16-leaf sidecar, and `alloc_cx` and `poison` arrived
with 6.6.20.

`dist/goonj.deps` names four leaves: `syscalls`, `sakshi`, `simd` and `io`. From
cyrius 6.6.18 the sidecar holds only what the compile-verify proves, and everything
else reaches a consumer through hisab's own `# Requires` block. `sakshi` joined at
2.3.2, because hisab no longer brings it.

## Consumers

**A consumer of goonj 2.4.0 or 2.4.1 needs cyrius ≥ 6.7.21**, for `vec_with_capacity`
([ADR-0013](../adr/0013-known-lengths-and-zeroed-memory.md)), **and ≥ 6.7.23 with
hisab 3.6.0**, whose f32 functions need it. Measured on pins from 6.7.18 to 6.7.24, with
each hisab: below 6.7.23 hisab 3.6.0 does not compile; with 3.5.0, below 6.7.21, a program
that reaches `vec_with_capacity` does not build, and one that does not reach it builds with a
warning. From the floor up the results are equal. Take hisab 3.6.0 with it: from 6.7.21 on, hisab 3.5.0 lets a ray meet a box with a
NaN corner (hisab's changelog). goonj 2.1.0 to 2.3.2 needed 6.7.2.

**It needs hisab ≥ 3.4.2**, since 2.3.2. The BVH query calls `hisab_alloc_scope`
([ADR-0009](../adr/0009-bvh-query-scratch-through-hisabs-scope.md)), and against 3.4.1 the
build stops. A unit resolves one hisab, and the root's wins.

Nine repos declare `[deps.goonj]`, all at tag 2.3.2 (their manifests, 2026-12-24):

| Repo | Version | cyrius | hisab | goonj functions called |
|------|---------|--------|-------|------|
| naad | 2.3.5 | 6.7.18 | 3.5.0 | 33 |
| dhvani | 2.11.3 | 6.7.18 | 3.5.0 | 23 |
| soorat | 2.0.1 | 6.7.18 | through its deps | 19 |
| garjan | 2.8.0 | 6.7.18 | 3.5.0 | 0 |
| ghurni | 2.8.0 | 6.7.18 | 3.5.0 | 0 |
| prani | 2.3.3 | 6.7.18 | 3.5.0 | 0 |
| svara | 3.14.0 | 6.7.18 | 3.5.0 | 0 |
| hoosh | 3.0.1 | 6.7.24 | 3.6.0 | 0 |
| vansh | 0.2.0 | 6.7.24 | 3.6.0 | 0 |

The seven on 6.7.18 have to move their pin before they can take 2.4.0. None of the nine
calls a function whose result changed in 2.4.0 (grep, 2026-12-24). None was built against it.

**Derived accessors count as public here,** even where Rust's fields are private, and
consumers read them: naad's suite is how 2.1.3's `Fdn_delay_lines` change was found.
Before changing what one returns, search these repos as well as this one. naad's
`tests/bundle.tcyr` also reads goonj's `ERR_*` codes by name.

**Names are shared with every consumer's unit.** `scripts/check-namespace.sh <lib-dir>`
checks a consumer's bundles. Against dhvani's `lib/` it reported one name at 2.3.2,
`ERR_NONE`, which shravan also defines as 0. Against pravash 2.0.1's bundle it reports
`logging_init` ([issue](issues/2026-11-15-logging-init-collides-with-pravash.md)).

## Next

See [`roadmap.md`](roadmap.md). What remains is f32 on the ray paths. hisab 3.6.0 has the
vector it waited for, and not yet the ray, plane and BVH tests.

**Every language pattern is now proven** (f32→f64, hex literals, integer errors,
HVec3, manual layout, `Vec`, closures→fnptr+ctx, tuple→struct, bit-ops/xorshift,
caller-supplied randoms). Only **serde** is unhandled — and it's being dropped
(no consumer needs it yet).
