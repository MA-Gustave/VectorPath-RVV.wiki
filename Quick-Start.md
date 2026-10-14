> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Quick start

This page distinguishes a **normal host build** from **RVV backend testing**. The project is experimental; a successful build does not establish native RVV correctness.

## 1. Clone the development branch

```bash
git clone --branch main https://github.com/MA-Gustave/vectorpath-rvv.git
cd VectorPath RVV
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

## 4. Native hardware first, performance second

```bash
python3 scripts/rvv/perf/bench_native.py preflight --compiler gcc
python3 scripts/rvv/native_suite.py --preset phase1
```

Run those **on native RVV 1.0 hardware**; performance under QEMU is not valid evidence. Native suites may also access the public upstream repository to construct a controlled baseline. If preflight or required correctness gates fail, do not present the benchmark as validated.

## What to read next

- [Build and toolchains](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Build-and-Toolchains) — toolchain environments and cross-compilation caveats
- [Known limitations and status](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Known-Limitations-and-Status) — current qualification requirements
- [V5 migration status](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/RVV_V5_MIGRATION_STATUS.md) — the snapshot's known migration checklist
