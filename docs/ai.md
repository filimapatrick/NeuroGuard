# 🤖 AI Copilot Integration

The **AI Copilot Layer** is designed to complement—not replace—the scientific core of NeuroGuard. While the Core SDK executes deterministic mathematical operations (QC checks, ComBat, MCMC sampling), the AI Copilot Layer acts as an interpreter, assistant, and workflow accelerator.

This ensures a clean separation of concerns:
> **The Bayesian and Statistical models generate the science. The AI explains the science.**

---

## The 7 Levels of AI Integration

```text
               Level 1: AI QC Summary
               Translate warnings/errors into natural language.
                         │
                         ▼
             Level 2: Natural Language Query
             Ask: "Why did subject 023 fail QC?"
                         │
                         ▼
             Level 3: Adaptive Quality Control
             Predict scan usability using multi-feature models.
                         │
                         ▼
             Level 4: AI Harmonization Advisor
             Check if scanner differences require ComBat correction.
                         │
                         ▼
             Level 5: AI Research Copilot
             Suggest Bayesian model structures (fixed/random effects).
                         │
                         ▼
             Level 6: Automated Code Generator
             Write PyMC, R, or Brainlife workflow config files.
                         │
                         ▼
             Level 7: Literature-Aware Assistant
             Connect posterior volume results with scientific papers.
```

### Level 1 — AI QC Summary (Low Risk, High Value)
Summarizes complex structured lists of validation warnings.
- *Inputs*: Raw `report.json` outputs.
- *Outputs*: A formatted list highlighting missing metadata, incomplete sequences, and scanner variations, with actionable recommendations (e.g., "Remove subjects 004 and 017").

### Level 2 — Natural Language Interface
Provides an interactive assistant in the dashboard or CLI.
- *Capabilities*: Allows queries like `"Compare Hospital A and Hospital B"` or `"Why is the reproducibility score 72?"`. It parses the aggregated stats to present comparative bullet points.

### Level 3 — Adaptive Quality Control (Machine Learning)
Moves beyond rigid threshold checks (e.g., SNR < 20).
- *Mechanism*: Uses statistical models trained on multi-site metadata (voxel size, contrast, dimensions, SNR) to output a *Probability of Usability* (e.g., "Probability scan is usable: 97%"), providing flexible QC flagging.

### Level 4 — AI Harmonization Advisor
Prevents unnecessary or excessive data manipulation.
- *Mechanism*: Evaluates covariates and scanner drift. If systematic differences between sites are minimal, it warns against ComBat, preserving original feature variance.

### Level 5 — AI Research Copilot
Guides statistical model architecture.
- *Mechanism*: Evaluates the dataset schema and design matrix, proposing fixed effects (e.g., Diagnosis, Age, Sex) and random effects (e.g., Site, Scanner) suitable for Bayesian Hierarchical modeling.

### Level 6 — Automatic Code Generation
Bridges the gap between validation outputs and coding.
- *Mechanism*: Auto-generates starter code templates (`PyMC` model block, R scripts, or a JSON Brainlife pipeline) based on the recommended model structure.

### Level 7 — Literature-Aware Assistant (RAG)
Places study results in the context of published literature.
- *Mechanism*: Uses Retrieval-Augmented Generation (RAG) to search neuroinformatics repositories (e.g., PubMed, PMC) and compile related studies (e.g., comparing the model's posterior mean for Thalamus Volume with previous Parkinson's papers), providing inline DOI citations.

---

## Multimodal Capabilities

To avoid acting as a simple generic chat overlay, the NeuroGuard Copilot is designed to interpret visual scientific inputs:

1. **Posterior & Forest Plots**: Explains Credible Interval distributions, posterior densities, and parameter coefficients in plain language (e.g., *"The model indicates a 99.4% probability of reduced thalamic volume in the PD cohort"*).
2. **MRI Slice Flashes**: Inspects flagged volumes to describe anomalies (e.g., motion artifacts, severe shading, or clipping).
3. **Workflow Graphs**: Analyzes Brainlife pipeline graphs to locate failed nodes and suggest corrections.
