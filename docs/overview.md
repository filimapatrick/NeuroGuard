# 📖 Overview

NeuroGuard is an open-source neuroinformatics operating system designed to ensure **dataset readiness** and **reproducibility** in neuroscience research.

---

## The Philosophy: ESLint for Neuroimaging

Traditional neuroimaging frameworks focus on image processing (e.g., skull stripping, segmentation, registration) and downstream machine learning. However, neuroimaging pipelines are notoriously complex, resource-intensive, and prone to silent failures. 

NeuroGuard follows a distinct philosophy:

> **Do not analyze the MRI. Analyze whether the MRI is ready to be analyzed.**

Like code linters (ESLint, Ruff, Clang-Tidy), NeuroGuard does not execute statistical inference or registration on its own. Instead, it inspects datasets for:
- Missing sessions, modalities, or subject folders.
- Incomplete or corrupted file headers.
- Deviations in scanner acquisition parameters (TR, TE, Flip Angle, Slice Thickness).
- Scanner-specific batch effects that could confound biological results.

By executing fast, lightweight checks beforehand, NeuroGuard saves significant computational hours and ensures researchers only analyze high-quality, comparable datasets.

---

## Core Components

The NeuroGuard ecosystem is divided into three main modules:

### 1. NeuroGuard QC (Quality Control & Validation)
Inspects structural dataset compliance with the Brain Imaging Data Structure (BIDS) standard, checks file integrity using `NiBabel` for header metadata, and generates natural language warnings for dataset managers.

### 2. NeuroGuard Harmonize (Cross-Site Harmonization)
Aggregates scanner parameters across clinics, checks for acquisition drift, and utilizes ComBat to remove technical scanner batch effects from derived numerical features (e.g., region of interest volumes or cortical thickness).

### 3. NeuroGuard Bayes (Bayesian Hierarchical Modeling)
Builds hierarchical models automatically from config schemas using `PyMC` and `Bambi`. By executing partial pooling (shrinkage), it decomposes variance into subject-level, scanner-level, and site-level contributions, providing true posterior distributions and credible intervals instead of frequentist p-values.

---

## Positioning in the Ecosystem

NeuroGuard builds upon the neuroimaging ecosystem by reusing proven libraries instead of reinventing existing solutions:

| Tool | Focus | How NeuroGuard Integrates / Differs |
| :--- | :--- | :--- |
| **BIDS Validator** | Strict BIDS directory check. | NeuroGuard checks for metadata completeness required specifically by downstream statistical models. |
| **NiBabel** | NIfTI file read/write. | Used by NeuroGuard for lightweight, lazy header metadata extraction. |
| **MRIQC** | Raw image quality metrics. | NeuroGuard does not compute raw IQMs; it parses `iqms.json` if available and reports trends. |
| **neuroCombat** | Batch effect correction. | Used by NeuroGuard to harmonize derived features. |
| **PyMC / Bambi** | Probabilistic programming. | NeuroGuard abstracts these libraries with a no-code YAML configuration. |
| **Brainlife** | Cloud analysis platform. | NeuroGuard runs natively as modular apps in Brainlife workflows. |
