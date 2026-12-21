# KC1 research reproducibility package (v1.0.0)
## Download and Reproduce the Study

Download and extract [KC1_Reproducibility_Package_v1.0.0.zip](KC1_Reproducibility_Package_v1.0.0.zip).

The archive contains the dataset, notebooks, scripts, experimental results, figures, dataset attribution and reproducibility instructions.

This public reproducibility package accompanies the revised research manuscript of Faiqa Qaisar. It includes the supplied KC1.csv and unmodified original extracted output files, and independently executed replication/extension scripts and numerical results. The original supplied KC1_experiment.ipynb is included unmodified. Source review and a non-SHAP replay of its analysis cells confirmed all seven generated non-SHAP CSVs exactly (parsed dataframes), including the original eight-feature reduction. The original SHAP code and saved outputs were inspected, and the ten printed SHAP scores match the archived data to their displayed precision; SHAP was unavailable in the local replay environment. Subsequently, the author supplied both Colab rerun ZIPs; the original rerun matched all ten archived output files byte-for-byte, including SHAP.

Dataset: Shepperd, M., Song, Q., Sun, Z., and Mair, C. (2018), *MDP data sets (D' and D'') - zipped up*. Figshare, DOI https://doi.org/10.6084/m9.figshare.6071675, CC BY 4.0 per the item record. Collection DOI https://doi.org/10.6084/m9.figshare.c.4054940.v1. User-supplied CSV SHA-256: ca45d2b036d581399a6184e8ae877f5375e0d7a765f47e25ac3e1780e6978804. The CSV has been verified against the original cleaned D'' KC1 ARFF dataset. All 1,183 rows, 21 predictors, defect labels and row order match exactly after numeric parsing. The original conversion procedure remains undocumented.

## Run
Extract the reproducibility ZIP and open the extracted project directory. Use Python 3.12.16 and install the pinned dependencies from requirements.txt before running the following commands:
```
pip install -r requirements.txt
python run_experiments.py --data KC1.csv --original original_outputs --out results --jobs 6
python sensitivity.py
python make_figures.py
```

All training transformations, feature clustering and feature representative selection are fitted separately in each training split. Holdout seed 0, repeated stratified seeds 100–129, estimator seed 0. Each of 31 splits evaluates 14 configurations (4 model families × 3 variants, LR LOC-only, majority). Five-fold CV uses fixed training partition only. The original holdout train/test files match the CSV-derived splits in exact row order, and all 35 fixed scores match the original rounded values within 0.0005. RF repeated results differ slightly from the original archived means because the independent protocol keeps estimator seed 0, whereas the original notebook varies estimator and partition seeds together (100–129); the source replay reproduces the original rounded repeated scores exactly. Original values and new execution are not conflated. Complete-link clustering with 0.90 cutoff is an explicitly specified new ablation, yielding nine representatives rather than the eight retained by the original average-link clustering at distance 0.10. Average linkage does not guarantee every pair has |Spearman rho| >= 0.90; the original LOC_TOTAL cluster has a minimum pairwise absolute correlation of approximately 0.832. Sensitivity checks use 0.85, 0.90, 0.95; permutation importance uses 10 shared shuffles per split. The extension does not perform SHAP; the author-supplied original rerun contains the matching SHAP output.

## Colab rerun instructions
1. Open KC1_experiment.ipynb in Google Colab. In a fresh session run all cells, upload KC1.csv when prompted, and retain the downloaded outputs.zip and recorded software versions. Verify that the SHAP cell completes and compare it with the archived SHAP table. Do not overwrite the archived outputs.
2. Open Run_Extension_in_Colab.ipynb (the convenience runner, provided as an unexecuted notebook). Run its cells in order, upload the supplied reproducibility ZIP, install dependencies and execute the three independent scripts. Download the new result CSVs and compare them to the package. The individual analysis scripts have been executed locally; the supplied Colab extension rerun has been verified against the local outputs.
3. To replay only the original non-SHAP analysis locally, work in a fresh directory with KC1.csv and run notebook_replay/replay_original.py copied there. Install the pinned independent dependencies first. The script is the unchanged executable Python content of notebook cells 2, 4, 6, 8, 10, 12 and 14 (zero-indexed); it excludes Colab upload/install/download and version-printing cells. SHAP is optional in its try/except block.

## Author-side output verification (16 December 2026)
The supplied Colab output archives are preserved without modification in author_rerun/. Compare them with the original reference and local extension outputs using:
```
python verify_author_reruns.py
```
The original rerun matches all 10 files byte-for-byte, including the 21-feature SHAP CSV and two figures. In the extension, 15 of 18 files match byte-for-byte, including performance, CV, split membership, errors, permutation, sensitivity and rank stability tables. All 102,858 prediction rows agree in true label, predicted class, and identity; LR probabilities show a maximum absolute difference of approximately 2.154e-7. Paired-effect values differ only at floating-point precision (maximum 1.11e-16). The audit dataset hash and other fields match, except Python 3.13.18 (author rerun) versus 3.12.16 (local extension). These differences do not change reported results. The supplied original rerun library versions were not included, and execution itself was not directly observed.
 
## Artifacts
- author_rerun/: two unmodified author-supplied ZIPs and audit.json, including file SHA-256 checksums.
- verify_author_reruns.py: reproducible output comparison.
- KC1_experiment.ipynb: supplied original notebook, including original outputs and recorded library versions.
- notebook_replay/: source-derived replay, output CSVs/figures, run log and audit.json with exact comparison results, average-link membership and SHAP saved-output comparison.
- Run_Extension_in_Colab.ipynb: convenience notebook for author-side execution.
- original_outputs/: unmodified supplied output CSVs/figures/split files.
- results/audit.json: exact data audit and environment versions.
- results/all_scores.csv: split-level metrics; results/predictions.csv: out-of-sample row-level scores and labels; results/split_indices.csv: input CSV zero-based row indices.
- results/cv_train_scores.csv / repeated_summary.csv / fixed_scores.csv / original_fixed_comparison.csv.
- results/paired_effects.csv: corrected-resampling intervals using paired differences, approximate and exploratory.
- results/cluster_membership.csv / permutation_individual.csv / permutation_grouped.csv / LOC_cluster_permutation.csv / rank_stability.csv / feature_frequency.csv.
- results/threshold_sensitivity.csv: additional RF threshold sensitivity; results/error_profiles.csv: fixed holdout category profiles.
- figures/: generated from results using make_figures.py.

This repository contains the KC1 research reproducibility package. The dataset has been verified against the original Figshare D'' archive. Both author-supplied experimental rerun archives have been verified. The reproducibility package (v1.0.0) is permanently archived on Zenodo and publicly accessible at https://doi.org/10.5281/zenodo.25500256.

## Dataset Attribution

Dataset: Cleaned NASA MDP KC1 (D'')

Creators: Martin Shepperd, Qinbao Song,
Zhongbin Sun and Carolyn Mair (2018).

Source: https://doi.org/10.6084/m9.figshare.6071675

License: CC BY 4.0

https://creativecommons.org/licenses/by/4.0/

All 1,183 rows, 21 predictors, defect labels
and row order have been verified to match
the original ARFF dataset.
The redistributed dataset is provided in CSV format instead of ARFF. The CC BY 4.0 license applies specifically to the source dataset.
