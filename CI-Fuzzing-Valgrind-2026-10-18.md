> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Fuzzing, sanitizers and Valgrind — scoped CI evidence

## What GitHub Actions actually verified

The workflow **“Fuzz and run valgrind”** belongs to the **separate repository** [`MA-Gustave/Simdjson-rvv-vla`](https://github.com/MA-Gustave/Simdjson-rvv-vla), not the unpublished frozen VectorPath source snapshot.

- Run **#74** failed, reported exit code **7**, on commit [`81c6b1c150a73925894c5f5863d2892cc0a1ec4c`](https://github.com/MA-Gustave/Simdjson-rvv-vla/commit/81c6b1c150a73925894c5f5863d2892cc0a1ec4c).
- Runs **#75, #76, #77, #78** displayed **Success** in the supplied GitHub Actions screenshots. Run **#78**, ID `39155386567`, finished in **22m31s**, on the **same commit**.
- [Run #78](https://github.com/MA-Gustave/Simdjson-rvv-vla/actions/runs/39155386567) showed compilation/fuzzing, corpus upload, Valgrind replay and artifact upload steps complete. The historical #74 root cause **has not been confirmed**. A `curl`/network upload failure was suspected but is **not proven by its job log**.
- Two artifact SHA-256 values provided in GitHub UI were **archive digests**, not Git commit SHA: `cee39ccf2f7900216f4f96d78e2a8767f68534ee10cd4229e76c3c4a21b587cd` (Valgrind results) and `cf78ebea517aa26f76412e222032e4ecb15b3a53452ace7800ef8b61f0e0f8c1` (corpus).

## What was actually visible in the Valgrind log excerpt

GitHub's step replay used `valgrind build-replay/fuzz/fuzz_$fuzzer` for sampled minimized inputs; environment included Clang 19, optimization `-O3`, Valgrind **3.22.0**, and the named implementations `haswell`, `westmere`, `fallback` on an Ubuntu runner. **Five complete Valgrind runs** in the supplied *partial pasted log* each ended with **`ERROR SUMMARY: 0 errors from 0 contexts`**, and `in use at exit: 0 bytes in 0 blocks`. This is positive evidence for these five executions, **not** a claim that every run in the full, undownloaded artifact was inspected.

The warning `sort: write failed: 'standard output': Broken pipe` is consistent with `sort | head -n200` terminating its upstream writer; it does **not** by itself imply a parser memory bug. Conversely, the script's `... | tee ...` pipeline may mask Valgrind's nonzero exit code unless appropriate shell `pipefail` handling or explicit `--error-exitcode` is present. Green steps should not be elevated to a stronger claim than the actual logs support.

## Boundaries of evidence

| Evidence | Demonstrated | Not demonstrated |
|---|---|---|
| Test 106 on Cloud-V/EPCC | Native RVV-VLA throughput, selected differential correctness and stable-vs-A2 acceptance | Native RVV Valgrind/ASan across all APIs/VLENs |
| Test 107 | Archived native evidence and selected frozen source-file identity | Fresh runtime execution |
| #78 CI on another repository | Workflow success, sanitizers/fuzzer step completion and clean **sampled** x86/default Valgrind records | Same VectorPath frozen source tree, native RISC-V memory safety |

**Sign-off interpretation:** no evidence presently links #74 to a VectorPath regression. Recent successful checks justify documenting #74 as an isolated *historical failure of unknown cause*, without pretending that the whole native RVV memory-safety problem is solved.

For publication use wording such as: “A related x86/default-implementation fuzz/Valgrind workflow passed at commit `81c6b1c`; native RVV performance and conformance were evaluated independently on Cloud-V and EPCC.”

See [source scope](Release-Status-and-Scope), [final checklist](Final-Release-Checklist) and [security reporting](Security-and-Reporting).
