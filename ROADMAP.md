# 🗺 ROADMAP

This roadmap outlines the development timeline for NeuroGuard, structured to align code milestones directly with scientific publication submissions.

---

## Publication-Driven Timeline

```text
  Phase 1: QC & Validation
  [ Weeks 1 - 6 ]
  ★ Paper 1: NeuroGuard: A Framework for Neuroimaging Data Validation
         │
         ▼
  Phase 2: Harmonization & Aggregation
  [ Weeks 7 - 10 ]
  ★ Paper 2: Dataset Harmonization and Site Bias Detection in Low-Resource Research Settings
         │
         ▼
  Phase 3: Bayesian Modeling & Copilot
  [ Weeks 11 - 16 / Months 3 - 6 ]
  ★ Paper 3: Bayesian Hierarchical Neuroimaging Analysis for Multi-Site Studies
  ★ Paper 4: Neuroinformatics Copilot: A Multimodal Assistant for Reproducible Neuroscience
         │
         ▼
  Phase 4: AI Research Agent
  [ Months 6+ / Future ]
  ★ Software Paper: Journal of Open Source Software (JOSS) Submission
```

---

## Phase Details

### Phase 1 — AI-Assisted QC (Weeks 1–6)
*Focus: Structural dataset validation, basic image integrity checks, and natural language QC summaries.*

- **Week 1 — Project Foundation**
  - Establish the core command-line interface (`neuroguard cli`).
  - Implement basic directory structure scanning for BIDS conformity.
- **Week 2 — Validation Engine**
  - Check for missing files (e.g., matching T1w, T2w, and FLAIR modalities).
  - Inspect JSON sidecar files to verify required scanner parameters (TR, TE, Flip Angle, Slice Thickness).
- **Week 3 — Image Integrity Checks**
  - Integrate `NiBabel` for lightweight header parsing (voxel dimensions, spatial spacing, data orientation).
  - Compute quick statistical diagnostics (mean intensity, standard deviation, empty volume checks).
- **Week 4 — Reporting & AI Assistance**
  - Output standard machine-readable `report.json` and human-readable `report.html` dashboards.
  - Implement **AI QC Summary** to translate raw warning codes into natural language.
  - Add the **Ask NeuroGuard CLI Chat** interface for troubleshooting.
  - Automate the generation of dataset `README.md` files.
- **Week 5 — Dockerization**
  - Package the CLI into a portable, platform-independent Docker container.
- **Week 6 — Brainlife Integration**
  - Wrap the Docker container as an official Brainlife application.
  - Configure inputs/outputs (`report.json`, `report.html`, and `README.md`).
- **★ Publication Milestone**: Submit **Paper 1** detailing the validation framework and BIDS checklist automation.

---

### Phase 2 — AI for Scientific Interpretation (Weeks 7–10)
*Focus: Dataset-level aggregation, batch-effect feature harmonization, and manuscript drafting.*

- **Week 7 — Dataset Aggregation Engine**
  - Extract statistics across the entire study (demographics distribution, scanner vendors, missing-modality maps).
- **Week 8 — Harmonization Engine & AI Advisor**
  - Integrate `neuroCombat` to correct for scanner batch effects on derived numerical features (e.g., regional volumes).
  - Implement the **AI Harmonization Advisor** to check if site variations are statistically large enough to require ComBat.
  - Implement **Dataset Demographics Insights** to compare and report differences between acquisition clinics.
- **Week 9 — Advanced Quality Scoring**
  - Implement multi-dimensional quality metrics (BIDS compliance, scanner consistency, motion, metadata completeness).
- **Week 10 — Dataset Reports & AI Guidance**
  - Implement **Bayesian Model Recommendation** to suggest fixed and random effect structures based on dataset metadata.
  - Implement the **Automatic Methods Draft** compiler to draft methodology text for papers.
- **★ Publication Milestone**: Submit **Paper 2** on scanner bias detection and feature harmonization performance, focusing on multi-site low-resource settings.

---

### Phase 3 — Neuroinformatics Copilot (Weeks 11–16 / Months 3–6)
*Focus: Bayesian hierarchical modeling, REST API, interactive dashboards, and multimodal AI assistance.*

- **Week 11 — Bayesian Hierarchical Modeling Engine**
  - Build the model constructor utilizing `Bambi` and `PyMC` using configuration YAML inputs.
- **Week 12 — Posterior Inference & Model Diagnostics**
  - Automate MCMC sampling convergence diagnostics (R-hat, effective sample size, divergences).
  - Add AI diagnostic guidance when models fail to converge (e.g., suggesting priors or parameter adjustments).
- **Week 13 — Publication Figure Generation**
  - Automate generation of forest plots, posterior densities, and site-effect plots.
- **Week 14 — Automated Scientific Reporting & Literature Search**
  - Create the **Literature-Aware Assistant** (RAG-powered) that matches model outcomes with published neuroscientific findings.
- **Week 15 — Interactive Dashboard**
  - Develop the `FastAPI` backend and `Next.js` frontend to provide interactive data, QC, and posterior exploration views.
- **Week 16 — REST API, Plugin Framework & Brainlife Ecosystem**
  - Launch standard REST endpoints (`/validate`, `/harmonize`, `/analyze`) and the modular plugin system (EEG/DWI/fMRI extensions).
  - Deploy **NeuroGuard-QC**, **NeuroGuard-Harmonize**, and **NeuroGuard-Bayes** as connected apps on Brainlife.
- **★ Publication Milestones**: 
  - Submit **Paper 3** detailing the Bayesian hierarchical modeling engine for multi-site study variance decomposition.
  - Submit **Paper 4** presenting the Multimodal Neuroinformatics Copilot architecture.

---

### Phase 4 — AI Research Agent (Months 6+ / Future Vision)
*Focus: Fully orchestrated autonomous studies.*

- Develop the **AI Research Agent** capable of running end-to-end studies:
  ```text
  Upload Dataset ➔ Validate ➔ Run QC ➔ Harmonize ➔ Recommend Model ➔ Run Bayes Inference ➔ Generate Figures ➔ Draft Manuscript
  ```
- All agent steps will run under researcher review and gatekeeper approval checkpoints.
- **★ Publication Milestone**: Submit to the **Journal of Open Source Software (JOSS)** for the complete unified platform.
