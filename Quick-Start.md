> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Quick start

This page distinguishes a **normal host build** from **RVV backend testing**. The supplied 18 October 2026 A2 configuration is a **release candidate**, not yet approved by native Test 106. If using an archived DROP ROOT, extract it over the separate **VectorPath-RVV root**, not the MethodLab root. Do not assume that a remote GitHub `main` checkout has the same source as the supplied RC ZIP.

## 1. Clone the development branch

```bash
git clone --branch main https://github.com/MA-Gustave/vectorpath-rvv.git vectorpath-rvv
cd vectorpath-rvv
git rev-parse HEAD
```

Record the SHA in any bug report or benchmark. The GitHub repository's default branch may differ from the experimental development branch.

## 2. Basic host build (not an RVV functional test)

```bash
cmake -S . -B build-host -D SIMDJSON_DEVELOPER_MODE=ON
cmake --build build-host --parallel
ctest --test-dir build-host --output-on-failure
```

This exercises the build and tests available on the **current host**, not the scalable RVV implementation if your CPU is not RISC-V with the relevant vector extension.

## 3. RVV correctness matrix

From a Linux or configured Windows/WSL environment with the required cross-compilers, QEMU and sysroot:

```bash
python3 scripts/rvv/run_tests.py --compiler gcc --profile global --suite rvv
python3 scripts/rvv/run_tests.py --compiler clang --profile global --suite rvv
python3 scripts/rvv/run_tests.py --compiler gcc --profile dispatch --suite rvv
```

The test runner's default emulated VLEN sequence is **128, 256, 512, 1024 bits**. It runs tagged RVV tests with `SIMDJSON_FORCE_IMPLEMENTATION=rvv` and sets `QEMU_CPU` per VLEN under emulation. On native RISC-V it runs the labels without QEMU. See [Testing and correctness](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Testing-and-Correctness).

On Windows, `run_tests.py` can re-execute through WSL; its default distro name is `Debian` and can be overridden by `RVV_WSL_DISTRO`. Verify dependencies inside that distro.

## 4. A2 stable defaults and optional Stage 2 variants

The RC defaults to A2 level 2, a 16 KiB threshold and packed paths off. `SIMPLE_RUN` and `NL4` are **compile-time experiments, both off by default**. For exact macros and the release gate, see [A2 release candidate](Release-Candidate-A2-2026-10-18). The standard x86 build may exercise fallback even if these RVV files are present.

## 5. Native hardware first, performance second

```bash
python3 scripts/rvv/perf/bench_native.py preflight --compiler gcc
python3 scripts/rvv/native_suite.py --preset phase1
```

Run those **on native RVV 1.0 hardware**; performance under QEMU is not valid evidence. Native suites may also access the public upstream repository to construct a controlled baseline. If preflight or required correctness gates fail, do not present the benchmark as validated.

## What to read next

- [RC consolidation and native release gate](Release-Candidate-A2-2026-10-18)
- [Build and toolchains](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Build-and-Toolchains) — toolchain environments and cross-compilation caveats
- [Known limitations and status](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Known-Limitations-and-Status) — current qualification requirements
- [V5 migration status](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/RVV_V5_MIGRATION_STATUS.md) — the snapshot's known migration checklist

## Starting specifically from the frozen A2 source distribution

The 18 October **complete source ZIP** is not the older DROP ROOT overlay: extract it into a **new or backed-up VectorPath-RVV working tree**, keeping original licences/notices. Check `RELEASE_START_HERE.md`, `docs/release/FROZEN_SOURCE_MANIFEST.json` and `SHA256SUMS_RELEASE.txt`. Keep MethodLab's `engine/` **unchanged**.

The intended default profile is A2/16384/packed off/original Stage 2. Source and regenerated `singleheader/` were smoke-tested, but native benchmarks are in the separately archived Test 106 results. For publish/review, see [release status](Release-Status-and-Scope), [build flags](Release-Candidate-A2-2026-10-18), and [publishing checklist](Final-Release-Checklist).
