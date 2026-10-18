# A2 stable release candidate — 18 October 2026

**Status: release candidate (RC), not a final certified release.** This page describes the **supplied VectorPath-RVV A2 stable / optional Stage 2 ZIP**, not an independently verified live GitHub tag. Native release acceptance is pending Test 106 on **both Cloud-V and EPCC**.

## Responsibility and source identity

- **VectorPath-RVV** is the simdjson-derived C++ engine and intended separately distributed implementation.
- **VLA-MethodLab** is the experiment, corpus, UI, remote execution and evidence environment. Its older `engine/` must remain pinned for historical Tests 101–105.
- The RC was consolidated from the same historical fork used in Tests 101–105. The pinned original source identity includes `src/simdjson.cpp` SHA-256 `fdaea284a48b30ab3e912e1cd3580e920fe186a229faabba97d9b24eed095e16` and `src/rvv/engines/engine_plan.h` SHA-256 `7ebd7d2f4606c9ed9db77bcced50371e669698e5278f1afc4e5369fc5b4e7f4e` **before** RC modifications. These are NOT the new patched-file checksums.
- Create a new immutable Git tag and checksum manifest only **after** final native validation. Until then, call it an RC and do not reuse historic source hashes to identify the RC binaries.

## Default configuration in the supplied RC

| Control | Stable RC setting | Source / reason |
|---|---|---|
| Adaptive plan level | `SIMDJSON_RVV_ADAPTIVE_V2_LEVEL=2` | A2 classifier |
| Minimum adaptive size | `SIMDJSON_RVV_ADAPTIVE_V2_MIN_BYTES=16384` | 16 KiB, empirically selected |
| Quick prefix | `SIMDJSON_RVV_ADAPTIVE_V2_QUICK_BYTES=512` | Classification prefix |
| Packed writer / escape / quote / shift | disabled by default | Previously observed negative performance cases |
| Backend selection | RVV-VLA preferred when RVV-VLA and RVV-VLS are both available | Same family as benchmarked A2 |
| Normal Stage 2 decoder | original stable path | No unconditional Stage 2 promotion |
| `SIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN` | `0` (off) | Experimental adjacent simple escape loop |
| `SIMDJSON_VECTORPATH_STAGE2_NL4` | `0` (off) | Experimental four-pair `\\n` specialization |

The adaptive and packed settings are in `src/rvv/engines/engine_plan.h`. Stage 2 compile-time options are in `src/generic/stage2/stringparsing.h`. Both experimental flags are **off unless explicitly set to 1**. `NL4=1` requires `SIMPLE_RUN=1`; the source rejects invalid combinations. Legacy flags remain available for separate research builds; their presence is not a recommendation for production.

## Build variants without modifying the RC source

Create independent build directories or compilation units and apply these **definitions to the whole `simdjson.cpp` compilation**, not only a benchmark client.

```text
STABLE:      -DSIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN=0 -DSIMDJSON_VECTORPATH_STAGE2_NL4=0
SIMPLE_RUN:  -DSIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN=1
NL4:         -DSIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN=1 -DSIMDJSON_VECTORPATH_STAGE2_NL4=1
```

The stable build uses these `0` settings by default even when the explicit `-D` switches are omitted. When targeting native RISC-V, the benchmarked A2 class uses `-O3 -march=rv64gcv -mabi=lp64d` and the `rvv` implementation, with `rvv_vls` disabled for a strict same-backend comparison. Compiler-specific toolchain configuration is required.

## Source distribution

The supplied RC refreshes `src/`, `include/` and the **generated** `singleheader/`. Verify the single-header artifacts match the normal source build and do not copy a stale single-header from the earlier development snapshot. Compilation and local x86 fallback checks were performed; these are **not native RVV test evidence**.

## Release gate — do not skip

1. **Native correctness:** pinned 18 original public JSON, JSONTestSuite including negatives and implementation-dependent cases, UTF-8 / Unicode / surrogate handling, streaming and On-Demand paths; compare normal and single-header builds.
2. **Same-machine A/B:** compare `VP_STABLE` to the original `A2_ORIGINAL` with identical compiler, flags, CPU and inputs on each machine. The independent official 5.0.4 **fallback** baseline is context, not the same-backend gate.
3. **Predeclared public gate:** file-equal geomean `VP_STABLE / A2_ORIGINAL ≥ 0.995x` over the **18 original public documents**, and investigate/reject any document below `0.980x` as specified by Test 106. Check separate tiny valid JSONTestSuite and escape-stress strata; never combine them into a single headline score.
4. **Optional Stage 2**: promote only after conformance, public non-regression and convincing results on independent **real escaped** JSON on both machines. Dense homemade strings alone are insufficient.
5. **Freeze:** record real RC commit and binary hashes, raw logs, compiler versions, two machine reports and known limits; tag, then avoid extra tuning before publication.

Test 106 is the short, **two-hour measurement** release comparison. Compilation and Slurm queueing are extra. See the MethodLab [Test 106 validation](https://github.com/MA-Gustave/vla-methodlab/wiki/Test-106-Release-Validation) and this wiki's [Native benchmarks](Native-Benchmarks) and [Known limitations](Known-Limitations-and-Status).
