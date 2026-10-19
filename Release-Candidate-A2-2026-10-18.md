> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# A2 stable — validated source snapshot (18 October 2026)

**Status:** source distribution frozen and **native Test 106 accepted on both machines**. A public VectorPath Git commit/tag/Release is **not documented by this offline archive**; the maintainer must still create and record one. The word *stable* describes the **chosen configuration**, not a claim of universal correctness.

## Exactly what we intend to ship

| Compile-time control | Frozen value | Evidence / behavior |
|---|---:|---|
| `SIMDJSON_RVV_ADAPTIVE_V2_LEVEL` | **2** | A2 dispatch classifier |
| `SIMDJSON_RVV_ADAPTIVE_V2_MIN_BYTES` | **16384** | 16 KiB public-tested cutoff |
| `SIMDJSON_RVV_ADAPTIVE_V2_QUICK_BYTES` | 512 | prefix classifier |
| `SIMDJSON_RVV_ENABLE_PACKED_CONTROL` | **0** | packed paths disabled by default |
| packed index/escape/quote/shift sub-switches | inherit disabled state | can override explicitly for historical experiments |
| `SIMDJSON_IMPLEMENTATION_RVV_VLS` | preferred off when VLA available | steer to scalable RVV-VLA |
| `SIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN` | **0** | experimental opt-in |
| `SIMDJSON_VECTORPATH_STAGE2_NL4` | **0** | experimental opt-in; requires SIMPLE_RUN |

Primary policy in `src/rvv/engines/engine_plan.h`; additional packed control in `src/rvv/string_scanner.h`; experimental Stage 2 branches in `src/generic/stage2/stringparsing.h`. These defaults are documented in the shipped **`RELEASE_START_HERE.md`** and **`README-VECTORPATH-RELEASE-CANDIDATE.md`**. Normal source tree and regenerated `singleheader/` are both supplied.

## Build examples

Set target ISA and ABI for the actual RISC-V compiler; options applied to the **library translation unit**, not only the client:

```bash
# Example native RISC-V GCC C++ source compile. Adjust include/link and target path to your build.
g++ -std=c++17 -O3 -DNDEBUG -g0 -pthread \
    -march=rv64gcv -mabi=lp64d -Iinclude -c src/simdjson.cpp -o simdjson-stable.o

# Experimental only; do not use for published stable numbers:
# -DSIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN=1
# -DSIMDJSON_VECTORPATH_STAGE2_SIMPLE_RUN=1 -DSIMDJSON_VECTORPATH_STAGE2_NL4=1
```

For Clang cross-compilation, use the configured sysroot and `--target=riscv64-unknown-linux-gnu`, inspect the emitted backend and record complete flags. `NL4=1` without `SIMPLE_RUN=1` is a deliberate compilation error. Host portable smoke check (fallback on x86):

```bash
python3 scripts/rvv/release_candidate_check.py --compiler g++
```

## Native release gate — completed

Test 106 used **18 original public JSONs** in confirmation and a same-host same-compiler original A2 control. The predeclared acceptance gate was a stable/A2 geometric mean **≥0.995×** and no public document below **0.980×**. `VP_STABLE` passed on both hosts (Cloud-V **+0.001%**, EPCC **−0.041%** vs original A2). ELF hashes matched old A2 on each host, and 340 JSONTestSuite verdicts per host matched.

`VP_SIMPLE` passed the formal 18-file gate but did not deliver convincing overall benefit on Cloud-V; `VP_NL4` **failed** on Cloud-V (`twitterescaped.json` 0.9797×). Both stay off. The complete result is on [Test 106](Test-106-Final-Results).

## Do not confuse release identities

- The native tested files are five SHA-256-matched C++ sources recorded in `docs/release/FROZEN_SOURCE_MANIFEST.json`.
- The full ZIP is a **complete source snapshot**, not a patch and not a Git clone.
- Historical `engine/` in VLA-MethodLab is an earlier pinned source for old experiments. **Do not overwrite it** with the VectorPath ZIP.
- The external official comparison is **simdjson 5.0.4 fallback**, while VectorPath is a **5.0.3-derived fork**.

See [release status](Release-Status-and-Scope), [full reproducibility checklist](Release-Reproducibility-and-Provenance), [per-document results](Test-106-Final-Results) and [final checklist](Final-Release-Checklist).
