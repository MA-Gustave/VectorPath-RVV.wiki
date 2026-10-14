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
