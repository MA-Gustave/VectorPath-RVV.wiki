> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Native benchmarking: final methodology and reproducibility

**Primary final evidence:** completed [Test 106](Test-106-Final-Results), 18 original public JSON documents with per-document geometric-mean paired ratios in the **confirmation** phase. Official comparator: **simdjson 5.0.4 fallback**. Use native RISC-V; **QEMU is not a throughput platform**.

## Machines and compilers

| Environment | Cloud-V | EPCC |
|---|---|---|
| Host from Test 106 | `bpf3-16G-2` | `rvc02` |
| Target | riscv64, RVV-VLA | riscv64, RVV-VLA |
| Toolchain | Native GCC | LLVM/Clang 16 targeting riscv64 |
| ISA/ABI | `rv64gcv` / `lp64d` | same |
| Confirmation rows total, incl. all workloads | 92,435 rows across run | 75,400 rows across run |
| Affinity listed in run manifest | 8 CPUs | 2 CPUs |

## Variant matrix

- `OFFICIAL_504`: upstream official **fallback** reference.
- `A2_ORIGINAL`: pinned old A2; *internal* release control.
- `VP_STABLE`: frozen A2/16 KiB/packed off, Stage 2 original.
- `VP_SIMPLE`: experimental simple escape chaining; **not shipping**.
- `VP_NL4`: experimental four-`\n` optimization; **not shipping**.

Each variant is separately built in the appropriate run directory; keep the exact compiler, flags, definitions, corpus hash, backend selection and ELF hash. Compare on **the same machine** and document, not across EPCC/Cloud-V absolute GB/s values.

## Split populations (never merge)

- **18 public JSON files:** primary real-document performance headline and release gate. One ratio per public document, equal document weight.
- **95 tiny valid JSONTestSuite files:** secondary benchmark of documents 2–110 bytes; monitor regressions separately.
- **Remaining JSONTestSuite cases:** validity/conformance, not throughput data when invalid or implementation-defined.
- **Synthetic escapes:** targeted mechanism analysis, not population-level performance.

## Metric meaning

Compute `ratio = throughput(candidate) / throughput(reference)` for a paired document and take the **geometric mean** of ratios across documents. 1.6007× means 60.07% greater throughput on this aggregation, not 60.07% lower time for every document. Stage 1 and Stage 2 ratios characterize different operations and should not be summed.

## Qualification and historical interpretation

Test 106 stable-vs-old A2: **+0.001% Cloud-V** and **−0.041% EPCC**; both passed their preset non-regression gate. Test 89's +64.1% Cloud-V used another corpus and comparator and cannot be subtracted from Test 106. Test 105's compiler matrix remains unverified as complete in the supplied record.

Detailed native measurements, full per-document table and the source manifest are archived in the separate Test 106 evidence ZIP. More: [Test 106](Test-106-Final-Results), [baselines](Performance-Interpretation-and-Baselines), [build/toolchains](Build-and-Toolchains), [source custody](Release-Reproducibility-and-Provenance).
