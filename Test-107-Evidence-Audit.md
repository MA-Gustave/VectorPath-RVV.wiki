> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Test 107 — offline formal release-evidence audit

**Type:** local evidence audit, **not** Test 106 repeated, no new RVV benchmark, no remote compiler, no SSH or Slurm. It evaluates previously generated Test 106 files against a source distribution and a predeclared decision rule.

## Inputs

1. Original **Cloud-V Test 106 native ZIP**, preserved byte-for-byte.
2. Original **EPCC Test 106 native ZIP**, preserved byte-for-byte.
3. Optional **full VectorPath-RVV A2 stable ZIP** for checking selected source files. Without this third input, source-to-distribution identity cannot be asserted as strongly.

Do not point the auditor to the `release_candidates/vectorpath_a2_rc_20261018/vectorpath_rc_sources.zip` overlay when it requests the **full distribution**: that nested archive holds a smaller build source overlay used by Test 106, not a full repository package. Do not unpack a full VectorPath ZIP over MethodLab's pinned `engine/`.

## What is checked

- Complete status and machine labels; file and manifest integrity where checksums are present.
- Presence of both per-machine raw measure sets, 18 public document identities and confirmation phase.
- Baseline, A2 and stable per-document throughput ratios / release-gate thresholds.
- 340 JSONTestSuite case verdicts per machine, with implementation-defined handling.
- Binary identity (`VP_STABLE` and `A2_ORIGINAL`) within each host.
- Optional agreement of five frozen native C++ source files with Test 106 source manifests.

## Verified historical audit (not a new certification)

| Machine | Rows | Public stable / official | Stable / A2 | Worst public doc / A2 | Verdict |
|---|---:|---:|---:|---:|---|
| Cloud-V | 92,435 | 1.6007× | 1.00001× | 0.9976× | ENGINE PASS |
| EPCC | 75,400 | 1.8946× | 0.99959× | 0.9970× | ENGINE PASS |

**Total audited:** 167,835 recorded rows. JSONTestSuite: 340/340 per host with zero reported discrepancies. The **ENGINE PASS** concerns these quantitative and differential gates, **not universal memory-safety proof**.

## About `SHIP HOLD`

The original local audit report encoded `SHIP HOLD` because GitHub Actions fuzz/Valgrind #74 was unresolved at audit time. **Subsequently**, runs #75–78 completed successfully; #78 ran at the same separate-repository commit as #74. This is additional **out-of-band CI evidence**, not a recomputed 107 result. Do not rewrite the historical Test 107 output to pretend it included later proof. A maintainer can sign off with an addendum explaining the newer CI evidence and its x86 scope.

## Operational note: local Studio hang

A local Studio invocation was observed to show “Not responding” for approximately one hour. This is **abnormal for an offline audit**; the interface implementation may block the GUI. There is no scientific value in rerunning it solely to obtain a green UI. Preserve the previously validated audit and raw 106 evidence. Investigate the UI separately if necessary; do not interpret the UI hang as a VectorPath parser failure.

See [release status](Release-Status-and-Scope), [Test 106](Test-106-Final-Results), [CI scope](CI-Fuzzing-Valgrind-2026-10-18), and the [MethodLab Test 107 guide](https://github.com/MA-Gustave/VLA-MethodLab/wiki/Test-107-Formal-Audit).
