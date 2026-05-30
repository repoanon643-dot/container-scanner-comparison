# Replication Package

Replication data for the paper *"Toward Trustworthy Container Vulnerability Assessment: An Empirical Evaluation of Container Scanners."*

## Tools

- Trivy 0.69.3 (Aqua Security)
- Grype 0.110.0 (Anchore)
- OSV-Scanner 2.3.5 (Google)

All vulnerability databases pinned to the 2026-03-30 snapshot. All container images pinned by digest on 2026-03-31.

## Container Images (9)

| Group | Image | EOL |
|-------|-------|-----|
| A | vulnerables/web-dvwa | yes |
| A | bkimminich/juice-shop | no |
| B | nginx:1.19 | yes |
| B | node:14 | yes |
| B | python:3.8 | yes |
| C | alpine:3.19 | no |
| C | nginx:1.29.7 | no |
| C | node:20 | no |
| C | python:3.12 | no |

## Structure

```
replication-anon/
├── raw_scanner_outputs/    Raw JSON output, one file per (tool, image)
│   ├── grype/              Grype scan results (9 JSONs)
│   ├── osv/                OSV-Scanner scan results (9 JSONs)
│   └── trivy/              Trivy scan results (9 JSONs)
├── derived/                Aggregated analysis data
│   ├── analysis_tables.json    Per-image overlap, severity, CWE stats
│   ├── benchmark_summary.json  Per-(tool,image) execution-time runs
│   ├── parsed_results.json     Normalised finding records
│   └── tables/                 CSVs matching paper tables/figures
└── figures/                Generated figures (PNG)
```

## Mapping Paper Claims to Files

- Table 1 (counts) → `derived/tables/table1_core_counts.csv`
- Table 2 (fix rates) → `derived/tables/table2_fix_status_*.csv`
- Table 3 (CVE overlap) → `derived/tables/table3_cve_overlap.csv`
- Table 4 (severity agreement) → `derived/tables/table4_severity_agreement.csv`
- Table 5 (CWE breakdown) → `derived/tables/table5_*.csv`
- Table 6 (performance) → `derived/tables/table6_performance.csv`
- Figures referenced in the paper → `figures/`

## Format Notes

Raw outputs are unmodified scanner JSON. Grype reports may use GHSA-prefixed identifiers; CVE aliases are present in the `relatedVulnerabilities` field. OSV-Scanner reports at advisory granularity (one advisory may bundle multiple CVEs).
