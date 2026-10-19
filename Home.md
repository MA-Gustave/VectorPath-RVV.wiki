> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# VectorPath-RVV — RISC-V RVV-VLA engine

**Release focus:** A2 stable source snapshot, validated natively in MethodLab Test 106. VectorPath is the C++ simdjson-derived engine; **VLA-MethodLab** orchestrates experiments and holds independently pinned historical source snapshots. [Maintainer repository](https://github.com/MA-Gustave/VectorPath-RVV) · [MethodLab repository](https://github.com/MA-Gustave/VLA-MethodLab).

## Final native performance result

| Test 106 confirmation, 18 pinned public JSON files | Cloud-V (`bpf3-16G-2`, GCC) | EPCC (`rvc02`, LLVM 16) |
|---|---:|---:|
| **Stable RVV-VLA A2 / official simdjson 5.0.4 fallback**, throughput | **1.6007× (+60.07%)** | **1.8946× (+89.46%)** |
| Stable / historical A2 | 1.00001× (+0.001%) | 0.99959× (−0.041%) |
| JSONTestSuite verdicts, 340 per machine | 340/340, zero reported discrepancies | 340/340, zero reported discrepancies |

Ratios are **per-document geometric means** in the **confirmation phase**. They do not imply superiority to optimized official x86 implementations, universal JSON workloads or even 2–110-byte documents. The native ELF files `VP_STABLE` and `A2_ORIGINAL` were **binary-identical within each platform**.

## Delivery profile

`SIMDJSON_RVV_ADAPTIVE_V2_LEVEL=2`, minimum `16384` bytes, packed writer/escape/quote/shift disabled, **RVV-VLA preferred** over optional VLS, original stable Stage 2. `SIMPLE_RUN` and `NL4` are **opt-in, not shipping defaults**.

## Read in this order

1. [Release status and exact scope](Release-Status-and-Scope) — measured candidate vs Git tag, provenance, exact baselines.
2. [A2 configuration and build flags](Release-Candidate-A2-2026-10-18) — compiler controls, optional Stage 2, location of sources.
3. [Final Test 106 results](Test-106-Final-Results) — all 18 documents, stage attribution, tiny JSON and escaped strings.
4. [Test 107 evidence audit](Test-107-Evidence-Audit) — offline analysis; **not** a new benchmark.
5. [CI fuzzing and Valgrind evidence](CI-Fuzzing-Valgrind-2026-10-18) — runs #74–78, separate repository, limits.
6. [Reproducibility and artifact custody](Release-Reproducibility-and-Provenance) and [maintainer release checklist](Final-Release-Checklist).

For general architecture, see [RVV-VLA architecture](RVV-VLA-Architecture), [quick start](Quick-Start), [testing](Testing-and-Correctness), [known limits](Known-Limitations-and-Status), [licences](Licences-and-Credits), and [upstream independence](Scope-and-Provenance).

**Licensing:** mixed-origin simdjson-derived source. Preserve upstream notices and consult the repo's `LICENSE`, `LICENSE-SCOPE.md`, `PROVENANCE-ADDITIONS.md` and `UPSTREAM-EXCLUSION.md`. No endorsement, affiliation or acceptance by official simdjson is asserted.
