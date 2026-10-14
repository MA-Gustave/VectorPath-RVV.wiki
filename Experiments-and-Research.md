> **Independent experimental fork:** Maintained by Gustave Leblanc (MA-Gustave), not the official simdjson project. [Scope and provenance](https://github.com/MA-Gustave/vectorpath-rvv/wiki/Scope-and-Provenance).

# Experiments and research method

## Research question

How far can a human operator steer low-level software optimization through AI-assisted implementation, experiment design and evidence review, while making **correctness and reproducibility** the conditions for accepting technical conclusions?

The method is documented separately in [AI-Orchestrated Experimental Development](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development). The method's central contribution is an **experimental and orchestration workflow**, not a proven universal speedup or an invention of autotuning.

## Observed workflow

1. Define hardware, baseline, explicit risks and measurement protocol.
2. Collect bounded optimization hypotheses in a versioned pattern library.
3. Create **fixed candidate configurations** with traceable compiler flags.
4. Run correctness tests before measuring throughput.
5. Measure diverse workloads and retain failure/regression cases.
6. Produce reports with raw logs and source provenance, not AI narrative alone.
7. Freeze the proposal before confirmatory evaluation on held-out workloads and ideally another machine.

This is a description of the published research method, **not** evidence that every phase has been completed for the v5 fork.

## Experimental matrix

The branch includes [`scripts/rvv/engines/experiments.json`](https://github.com/MA-Gustave/vectorpath-rvv/blob/main/scripts/rvv/engines/experiments.json), which records fifteen **predeclared** entries, E00–E14. The entries explore:

| Family | Examples from the experiment plan |
| --- | --- |
| Baseline / plan selection | historical baseline; bounded classifier; balanced plan |
| Structural indexing | dense input; word-mask writer; packed/disabled controls |
| Numbers | numeric workload sparse writer |
| Strings | text fast path; escaped strings; Unicode escapes; raw UTF-8 |
| Controls | packed quote/shift negative-control experiment |
| Stage 2 | experimental prefetch hint |

Do not describe these as a continuously adapting engine or automatically discovered winners: the matrix is fixed and the operator controls the campaign.

## Evidence classes

- **Documented observation:** backed by named logs, code snapshots or reproducible project data; not necessarily independently replicated.
- **Conceptual interpretation:** a proposed way to organize development work, not an established empirical law.
- **Publicly described method:** what readers can inspect in published scripts and procedures.
- **Hypothesis:** what requires a prospective experiment before claiming a result.

The related lab's figures must always be labelled with their own date, source provenance and limitations, especially where a historical source was a modified working tree. See the research project's [evidence ledger](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development/blob/main/docs/EVIDENCE_LEDGER.md) and [method](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development/blob/main/docs/PUBLIC_METHOD.md).

## Why keep the research separate?

The code fork contains implementation and test material. [RVV-VLA-Lab](https://github.com/MA-Gustave/vla-methodlab) contains related experiments and reports. The [AI-Orchestrated Experimental Development project](https://github.com/MA-Gustave/AI-Orchestrated-Experimental-Development) is the research interpretation, methodology and publication layer. The three repositories have distinct purposes; none substitutes for independent replication.
