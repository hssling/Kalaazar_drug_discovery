# Kala-azar (Visceral Leishmaniasis) Host-Directed Therapy Pipeline

[![CI](https://github.com/hssling/Kalaazar_drug_discovery/workflows/CI/badge.svg)](https://github.com/hssling/Kalaazar_drug_discovery/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

Computational pipeline for identifying host-directed therapy (HDT) targets for **Visceral Leishmaniasis (Kala-azar)**, supporting India's elimination goal by enhancing macrophage activation and Th1 responses.

## Key Findings

### Priority Targets

| Rank | Target | Pathway | Rationale |
|------|--------|---------|-----------|
| 1 | **TNF** | Th1 | Macrophage activation |
| 2 | **IFNG** | Th1 | Critical for killing |
| 3 | **IL6** | Inflammasome | Acute phase |
| 4 | **NOS2** | Macrophage | iNOS killing |
| 5 | **NLRP3** | Inflammasome | IL-1 processing |

### Treatment Strategy

| Category | Drug | Evidence |
|----------|------|----------|
| First-line | AmBisome 10mg/kg | Standard |
| HDT adjunct | IFN-gamma | Clinical trials |
| HDT adjunct | IL-12 | Th1 polarization |
| PKDL | Miltefosine 12wk | Standard |

## Project Structure

```
Kalaazar_HDT_Pipeline/
├── config/kalaazar_config.yaml
├── data/gene_signature.csv
├── outputs/figures/, tables/
├── manuscripts/
│   ├── Manuscript_Kalaazar_HDT.docx
│   └── CoverLetter_Kalaazar_IJMR.docx
└── scripts/
```

## Quick Start

```bash
git clone https://github.com/hssling/Kalaazar_drug_discovery.git
cd Kalaazar_drug_discovery
pip install pandas numpy matplotlib seaborn python-docx
python scripts/run_pipeline.py
```

## India's Elimination Goal

- ~12,000 annual cases (declining)
- Bihar, Jharkhand, UP endemic belt
- AmBisome single-dose achieving >95% cure
- PKDL remains transmission reservoir

## Author

**Dr. Siddalingaiah H S**  
SIMS Tumkur, Karnataka, India  
hssling@yahoo.com | ORCID: 0000-0002-4771-8285

## License

MIT License

---

## 🏆 This is the 11th and FINAL disease in the 2026 HDT Portfolio!
