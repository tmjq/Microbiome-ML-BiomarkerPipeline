# Indicator Taxa Discovery Pipeline for Root Microbiome Growth Stage and Legacy Analysis
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25337236.svg)](https://doi.org/10.5281/zenodo.25337236)


**Lead Developer & First Author:** Thomas Martini Jørgensen 
**Co-author (Data Preprocessing & Selected Figures):** Frederik Bak 
**License:** MIT License 

## Overview
This repository contains the complete R and Python machine learning and statistical pipeline developed to identify, rank, and statistically validate microbial indicator taxa (biomarkers) associated with plant growth stages and historical fertilizer treatments (*legacy analysis*) in root microbiome data.

Both analytical workflows follow a modular 3-step architecture orchestrated by master Bash scripts:
1. **Step 01 (R):** Prepares cross-validation training and test folds from `phyloseq` objects.
2. **Step 02 (Python):** Trains an ensemble of 20 Random Forest classifiers per fold and computes Shapley Additive exPlanations (SHAP) values to quantify sample- and model-level feature importance.
3. **Step 03 (R):** Integrates SHAP importance with log fold-change metrics, filters on true positives, applies cross-model consistency weights across the 20 Random Forest models and samples, and produces ranked biomarker tables and plots.

---

## Repository Structure

```text
├── run_growth_stage_analysis.sh   # Master pipeline script for growth stage biomarker analysis (Steps 01 -> 02 -> 03)
├── run_legacy_analysis.sh         # Master pipeline script for fertilization legacy biomarker analysis (Steps 01 -> 02 -> 03)
├── src/
│   ├── r/
│   │   ├── 01_generate_growth_stage_datasets.r       # Step 1 (Growth stage): Train/test fold generation
│   │   ├── 01_GeneratingDataSetsForLegacyAnalysis.r  # Step 1 (Legacy): Soil-to-root train/test fold generation
│   │   ├── 03_create_growth_stage_rankings.R         # Step 3 (Growth stage): Consistency weighting, ranking & plots
│   │   └── 03_Legacy_Biomarker_Ranking.r             # Step 3 (Legacy): Consistency weighting, ranking & plots
│   └── python/
│       ├── 02_train_growth_stage_models.py           # Step 2 (Growth stage): 20 Random Forest models & SHAP analysis
│       └── 02_RandomForestTrainingAndShapleyAnalysisForLegacyData.py # Step 2 (Legacy): 20 RF models & SHAP analysis
├── Input_files/                   # Input Phyloseq objects (e.g., Phyloseq_genus.rds) and metadata
├── Dada2/                         # ASV sequence processing and taxonomic assignment scripts
├── BiomarkersForGrowthStages/     # Intermediate and final outputs for growth stage indicator taxa
├── Diversity_Analysis_Results/    # Alpha/beta diversity metrics and ordination results
├── Outputs/                       # Model performance metrics, SHAP outputs, and ranked biomarker lists
├── Figures/                       # Publication-ready main and supplementary figures
├── CITATION.cff                   # Citation metadata for GitHub and Zenodo DOI archiving
└── LICENSE                        # MIT License 
```

---

## Usage

### 1. Growth Stage Indicator Analysis
Executes `01_generate_growth_stage_datasets.r` → `02_train_growth_stage_models.py` → `03_create_growth_stage_rankings.R` for a specified cross-validation block fold and fertilizer subset:

```bash
bash run_growth_stage_analysis.sh <input_file> <train_blocks> <test_blocks> <fertilizers>
```

**Example (blocks 1,3 vs. 2,4):**
```bash
bash run_growth_stage_analysis.sh Input_files/Phyloseq_genus.rds "1,3" "2,4" "M1P1,N1K1,N1P2K2"
```

### 2. Fertilization Legacy Biomarker Analysis
Executes `01_GeneratingDataSetsForLegacyAnalysis.r` → `02_RandomForestTrainingAndShapleyAnalysisForLegacyData.py` → `03_Legacy_Biomarker_Ranking.r` using either random or block-wise splitting:

```bash
bash run_legacy_analysis.sh <input_file> <split_method> <train_blocks> <test_blocks>
```

**Examples:**
```bash
bash run_legacy_analysis.sh Input_files/phyloseq_genus.rds random "none" "none"
bash run_legacy_analysis.sh Input_files/phyloseq_genus.rds block "1,3" "2,4"
```

### 3. Supplementary Figures & Statistical Robustness
To generate the supplementary validation figures and confidence interval evaluations:
```r
rmarkdown::render("Figures/Supplementary_figures.Rmd")
```

---

## Requirements

* **Bash** (Unix/Linux environment)
* **R** (≥ 4.x) with `phyloseq`, `tidyverse`, `rmarkdown`, and statistical evaluation packages
* **Python** (≥ 3.9) with `scikit-learn`, `shap`, `pandas`, and `numpy`

---

## Authors & Citation

* **Thomas Martini Jørgensen:** Pipeline architecture, machine learning and statistical implementation (>3,100 lines of R and Python code), SHAP/fold-change/consistency ranking methodology, statistical robustness testing, and visualization.
* **Frederik Bak:** Initial sequence preprocessing (`Dada2` / phyloseq object preparation) and selected figure components.
* **License:** Released under the MIT License (see `LICENSE`).

If you use this software or methodology in your research, please cite it via the **"Cite this repository"** button on GitHub (powered by `CITATION.cff`) or the archived Zenodo DOI:
>Jørgensen, T. M., & Bak, F. (2026). Machine Learning and SHAP-based Pipeline for Identifying Bacterial Indicator Taxa of Soil Legacy Effects and Growth Stages in the Wheat Root Microbiome. GitHub / Zenodo. https://github.com/tmjq/Microbiome-ML-BiomarkerPipeline | DOI: https://doi.org/10.5281/zenodo.25337236


