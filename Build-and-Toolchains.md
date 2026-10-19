> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Build and toolchains

## Environments

1. **Ordinary x86-64 / ARM host:** build inherited or generic simdjson targets, but do not treat these as tests of a RISC-V vector machine.
2. **Linux + cross-compiler + QEMU user-mode:** correctness and VLEN coverage under emulation; not native speed measurements.
3. **Native RISC-V RVV 1.0 hardware:** preferred for the full correctness and performance workflow.
4. **Windows with WSL:** supported by the provided `run_tests.py` delegation to a configured Linux distro; Windows PowerShell alone is not an RVV toolchain.

## Toolchain files

The tree provides the following toolchain definitions:

- [`cmake/toolchains/rvv-vla-qemu-gcc.cmake`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/cmake/toolchains/rvv-vla-qemu-gcc.cmake) — searches for `riscv64-linux-gnu-gcc`, `riscv64-linux-gnu-g++`, and optionally `qemu-riscv64`.
- [`cmake/toolchains/rvv-vla-qemu-clang.cmake`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/cmake/toolchains/rvv-vla-qemu-clang.cmake) — Clang target `riscv64-linux-gnu`, Debian-style cross toolchain integration, and optionally QEMU.

Both use `RVV_MARCH` (default `rv64gcv`) and `RVV_CPP_FLAGS`, while `RVV_SYSROOT` may be used as the QEMU `-L` runtime prefix. The Clang file intentionally does **not** indiscriminately set a cross sysroot, due to linker-script path handling on Debian layouts.

## A2 release-candidate compiler controls (18 October 2026)

The actual A2 RC defaults in `src/rvv/engines/engine_plan.h` are `SIMDJSON_RVV_ADAPTIVE_V2_LEVEL=2`, `SIMDJSON_RVV_ADAPTIVE_V2_MIN_BYTES=16384`, quick prefix 512, packed settings disabled. The three compiled Stage 2 variants use different source definitions, **not runtime toggles**:

```text
Stable:      -DSIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN=0 -DSIMDJSON_VECTORPATH_STAGE2_NL4=0
SIMPLE_RUN:  -DSIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN=1
NL4:         -DSIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN=1 -DSIMDJSON_VECTORPATH_STAGE2_NL4=1
```

Apply flags to `src/simdjson.cpp` or the selected amalgamated implementation consistently, never only the benchmark client. The RC prefers RVV-VLA when both VLA and VLS are available; for native A/B compile with `-O3 -march=rv64gcv -mabi=lp64d` and inspect the actually selected implementation. **Normal x86 CMake builds test fallback, not native RVV performance.** See [RC config](Release-Candidate-A2-2026-10-18).

## Recommended way to build RVV test targets

Prefer the wrapper, which configures compiler choice, architecture flags, labels, emulator settings and VLEN matrix together:

```bash
python3 scripts/rvv/run_tests.py --compiler gcc --profile global --suite rvv
python3 scripts/rvv/run_tests.py --compiler clang --profile global --suite rvv
python3 scripts/rvv/run_tests.py --compiler gcc --profile dispatch --suite rvv
```

Additional flags:

```bash
python3 scripts/rvv/run_tests.py --compiler gcc --profile global \
  --suite all --vlens 128,256,512,1024 --jobs 4
```

`--suite all` includes `rvv` and `acceptance` groups and therefore requires more prerequisites and time than the normal RVV-only path. The runner uses separate build directories at `.repodiag/builds/<compiler>-<profile>` by default.

## CMake and RVV tests

The fork's RVV test source list is under [`tests/rvv/CMakeLists.txt`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/tests/rvv/CMakeLists.txt), with test activation described through `SIMDJSON_RVV_TESTS=ON`. The runner also enables `SIMDJSON_DEVELOPER_MODE=ON` and selects `Release`.

Do **not** mistake a CMake configure success for a native functional test. Confirm the selected implementation, successful test execution and runtime environment.

## Reproducibility checklist

Record: Git SHA, toolchain binary paths and versions, `-march`/`-mabi`, compile definitions, link details, `QEMU_CPU` when applicable, real VLEN and CPU where native, suite target, corpus hashes, and exit status. Keep raw logs. See [Testing and correctness](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Testing-and-Correctness).

## Final tested distribution — native versus portable builds (18 October 2026)

The Test 106 accepted release defaults are `SIMDJSON_RVV_ADAPTIVE_V2_LEVEL=2`, `SIMDJSON_RVV_ADAPTIVE_V2_MIN_BYTES=16384`, packed controls off and experimental Stage 2 flags off. Its two native toolchains were GCC on Cloud-V and LLVM/Clang 16 on EPCC. **The complete frozen ZIP is not a Git tag.** See [exact RC macros](Release-Candidate-A2-2026-10-18), [native results](Test-106-Final-Results), [reproducibility](Release-Reproducibility-and-Provenance).

Use separate builds for `VP_STABLE`, `VP_SIMPLE`, `VP_NL4`, and compare to `A2_ORIGINAL` and `OFFICIAL_504` under pinned flags. `python3 scripts/rvv/release_candidate_check.py --compiler g++` is a **portable smoke check**, not a native RVV performance result. Record sysroot, target, ELF SHA-256 and selected implementation; do not mistake fallback execution on an x86 development host for native RVV validation.
