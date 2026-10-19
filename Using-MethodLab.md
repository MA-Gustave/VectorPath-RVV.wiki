# VectorPath engine and VLA-MethodLab — source separation

**VectorPath-RVV is the intended standalone C++ engine.** **VLA-MethodLab is the orchestration, correctness, experimental benchmark and evidence workspace.** Keep separate repositories and versioned source identities.

```text
workspace/
  vectorpath-rvv/   # new A2 release candidate, independent source tree
  vla-methodlab/    # historical engine/ pinned for Tests 101–105
```

## Preserve older experiments

Tests 101–105 verify the historical `engine/` by its pre-RC source hashes. **Do not overwrite that directory with the new RC**: doing so invalidates source pinning and can break the existing tests. A new Lab installation or explicit engine attachment is a distinct workflow; do not use it to rewrite historical evidence.

For new standalone checkouts, the Lab retains an `attach_vectorpath.py` workflow; consult `python tools/attach_vectorpath.py --help` and make sure you are not targeting the historical Test 101–105 tree before running it.

## Test 106: compare old and new without modifying old

The **Test 106** MethodLab extension uses a SHA-256-pinned, five-file RC source overlay to construct a **separate source copy in the new run directory**. It compares:

- `OFFICIAL_504` — official simdjson 5.0.4 **fallback** (external reference);
- `A2_ORIGINAL` — original experimental A2 / 16 KiB / packed-off;
- `VP_STABLE` — optimized VectorPath defaults, original Stage 2;
- `VP_SIMPLE` — RC with simple-escape decoder opt-in;
- `VP_NL4` — RC with simple-escape decoder and NL4 opt-in.

The release gate is **same-machine, same-compiler `VP_STABLE / A2_ORIGINAL`**, plus JSONTestSuite, public JSON and other correctness checks. Separate Cloud-V and EPCC ZIPs are required for final acceptance; a release-candidate ZIP alone is not enough.

See [RC validation](Release-Candidate-A2-2026-10-18) and the MethodLab wiki [Test 106](https://github.com/MA-Gustave/vla-methodlab/wiki/Test-106-Release-Validation).

## Final handoff contract (18 October 2026)

VectorPath is the **published engine/source candidate**; MethodLab is the **experimental harness/evidence custodian**. The frozen candidate was benchmarked natively in MethodLab **Test 106**, and audited offline in **Test 107**. MethodLab's historical pinned `engine/` must not be overwritten to import VectorPath: release-candidate sources live separately under `release_candidates/` and in Test 106 run overlays. Keep raw EPCC/Cloud-V ZIPs immutable and refer to the 18-file Test 106 geomeans. [Details](https://github.com/MA-Gustave/VLA-MethodLab/wiki/Test-106-Release-Validation).
