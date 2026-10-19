> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# FAQ

### Is this the official simdjson project?

No. It is a separately maintained experimental fork derived from the original library. See [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

### Are original upstream speed claims valid for the new RVV backend?

Not automatically. Upstream benchmark data describes its measured code/hardware. RVV-VLA results need their own validation and reproducible native measurements.

### Does the upstream project forbid AI-assisted development?

No. Its published policy **permits AI tools** subject to human review before requesting maintainer review. This fork uses a distinct methodology and makes **no request for upstream review or maintenance**. See [AI policy](https://github.com/MA-Gustave/vectorpath-rvv/wiki/AI-Development-Policy).

### Has the upstream project rejected this RVV-VLA work?

This documentation makes **no such claim**. The fork author has chosen not to submit the work under that contribution process.

### Can I use the fork commercially or downstream?

Use depends on the full set of applicable open-source and third-party licences and any relevant rights. The historical original simdjson library offers Apache-2.0 or MIT, but an independent assessment is required for specific redistributed components and modifications. See [Licences](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Licences-and-Credits).

### Should security bugs go to Daniel Lemire?

Only consult the original project's published contact and policy for a problem **reproducible in official unmodified simdjson**. Fork-specific flaws should be routed privately to the fork where possible, without automatically assigning work to upstream. See [Security](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Security-and-Reporting).

### Why do I see the word `simdjson` in CMake targets and namespaces?

Many identifiers remain inherited for compatibility with simdjson consumers. Naming is **not evidence of upstream endorsement**.

### Do QEMU VLEN tests prove real-device throughput?

No. They are functional checks. Use real RVV hardware and a documented measurement protocol for performance claims.

### Is there a self-tuning AI optimizer choosing plans automatically?

The available E00–E14 matrix is fixed. Research descriptions explicitly distinguish AI-assisted experiment planning from autonomous, self-tuning runtime selection.

### How can I verify that a result belongs to the current branch?

Require the exact Git SHA, reproducible commands and matching raw logs. Do not equate old lab numbers with the new v5 tree unless provenance establishes the connection.

### Why are the default A2 settings different from old wiki pages?

The 18 October 2026 RC consolidates A2 level 2, a 16 KiB gate and packed paths disabled. Older E00–E14 and migration pages are historical. See [Release candidate](Release-Candidate-A2-2026-10-18).

### Are SIMPLE_RUN and NL4 enabled in the version planned for delivery?

**No.** Both are present as optional compile-time experiments and default to disabled. Tests 103–104 showed large synthetic escape benefits but no clear universal improvement on ordinary public JSON on both targets.

### Is VectorPath already the benchmarked final release?

**No.** The documented 101–104 ratios measure the historic A2 experimental fork against the official **fallback** backend. New VectorPath RC correctness and performance must be verified by Test 106 on both machines before a final version is frozen.

### Is the Test 106 +60% / +89% improvement a speedup over every official simdjson implementation?

No. It is against **official simdjson 5.0.4 `fallback`**, on **18 pinned public documents**, per-document confirmation geomean. The fork is based on 5.0.3 and uses RVV-VLA. The 95 tiny valid JSONTestSuite fixtures are slower than fallback. [Measured scope](Test-106-Final-Results).

### Did VectorPath regress after +64.1% Cloud-V in Test 89?

The +64.1% headline used an exploratory corpus and official 5.0.3 VLS256 comparator. Tests 101–106 used a different comparator or measurement procedure. **Within Test 106**, stable/old-A2 is +0.001% Cloud-V, with identical ELF SHA; no meaningful *consolidation* regression was demonstrated. [Baselines](Performance-Interpretation-and-Baselines).

### Did GitHub CI #78 prove the VectorPath binary is free of RVV memory errors?

No. #78 ran in a **separate repository** at commit `81c6b1c`, with x86/default-implementation Valgrind replay; clean sampled logs are meaningful but not native RVV certification. [CI scope](CI-Fuzzing-Valgrind-2026-10-18).

### Is Test 107 worth rerunning for hours?

No. It is an **offline evidence audit**, not a benchmark; an hour-long “Not responding” state in Studio is abnormal. Preserve its previous report and Test 106 raw inputs. [Test 107](Test-107-Evidence-Audit).
