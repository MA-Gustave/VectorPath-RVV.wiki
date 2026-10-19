> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# References and source provenance

## Primary source repositories

- **Independent development:** [https://github.com/MA-Gustave/vectorpath-rvv](https://github.com/MA-Gustave/vectorpath-rvv), branch [`main`](https://github.com/MA-Gustave/vectorpath-rvv/tree/main).
- **Original library and authors:** [https://github.com/simdjson/simdjson](https://github.com/simdjson/simdjson).
- **Research method:** [https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development), including [thesis and scope](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development/blob/main/docs/THESIS_AND_SCOPE.md), [public method](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development/blob/main/docs/PUBLIC_METHOD.md) and [evidence ledger](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development/blob/main/docs/EVIDENCE_LEDGER.md).
- **Related engine experiments:** [https://github.com/MA-Gustave/vla-methodlab](https://github.com/MA-Gustave/vla-methodlab).

## Technical sources in the fork

- [Migration status](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/RVV_V5_MIGRATION_STATUS.md)
- [RVV-specific tests](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/tests/rvv/README.md)
- [QEMU / cross-compiler runner](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/run_tests.py)
- [Native suite](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/native_suite.py)
- [Native benchmark README](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/perf/README.md)
- [Fixed engine experiments](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/engines/experiments.json)
- [RVV architecture files](https://github.com/MA-Gustave/vectorpath-rvv/tree/main/src/rvv)

## Governance and disclosure

- [Original AI policy](https://github.com/simdjson/simdjson/blob/master/AI_USAGE_POLICY.md)
- [Original contributing instructions](https://github.com/simdjson/simdjson/blob/master/CONTRIBUTING.md)
- [Original security policy](https://github.com/simdjson/simdjson/blob/master/SECURITY.md)
- [Fork AI policy](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/AI_USAGE_POLICY.md) / [fork contributing](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/CONTRIBUTING.md) / [fork security](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/SECURITY.md).
- [Licence: Apache-2.0 text](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/LICENSE) / [Licence: MIT text](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/LICENSE-MIT).

## Scientific work to attribute to original simdjson authors

- Geoff Langdale and Daniel Lemire, **Parsing Gigabytes of JSON per Second** (2019), [arXiv:1902.08318](https://arxiv.org/abs/1902.08318).
- John Keiser and Daniel Lemire, **On-Demand JSON: A Better Way to Parse Documents?** (2024), [arXiv:2312.17149](https://arxiv.org/abs/2312.17149).
- John Keiser and Daniel Lemire, **Validating UTF-8 In Less Than One Instruction Per Byte** (2021), [arXiv:2010.03090](https://arxiv.org/abs/2010.03090).

These citations describe the original team's work; they do not establish that the experimental fork was accepted or its performance reproduced by that team.

## Document version

Wiki drafted **13 October 2026** from the user-supplied source snapshot, the fork-scope documentation package and public project research notes. Because the wiki is maintained in a **separate Git repository**, it has its own edit history. Pages should be updated with evidence and commit identifiers when the experimental status changes.

## Release evidence note — 18 October 2026

**Current source validation scope:** Test 106 evidence applies to the frozen five benchmark-linked VectorPath C++ files; related x86/default CI #78 belongs to a different repository. Neither result changes authorship, licences or upstream contributor policies. See [release scope](Release-Status-and-Scope) and [CI limits](CI-Fuzzing-Valgrind-2026-10-18).
