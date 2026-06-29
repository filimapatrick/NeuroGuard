# 👁 VISION

## Why NeuroGuard Exists

In computational neuroscience, reproducibility is a severe bottleneck. Neuroimaging datasets collected across different scanner manufacturers, software versions, and clinical settings are plagued by systematic technical variation. 

These inconsistencies result in:
- Fragile processing pipelines that fail midway, wasting valuable high-performance computing (HPC) hours.
- Divergent scientific conclusions based on scanner-specific bias (batch effects) rather than underlying biology.
- A widening barrier to entry for researchers in low-resource environments (e.g., across the African Brain Data Network) who lack access to massive compute grids.

NeuroGuard exists to serve as an **open-source neuroinformatics operating system for reproducible neuroscience**. Rather than focusing on post-processing or machine learning prediction, NeuroGuard establishes a dataset-level validation and harmonization gateway to guarantee that a dataset is structurally, metadata-wise, and statistically ready for downstream science.

---

## The Problems We Solve

1. **Pipeline Fragility**: Identifying directory layout errors (BIDS compliance), missing acquisition parameters (e.g., repetition times, slice thickness), and corrupted file headers *before* running compute-heavy tools.
2. **Scanner and Site Bias**: Quantifying and removing scanner-induced variations in derived quantitative neuroimaging features (such as cortical thickness and subcortical volumes) without destroying biological signals.
3. **Uncertainty Quantification**: Accounting for hierarchical structure (subject -> scanner -> hospital -> country) using Bayesian hierarchical modeling to estimate posterior probability distributions rather than relying on brittle, over-fit frequentist p-values.
4. **Accessible Translation**: Demystifying complex statistical diagnostics and quality metrics using natural language AI explanation interfaces, bridging the gap between developers, statisticians, and clinical neuroscientists.

---

## Who We Serve

- **Principal Investigators (PIs)** coordinating multi-site neuroimaging clinical trials.
- **Data Stewards** and database managers validating compliance for open-science repositories.
- **Clinical Neuroscientists** wanting to combine historical scanner data with newly collected samples.
- **Neuroinformatics Developers** seeking an SDK to build reproducible BIDS pipelines.
- **Students & Researchers in Low-Resource Settings** needing cheap, automated, and lightweight validation tools that run effectively on standard laptops.

---

## Long-Term Vision

```text
               5-Year Milestone
   [ Standard Validation Gateway ]
  - Installable SDK via pip
  - Native integration on Brainlife
  - Default preprocessing checker 
    for major open-science datasets
                 │
                 ▼
              10-Year Milestone
   [ Federated Neuroinformatics Standard ]
  - Edge-based validation for clinical sites
  - Global, anonymized scanner-effect database
  - Multi-modal plugin ecosystem (MRI/EEG/MEG)
```

### The 5-Year Vision
NeuroGuard becomes the default pre-check gatekeeper for neuroimaging research. Any major pipeline (like fMRIPrep or QSIPrep) or repository (like OpenNeuro) will run a fast `neuroguard validate` step to generate a standardized reproducibility score. It will be fully integrated into the Brainlife marketplace.

### The 10-Year Vision
NeuroGuard serves as a global, federated network standard. Clinical sites can validate datasets locally at the scanner console without sharing raw patient data, using decentralized AI and Bayesian metrics to gauge data completeness and scanner drift.

---

## Core Principles

### 1. Hard Separation of Concerns (Science vs. AI)
- **The Scientific Layer** is deterministic, mathematically validated, and fully reproducible. It executes ComBat, runs BIDS parsers, and runs Bayesian models.
- **The AI Copilot Layer** is interpretative and auxiliary. It translates mathematical outputs, writes draft methods sections, and explains plots. The AI never alters the calculated statistics or raw datasets.

### 2. Low-Resource Optimization
All core validation and header inspections must be computationally lightweight. Users should not need GPUs or high-end clusters to verify if their dataset is complete; the CLI must run smoothly on a standard 8GB RAM laptop.

### 3. Open-Science First
Every module, template, container, and dataset adapter is completely open-source, reproducible, and documented. Provenance logging is automatic, capturing software versions, operating systems, and seed values to ensure any analysis can be recreated.

### 4. Modular Interoperability
NeuroGuard is not a monolithic application. It is a set of modular applications (`qc`, `harmonize`, `bayes`) built on top of a shared core SDK. Researchers can use individual components or chain them together into custom workflows.
