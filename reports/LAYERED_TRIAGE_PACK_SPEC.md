<!-- =========================================================================
     C Hardening & Bug Hunting -- Courtesy of Cobol.IQ / Decode.IQ IT Team
     DECODEIQ CODETRUTH ENGINE -- 3-PASS LAYERED TRIAGE PACK SPECIFICATION
     File Role : Specification & redacted JSON schema of --critical-found <DIR>
     ========================================================================= -->

# `--critical-found <DIR>` -- 3-Pass Layered Triage Pack Specification

In enterprise C/C++ audits, raw SARIF files on multi-million-LOC repositories routinely reach **300--500 MB** and exceed human review capacity. The `--critical-found <DIR>` flag (available in both CLI and MCP server modes) distills every scan into **9 structured, deterministic files** designed for immediate triage and CI/CD gating.

---

## 1. CLI & MCP Invocation

```bash
# Non-destructive high-speed audit + 3-pass layered triage pack
decodeiq harden-c /path/to/c_cpp_repo --audit-only --critical-found ./triage_out

# Combine with EU CRA Annex I compliance pack + SARIF + CycloneDX SBOM in one pass
decodeiq harden-c /path/to/c_cpp_repo --audit-only \
  --critical-found ./triage_out \
  --sarif ./audit.sarif \
  --sbom ./sbom.cdx.json \
  --cra-report ./eu_cra_annex1.md
```

---

## 2. Generated Directory Layout (9 Deterministic Files)

```text
triage_out/
|-- 00_EXECUTIVE_TRIAGE_SUMMARY.md        # CISO/Lead scorecard, 3-pass funnel table, verdict, subsystem heatmap
|-- 01_LAYER3_PURE_BUGS.md                # Pass 3: Zero-ambiguity defects (file:line, snippet, fix, rationale)
|-- 02_LAYER2_HIGH_SIGNAL_CANDIDATES.md   # Pass 2: High-signal review pool (var*var alloc, narrowing, NULL, crypto)
|-- 03_LAYER1_MEMORY_AND_ALLOCATION.md    # Pass 1: Full production domain bucket (memory & allocation)
|-- 04_LAYER1_BUFFERS_AND_FORMAT_STRINGS.md # Pass 1: Full production domain bucket (buffers, format strings, OS exec)
|-- 05_LAYER1_INTEGER_AND_TRUNCATION.md   # Pass 1: Full production domain bucket (integer safety & truncation)
|-- 06_LAYER1_CRYPTO_AND_BACKDOORS.md     # Pass 1: Full production domain bucket (CWE-506, secrets, crypto hygiene)
|-- 07_EXCLUDED_TESTS_AND_TOOLS.md        # Pass 1: Separated test/KUnit/selftest/script/tool findings
`-- critical_triage.json                  # CI/CD & issue-tracker JSON (funnel telemetry + L3/L2 arrays)
```

---

## 3. Redacted `critical_triage.json` Schema Preview

The machine-readable `critical_triage.json` enables zero-configuration CI/CD release gating (for example, fail pull requests whenever `funnel.layer3_pure_bugs > 0`, while surfacing `layer2_high_signal_candidates` as review warnings):

```json
{
  "schema_version": "2.0.0",
  "engine": "DecodeIQ Deterministic CodeTruth Engine",
  "pipeline": "3-Pass Layered Noise Elimination Funnel (Layer 0 -> Layer 1 -> Layer 2 -> Layer 3)",
  "target": "<project_root>",
  "funnel": {
    "files_scanned": 64924,
    "total_lines": 38175157,
    "layer0_raw_total": 398380,
    "pass1_excluded_tests_tools": 7325,
    "layer1_production_crit_high": 46400,
    "layer2_high_signal_pool": 429,
    "layer2_candidates_only": 354,
    "layer3_pure_bugs": 75
  },
  "layer3_pure_bugs": [
    {
      "layer": "L3-PURE",
      "severity": "CRITICAL",
      "cwe": "CWE-467",
      "cra_clause": "EU-CRA-2024/2847-Annex-I-Part-I-2a",
      "rule": "CERT-C-MEM35-SIZEOF-POINTER-MISMATCH",
      "subsystem": "<redacted_in_public_benchmark>",
      "file": "<redacted_in_public_benchmark>",
      "line": 0,
      "column": 0,
      "snippet": "<available_in_licensed_output>",
      "suggested_fix": "<available_in_licensed_output>",
      "explanation": "<available_in_licensed_output>"
    }
  ],
  "layer2_high_signal_candidates": [
    {
      "layer": "L2-HIGH",
      "severity": "CRITICAL",
      "cwe": "CWE-197",
      "rule": "CERT-C-INT31-NARROW-OFFSET-TRUNCATION",
      "file": "<redacted_in_public_benchmark>"
    }
  ]
}
```
