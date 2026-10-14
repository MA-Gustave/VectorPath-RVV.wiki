> **Historical research documentation:** migrated from the earlier experimental fork. Interpret dates and status with the archived snapshot; current source-of-truth is VectorPath RVV.

> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Project scope and provenance

## Two distinct projects

| | Original simdjson | Independent RVV-VLA fork |
| --- | --- | --- |
| Source | [https://github.com/simdjson/simdjson](https://github.com/simdjson/simdjson) | [https://github.com/MA-Gustave/vectorpath-rvv](https://github.com/MA-Gustave/vectorpath-rvv) |
| Accountability | Original authors, contributors and upstream maintainers | **Gustave Leblanc / MA-Gustave** for fork-specific development and published experiments |
| Scope | Existing core, APIs, architecture backends and historical publications | Experimental RVV-VLA backend and integration, experiments, tests and tooling |
| Governance | Official upstream rules and contributor policies | Fork's own published guidance and AI-assisted experimental workflow |
| Review and support | Upstream decides what to accept and support | No implied upstream review, validation, repair, or integration |

## Attribution by component, not by repository name

The integrated tree deliberately uses inherited `simdjson` interfaces, build targets and source names for compatibility. Such names do **not** make this repository an official release. The exact provenance of a **modified shared file** should be determined through the source history and copyright notices; it may combine inherited and experimental edits.

- Original authors include **Daniel Lemire, Geoff Langdale and John Keiser**, as stated in the inherited `AUTHORS` record. Other contributors retain their original credits.
- **Gustave Leblanc** coordinates and develops the fork-specific experimental RVV-VLA work. This is not a claim to authorship of the original parser.
- Preserve inherited notices and original history where appropriate; do not relabel historical results or papers as products of this fork.

## Policies are not transferable by implication

The original project's [AI policy](https://github.com/simdjson/simdjson/blob/master/AI_USAGE_POLICY.md) permits AI tools but requires contributors to read and review LLM-generated material **before asking its maintainers to review it**. That is an upstream contribution-review condition, not a blanket AI prohibition.

The fork uses a different research workflow and **does not submit this RVV-VLA work for upstream validation, debugging, repairs, optimization, support or integration**. It does not allege that a specific upstream PR was rejected. See [AI development policy](https://github.com/MA-Gustave/vectorpath-rvv/wiki/AI-Development-Policy).

The original project's [security policy](https://github.com/simdjson/simdjson/blob/master/SECURITY.md) is a contact route for **problems reproducible in unmodified official simdjson**, not a default route for fork-specific bugs. See [Security and reporting](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Security-and-Reporting).

## Governing records

The following files are present on the checked development branch and provide the primary project policies:

- [README.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/README.md) and [FORK_SCOPE.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/FORK_SCOPE.md)
- [AI_USAGE_POLICY.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/AI_USAGE_POLICY.md) vs. [UPSTREAM_AI_USAGE_POLICY.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/UPSTREAM_AI_USAGE_POLICY.md)
- [CONTRIBUTING.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/CONTRIBUTING.md) vs. [UPSTREAM_CONTRIBUTING.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/UPSTREAM_CONTRIBUTING.md)
- [AUTHORS](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/AUTHORS) / [CONTRIBUTORS](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/CONTRIBUTORS)
- [LICENSE](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/LICENSE) / [LICENSE-MIT](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/LICENSE-MIT)

**Licence and copyright obligations remain in effect independent of maintainer policies or the fork's decision not to send patches upstream.**
