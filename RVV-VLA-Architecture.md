> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# RVV-VLA architecture

## Objective

The fork adds an experimental backend for the **RISC-V Vector Extension** with a **vector-length-agnostic** implementation style. VLA code is intended to adjust to the active vector length, instead of assuming one compile-time RVV-VLS width. This design goal still requires validation across actual VLENs and compilers.

## Structural map

| Source family | Role in this fork's source snapshot |
| --- | --- |
| [`include/simdjson/rvv/`](https://github.com/MA-Gustave/vectorpath-rvv/tree/main/include/simdjson/rvv) | RVV declarations, implementation headers, intrinsics and parsing definitions |
| [`src/rvv.cpp`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/src/rvv.cpp) | RVV backend implementation entry |
| [`src/rvv/stage1.h`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/src/rvv/stage1.h) | Vectorized Stage 1 and structural index handling |
| [`src/rvv/string_scanner.h`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/src/rvv/string_scanner.h) | String-related scanner work |
| [`src/rvv/utf8_validation.h`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/src/rvv/utf8_validation.h) | UTF-8 validation path |
| [`src/rvv/minify.h`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/src/rvv/minify.h) | Minification path |
| [`src/rvv/stream_support.h`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/src/rvv/stream_support.h) | Streaming support |
| [`src/rvv/engines/`](https://github.com/MA-Gustave/vectorpath-rvv/tree/main/src/rvv/engines) | Experimental plan selection, workload profiling, structural writers and Stage 2 bridge |
| [`tests/rvv/`](https://github.com/MA-Gustave/vectorpath-rvv/tree/main/tests/rvv) | Fork-specific regression and differential tests |

These paths describe the **13 October 2026 development snapshot**; inspect the current branch for implementation details before attributing behavior to a release.

## Two-stage parsing context

simdjson's pre-existing design identifies structural and pseudo-structural locations in **Stage 1**, then constructs representations and parses values in **Stage 2**. This inherited architecture is not a new invention of the fork.

```mermaid
flowchart TD
    I[JSON input] --> P[Backend selection and workload context]
    P --> S1[RVV VLA Stage 1 scanning and structural indexes]
    S1 --> S2[Inherited and modified Stage 2 parsing paths]
    S2 --> O[DOM / On-Demand consumer]
    I --> U[UTF-8 and string / escape paths]
    U --> S1
```

The diagram is an **architectural overview**, not a guarantee that every API exercises exactly the same internal path.

## Dispatch and compilation distinctions

The project distinguishes scalable **`rvv`** from fixed-width **`rvv_vls`**, and its migration checklist asks that both be checked at runtime. The test harness offers `global` and `dispatch` build profiles. Native GCC 14.2 and Clang 20.1.2 behavior was specifically identified as requiring verification in the migration snapshot.

Build-specific macro candidates visible in the source include `SIMDJSON_IMPLEMENTATION_RVV`, `SIMDJSON_IMPLEMENTATION_RVV_VLS`, `SIMDJSON_RVV_FORCE_PLAN` and `SIMDJSON_RVV_STAGE2_PREFETCH`. Do not change flags in one component while reusing artifacts compiled with different flags in another component: create separate build directories and record settings.

## Engine library and experiment candidates

[`scripts/rvv/engines/experiments.json`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/engines/experiments.json) describes a **fixed E00–E14 matrix** of hypotheses, including dense structural documents, numeric inputs, escaped strings, UTF-8, packed indexes and Stage 2 prefetch. This is a set of declared experiments, **not** evidence of a live self-improving autotuner or validated speedups.

Continue with [Experiments and research](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Experiments-and-Research).
