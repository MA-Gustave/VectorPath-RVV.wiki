> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Security and vulnerability reporting

## Scope determines the route

Security responsibilities **cannot be reduced to “the upstream core alone needs security.”** This repository may combine unmodified inherited code, modified shared code, RVV-VLA backend code and build/distribution changes. Every such component can introduce risk in the **integrated fork**.

| Affected code / reproduction | Reporting guidance |
| --- | --- |
| Vulnerability reproducible in **unmodified official simdjson** | Follow the [original simdjson SECURITY.md](https://github.com/simdjson/simdjson/blob/master/SECURITY.md) if you choose to report it to upstream. |
| Vulnerability present only in **RVV-VLA or fork changes** | Report privately to **MA-Gustave** by a private route available for this fork. Do not use upstream contacts by default. |
| Unclear or shared-origin vulnerability | Compare reproduction against a pristine official release and the fork, then choose appropriate coordinated disclosures. Do not expose exploit details in public. |

The original maintainer contact in an inherited security file should **not** be presented as the maintenance contact for this independent fork.

## Reporting to the fork

1. Avoid posting exploits, memory disclosure data, credentials or unpatched attack details in public Issues, Discussions or PR comments.
2. If GitHub private vulnerability reporting is enabled, use the [fork's private advisory submission](https://github.com/MA-Gustave/vectorpath-rvv/security/advisories/new). The page may be unavailable if not enabled.
3. Otherwise check the [MA-Gustave profile](https://github.com/MA-Gustave) for a suitable **private** contact method. No dedicated secure email address is asserted here.
4. When a secure channel exists, provide affected SHA, platform, compiler/flags, component, impact, minimal safe reproducer, and whether the behavior reproduces in original simdjson.

**No guaranteed response window, security audit or support SLA is offered.** If no private reporting path is available, do not assume a public issue is an acceptable place for sensitive details.

## Status of experimental code

- Native correctness had not yet been validated in the cited v5 migration snapshot.
- Functional tests and fuzzing are relevant but do not guarantee absence of memory-safety flaws.
- Downstream users must assess risks independently before production use.
- Original simdjson maintainers have **not** been asked to validate, repair or support this fork.

Read the [fork SECURITY.md](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/SECURITY.md) for the controlling project statement.

## Release evidence note — 18 October 2026

**Current source validation scope:** Test 106 evidence applies to the frozen five benchmark-linked VectorPath C++ files; related x86/default CI #78 belongs to a different repository. Neither result changes authorship, licences or upstream contributor policies. See [release scope](Release-Status-and-Scope) and [CI limits](CI-Fuzzing-Valgrind-2026-10-18).
