> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# AI development policy — fork versus upstream

## The upstream policy belongs to upstream

The original [simdjson AI Usage Policy](https://github.com/simdjson/simdjson/blob/master/AI_USAGE_POLICY.md) allows contributors to use AI tools. It demands that contributions involving LLM-generated code or text be read and reviewed by a **human before requesting review from original project members**. It warns against sending unreviewed AI output for scarce maintainer time. It is **not a general ban on AI**.

That is the original project's contribution-review boundary. It is not a statement that the experimental fork's method has been approved or prohibited by upstream.

## This fork follows its own experimental method

**Gustave Leblanc (MA-Gustave)** directs an independent process involving AI-assisted hypothesis generation, candidate code, test automation, measurement analysis and report drafting. Human responsibilities remain research objectives, constraints, interpretation, provenance, licensing, risk, and publication accountability.

This process does **not** certify line-by-line manual inspection of all generated work to the upstream contribution standard. Nor does an AI-generated explanation make a measurement or code path correct: correctness gates, evidence and independent reproduction remain necessary.

See [research method](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development/blob/main/docs/PUBLIC_METHOD.md) and [attribution and privacy](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development/blob/main/docs/ATTRIBUTION_AND_PRIVACY.md).

## No upstream submission and no workload requested

I am **not submitting this experimental RVV-VLA work** to the original simdjson maintainers for PR review, acceptance, integration or maintenance.

I am **not asking them** to perform validation, debugging, repairs, tuning, security review, support or mentorship for this fork. I do not claim they rejected a specific submitted patch. The point is to respect their stated process without adopting it as my own experimental workflow.

## Independent use and limits

I may continue experimenting with, publishing and using the fork's results in other settings **where copyright, third-party rights and applicable licence terms permit**. No upstream endorsement, production readiness, security certification or general performance improvement is implied. Responsible users of the fork should test their actual workloads and operating conditions.

**Documents:** [fork AI policy](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/AI_USAGE_POLICY.md) · [upstream AI policy copy](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/UPSTREAM_AI_USAGE_POLICY.md) · [original published policy](https://github.com/simdjson/simdjson/blob/master/AI_USAGE_POLICY.md)

## Release evidence note — 18 October 2026

**Current source validation scope:** Test 106 evidence applies to the frozen five benchmark-linked VectorPath C++ files; related x86/default CI #78 belongs to a different repository. Neither result changes authorship, licences or upstream contributor policies. See [release scope](Release-Status-and-Scope) and [CI limits](CI-Fuzzing-Valgrind-2026-10-18).
