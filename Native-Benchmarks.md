> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Native performance benchmarking

> **Performance claims require native RVV hardware.** QEMU is appropriate for many correctness checks but **not** for comparing native parser throughput.

## Current archived native evidence: A2 vs official fallback

The 18-document Test 104 public performance stratum reports **A2_G16384 / official 5.0.4 fallback DOM throughput** of **1.8944x on EPCC** and **1.5945x on Cloud-V**. The official comparator is **fallback**, not an RVV implementation. Stage 2 experiments improved synthetic dense escaped strings substantially but had small public-document regressions on Cloud-V. See the full [Results 2026-10-18](Results-2026-10-18), including the 95 tiny valid JSONTestSuite files where official fallback was faster.

**These measurements are not validation of the newly consolidated VectorPath RC.** The new `VP_STABLE / A2_ORIGINAL` native comparison is Test 106 and must pass on both platforms before release. Older `bench_native.py` native comparisons against a v5.0.3 VLS reference are a **different experiment**: never combine its ratio with the later v5.0.4 fallback results.

## Benchmark harness

The source includes [`scripts/rvv/perf/bench_native.py`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/perf/bench_native.py) and [`scripts/rvv/native_suite.py`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/native_suite.py).

```bash
python3 scripts/rvv/perf/bench_native.py preflight --compiler gcc
python3 scripts/rvv/perf/bench_native.py all --compiler gcc --profile quick --vls-bits 256
```

The standalone performance harness supports `preflight`, `prepare`, `run`, `report` and `all`. It compares a current RVV-VLA candidate with a pristine upstream RVV-VLS reference at an explicitly pinned base version.

An integrated run can be launched with:

```bash
python3 scripts/rvv/native_suite.py --preset phase1
```

The suite advertises `smoke`, `phase1`, `matrix` and `standard` presets. Check tool availability, correct compilation and test results **before** interpreting output.

## Baseline provenance

The performance README pins upstream **simdjson v5.0.3** to commit **`bf89ddd00ef5fcb6a7f20611ea8853d258b67249`**. The baseline is a reference source version, not a confirmation that every fork experiment ran successfully. The source record includes VLA variants such as `current`, `sparse-index`, and `packed-index`, and E00–E14 engine plans.

Do not compare runs built with different corpus sizes, dispatch behavior, target flags or differently modified upstream trees as if they were equivalent.

## Reporting format

For each *independently measured* result, publish:

1. Git SHA and state of the working tree (include an archived snapshot if dirty).
2. CPU model, machine configuration, RVV version, physical VLEN, OS and governor/affinity.
3. GCC/Clang versions, complete compiler/link flags, selected backend and build artifact hashes.
4. Parsed workload identity, corpus hash, JSON characteristics, input size and trial count.
5. Test suite status, correctness failures and exclusion criteria.
6. Stage 1, Stage 2 and end-to-end DOM results **separately**, including units and run-to-run variation.
7. Paired baseline details, handling of startup, dispatch, and input profiling overhead.
8. Negative cases and regressions, not only aggregate speedups.

## Research results versus a product guarantee

The associated [research repository](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development) records experimental observations, including historic E00–E14 measurements and limitations. Those figures are **reported observations under stated conditions**, not universal gains, independently certified performance or results from this new v5.0.3 migration unless a matching run is documented.

Read [Experiments and research](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Experiments-and-Research) and [`scripts/rvv/perf/README.md`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/perf/README.md).
