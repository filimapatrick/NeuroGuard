# 🏗 ARCHITECTURE

NeuroGuard is structured as a three-tier neuroinformatics operating system, ensuring that developers, cli scripts, web dashboards, and AI agents can all interface with the same core SDK.

---

## Architecture Diagram

```text
       ┌─────────────────────────────────────────────────────────┐
       │                   PRESENTATION LAYER                    │
       │                                                         │
       │  ┌──────────────┐ ┌──────────────┐ ┌─────────────────┐  │
       │  │  CLI Client  │ │   REST API   │ │   Interactive   │  │
       │  │   (Typer)    │ │  (FastAPI)   │ │ Dashboard (Next)│  │
       │  └──────┬───────┘ └──────┬───────┘ └────────┬────────┘  │
       │         │                │                  │           │
       │         └────────────────┼──────────────────┘           │
       │                          ▼                              │
       │                Neuroinformatics Copilot                 │
       │               (Multimodal Explainer/LLM)                │
       └──────────────────────────┬──────────────────────────────┘
                                  │
                                  ▼
       ┌─────────────────────────────────────────────────────────┐
       │                     CORE SDK LAYER                      │
       │                                                         │
       │  ┌──────────────┐ ┌──────────────┐ ┌─────────────────┐  │
       │  │  Validation  │ │  QC Engine   │ │  Harmonization  │  │
       │  │   (PyBIDS)   │ │  (NiBabel)   │ │  (neuroCombat)  │  │
       │  └──────────────┘ └──────────────┘ └─────────────────┘  │
       │  ┌──────────────┐ ┌──────────────┐                      │
       │  │  Bayes Model │ │  Reporting   │                      │
       │  │(PyMC/Bambi)  │ │   (Jinja)    │                      │
       │  └──────────────┘ └──────────────┘                      │
       └──────────────────────────┬──────────────────────────────┘
                                  │
                                  ▼
       ┌─────────────────────────────────────────────────────────┐
       │                  INFRASTRUCTURE LAYER                   │
       │                                                         │
       │  ┌──────────────┐ ┌──────────────┐ ┌─────────────────┐  │
       │  │    Docker    │ │  Brainlife   │ │   Structured    │  │
       │  │  Containers  │ │   Runtime    │ │Provenance Logs  │  │
       │  └──────────────┘ └──────────────┘ └─────────────────┘  │
       └─────────────────────────────────────────────────────────┘
```

---

## 1. Presentation Layer

The presentation tier exposes NeuroGuard to different environments and workflows:

- **Command Line Interface (CLI)**: A lightweight, headless Python executable (`neuroguard`) built using `Typer` and `Rich`. It runs locally or inside SLURM/SGE job schedulers, printing structured tables and progress indicators.
- **REST API**: Built on `FastAPI`, it provides endpoints (`/validate`, `/harmonize`, `/analyze`) to integrate NeuroGuard features into web services and cloud platforms.
- **Interactive Dashboard**: A `Next.js` and `React` frontend that consumes API endpoints to render interactive charts (subjects QC, scanner SNR comparison, forest plots of posterior densities) using `Plotly` and `D3`.
- **AI Copilot**: An LLM-powered module (`neuroguard-copilot`) that interfaces with all SDK modules. It translates raw mathematical JSON outputs into plain text explanation summaries, provides convergence guidance, and writes draft manuscript methods sections.

---

## 2. Core SDK Layer

The computational engine of the operating system:

- **Validation Engine**: Uses `pybids` and custom schemas to verify directory conformity and metadata completeness, flagging missing sidecar JSON values (e.g., EchoTime, RepetitionTime).
- **QC Engine**: Integrates with `NiBabel` for cheap metadata/header reading. Calculates basic image properties (voxel sizes, image orientation, intensity standard deviation) without loading full volumetric arrays into memory.
- **Harmonization Engine**: Wraps `neuroCombat` to perform feature-level batch correction on derived tables, removing scanner effects while preserving biological covariates (age, sex, diagnosis).
- **Bayesian Modeling Engine**: Synthesizes a hierarchical model using `Bambi` and `PyMC` compiled from a declarative YAML config, running MCMC or Variational Inference (ADVI) to quantify site-level uncertainty.
- **Reporting Engine**: Uses `Jinja2` templates to compile the validation data, QC score histograms, ComBat settings, and PyMC diagnostics into a unified `report.json`, static `report.html`, or LaTeX draft methods.

---

## 3. Infrastructure Layer

Handles packaging, orchestration, and provenance:

- **Docker Container**: Packages Python, libraries, and compilation toolchains into an immutable image. Ensures consistent runs across macOS, Windows, Linux, and HPC clusters.
- **Brainlife Apps**: Integrates as independent App definitions (`app.json`, `manifest.json`), mapping BIDS directories to standardized inputs/outputs within the Brainlife cloud pipeline.
- **Structured Provenance Logging**: Records OS version, python dependencies, seed values, and container SHAs alongside scientific outputs, ensuring full computational reproducibility.
