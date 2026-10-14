> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Testing and correctness

## Qualification is not inherited automatically

Original simdjson's test record does **not** validate changes made in this independent RVV backend. The integrated fork must be exercised on both normal and adversarial JSON inputs. A single passing smoke test or an emulated run cannot provide a blanket assurance for native configurations.

## Test coverage implemented in the snapshot

The opt-in RVV suite lists checks for:

- Implementation registration and backend selection
- DOM equivalence against comparison implementations
- Stage 1 boundaries and structural indexes
- String-aware minification
- UTF-8 validity, including true multibyte content
- Number parsing and On-Demand operations
- Streaming, including v5 formats
- Randomized differential parsing and included corpus cases

See [`tests/rvv/README.md`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/tests/rvv/README.md) and [`tests/rvv/CMakeLists.txt`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/tests/rvv/CMakeLists.txt).

## Execute the matrix

```bash
python3 scripts/rvv/run_tests.py --compiler gcc --profile global --suite rvv
python3 scripts/rvv/run_tests.py --compiler clang --profile global --suite rvv
python3 scripts/rvv/run_tests.py --compiler gcc --profile dispatch --suite rvv
```

The runner defaults to **VLEN 128 / 256 / 512 / 1024 under QEMU** and sets `SIMDJSON_FORCE_IMPLEMENTATION=rvv`. Use `--vlens 128,256` to constrain an initial test pass; publish full VLEN coverage only for widths actually tested.

A native host is not subject to the QEMU VLEN loop: record the physical hardware's RVV capability and test explicitly what it supports.

## What a useful test result includes

| Field | Why it matters |
| --- | --- |
| Commit ID | Reconstruct the exact code |
| Compiler build and flags | Intrinsics and dispatch paths can differ |
| Native CPU or emulator build | Establish which environment ran the test |
| VLEN and RVV version | Expose length-dependent assumptions |
| Test names and raw logs | Avoid relying on a summary alone |
| Corpus hashes and provenance | Make reported equivalence repeatable |
| Known failures | Prevent silent promotion of an invalid candidate |

## Native acceptance gate

The migration checklist calls for **native GCC global**, **native Clang global**, and **GCC dispatch** verification before promoting RVV-VLA. Confirm `rvv` and `rvv_vls` behavior separately; compare DOM, On-Demand and streaming semantics. Include incorrect JSON, escape crossings, UTF-8 edge cases, unusual numbers and block boundaries.

**Documented state at the 13 October 2026 source snapshot:** the file [`RVV_V5_MIGRATION_STATUS.md`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/RVV_V5_MIGRATION_STATUS.md) says native correctness had **not yet been validated**. A later run must be published with logs to supersede that statement.
