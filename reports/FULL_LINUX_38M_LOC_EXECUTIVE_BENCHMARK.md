<!-- =========================================================================
     C Hardening & Bug Hunting -- Courtesy of Cobol.IQ / Decode.IQ IT Team
     DECODEIQ CODETRUTH ENGINE -- FULL LINUX KERNEL (38.18M LOC) DOSSIER
     File Role : Detailed anonymized executive benchmark & FinOps analysis
     ========================================================================= -->

# Full Linux Kernel (38.18M LOC) -- Anonymized Executive Benchmark Dossier

**Target:** `torvalds/linux` commit `5dff0c81e94cd72d52bdfbb6044462c1be10f8d0` (100% of repository `.c`/`.h` source tree)  
**Engine:** DecodeIQ Deterministic CodeTruth Engine (`v0.9.1`, 35 CERT-C / MISRA-C:2023 / CWE Top 25 / CWE-506 / EU CRA Annex I rules)  
**Mode:** `--audit-only --critical-found <DIR>` (non-destructive, 100% local, zero cloud/LLM inference)

---

## 1. End-to-End Scale & Performance Telemetry

| Telemetry Item | Measured Value |
| :--- | ---: |
| Total `.c` / `.h` Files Scanned | `64,924` |
| Total Source Lines Analyzed | `38,175,157 LOC` |
| Core 35-Rule Parallel Scan Time | `181.011 s` (`3m 01s`) |
| Sustained Throughput (Single Host) | `210,900 LOC/s` |
| 3-Pass Layered Triage Pack Export (9 Files) | `0.82 s` |
| Total End-to-End Wall-Clock Time | `181.83 s` |
| Process Exit Code / Crashes | `0` (`0` crashes, `0` stack overflows) |
| External Network Calls / LLM Tokens | `0` / `0` |
| `CWE-506` Supply-Chain Backdoor False Positives | `0` across `38,175,157 LOC` |

**Extrapolated 24-Hour Capacity (Single Node):** At `210,900 LOC/s` sustained, a single air-gapped DecodeIQ server processes roughly **18.2 billion LOC per 24 hours** with `$0` variable API or token billing.

---

## 2. Multi-Pass Distillation Funnel (Layer 0 -> Layer 3)

| Layer | Description | Findings | Delta vs Previous | Delta vs Layer 0 |
| :--- | :--- | ---: | ---: | ---: |
| **Layer 0** | Raw 35-rule scan output (`3,810` Critical / `49,915` High / `344,655` Medium / `0` Low) | `398,380` | - | - |
| **Layer 1** | Production Critical + High (`3,041` Crit / `43,359` High); `7,325` test/KUnit/selftest/tool items separated cleanly into `07_EXCLUDED_TESTS_AND_TOOLS.md` | `46,400` | `-88.4%` | `-88.4%` |
| **Layer 2** | High-Signal Pool surviving macro, variadic wrapper, `sizeof(...)` constant, and allocation-constant elimination (`75` L3 + `354` L2 review) | `429` | `-99.1%` | `-99.89%` |
| **Layer 3** | Zero-ambiguity pure defect shortlist (`01_LAYER3_PURE_BUGS.md`, `26.9 KB`) | `75` | `-82.5%` | **`-99.981%`** |

---

## 3. Domain Bucket Breakdown (Layer 1 Production Critical + High)

All production Critical + High findings remain preserved in four domain-sorted audit files so compliance teams never lose traceability while engineers work strictly from Layer 3 and Layer 2:

| Domain Bucket (Licensed Output File) | Production Crit+High Count |
| :--- | ---: |
| `03_LAYER1_MEMORY_AND_ALLOCATION.md` | `860` |
| `04_LAYER1_BUFFERS_AND_FORMAT_STRINGS.md` | `777` |
| `05_LAYER1_INTEGER_AND_TRUNCATION.md` | `43,681` |
| `06_LAYER1_CRYPTO_AND_BACKDOORS.md` | `1,082` |
| `07_EXCLUDED_TESTS_AND_TOOLS.md` (Separated at Pass 1) | `7,325` |

---

## 4. Layer-2 High-Signal Candidate Breakdown by CWE (`354` items -- file paths redacted)

| CWE ID | High-Signal Review Category | Layer-2 Count |
| :---: | :--- | ---: |
| `CWE-14` | Compiler-Elided `memset` on Secret Material (Crypto/Auth Paths) | `105` |
| `CWE-197` | Narrow-Through-Wider Truncation (`CVE-2026-139281` class, no `sizeof`) | `89` |
| `CWE-134` | Multi-Arg / Table-Indexed Non-Literal Format Strings | `74` |
| `CWE-208` | Non-Constant-Time `memcmp` on Secret/Auth Material | `51` |
| `CWE-476` | Unchecked Heap Allocation `NULL` Dereference | `26` |
| `CWE-680` | Allocation `runtime_var * runtime_var` Multiplication Overflow | `9` |

---

## 5. Commercial Redaction Boundary

All concrete file paths, line numbers, symbols, code snippets, and auto-remediation diffs from this 38.18M LOC run are intentionally withheld from public release.

- **Public Precision Verification:** For open, line-by-line code proof and `git apply --check`-verified mainline patches, see [`coboliqcom/linux-kernel-9m-loc-codetruth-audit`](https://github.com/coboliqcom/linux-kernel-9m-loc-codetruth-audit).
- **Commercial License:** Engineering organizations seeking unredacted 9-file triage packs, CI/CD release gates, SARIF 2.1.0, CycloneDX 1.5 SBOM, and EU CRA Annex I Technical Evidence Packs on their own C/C++ repositories can deploy Decode.IQ air-gapped via [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls).
