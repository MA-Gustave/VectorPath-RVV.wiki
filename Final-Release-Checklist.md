> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Maintainer sign-off checklist — frozen A2 distribution

This is a procedure, **not a claim that a tag or release already exists**. Do not make further optimization changes just to move the historical headline number.

- [ ] Back up the existing VectorPath checkout and Git history; import the **complete frozen source distribution** into a clean working tree.
- [ ] Inspect `git status`, `git diff --stat`, source changes, licences/notices and `docs/release/` before committing. Preserve the original simdjson attribution.
- [ ] Compare the five pinned C++ source hashes in `docs/release/FROZEN_SOURCE_MANIFEST.json` to the imported files; review `SHA256SUMS_RELEASE.txt` and generated single-header consistency.
- [ ] Keep **A2 / 16 KiB / packed OFF / RVV-VLA / original Stage 2** defaults; do not globally enable `SIMPLE_RUN` or `NL4` (NL4 failed the Cloud-V public gate).
- [ ] Verify local smoke compilation of normal and single-header library. Retain local logs, noting x86 is fallback-only.
- [ ] Preserve Test 106 Cloud-V and EPCC native archives (92,435 + 75,400 rows), per-file results and JSONTestSuite verdicts. Link the **external evidence ZIP** from the eventual release.
- [ ] Attach the formal offline Test 107 report with the historical ENGINE PASS / CI hold note **and a dated CI #78 addendum**; do not alter the original report retroactively.
- [ ] Document GitHub Actions #74 as an isolated historical failure of unknown root cause followed by #75–78 successes on the separate simdjson-rvv-vla repository. Qualify Valgrind as **x86/default**, five clean records observed in an excerpt, full artifact not inspected.
- [ ] Add a statement of limitations: 95 tiny JSONTestSuite inputs slower than fallback, pathological escape stress, not a performance comparison to optimized upstream backends, no established cross-compiler causal result.
- [ ] Create the final commit and immutable tag in **VectorPath**; record commit SHA, tag, release archive SHA-256 and platform/toolchain identities in a final manifest.
- [ ] Publish the paper/report with exact denominator: **official simdjson 5.0.4 fallback**, 18 public JSONs, per-document confirmation geomean, +60.07% Cloud-V and +89.46% EPCC.

If the post-freeze C++ code changes, re-run the relevant correctness and native acceptance checks; the old binary identity does not automatically transfer to a modified build.

See [release scope](Release-Status-and-Scope), [reproducibility](Release-Reproducibility-and-Provenance), and [CI details](CI-Fuzzing-Valgrind-2026-10-18).
