# NeuroGuard Phase 2
### Dataset Harmonization, Site Analysis, and Scientific Feature Engineering

> **Transforming NeuroGuard from a validation tool into a reproducible neuroimaging quality and harmonization platform.**

---

# Overview

Phase 1 established NeuroGuard as an automated validation and quality control framework for neuroimaging datasets. It ensured that datasets were structurally correct, complete, and suitable for downstream processing.

Phase 2 expands NeuroGuard beyond subject-level quality control into **dataset-level scientific analysis**.

Instead of validating individual MRI scans in isolation, NeuroGuard now analyzes entire multi-site studies, identifies systematic differences between hospitals and scanners, harmonizes derived imaging features, and prepares reproducible outputs for advanced statistical modeling.

By the end of Phase 2, researchers should be able to combine MRI datasets from multiple hospitals, execute a single NeuroGuard workflow, and obtain a comprehensive overview of dataset quality, scanner effects, site variability, and harmonized features ready for downstream statistical analysis.

NeuroGuard is no longer simply a quality control tool—it becomes the first stage of a reproducible neuroimaging research pipeline.

---

# Goals

The primary objectives of Phase 2 are to:

- Aggregate information across entire neuroimaging studies.
- Detect variability introduced by different hospitals and imaging sites.
- Analyze scanner-specific acquisition characteristics.
- Harmonize derived neuroimaging features across scanners.
- Produce interpretable quality and reproducibility scores.
- Generate publication-ready reports and visualizations.
- Export standardized datasets for Bayesian hierarchical modeling and other statistical workflows.
- Integrate seamlessly with Brainlife and other reproducible neuroscience platforms.

---

# What Phase 2 Adds

Compared to Phase 1, NeuroGuard now introduces:

- Dataset aggregation
- Site-level statistics
- Scanner bias analysis
- Feature harmonization
- Advanced quality scoring
- Dataset-wide reporting
- Scientific feature exports
- Reproducibility metadata
- Publication-ready visualizations

---

# Phase 2 Architecture

```text
                           Raw MRI Dataset
                                 │
                                 ▼
                     Phase 1 Validation Engine
                                 │
          ┌──────────────────────┴──────────────────────┐
          ▼                                             ▼
     File Validation                             Image Validation
          │                                             │
          └──────────────────────┬──────────────────────┘
                                 ▼
                     Dataset Aggregation Engine ──────────┐
                                 │                        │
          ┌──────────────────────┴──────────────────────┐ │
          ▼                                             ▼ ▼
                 Harmonization Engine          QC Scoring Engine
                         │                              │
                         ▼                              ▼
                 Dataset Statistics Engine       AI Copilot Layer
                         │                              │
                         ▼                              ▼
                 Bayesian Feature Export Engine   - Harmonization Advisor
                         │                        - Model Recommendation
                         ▼                        - Methods Auto-Draft
           Brainlife Outputs + Reports + JSON + CSV ◄────┘
```

The architecture remains modular, ensuring the AI Copilot layer serves as an interpretive advisor that consumes statistical outputs rather than modifying the scientific calculations.

---

# Updated Project Structure

```text
neuroguard/

├── harmonization/
│   ├── combat.py
│   ├── scanner_effect.py
│   ├── normalization.py
│   └── feature_scaling.py
│
├── scoring/
│   ├── score_engine.py
│   ├── weighting.py
│   └── confidence.py
│
├── statistics/
│   ├── site_summary.py
│   ├── demographics.py
│   └── acquisition.py
│
├── ai/
│   ├── harmonization_advisor.py
│   ├── model_advisor.py
│   └── methods_draft.py
│
├── bayesian/
│   ├── export.py
│   ├── pymc_format.py
│   └── stan_format.py
│
├── reports/
│   ├── dashboard.py
│   ├── plots.py
│   └── html.py
│
├── brainlife/
│   ├── app.py
│   ├── config.py
│   └── outputs.py
```

At this stage, NeuroGuard evolves from a validator into a scientific software platform capable of supporting reproducible multi-site neuroimaging research.

---

# Development Roadmap

---

# Week 7 — Dataset Aggregation Engine

## Objective

Phase 1 evaluated subjects independently.

Phase 2 begins analyzing the dataset as a complete scientific study.

For example:

```text
Hospital A

120 Subjects

Hospital B

95 Subjects

Hospital C

83 Subjects
```

The aggregation engine automatically summarizes:

- Number of subjects per site
- Scanner manufacturers
- Scanner models
- Acquisition protocols
- Subject demographics
- Age distributions
- Sex distributions
- Missing imaging modalities
- Average voxel sizes
- Average image dimensions
- Orientation consistency
- Metadata completeness

This immediately allows researchers to identify inconsistencies before running computationally expensive analyses.

---

## Expected Outputs

Example:

```text
Sites

Hospital A

120 Subjects

Hospital B

95 Subjects

Hospital C

83 Subjects

--------------------------------

Scanner Vendors

Siemens

GE

Philips

--------------------------------

Missing Modalities

FLAIR

12 Subjects

T2

5 Subjects

--------------------------------

Average Voxel Size

1.0 × 1.0 × 1.0 mm
```

---

# Week 8 — Harmonization Engine & AI Advisor

## Objective

Different MRI scanners often produce systematic measurement differences that are unrelated to biology. The Harmonization Engine reduces these scanner-induced batch effects using established statistical harmonization techniques.

Importantly:

**NeuroGuard does not modify raw MRI images.**

Instead, it harmonizes **derived numerical features** (such as cortical thickness, regional volumes, and diffusion metrics), keeping raw and harmonized values separate.

---

## Example Input

| Subject | Site | Scanner | Age | Sex | Diagnosis | Thalamus Volume |
|----------|------|----------|-----|-----|-----------|-----------------|
| 001 | Hospital A | Siemens | 54 | F | Control | 14200 |
| 002 | Hospital B | GE | 53 | F | Control | 15080 |

---

## After Harmonization


39.4
```

Researchers can immediately determine whether scanner hardware introduces systematic variability into the study.

---

# Site Effect Analysis

For studies involving multiple institutions:

```text
Nigeria

Kenya

South Africa

Oxford
```

NeuroGuard reports:

- Average voxel size
- Mean intensity
- Cortical thickness
- ROI distributions
- Mean QC score
- Metadata completeness
- Acquisition parameter variability

These summaries help researchers identify systematic site-specific effects before statistical analysis.

---

# Week 9 — Advanced Quality Scoring

Phase 1 introduced a basic reproducibility score.

Phase 2 expands this into a transparent multi-dimensional quality assessment.

Example:

```text
Overall Dataset Quality

91 / 100

--------------------------------

BIDS Compliance

100

Metadata

96

Orientation

100

Dimensions

98

Image Integrity

92

Scanner Consistency

87

Site Consistency

83

Motion

78

Harmonization Confidence

95
```

Each score is computed independently before contributing to the overall dataset quality score.

---

# Confidence Scores

Every quality metric is accompanied by a confidence estimate.

Example:

```text
Metadata Quality

95

Confidence

99%

----------------------------

Motion Quality

81

Confidence

72%
```

Future Bayesian models can replace these rule-based confidence estimates with probabilistic uncertainty measures.

---

# Week 10 — Dataset Reports & AI Guidance

Phase 2 introduces comprehensive study-level reporting, automatic publication-ready visualizations, and standardized statistical data exports.

---

# Bayesian Feature Export Layer

This layer bridges NeuroGuard with downstream statistical analysis. Phase 2 does **not** perform Bayesian inference. Instead, it prepares standardized feature tables (e.g., CSV, Parquet, PyMC/Stan formats) containing covariates, QC scores, raw volume measurements, and harmonized volume measurements.

---

# AI-Powered Modeling Recommendations & Manuscript Drafting

The AI Copilot layer assists researchers in transitioning from standardized data files to actual scientific papers:

### 1. Bayesian Model Recommendation
The AI assistant inspects the exported dataset schema, metadata, and site distributions, and recommends appropriate hierarchical model configurations to account for batch effects.
* **Example Recommendation**:
  > **Outcome**: `Thalamus Volume`
  > **Recommended Model**: Bayesian Hierarchical Regression (using Bambi/PyMC)
  > - **Fixed Effects**: `diagnosis` (PD vs Control), `age`, `sex`
  > - **Random Effects**: `site` (to account for hospital differences), `scanner` (to account for scanner vendor differences)
  > *Rationale: Hospital B and Hospital C exhibit significant differences in mean SNR, and sample sizes per site are highly unequal. Partial pooling will prevent over-fitting to smaller sites.*

### 2. Automatic Methods Draft
The software compiles pipeline information (software version, pre-checks, QC criteria, ComBat harmonization parameters) into a drafted methods section suitable for academic publications.
* **Example Draft**:
  > *"We evaluated dataset quality using NeuroGuard (version 2.0.0). Of the 254 subjects, 242 passed structural quality control, while 12 were flagged with warnings due to missing metadata (n=9) or failed integrity checks (n=3). Derived anatomical regional volumes (Thalamus Volume) were harmonized across 4 sites and 3 scanner vendors using NeuroCombat to minimize systematic scanner-induced variance..."*

---

# Automatic Visualizations

NeuroGuard generates publication-ready figures, including:

- Subject count by site
- Scanner vendor distribution
- Age/Sex distributions
- QC score and voxel size distributions
- Scanner/Site consistency comparisons
- Metadata completeness charts

---

# Brainlife Integration

Phase 2 behaves as a mature Brainlife application.

Each output serves a clearly defined purpose.

```text
output/

├── report.html
├── report.json
├── summary.csv
├── harmonized_features.csv
├── site_statistics.csv
├── qc_scores.csv
├── plots/
└── logs/
```

This modular output structure enables seamless integration with downstream Brainlife applications.

---

# Reproducibility Logging

Every execution records sufficient metadata to reproduce the analysis.

Example:

```text
NeuroGuard Version

2.0.0

Python

3.12

NiBabel

5.2

PyBIDS

0.17

Docker Image

sha256:...

Execution Time

5m 18s
```

These logs support transparent, reproducible computational neuroscience.

---

# Testing Strategy

The Phase 2 test suite expands significantly.

Automated tests cover:

- Malformed BIDS datasets
- Missing metadata
- Corrupted NIfTI files
- Multi-site datasets
- Harmonization outputs
- Scanner effect analysis
- Dataset aggregation
- Report generation
- Bayesian exports
- Brainlife integration

A comprehensive testing framework is essential for ensuring scientific reliability and encouraging adoption by the wider neuroimaging community.

---

# Technology Stack

| Purpose | Library |
|----------|---------|
| Image IO | NiBabel |
| Dataset Parsing | PyBIDS |
| Numerical Computing | NumPy |
| Data Processing | Pandas |
| Plotting | Matplotlib / Plotly |
| Harmonization | neuroCombat / neuroHarmonize |
| CLI | Typer |
| HTML Reports | Jinja2 |
| Validation | Pydantic |
| Logging | Rich + Python Logging |

---

# Deliverables

At the completion of Phase 2, NeuroGuard will produce:

- Detailed subject-level quality control reports.
- Dataset-level summaries describing demographics, scanner vendors, imaging sites, and acquisition characteristics.
- Harmonized feature tables suitable for statistical analysis.
- Scanner and site bias reports identifying potential batch effects.
- Dataset quality scores with interpretable component metrics.
- Confidence estimates for each quality assessment.
- Publication-ready visualizations and dashboards.
- Standardized exports compatible with Python, R, Brainlife, and downstream statistical workflows.
- Comprehensive reproducibility logs documenting every execution.

---

# Looking Ahead

Phase 2 establishes the scientific foundation for NeuroGuard.

Rather than embedding Bayesian inference directly into the platform, NeuroGuard focuses on producing high-quality, harmonized, and fully documented datasets that are ready for probabilistic analysis.

This naturally leads to **Phase 3**, where a dedicated application—**`neuroguard-bayes`**—will consume the standardized outputs generated by NeuroGuard and perform Bayesian hierarchical modeling for multi-site neuroimaging studies.

Separating quality assurance from statistical inference keeps the platform modular, easier to validate scientifically, and more reusable across diverse neuroimaging workflows.

---

# Vision

Phase 2 transforms NeuroGuard into more than a quality assurance application.

It becomes a reproducible scientific platform capable of validating neuroimaging datasets, characterizing scanner and site variability, harmonizing quantitative imaging features, and producing standardized, analysis-ready outputs for modern statistical methods.

By combining rigorous quality control with harmonization and reproducible feature engineering, NeuroGuard lays the foundation for reliable, collaborative, and scalable neuroimaging research across Africa and the global neuroscience community.