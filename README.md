# Adaptive Hierarchical Local Repair for State-Aware Routing in Flying Ad Hoc Networks

**ELM-CH-AODV-EM — research data and reproducibility**

This repository provides the processed simulation datasets and accompanying reproducibility material for manuscript Sensors-4755395.

## Research data

[Download the research-data package (v1.1)](https://github.com/raxmetullakabilov-svg/ELM-CH-AODV-EM-research-data/releases/download/v1.1/ELM_research_data_v1.1.zip)

[GitHub Release v1.1](https://github.com/raxmetullakabilov-svg/ELM-CH-AODV-EM-research-data/releases/tag/v1.1)

The dedicated release asset contains processed simulation datasets, archived run-level observations, statistical results, evidence tables, verification and analysis scripts, Supplementary Materials, and experiment provenance records.

## Included evidence

| Evidence | Coverage |
|---|---|
| H300 primary campaign | 144 run-level observations |
| H600 historical dataset | 96 run-level observations |
| STEP 7A mechanism ablation | 60 analysis rows |
| STEP 7.3C network-conditioned replay | 48 run-level summaries and 64 threshold-grid rows |
| Adaptation comparison | Six evaluated implementations across four seed identifiers each |
| AM-GPSR technical records | Four experimental seeds |
| Numerical evidence index | 13 main tables, 23 supplementary tables, 14 figures |

Overlapping cohorts do not constitute additional independent scenario realizations. H600 is preserved as historical evidence and is excluded from the current article comparisons.

## Verification

Extract the dedicated ZIP package and execute:

```bash
python scripts/verify_minimal_release.py
python scripts/rebuild.py --out recomputed
python scripts/rebuild_tables.py --out recomputed_tables
python scripts/test_release_integrity.py
```

SHA-256 of the v1.1 ZIP package:

`b63ec7a6f7f6ff92b7177a58436a19267545d3d3498103ff6c5c35a5a75ecd51`

## Reproducibility scope

The AM-GPSR results describe a ranked-failover adaptation. Equivalence to the original AM-GPSR implementation has not been established.

The package supports numerical and statistical verification. The complete original simulator, frozen raw packet traces, immutable scenario inputs, and historical simulation checkpoints are not included.

Attribution, usage conditions, provenance and verification boundaries are documented within the research-data package.

## Releases

- [v1.1 — Verified Research Data Release](https://github.com/raxmetullakabilov-svg/ELM-CH-AODV-EM-research-data/releases/tag/v1.1)
- [v1.0 — Minimal Research Data Release](https://github.com/raxmetullakabilov-svg/ELM-CH-AODV-EM-research-data/releases/tag/v1.0)
