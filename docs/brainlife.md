# 🧠 Brainlife Integration

NeuroGuard is designed to integrate natively with the **Brainlife.io** neuroimaging platform. Instead of deploying a single large application, NeuroGuard is split into three independent, containerized applications that can be integrated into standard Brainlife pipeline workflows.

---

## Brainlife Pipeline Flow

```text
    [ Raw Dataset (BIDS) ]
               │
               ▼
      [ NeuroGuard-QC App ] ➔ Generates report.json, report.html, README.md
               │
               ▼
  [ Derived Feature Extractor ] (e.g., FreeSurfer App)
               │
               ▼
  [ NeuroGuard-Harmonize App ] ➔ Harmonizes derived features, removes site effects
               │
               ▼
    [ NeuroGuard-Bayes App ] ➔ Runs PyMC MCMC, generates figures, drafts paper
```

---

## Modular Brainlife Applications

### 1. NeuroGuard-QC App
Performs structural, directory, and metadata validation on raw incoming datasets.

- **Inputs**:
  - `directory`: BIDS dataset folder, NIfTI folder, or a single NIfTI image.
- **Parameters**:
  - `strict_bids`: (Boolean) Enable/disable strict compliance checks.
  - `required_metadata`: (Array of Strings) Key values needed for downstream models (e.g., `RepetitionTime`, `EchoTime`).
- **Outputs**:
  - `report.json`: Structured validation details.
  - `report.html`: Visual QC dashboard containing the interactive AI chat assistant.
  - `README.md`: AI-generated markdown summary of the dataset characteristics.
  - `summary.csv`: Simple table of subject counts and validation status.

---

### 2. NeuroGuard-Harmonize App
Harmonizes regional volumetric or cortical thickness measurements extracted from structural MRI scans.

- **Inputs**:
  - `tsv`: Table of derived quantitative features (e.g., FreeSurfer statistics, regional volumes).
  - `covariates`: Clinical metadata sheet containing biological factors (age, sex, clinical diagnosis).
- **Parameters**:
  - `batch_variable`: Column representing scanner or acquisition site (default: `scanner` or `site`).
  - `biological_covariates`: Columns to preserve during ComBat harmonization.
- **Outputs**:
  - `harmonized_features.csv`: Feature table containing both original and ComBat-harmonized variables.
  - `site_statistics.csv`: Summary statistics comparing SNR and voxel deviations across clinics.
  - `report.html`: Interactive dashboard showing density plots before and after harmonization, with an integrated AI Harmonization Advisor section.

---

### 3. NeuroGuard-Bayes App
Executes Bayesian hierarchical modeling to estimate posterior probability distributions of disease effects while controlling for site and scanner variance.

- **Inputs**:
  - `csv`: Harmonized dataset output from NeuroGuard-Harmonize.
  - `config`: YAML configuration file specifying model formula structures.
- **Parameters**:
  - `draws`: Number of posterior draws (default: 2000).
  - `tune`: Number of tuning/warmup steps (default: 1000).
  - `target_accept`: MCMC step size tuning parameter (default: 0.85).
- **Outputs**:
  - `posterior_samples.nc`: NetCDF file containing the full trace and posterior parameters.
  - `plots/`: Directory containing publication-ready forest plots, posterior densities, and trace graphs.
  - `manuscript/`: LaTeX draft files of the study methods, data summary, and statistical outcomes.
  - `report.html`: Dashboard showing diagnostic checks (R-hat, effective sample sizes) and the Literature-Aware AI Assistant.

---

## Brainlife Deployment Spec (`app.json`)

Each NeuroGuard application defines its configuration spec. Below is a mock configuration schema for `NeuroGuard-QC`:

```json
{
  "name": "NeuroGuard-QC",
  "description": "An open-source quality control linter and AI assistant for structural BIDS neuroimaging datasets.",
  "inputs": [
    {
      "id": "bids",
      "type": "bids",
      "desc": "A BIDS compliant neuroimaging dataset",
      "required": true
    }
  ],
  "outputs": [
    {
      "id": "qc_report",
      "type": "raw",
      "desc": "Directory containing report.json, report.html, and dataset README"
    }
  ],
  "config": {
    "strict": {
      "type": "boolean",
      "default": false
    }
  }
}
```
