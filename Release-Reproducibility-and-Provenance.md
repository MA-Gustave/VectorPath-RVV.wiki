> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Reproduce and preserve the final VectorPath evidence

## Files to freeze together

| Item | Function | Evidence status |
|---|---|---|
| Complete frozen VectorPath source ZIP | Buildable RVV-VLA fork, licences, sources, `singleheader/`, `docs/release/` | Assembled; SHA-256 distribution inventory |
| `docs/release/FROZEN_SOURCE_MANIFEST.json` | Five benchmark-linked patched C++ file hashes and prior identities | Provided in source distribution |
| `SHA256SUMS_RELEASE.txt` | File-by-file ZIP source integrity | Provided in source distribution |
| Test 106 Cloud-V archive | Native GCC measurements, conformance, ELF/source metadata | 92,435 recorded rows |
| Test 106 EPCC archive | Native LLVM 16 measurements, conformance, ELF/source metadata | 75,400 recorded rows |
| Test 107 audit and raw analyses | Frozen evidence-gate calculations | Historical ENGINE PASS; CI hold at that time |
| CI #78 screenshot / pasted Valgrind excerpt | x86/default-implementation supplementary safety evidence | Scoped, partial |
| Maintainer Git commit/tag after import | Identifies what was actually published | **Must still be recorded** |

The *frozen* source tree was reconstructed from a provided VectorPath snapshot plus a tested overlay. The archive is **not itself an immutable Git reference**. Compare imported source hashes to the manifest before tagging.

## Exact benchmark-linked frozen C++ SHA-256 inventory

The frozen release manifest records these **five** files; the rest of the source distribution also has its own `SHA256SUMS_RELEASE.txt` inventory.

| Source file | SHA-256 |
|---|---|
| `include/simdjson/implementation_detection.h` | `e174d29e3fa839c48b57b643a2edba422260e47bf0f3d3ad4b65673428db0eb9` |
| `src/generic/stage2/stringparsing.h` | `2d2c6ea59d34c3c7b5d04078eb51acfee81c986f64b582a14cfe5dfe926decff` |
| `src/rvv/engines/engine_plan.h` | `d289fbaacc53ce5139b9bc72a9262155b96d23263ab324500d1671192a32785a` |
| `src/rvv/engines/structural_writers.h` | `8029f462063c97f270de844bbc61299975d5160db0acde97276fe31a07b2ef1f` |
| `src/rvv/string_scanner.h` | `12ef1804f6a3b26ee915b72ffc979f111698c44b16eb407363186a6992143d22` |

**Old A2/VectorPath binary digests measured in Test 106:** Cloud-V `87e658bd1be322dd41a92e42a60d0d41308819dac9af188ac535f138c93b555f`; EPCC `9c965fb58f31053f0b9a1cfc54e051d8787ab59d4eda307bb6878a78023ecddb`. These are **per-host ELF hashes**, not hashes of the published source ZIP.

## Candidate vs control, build isolation

Use **separate build directories** per `OFFICIAL_504`, `A2_ORIGINAL`, `VP_STABLE`, `VP_SIMPLE`, `VP_NL4`. Apply compile-time flags consistently to the `simdjson.cpp` library compilation unit (or corresponding amalgamated source) and record the resulting ELF SHA-256.

`VP_STABLE` must use the same A2/16 KiB/packed-off intent as `A2_ORIGINAL`; the external `OFFICIAL_504` reference must actually select **fallback**. Capture the compiler's `--version`, target triplet, `-march=rv64gcv -mabi=lp64d`, optimization flags, CPU affinity and backend selection.

## Retain primary data and the processing contract

Keep raw per-machine ZIPs **unchanged** and out of the slim source repository if large. Include a separate evidence package or immutable release assets with SHA-256. Preserve exploration and confirmation as separate phases, and **do not merge synthetic + public + JSONTestSuite** into one aggregate.

Raw results may contain absolute local paths, machine usernames, SSH details or scheduler identifiers. Sanitize publication copies, but preserve private originals and a record of redactions. Never publish credentials, `.env`, private keys, cookies or personal identifying details.

## Local checks (not native speed verification)

From the **extracted complete source tree**, run:

```bash
python3 scripts/rvv/release_candidate_check.py --compiler g++
```

This checks portable compilation/DOM behavior of the stable and optional Stage 2 variants in normal and single-header builds; on x86 it tests the fallback execution path, **not RVV timing**. Native Test 106 archives are separate measured evidence.

## Maintain source distinctions

- VectorPath source package is independent of MethodLab `engine/`, which remains pinned for historical experiments.
- The separate [`Simdjson-rvv-vla` CI commit](https://github.com/MA-Gustave/Simdjson-rvv-vla/commit/81c6b1c150a73925894c5f5863d2892cc0a1ec4c) is **not automatically the VectorPath commit**.
- For public attribution, consult [mixed-origin licensing](Licences-and-Credits) and [scope/provenance](Scope-and-Provenance).

See [release status](Release-Status-and-Scope), [Test 107](Test-107-Evidence-Audit) and [checklist](Final-Release-Checklist).
