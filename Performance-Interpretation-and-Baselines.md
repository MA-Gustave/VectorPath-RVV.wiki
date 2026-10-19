> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Interpreting gains, baselines and campaign drift

## The denominator determines the claim

**Speedup = geometric mean of (candidate DOM throughput / official fallback DOM throughput) across the 18 public files.** For example, Test 106 Cloud-V **1.6007×** corresponds to **60.07% more throughput**, not 60.07% less time in every run. EPCC **1.8946×** corresponds to **89.46% more throughput**.

The fork is based on **simdjson 5.0.3**, while the external reference was **official simdjson 5.0.4 compiled for fallback**. This is an honest cross-version/backend experiment, **not** a head-to-head against an optimized official RVV-VLS implementation or a universal backend ranking.

## Historical Cloud-V figures are not interchangeable

| Study | Headline Cloud-V result | Why the conditions differ |
|---|---:|---|
| Test 89 | +64.1% | Exploratory corpus; official 5.0.3 RVV-VLS256 comparator |
| Test 101 | +62.90% | 18 pinned public files; official 5.0.4 fallback; earlier DOM timing procedure |
| Test 102 | +60.74% | Same 18, different diagnostic timing/protocol |
| Test 103 | ≈ +59.47% (original A2) | Separate Stage 2 experiment protocol |
| Test 104 | +59.45% (original A2) | Expanded validation/JSONTestSuite campaign |
| **Test 106** | **+60.07%** (stable) | Final release acceptance, paired five-variant procedure |

**Do not infer a 4-point runtime regression from 64.1 − 60.07.** Test 89 changed the comparator and corpus. Test 101 → 106 comparisons are affected by repetition/warmup and full benchmark architecture; previous analysis of their observed absolute throughputs found small opposite drifts in numerator and denominator. The **same-machine same-campaign** Test 106 stable-vs-A2 comparison is the correct release non-regression control.

## Three strata, three distinct conclusions

1. **18 public medium-to-large documents:** stable RVV-VLA wins against official fallback on both hosts (Test 106).
2. **95 very tiny valid JSONTestSuite files:** stable RVV-VLA loses against fallback; classify as small-input limit, not an incorrect validity verdict.
3. **Synthetic dense escape families:** Stage 2 experimental variants can greatly improve pathological backslash-heavy text, but do not uniformly improve the public documents and are off by default.

## Statistical cautions

- Each JSON file is an observational unit for the headline geomean; repeated microbench samples within a file should not be treated as independent corpus examples.
- EPCC and Cloud-V differ in compilers, CPU affinity, memory/platform and runtime conditions; no hardware-vs-compiler causal conclusion without the uncompleted native Test 105 cross-over.
- A few tenths of a percent can be comparable to timing and code-layout variability. Exact ELF identity across the two A2 candidates on each machine supports equivalence, not cross-campaign speedup.
- No claim is supported about production-wide JSON size frequency, energy efficiency, server throughput under contention or every possible Unicode distribution.

The full 18 rows and the release gate are on [Test 106](Test-106-Final-Results).
