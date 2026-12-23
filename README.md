# Conformal triage of BI-RADS 0 screening mammograms using whole-breast radiomics

Code for the article "Conformal triage of BI-RADS 0 screening mammograms using whole-breast radiomics: a pre-specified baseline study" (Lapresa Bech N., Carcamo Ibarra P.M., Osa-Sanchez A., Garcia-Zapirain B.; submitted to Medical Image Analysis).

The images are not included. The RSNA Screening Mammography Breast Cancer Detection dataset (RSNA-SMBC) is available from the Radiological Society of North America under a licence that does not allow redistribution.

## Files

| Step | Notebook | Environment |
|---|---|---|
| 0. Preprocessing | `preprocessing.ipynb`: DICOM to 16-bit images (inversion, flip, breast crop, window, resizing to 1024 x 1979) | Python 3.9+ |
| 1. Radiomics | `radiomic_extraction.ipynb`: PyRadiomics extraction (474 features per image) inside the whole-breast masks | `requirements_rad.txt` |
| 2. Models | `cohort_split.ipynb` (cohort, training/test split, folds) and `cross_validation.ipynb` (feature ranking and cross-validation) | `requirements.txt` |
| 3. Triage | `triage_test.ipynb`: cross-fitted scoring, conformal and capacity thresholds, single test-set evaluation, bootstrap, decision curves, figures | `requirements.txt` |

Paths are set in the first code cell of each notebook. In the code, the training set is called `dev`.

The dated analysis plan and decision log, written before the test set was opened, are `plan_article_original_es.md` and `plan_v2_original_es.md` (original, in Spanish).

The whole-breast masks were produced with a fine-tuned SAM2-UNet: https://github.com/Jabonsote/Fine-Tuning-SAM2-UNet-for-Breast-Image-Segmentation-Without-Pectoral-Muscle-and-Artifacts

## Released results

- Cross-validation outputs: per-fold feature rankings (`ranking_fold*.csv`), out-of-fold predictions of the final model on the training set (`oof_ganador_mama.csv`), cross-validation results (`cv_resultados.csv`, `cv_referencias.csv`), the selected configuration (`ganador.json`) and the model definitions (`modelos_definidos.pkl`).
- Triage outputs: fixed thresholds (`umbrales.json`), zones on the training set (`dev_zonas.csv`) and all test-set results reported in the article (`test_*.csv`, `analisis_secundarios.csv`).

## Reproducibility

`triage_test.ipynb` was run on two different computers (scikit-learn 1.7.2, LightGBM 4.6.0) and gave identical results.

The feature ranking in `cross_validation.ipynb` combines four methods. Three of them (mRMR, L1 logistic regression, Boruta) were reproduced exactly on a second computer; the XGBoost-SHAP component can differ between machines, so the released `ranking_fold*.csv` files are the ones used for all downstream results. Starting from these files, `triage_test.ipynb` reproduces the reported results exactly.

Radiomic features were extracted from two-dimensional images with `force2D` and `force2Ddimension: 0`. In this setting PyRadiomics treats each image row as a slice, so texture and wavelet features are computed along the horizontal direction, and the GLRLM features are identical to the GLSZM features (see the article, Section 2.3).
