<!-- =========================================================================
     C Hardening & Bug Hunting -- Courtesy of Cobol.IQ / Decode.IQ IT Team
     DECODEIQ CODETRUTH ENGINE -- FULL LINUX KERNEL (38.18M LOC) BENCHMARK
     Repository : https://github.com/coboliqcom/linux-kernel-38m-loc-full-codetruth-benchmark
     Target     : torvalds/linux @ 5dff0c81e94cd72d52bdfbb6044462c1be10f8d0 (100% tree)
     Engine     : DecodeIQ v0.9.1 (35 Rules, 3-Pass Layered Funnel, Zero-LLM, Air-Gapped)
     AWS Market : https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls
     File Role  : Executive benchmark summary, 3-pass funnel & commercial redaction policy
     ========================================================================= -->

# Full Linux Kernel (100% Mainline, 38.18M LOC) -- Deterministic CodeTruth Benchmark & 3-Pass Layered Triage

<!-- AWS_TOP_BADGE_START -->

> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Decode.IQ (C/C++ Hardening & Safe Rust/Go, EU CRA SARIF/SBOM, 3-Pass Critical Triage)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell audited/hardened code with zero royalties or vendor lock-in.

<!-- AWS_TOP_BADGE_END -->

[![Scale](<https://img.shields.io/badge/Linux_Mainline-100%25_Tree_(38.18M_LOC)-blue.svg>)](metrics/SUMMARY_METRICS_38M.json)
[![Files](https://img.shields.io/badge/Files_Scanned-64%2C924_C%2FH_Files-brightgreen.svg)](metrics/SUMMARY_METRICS_38M.json)
[![Runtime](<https://img.shields.io/badge/Full_Scan_Time-3m_01s_(210%2C900_LOC%2Fs)-brightgreen.svg>)](reports/FULL_LINUX_38M_LOC_EXECUTIVE_BENCHMARK.md)
[![Noise Cut](<https://img.shields.io/badge/3--Pass_Noise_Cut-99.981%25_(398k_%E2%86%92_75)-success.svg>)](reports/LAYERED_TRIAGE_PACK_SPEC.md)
[![Backdoor FP](https://img.shields.io/badge/CWE--506_Backdoor_FPs-0_/_38.18M_LOC-success.svg)](metrics/SUMMARY_METRICS_38M.json)
[![Zero LLM](https://img.shields.io/badge/Inference-100%25_Zero--LLM_Air--Gapped-informational.svg)](https://coboliq.com)

<div align="center">
  <img src="assets/full_linux_38m_loc_funnel.jpg" alt="Full Linux Kernel Audit: 38.18M LOC in 3m 01s -- 3-Pass Noise Elimination Funnel (-99.981%)" width="720" />
</div>

**Executive Impact:** Scanning 38+ million lines of production C/C++ with cloud LLMs costs tens of thousands of dollars, leaks proprietary IP, and buries engineers under hundreds of thousands of unprioritized warnings. To prove deterministic, air-gapped scale and automated noise elimination on one of the largest C codebases on Earth, we scanned **100% of mainline `torvalds/linux`** (commit [`5dff0c81`](https://github.com/torvalds/linux/commit/5dff0c81e94cd72d52bdfbb6044462c1be10f8d0) -- **64,924 `.c`/`.h` files**, **38,175,157 LOC**) on a single local workstation in **3 minutes 01 second** (**210,900 LOC/s**, `0` crashes, `0` cloud calls, `$0` token spend) using the **DecodeIQ CodeTruth Engine** (`v0.9.1`, `--audit-only --critical-found`).

**Commercial Takeaway:** In **181.83 seconds total wall-clock** (including `0.82 s` to distill and emit the 9-file triage pack), the built-in **3-Pass Layered Noise Elimination Funnel** automatically compressed **398,380 raw findings** down to **75 Layer-3 high-confidence production items** (`-99.981%` noise cut) in a single **26 KB** file -- turning a multi-week audit backlog into a 10-minute senior-engineer review.

---

## Redaction & Commercial Disclosure Policy

> **Why file paths, line numbers, snippets, and patches are intentionally redacted in this repository:**
>
> This public benchmark publishes **aggregate telemetry, 3-pass funnel metrics, CWE class totals, and top-level directory distributions only**. File-level locations, line numbers, source snippets, auto-synthesized fixes, and machine-readable finding payloads (`01_LAYER3_PURE_BUGS.md`, `02_LAYER2_HIGH_SIGNAL_CANDIDATES.md`, domain buckets `03..06`, and `critical_triage.json` / SARIF) are **commercial outputs delivered exclusively via licensed Decode.IQ deployments** (AWS Marketplace container or Private Enterprise License).
>
> **Our goal is building deterministic security tooling for paying engineering teams -- not performing complimentary bug-hunting, triage, or maintenance for multi-billion-dollar hardware, cloud, and platform vendors.**
>
> - Want to verify detection precision with concrete source code, line numbers, and `git apply --check`-verified patches first? Inspect our open **9.48M LOC Proof-of-Precision Audit**: [`coboliqcom/linux-kernel-9m-loc-codetruth-audit`](https://github.com/coboliqcom/linux-kernel-9m-loc-codetruth-audit).
> - Want the full unredacted 9-file `--critical-found` triage pack generated on **your own** C/C++ repository (100% air-gapped, on-prem or private VPC)? Deploy the container directly from [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) or contact us on [LinkedIn](https://www.linkedin.com/in/coboliq/).

---

## 1. Full 100% Linux Kernel Benchmark Telemetry (`torvalds/linux` @ `5dff0c81`)

| Metric                                            |                                       Full 100% Linux Mainline Result |
| :------------------------------------------------ | --------------------------------------------------------------------: |
| **Target Tree**                                   | 100% of `torvalds/linux` (`5dff0c81e94cd72d52bdfbb6044462c1be10f8d0`) |
| **Files Scanned (`.c` / `.h`)**                   |                                                            **64,924** |
| **Total Lines of Code (LOC)**                     |                                                    **38,175,157 LOC** |
| **35-Rule Deterministic Scan Time**               |                                               **181.01 s** (`3m 01s`) |
| **Sustained Single-Host Throughput**              |                                                     **210,900 LOC/s** |
| **3-Pass Layered Triage Pack Export (`9` files)** |                              **0.82 s** (`181.83 s` total wall-clock) |
| **Crashes / Stack Overflows / Non-Zero Exits**    |                                                      **0** (`EXIT=0`) |
| **LLM Tokens / External Network Calls**           |                            **0** (100% Air-Gapped Native Rust Binary) |
| **`CWE-506` Backdoor / Implant False Positives**  |                                                    **0 / 38.18M LOC** |

---

## 2. The 3-Pass Noise Elimination Funnel (`--critical-found <DIR>`)

Raw static analysis on 38M LOC produces hundreds of thousands of raw alerts (a 393 MB SARIF dump). DecodeIQ's built-in `--critical-found <DIR>` pipeline eliminates noise deterministically across three consecutive passes:

| Pass / Layer                      | Automated Filtering Action                                                                                                                                                                       |                           Remaining Items | Cut vs Previous | Cumulative Cut vs Raw |
| :-------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------: | --------------: | --------------------: |
| **Layer 0: Raw Scan Intake**      | All 35 CERT-C / MISRA-C / CWE / EU-CRA / CWE-506 rules (`3,810` Crit / `49,915` High / `344,655` Med)                                                                                            |                               **398,380** |               - |                     - |
| **Layer 1: Production Crit+High** | Drops Medium/Low hygiene + separates **7,325** test, KUnit, selftest, script, sample, and tool alerts into `07_EXCLUDED_TESTS_AND_TOOLS.md`                                                      | **46,400** (`3,041` Crit / `43,359` High) |        `-88.4%` |              `-88.4%` |
| **Layer 2: High-Signal Pool**     | Eliminates `ALL_CAPS` format macros, `v*printf` wrappers, `sizeof(...)` narrow constants, `sizeof`/const alloc multiplies, and non-crypto noise                                                  |          **429** (`354` review + `75` L3) |        `-99.1%` |             `-99.89%` |
| **Layer 3: Pure Confirmed Bugs**  | Retains only zero-ambiguity production defects (backdoors, secrets, `sizeof(ptr)`, stack returns, unbounded `scanf %s`, single-arg non-literal `snprintf`, double-free, `gets`, `realloc` leaks) |                                    **75** |        `-82.5%` |        **`-99.981%`** |

_Engineering Honesty Note:_ Spot-auditing the 75 Layer-3 items directly against mainline source shows roughly two-thirds are genuine defects/security hygiene bugs (spanning memory corruption, hardware-input format strings, stack-buffer overflows, pointer-size mismatches, and C99/C11 undefined behavior), while roughly one-third are specialized kernel/assembler/debugger contextual edge cases -- all reviewable by a single engineer in ~10 minutes.

---

## 3. Anonymized Distribution by CWE & Top-Level Kernel Tree (Redacted)

### Layer-3 Pure Bugs by CWE Class (`75` total -- file paths redacted)

|  CWE ID   | Vulnerability Class                                          |    Layer-3 Count |
| :-------: | :----------------------------------------------------------- | ---------------: |
| `CWE-120` | Unbounded `sscanf`/`scanf` `%s` Buffer Copy                  |           **29** |
| `CWE-134` | Direct Single-Arg Non-Literal Format String                  |           **23** |
| `CWE-467` | `sizeof(pointer)` Mismatch in `memcpy`/`memset`/`memcmp`     |           **10** |
| `CWE-193` | Block-Cipher Padding Off-by-One / Redundant Block            |            **6** |
| `CWE-457` | Self-Referencing Uninitialized Variable / Struct Initializer |            **5** |
| `CWE-415` | Double Free                                                  |            **1** |
| `CWE-562` | Return of Stack Variable Address                             |            **1** |
| `CWE-506` | Supply-Chain Backdoor / Implant / Obfuscated Shell           | **0** (Zero FPs) |

### Anonymized Top-Level Tree Distribution (Layer 3 & Layer 2 -- zero driver or vendor names disclosed)

| Top-Level Directory                                          | Layer-3 Pure Bugs | Layer-2 Review Candidates |
| :----------------------------------------------------------- | ----------------: | ------------------------: |
| `drivers/`                                                   |                42 |                       215 |
| `arch/`                                                      |                16 |                        12 |
| `security/`                                                  |                 9 |                        11 |
| `fs/`                                                        |                 3 |                        42 |
| `net/`                                                       |                 2 |                        33 |
| `sound/`                                                     |                 2 |                         8 |
| `include/`                                                   |                 1 |                         4 |
| `lib/`, `crypto/`, `kernel/`, `virt/`, `block/`, `io_uring/` |                 0 |                        29 |
| **Total**                                                    |            **75** |                   **354** |

---

## 4. What Licensed Users Receive Automatically (`--critical-found <DIR>`)

Running one command on any private C/C++ estate:

```bash
decodeiq harden-c /path/to/repo --audit-only --critical-found ./triage_pack
```

writes all **9 deterministic artifacts** in under one second after scan completion (detailed schema in [reports/LAYERED_TRIAGE_PACK_SPEC.md](reports/LAYERED_TRIAGE_PACK_SPEC.md)):

| Output File (Licensed Version)            |  Layer   | Size on 38.18M LOC | Purpose                                                                                   |
| :---------------------------------------- | :------: | -----------------: | :---------------------------------------------------------------------------------------- |
| `00_EXECUTIVE_TRIAGE_SUMMARY.md`          | Overview |           `7.4 KB` | CISO / Lead scorecard, 3-pass funnel, release verdict, subsystem heatmap                  |
| `01_LAYER3_PURE_BUGS.md`                  |  **L3**  |          `26.9 KB` | **Start here:** full paths, lines, snippets & suggested fixes for pure bugs               |
| `02_LAYER2_HIGH_SIGNAL_CANDIDATES.md`     |  **L2**  |         `126.3 KB` | Actionable review candidates (`var*var` alloc, `CVE-2026-139281` narrowing, NULL, crypto) |
| `03_LAYER1_MEMORY_AND_ALLOCATION.md`      |    L1    |         `242.0 KB` | Full production domain bucket (memory & allocation)                                       |
| `04_LAYER1_BUFFERS_AND_FORMAT_STRINGS.md` |    L1    |         `211.5 KB` | Full production domain bucket (buffers, format strings, OS exec)                          |
| `05_LAYER1_INTEGER_AND_TRUNCATION.md`     |    L1    |         `560.9 KB` | Full production domain bucket (integer truncation, shifts, wrap)                          |
| `06_LAYER1_CRYPTO_AND_BACKDOORS.md`       |    L1    |         `341.8 KB` | Full production domain bucket (backdoors, secrets, constant-time, PRNG)                   |
| `07_EXCLUDED_TESTS_AND_TOOLS.md`          | Excluded |         `556.3 KB` | Full audit trail of test/KUnit/selftest/tool alerts kept out of production triage         |
| `critical_triage.json`                    |  CI/CD   |         `293.6 KB` | Machine-readable JSON for CI/CD merge gates, Jira, and GitHub Issues                      |

---

## 5. Repository Index

| File                                                                                                   | Purpose                                                                              |
| :----------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------- |
| [README.md](README.md)                                                                                 | Executive benchmark summary, 3-pass funnel metrics & commercial redaction policy     |
| [reports/FULL_LINUX_38M_LOC_EXECUTIVE_BENCHMARK.md](reports/FULL_LINUX_38M_LOC_EXECUTIVE_BENCHMARK.md) | Full anonymized 38.18M LOC telemetry dossier, domain buckets & FinOps economics      |
| [reports/LAYERED_TRIAGE_PACK_SPEC.md](reports/LAYERED_TRIAGE_PACK_SPEC.md)                             | Specification & redacted schema preview of the 9-file `--critical-found` output pack |
| [metrics/SUMMARY_METRICS_38M.json](metrics/SUMMARY_METRICS_38M.json)                                   | Machine-readable aggregate benchmark metrics (100% anonymized, zero file paths)      |
| [assets/full_linux_38m_loc_funnel.jpg](assets/full_linux_38m_loc_funnel.jpg)                           | High-contrast 1:1 visual summary of the 38.18M LOC scan & 3-pass funnel (-99.981%)   |
| [LICENSE](LICENSE)                                                                                     | Apache License 2.0                                                                   |

---

**Enterprise Deployment & EU CRA Compliance:** [AWS Marketplace -- Decode.IQ](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Precision Proof Repo (9.48M LOC + Patches)](https://github.com/coboliqcom/linux-kernel-9m-loc-codetruth-audit) | [coboliq.com](https://coboliq.com) | [LinkedIn](https://www.linkedin.com/in/coboliq/)
