# 🧠 NeuroGuard

**An Open-Source Neuroinformatics Operating System for Reproducible Neuroscience**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Brainlife Compatible](https://img.shields.io/badge/Brainlife-Compatible-brightgreen)](https://brainlife.io)

NeuroGuard is an open-source neuroinformatics framework designed to improve the reliability, consistency, and reproducibility of multi-site neuroimaging studies. It acts as an **operating system and validation gateway** that checks dataset structure, sidecar parameters, and feature distributions *before* computationally expensive downstream analyses begin.

---

## 📖 Navigation & Documentation

- **[VISION.md](VISION.md)**: Why NeuroGuard exists, core principles, and our 5-to-10-year development strategy.
- **[ROADMAP.md](ROADMAP.md)**: Detailed weekly timeline mapped directly to peer-reviewed neuroinformatics paper releases.
- **[docs/overview.md](docs/overview.md)**: High-level system philosophy (the "MRI linter") and core objectives.
- **[docs/architecture.md](docs/architecture.md)**: Technical overview of the Presentation Layer, Core SDK, and Infrastructure Layer.
- **[docs/ai.md](docs/ai.md)**: Deep dive into the 7 levels of AI Copilot integration and multimodal capability.
- **[docs/brainlife.md](docs/brainlife.md)**: Specification details for integrating NeuroGuard Apps into Brainlife workflows.

---

## 🛠 Repository Directory Structure

The project layout organizes code, documentation, and metadata logically to scale from a Python CLI to a full SDK and ecosystem:

```text
NeuroGuard/
├── README.md                # Main entry point and documentation hub
├── VISION.md                # Core philosophy and 10-year vision
├── ROADMAP.md               # Weekly timeline aligned with publications
├── LICENSE                  # MIT License file
├── CONTRIBUTING.md          # Guide for developer contributions
├── CODE_OF_CONDUCT.md      # Community code of conduct rules
├── CITATION.cff             # Software citation metadata format
│
├── docs/                    # Architectural and feature specification files
│   ├── overview.md          
│   ├── architecture.md      
│   ├── ai.md                
│   └── brainlife.md         
│
├── apps/                    # Modular CLI and microservice applications
│   ├── qc/                  # Dataset validation & header quality checking
│   ├── harmonize/           # Site-effect feature correction (ComBat)
│   └── bayes/               # PyMC Bayesian hierarchical modeling
│
├── sdk/                     # Core NeuroGuard Python SDK code
├── examples/                # Jupyter notebook demonstrations
├── tests/                   # Automated unit and integration test suites
├── website/                 # Project documentation homepage source
└── papers/                  # Draft manuscripts for NeuroGuard publications
```

---

## 🚀 Quick Start (Mockup)

### Installation
Install the SDK and CLI using a single command:
```bash
pip install neuroguard
```

### CLI Usage
Run a fast, lightweight linter on a BIDS dataset:
```bash
neuroguard qc validate dataset/
```

Harmonize derived region-of-interest volumes across scanners:
```bash
neuroguard harmonize run --features volumes.csv --covariates demographics.tsv --batch site
```

### Python SDK Example
```python
import neuroguard as ng

# 1. Load and validate BIDS metadata
dataset = ng.bids.load_dataset("path/to/dataset/")
qc_report = ng.qc.run_integrity_checks(dataset)

if qc_report.passed:
    print(f"Dataset ready. Reproducibility Score: {qc_report.score}/100")
    
    # 2. Run ComBat Harmonization on extracted volumes
    harmonized_df = ng.harmonize.apply_combat(
        df=qc_report.derived_features,
        batch_col="site",
        biological_covariates=["age", "sex", "diagnosis"]
    )
    
    # 3. Formulate and fit a Bayesian Hierarchical model
    model = ng.bayes.create_hierarchical_model(
        data=harmonized_df,
        formula="thalamus_volume ~ diagnosis + age + sex + (1|site) + (1|scanner)"
    )
    trace = ng.bayes.sample(model, draws=2000, tune=1000)
```

---

## 🎯 Current Milestone Goal

* **Milestone**: By the end of the year, NeuroGuard should be fully installable via PyPI (`pip install neuroguard`), deployable on Brainlife, validated against real-world ABDN datasets, and submitted as a software paper to a leading neuroinformatics journal.
# NeuroGuard
