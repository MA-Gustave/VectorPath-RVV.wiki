> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Current status and known limitations

## Current source snapshot — 18 October 2026

The supplied frozen source distribution has **completed native release acceptance** under **Test 106** on Cloud-V and EPCC, and passed its predeclared **stable-vs-A2** non-regression gate. A later offline Test 107 audit also found **ENGINE PASS**. This does **not** establish an immutable public Git release/tag (maintainer action still required), nor complete memory safety or coverage across all RVV implementations.

## Validated under specific conditions

- RVV-VLA A2/16 KiB/packed-off stable defaults; original Stage 2.
- 18 pinned original public JSON documents; measured throughput against upstream **5.0.4 fallback**: **1.6007× Cloud-V**, **1.8946× EPCC**.
- 340 JSONTestSuite cases on each machine, zero observed expected-verdict discrepancies and cross-variant disagreement.
- Candidate `VP_STABLE` and old `A2_ORIGINAL` produced identical ELF digests *within each host*.
- Related GitHub Actions #78 in **separate `Simdjson-rvv-vla` repository** passed; five sampled Valgrind records from its x86/default replay were clean.

## Important performance and safety boundaries

1. **Tiny JSON regression:** for 95 valid 2–110-byte fixtures, the official fallback beat the stable RVV engine on both hosts (0.6665× / 0.8497×).
2. **Escaping density:** the stable Stage 2 path is slow on pathological backslash-heavy synthetic inputs; `SIMPLE_RUN`/`NL4` speed these up but are not a universal public-corpus win. NL4 failed the Cloud-V predeclared gate.
3. **No matched optimized official RVV comparison:** the official denominator is **fallback**, with a different upstream simdjson version than the fork.
4. **No cross-compiler causal inference:** the planned Test 105 native GCC×LLVM matrix is not documented as completed; performance differences may also reflect clock/affinity/OS conditions.
5. **No native RVV memory-safety certificate:** the observed CI Valgrind replay was on x86/default implementations, not the frozen VectorPath RISC-V binary.
6. **No universal correctness proof:** JSONTestSuite is valuable, but finite; additional VLEN/dispatch, On-Demand and streaming modes may still require testing.
7. **Source status:** the distributed ZIP is frozen, but public Git head / release tag identity has not been supplied.

## Historical migration note

The older file `RVV_V5_MIGRATION_STATUS.md` and wiki text around 13 October documented a pre-qualification snapshot whose native correctness was still pending. That history should **not override** the later Test 106 evidence, but the latter is narrower than a universal endorsement of all old migration tasks.

See [release status](Release-Status-and-Scope), [test results](Test-106-Final-Results), [CI](CI-Fuzzing-Valgrind-2026-10-18) and [final sign-off](Final-Release-Checklist).
