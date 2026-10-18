> **Historical research documentation:** migrated from the earlier experimental fork. Interpret dates and status with the archived snapshot; current source-of-truth is VectorPath RVV.

> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Known limitations and status

**Status snapshot: 13 October 2026.** This page describes what the supplied source record states; it is **not** a live CI dashboard or a current native-test certificate.

## More recent update — 18 October 2026 (RC, not certified)

The new A2 release candidate defaults to **A2 / 16 KiB / packed-off**, prefers RVV-VLA, and includes opt-in, default-disabled Stage 2 `SIMPLE_RUN`/`NL4` code. Local compilation and smoke tests were reported for the rebuilt normal and singleheader sources. **The native EPCC/Cloud-V Test 106 validation is not yet in the provided evidence**. Therefore, historical migration-state wording below applies to the earlier snapshot, while [A2 RC validation](Release-Candidate-A2-2026-10-18) applies to the new candidate. Do **not** claim a final stable public release, a new version tag or universal performance guarantee yet.

Test 104's reported standardized conformance had no disagreements; on extremely tiny JSON documents (median 8 bytes) the official fallback beat original A2. Compiler/hardware interaction remains uncertain pending Test 105 cross-toolchain results. See [Results](Results-2026-10-18).

## Confirmed source organization

- A backend called `rvv` and RVV-specific include/source/test directories appear in the snapshot.
- The migrated tree identifies upstream simdjson **v5.0.3**, commit `bf89ddd00ef5fcb6a7f20611ea8853d258b67249`, as its base reference.
- QEMU toolchains and a multi-VLEN test runner are present.
- Native performance scripts describe controlled comparisons to upstream RVV-VLS and variation experiments.
- E00–E14 is a fixed experiment matrix, not a deployed autonomous optimizer.

## Not established by the supplied record

- Complete native correctness across GCC, Clang, dispatch modes and VLENs.
- Production-grade memory safety or complete JSON API conformance for RVV changes.
- Benchmarks independently reproduced from an immutable release of the new v5 migration.
- General end-to-end speedup on arbitrary JSON documents or processors.
- An upstream maintainer's acceptance, integration, rejection of a specific PR, or support commitment.

The file [RVV_V5_MIGRATION_STATUS.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/RVV_V5_MIGRATION_STATUS.md) explicitly recorded **native correctness not yet validated** and requested the native GCC/Clang checks before promoting the backend.

## Priority next checks

1. Native GCC global RVV test suite.
2. Native Clang global RVV test suite.
3. GCC dispatch profile and actual backend selection for both `rvv` and `rvv_vls`.
4. Differential JSON validity, streaming, UTF-8, escapes, boundary and DOM/On-Demand tests.
5. Source snapshot and independent v5.0.3 baseline build with identical work conditions.
6. Native Stage 1 / Stage 2 / DOM measurements, plus negative-case reporting.
7. Optional replication with another CPU or compiler and held-out corpora.

A successful later test must be recorded with a date, SHA and logs to replace this page's snapshot status. See [Testing and correctness](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Testing-and-Correctness) and [Native benchmarks](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Native-Benchmarks).
