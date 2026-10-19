> **Evidence snapshot — 18 October 2026.** This wiki documents the supplied frozen A2 source distribution and archived Test 106 evidence. It does **not** assert a GitHub release/tag exists or that the current `main` branch contains the distribution. VectorPath is an independent simdjson-derived fork, not upstream simdjson.

# Test 106 — final native performance and correctness

**Study:** 18 October 2026, two native RISC-V machines; frozen `VP_STABLE` vs `A2_ORIGINAL` vs `OFFICIAL_504` fallback, plus two Stage 2 options. The raw test archives and standalone English report are provided in the separate Test 106 release evidence bundle, not necessarily committed in the code repository.

## Primary DOM throughput: 18 original public JSON documents

| Variant vs official 5.0.4 **fallback** | Cloud-V | EPCC |
|---|---:|---:|
| `A2_ORIGINAL` | 1.6007× (+60.070%) | 1.8954× (+89.537%) |
| **`VP_STABLE` — delivery configuration** | **1.6007× (+60.071%)** | **1.8946× (+89.459%)** |
| `VP_SIMPLE` (experimental) | 1.5950× (+59.504%) | 1.9012× (+90.124%) |
| `VP_NL4` (experimental) | 1.5907× (+59.066%) | 1.9026× (+90.262%) |

**Aggregation:** within each host/phase/document/metric/variant, derive robust central throughput from repeated paired measurements, then calculate candidate/baseline ratios and take the **geometric mean over the 18 distinct public documents**. Samples are not treated as 167,835 independent JSON documents. The ratio is a **throughput** ratio, not latency speedup, not 60% fewer cycles and not the share of all JSONs accelerated.

## Stage attribution: stable / official fallback

| Stage | Cloud-V | EPCC |
|---|---:|---:|
| Stage 1 | **2.0376×** | **2.5035×** |
| Stage 2 | **1.2727×** | **1.4687×** |
| DOM end-to-end | **1.6007×** | **1.8946×** |

Stage throughputs use distinct timed operations. **Do not add or multiply these ratios** to obtain DOM throughput.

## Per-document results (confirmation)

The final two columns compare *identical source behavior before and after consolidating defaults*; the middle columns compare against official fallback. Documents receive equal weight regardless of byte size.

| Public JSON document | Bytes | Cloud-V stable / official | EPCC stable / official | Cloud-V stable / A2 | EPCC stable / A2 |
|---|---:|---:|---:|---:|---:|
| `apache_builds.json` | 127,275 | 1.719x | 2.210x | 0.9976x | 1.0005x |
| `canada.json` | 2,251,051 | 1.331x | 1.292x | 1.0001x | 0.9998x |
| `citm_catalog.json` | 1,727,204 | 1.528x | 1.758x | 1.0025x | 1.0011x |
| `github_events.json` | 65,132 | 2.076x | 2.658x | 1.0005x | 1.0009x |
| `google_maps_api_compact_response.json` | 11,812 | 1.252x | 1.615x | 1.0006x | 1.0003x |
| `google_maps_api_response.json` | 26,102 | 1.410x | 1.690x | 0.9992x | 0.9993x |
| `gsoc-2018.json` | 3,327,831 | 3.087x | 4.152x | 0.9978x | 0.9988x |
| `instruments.json` | 220,346 | 1.440x | 1.761x | 1.0013x | 1.0011x |
| `marine_ik.json` | 2,983,466 | 1.259x | 1.391x | 1.0023x | 1.0005x |
| `mesh.json` | 723,597 | 1.352x | 1.359x | 1.0018x | 0.9994x |
| `mesh.pretty.json` | 1,577,353 | 1.493x | 1.489x | 0.9994x | 0.9970x |
| `numbers.json` | 150,124 | 1.405x | 1.318x | 1.0000x | 0.9978x |
| `twitter.json` | 631,515 | 1.908x | 2.370x | 1.0011x | 1.0008x |
| `twitter_api_compact_response.json` | 10,075 | 1.767x | 2.283x | 1.0003x | 0.9991x |
| `twitter_api_response.json` | 15,253 | 1.829x | 2.263x | 0.9984x | 0.9996x |
| `twitter_timeline.json` | 42,233 | 1.572x | 1.974x | 1.0005x | 1.0006x |
| `twitterescaped.json` | 562,408 | 1.409x | 1.805x | 0.9983x | 0.9984x |
| `update-center.json` | 533,178 | 1.712x | 2.294x | 0.9985x | 0.9978x |

## Same-machine release acceptance

| Variant relative to unchanged A2 | Cloud-V geomean | Worst Cloud-V document | EPCC geomean | Gate outcome |
|---|---:|---|---:|---|
| `VP_STABLE` | +0.001% | 0.9976×, `apache_builds.json` | −0.041% | PASS both |
| `VP_SIMPLE` | −0.354% | 0.9851×, `twitter_api_compact_response.json` | +0.309% | PASS formal thresholds, but not a compelling universal upgrade |
| `VP_NL4` | −0.628% | **0.9797×**, `twitterescaped.json` | +0.382% | **FAIL Cloud-V** |

Predeclared gate: stable / A2 document-equal geomean **≥0.995×**; flag any public document below **0.980×**. **The shipping build remains `VP_STABLE`.** A measured small regression within tolerance is not mathematically zero; unchanged ELF digests reinforce code identity, while timing variability remains possible.

## JSONTestSuite: correctness and micro-document throughput

- **340 cases per machine**, including valid, invalid, implementation-dependent and auxiliary cases; zero reported cross-variant disagreement and zero declared-verdict mismatch. The `i_` group has no universal acceptance verdict.
- Of these, **95 valid tiny inputs** are 2–110 bytes (median **8 bytes**). On those 95 valid files, `VP_STABLE` / official fallback: **0.6665× Cloud-V** (−33.35%) and **0.8497× EPCC** (−15.03%). This limitation must accompany any headline throughput claim.
- The 340-case suite is valuable differential evidence but **not a proof of complete JSON grammar or memory safety**.

## Stage 2 synthetic escape probes (separate stratum)

| Candidate improvement over A2 | Cloud-V `SIMPLE_RUN` | Cloud-V `NL4` | EPCC `SIMPLE_RUN` | EPCC `NL4` |
|---|---:|---:|---:|---:|
| Mixed escape family | +34.34% | +33.18% | +39.19% | +38.20% |
| Repeated `\n` family | +32.45% | +37.04% | +38.13% | +46.35% |
| Unicode escape family | −0.22% | −2.94% | +0.07% | −0.18% |

At the synthetic *requested* 50% mixed-backslash density, stable A2 is only **0.431× fallback on Cloud-V** and **0.462× on EPCC**, whereas `VP_NL4 / A2` reaches **2.993× / 3.192×**. Those are deliberate stress patterns, not claims about normal production JSON. The extreme family does **not** outweigh regressions in ordinary public documents.

## Test conditions and interpretation

| Recorded condition | Cloud-V | EPCC |
|---|---|---|
| Run host | `bpf3-16G-2` | `rvc02` |
| Compiler | Native GCC `g++` | LLVM/Clang 16 cross-targeting riscv64 |
| ISA/ABI | `-march=rv64gcv -mabi=lp64d` | same |
| Common C++ flags | `-O3 -DNDEBUG -g0 -pthread -std=c++17` | same |
| Recorded CPU affinity | 8 | 2 |
| Test 106 measurement rows | 92,435 | 75,400 |
| Confirm rounds | 136 | 111 |

The two hosts have different compilers and run environments; **we have not causally established** which explains a +0.3% EPCC / −0.4% Cloud-V Stage 2 variation. Test 105 was designed to address this, but no native completed cross-compiler matrix is established.

**Earlier +64.1% Cloud-V (Test 89)** measured another corpus/comparator (official 5.0.3 VLS256), and **+62.90% Test 101** used a different benchmark process. Do not claim a regression in VectorPath based on subtracting these headline numbers; the stable and old A2 ELF digests in Test 106 matched. See [baseline interpretation](Performance-Interpretation-and-Baselines).
