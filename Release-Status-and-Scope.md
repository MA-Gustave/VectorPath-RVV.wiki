> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Release status and precise scientific scope

## What is ready, and what is not

- **Ready as an offline source distribution:** complete frozen A2 tree, local GCC smoke checks, regenerable single-header, SHA-256 release inventory, native EPCC/Cloud-V Test 106 results and audit evidence.
- **Validated within specified workloads:** A2 stability and paired throughput on **18 pinned public simdjson-data documents**, JSONTestSuite 340-case verdict comparisons per host, and targeted synthetic escape controls.
- **Not yet established from these files:** a public immutable VectorPath Git tag, GitHub Release, native RVV Valgrind/ASan certification, complete compatibility with every compiler/OS/VLEN, or universal improvement over every simdjson backend.

**Recommended label:** “VectorPath-RVV A2 stable source snapshot / validated release candidate (18 October 2026).” Only call a public release finalized after the maintainer installs the exact source tree, reviews its diff, creates a commit/tag and records the published commit SHA.

## Distinguish source baselines

| Item | Identity | Role |
|---|---|---|
| Shipped fork | **simdjson 5.0.3-derived VectorPath-RVV** with RVV-VLA additions | Candidate under test |
| External performance baseline | **Official simdjson 5.0.4 fallback implementation** | DOM speed ratio denominator |
| Internal control | Prior MethodLab `A2_ORIGINAL`, A2/16 KiB/packed off | Check consolidation for regression |
| Optional variants | `VP_SIMPLE`, `VP_NL4` | Experimental Stage 2 A/B, off in released profile |

Do not call the external comparator “official RVV”, and do not present the test as a direct speedup over the fastest optimized x86 simdjson backend. Differences in upstream version, backend, workload and machine are disclosed.

## Why Test 106 matters

The five core patched C++ files in the complete frozen source archive are SHA-256-identical to those recorded for the Test 106 release candidate. This establishes **source-file identity for the five verified native C++ inputs**; it does not certify every ancillary file or any hypothetical future Git checkout. Test 106 also reported identical ELF SHA-256 for `A2_ORIGINAL` and `VP_STABLE` separately on each machine, strengthening the non-regression argument.

## Date and provenance boundaries

- **Tests 101–104:** prior research evidence; separate protocols and not uniformly comparable to Test 106.
- **Test 105:** GCC/LLVM cross-matrix protocol prepared, but **no completed native 2×2 result established** in supplied evidence. Compiler causality remains unproven.
- **Test 106:** completed native release acceptance; Cloud-V **92,435 rows**, EPCC **75,400 rows**, **167,835 in total**.
- **Test 107:** formal offline read-only evidence gate; not fresh parsing, SSH or native timing; verified from archived inputs, with Studio's local UI reported to hang in one user run. **Do not equate a GUI hang with a failed native engine**.
- **GitHub Actions #78:** successful workflow at `81c6b1c150a73925894c5f5863d2892cc0a1ec4c` in **a different repository** (`MA-Gustave/Simdjson-rvv-vla`); no demonstrated commit identity with the frozen VectorPath distribution.

## What a publication can say

“On 18 pinned public JSON files under Test 106 confirmation, this dedicated RISC-V RVV-VLA A2 configuration achieved a per-document geometric-mean DOM throughput of **1.6007× (Cloud-V, GCC)** and **1.8946× (EPCC, LLVM 16)** relative to upstream simdjson 5.0.4 **fallback**. Results are architecture-, corpus- and protocol-specific; tiny documents can be slower.”

For all caveats and archival methods, see [final Test 106](Test-106-Final-Results), [CI scope](CI-Fuzzing-Valgrind-2026-10-18), [limitations](Known-Limitations-and-Status) and [provenance](Release-Reproducibility-and-Provenance).
