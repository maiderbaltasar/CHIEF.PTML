# CHIEF-PTML

**Computational workflow for the analysis of molecular chirality using CHIEF-PTML descriptors and machine-learning models.**

## Overview

This repository contains the computational workflow, datasets, results, figures, and supporting analyses associated with the CHIEF-PTML study of molecular chirality and molecular activity prediction.

The workflow combines CHIEF-PTML descriptors with machine-learning classification models to investigate molecular activity, the contribution of chirality-related information, and the robustness of the proposed chiral function.

The repository includes:

- Calculation of CHIEF-PTML chirality-related descriptors.
- Machine-learning classification models.
- Compound-level training and independent test datasets.
- ECFP4-Chiral and non-chiral ECFP4 Random Forest benchmarks.
- Comparison with classical stereochemical descriptors.
- V1 feature ablation and chirality scoring sensitivity analyses.
- Enantiomeric pair and cross-partition analyses.
- Molecular representation and robustness analyses.
- Figures and processed results associated with the study.

## Repository structure

```text
CHIEF.PTML/
│
├── chirality_func/
│   ├── chiral_final_v3.py
│   └── chirality_score.py
│
├── data/
│   ├── all_test.zip
│   ├── all_train.zip
│   ├── chiral_train_test.zip
│   ├── compound_level_test.zip
│   ├── compound_level_train.zip
│   └── nonchiral_train_test.zip
│
├── ecfp4_chiral_benchmark/
│   ├── datasets/
│   ├── fingerprints/
│   └── results/
│
├── enantiomer_analysis/
│
├── figures/
│
├── results/
│
├── robustness_analysis/
│
├── CHIEFPTML models.ipynb
└── README.md
```

## Main computational workflow

The main analysis is provided in:

`CHIEFPTML models.ipynb`

The workflow evaluates seven binary classification algorithms using CHIEF-PTML descriptors:

- Random Forest (RF)
- Logistic Regression (LOGR)
- Linear Support Vector Machine (LSVM)
- k-Nearest Neighbors (KNN)
- Gaussian Naive Bayes (GNB)
- Decision Tree (DT)
- Stochastic Gradient Descent (SGD)

Model selection and hyperparameter optimization were performed using 5-fold StratifiedGroupKFold cross-validation, with compound identity used as the grouping variable to prevent compounds from appearing in both training and validation partitions.

The primary optimization metric was the F1-score.

## Chirality function

The implementation of the chirality-related calculations is provided in:

`chirality_func/`

This directory contains:

- `chiral_final_v3.py`
- `chirality_score.py`

These scripts implement the calculations used to generate the chirality-related information employed in the CHIEF-PTML workflow.

## Dataset partitioning

The datasets used in the analyses are provided in:

`data/`

The repository includes datasets corresponding to:

- All compounds.
- Chiral compounds.
- Non-chiral compounds.
- Compound-level training and independent test partitions.

The compound-level partitioning strategy was designed to prevent overlap of compound identities between training and independent test sets.

The datasets are provided as ZIP archives.

## ECFP4 stereochemical benchmark

The `ecfp4_chiral_benchmark/` directory contains the comparison between CHIEF-PTML and conventional molecular fingerprint representations.

The benchmark includes Morgan circular fingerprints with:

- Radius: 2 (ECFP4).
- Fingerprint size: 2048 bits.
- Chirality information enabled or disabled.

The controlled comparison additionally evaluates four classical stereochemical descriptors:

- Number of chiral centers.
- Number of R-configured centers.
- Number of S-configured centers.
- Number of unassigned stereocenters.

The models were evaluated using the same compound-level data partition and common independent test records.

The directory is organized into:

- `datasets/`: benchmark datasets.
- `fingerprints/`: generated fingerprints and associated metadata.
- `results/`: predictive performance and computational efficiency results.

## Feature ablation and chirality scoring analyses

The `results/` directory includes additional analyses investigating the contribution and robustness of chirality-related information.

These include:

- `v1_ablation_results.csv`: comparison of the full CHIEF-PTML model with the model excluding V1.
- `chirality_scoring_sensitivity_results.csv`: evaluation of alternative chirality scoring schemes.
- `final_model_summary.csv`: summary of the final model.
- `final_train_results.csv`: training performance results.
- `final_test_results.csv`: independent test performance results.
- `random_forest_feature_importance.csv`: Random Forest feature importance results.

## Enantiomer analysis

The `enantiomer_analysis/` directory contains analyses of enantiomeric pairs and their distribution across data partitions.

The analyses include:

- Enantiomeric pair distributions.
- Activity summaries.
- Cross-partition enantiomeric pairs.
- Sensitivity comparisons.
- Enantiomer-related activity analyses.

These analyses investigate the potential influence of enantiomeric compounds and their partitioning on model evaluation.

## Additional stereochemical evaluation

The repository also includes additional evaluations of stereochemistry-related model behavior.

These include:

- `discordant_enantiomers_results.csv`: evaluation of discordant enantiomeric test records.
- Cross-partition isolated test records, where available.

These analyses provide complementary assessments of model performance in stereochemically relevant subsets.

## Robustness analysis

The `robustness_analysis/` directory contains the notebook and supporting files used to investigate the robustness of the chirality function.

The analyses include:

- Comparison of chirality calculations across RDKit versions.
- Cross-version molecular validation.
- Pairwise validation.
- SMILES randomization robustness.
- Molecular data and associated chirality calculations.

The main notebook is:

`f-chiral-calculation-and-robustness-analysis.ipynb`

## Figures

The `figures/` directory contains figures generated during the computational analyses, including:

- Random Forest feature importance plots.
- ROC curves for the different datasets.
- Enantiomer sensitivity analysis figures.

## Reproducibility

The repository is organized to support reproduction and inspection of the computational analyses described in the associated manuscript.

The main workflow is available in `CHIEFPTML models.ipynb`, while additional calculations and robustness analyses are provided in the corresponding directories.

Input datasets, processed results, fingerprints, and figures are organized separately to facilitate access to the data used in each analysis.

The analyses were performed using Python and cheminformatics and machine-learning libraries.

## Software

The main software libraries used include:

- Python
- RDKit
- scikit-learn
- NumPy
- pandas
- Matplotlib

Exact package versions and computational environment details should be consulted in the corresponding analysis files.

## Citation

If you use this repository or the CHIEF-PTML methodology, please cite the corresponding publication:

[Publication details to be added.]

## Contact

For questions regarding the computational workflow or reproducibility of the analyses, please contact the corresponding author of the associated publication.
