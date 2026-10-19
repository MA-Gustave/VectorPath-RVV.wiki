> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Contributing and support

## Where should a proposal go?

- For a proposed change to **official simdjson**, consult the official [contribution guide](https://github.com/simdjson/simdjson/blob/master/CONTRIBUTING.md) and [AI policy](https://github.com/simdjson/simdjson/blob/master/AI_USAGE_POLICY.md). Their rules and review capacity are theirs to determine.
- For issues about the **experimental RVV-VLA fork**, consult [fork CONTRIBUTING.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/CONTRIBUTING.md), [AI policy](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/AI_USAGE_POLICY.md), and [Security and reporting](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Security-and-Reporting).
- The current fork is **not an upstream submission channel**. Do not ask the original project to validate, debug, integrate or maintain the experiments on the fork author's behalf.

## Fork reports with actionable evidence

Include a reproducible command, expected versus observed behavior, SHA, compiler versions, target flags, hardware and VLEN, relevant JSON inputs, test failures, and log/corpus hashes when possible. If a benchmark is involved, separate Stage 1, Stage 2 and DOM observations and provide the comparison baseline.

For potential vulnerabilities, **avoid a public report** containing exploitable details. See [Security and reporting](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Security-and-Reporting).

## Maintenance expectations

This is a publicly readable experimental project, not a guarantee of bug triage, compatibility commitments, production support, or acceptance of external contributions. No response deadline is offered. A published branch is not an upstream release.

## How to research responsibly

Keep negative results and known problems visible. Identify AI assistance, unverified hypotheses and missing native validation. Avoid treating the original project's speed claims, papers or users as independently demonstrated RVV-VLA outcomes.

## Release evidence note — 18 October 2026

**Current source validation scope:** Test 106 evidence applies to the frozen five benchmark-linked VectorPath C++ files; related x86/default CI #78 belongs to a different repository. Neither result changes authorship, licences or upstream contributor policies. See [release scope](Release-Status-and-Scope) and [CI limits](CI-Fuzzing-Valgrind-2026-10-18).
