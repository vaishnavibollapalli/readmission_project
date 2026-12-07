# Predicting 30-Day Hospital Readmission in Diabetic Patients

Vishnavi Abhishikta Bollapalli · Amrutha Natasha Kodali · Om Swaroop Reddy Udumula
3780 Fundamentals of Data Science, Fall 2026

## Presentation

**Who Comes Back in 30 Days?** (interactive 3D slide deck)

- Online: https://claude.ai/artifact/PPMRREw8uNibYWBB5jp6En (shared link; ask the team for access if it doesn't open)

Keys: ← → or Space to move between slides, O for the overview, D for speaker notes ("Go deeper").

## Files in this repository

```
README.md
requirements.txt                      Python packages needed to run the notebooks

data/
  raw/
    diabetic_data.csv                 original UCI dataset (101,766 encounters, 50 columns)
    IDS_mapping.csv                   lookup table for admission type / source / discharge IDs
    diabetes.zip                      original UCI download, unmodified
  processed/
    diabetes_readmission_clean.csv    cleaned dataset (output of notebook 01)
    preparation_log.csv               row/column counts after each cleaning step

notebooks/
  01_data_preparation.ipynb           data description, quality checks, cleaning and recoding
  02_eda.ipynb                        exploratory analysis, statistical tests, adjusted logistic regression
  03_modeling.ipynb                   baselines + logistic regression, random forest, gradient boosting
  04_interactive_results.ipynb        interactive 3D surface and threshold explorer (Plotly)

figures/                              figures used in the report (written by notebooks 02 and 03)
  fig01_target_and_repeats.png        fig10_age_by_discharge.png
  fig02_numeric_distributions.png     fig11_adjusted_odds_ratios.png
  fig03_visit_intensity_boxplots.png  fig12_roc_pr_curves.png
  fig04_prior_utilization.png         fig13_confusion_matrices.png
  fig05_categorical_rates.png         fig14_permutation_importance.png
  fig06_a1c_insulin_race.png          fig15_lr_coefficients.png
  fig07_correlations.png              fig16_cumulative_gains.png
  fig08_los_vs_meds.png               fig17_3d_surface.png
  fig09_a1c_by_diagnosis.png

images/                               copies of fig01–fig17 used in the presentation

results/                              summary tables written by notebooks 02 and 03
  numeric_vs_readmission.csv          numeric variables: means/medians by outcome, rank-biserial r, p-value
  categorical_vs_readmission.csv      categorical variables: chi-square test, Cramér's V, lowest/highest-rate group
  missingness_vs_readmission.csv      readmission rate by missing vs. present values
  adjusted_odds_ratios.csv            adjusted logistic regression odds ratios with 95% CI and p-values
  model_test_metrics.csv              test-set metrics (ROC-AUC, PR-AUC, recall, precision, F2, …) for baselines and models
  model_test_bootstrap_ci.csv         bootstrap 95% CIs for test ROC-AUC and PR-AUC
  permutation_importance.csv          permutation feature importance for each model
  capacity_analysis.csv               recall, precision and lift when flagging the top 10/20/30% of patients
  test_predictions.csv                predicted probabilities from each model for every test encounter
  modeling_summary.json               train/test split sizes, cross-validation results and best hyperparameters
  interactive/
    readmission_3d_surface.html       interactive 3D risk surface (open in any browser)
    threshold_explorer.html           interactive classification-threshold explorer

report/
  Readmission_FinalReport.docx        final report (Word)
```

## Reproducing

```bash
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_data_preparation.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_eda.ipynb
jupyter nbconvert --to notebook --execute --inplace 03_modeling.ipynb
jupyter nbconvert --to notebook --execute --inplace 04_interactive_results.ipynb
```

Run the notebooks in order (each one reads the previous one's output). Notebook 03 takes roughly
5–15 minutes on a laptop. All random steps use `random_state=42`.

## Data source

**Diabetes 130-US Hospitals for Years 1999–2008.** UCI Machine Learning Repository.
https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008
DOI: 10.24432/C5230J. License: Creative Commons Attribution 4.0 (redistribution permitted with
attribution).

Original study: Strack, B., DeShazo, J. P., Gennings, C., Olmo, J. L., Ventura, S., Cios, K. J., &
Clore, J. N. (2014). Impact of HbA1c measurement on hospital readmission rates: Analysis of 70,000
clinical database patient records. *BioMed Research International*, 2014, 781670.
https://doi.org/10.1155/2014/781670

**What one row is:** one inpatient hospital encounter of a patient with any diabetes diagnosis,
lasting 1–14 days, with lab tests and medications recorded. Raw data: 101,766 encounters from
71,518 patients, 50 columns. Processed data: 99,340 encounters from 69,987 patients.

## Processed dataset: variable description

| Column | Type | Description |
|---|---|---|
| `encounter_id`, `patient_nbr` | ID | Encounter and patient identifiers (used only for grouping and ordering, not as predictors) |
| `encounter_rank` | int | 1 = patient's first encounter in the data, 2 = second, … |
| **`readmit_30`** | 0/1 | **Target**: 1 if readmitted within 30 days of discharge |
| `race`, `gender` | category | Demographics; missing race → `Unknown` |
| `age` | ordered category | 10-year bracket, e.g. `[70-80)` |
| `age_mid` | int | Bracket midpoint in years (e.g. 75) |
| `admission_type` | category | Emergency / Urgent / Elective / Other-Unknown |
| `admission_source` | category | Emergency room / Referral / Transfer / Other-Unknown |
| `discharge_group` | category | Home / Home with health service / Skilled nursing-care facility / Other hospital-rehab-LTC / Left against medical advice / Other-Unknown |
| `payer_code` | category | Insurance payer code (MC = Medicare, MD = Medicaid, …); `Missing`, rare codes → `Other` |
| `medical_specialty` | category | Admitting physician specialty; top 10 + `Other` + `Missing` |
| `time_in_hospital` | int (days) | Length of stay, 1–14 |
| `num_lab_procedures`, `num_procedures`, `num_medications` | int (count) | Lab tests, non-lab procedures, distinct medications during the encounter |
| `number_diagnoses` | int (count) | Number of diagnoses entered |
| `number_outpatient`, `number_emergency`, `number_inpatient` | int (count) | Visits of each type in the year before the encounter |
| `total_prior_visits` | int (count) | Sum of the three prior-visit counts |
| `diag_1_group`, `diag_2_group`, `diag_3_group` | category | Primary/secondary/additional ICD-9 diagnosis grouped into Circulatory, Respiratory, Digestive, Diabetes, Injury, Musculoskeletal, Genitourinary, Neoplasms, Other, Missing |
| `max_glu_serum` | category | Max glucose serum test: Not measured / Norm / >200 / >300 mg/dL |
| `A1Cresult` | category | HbA1c result: Not measured / Norm / >7 / >8 % |
| `A1C_measured` | 0/1 | Whether HbA1c was measured |
| `metformin`, `glimepiride`, `glipizide`, `glyburide`, `pioglitazone`, `rosiglitazone`, `insulin` | category | No / Steady / Up / Down (dose during stay) |
| `n_diabetes_meds` | int (count) | Number of the 23 diabetes drugs prescribed |
| `n_med_changes` | int (count) | Number of diabetes drugs whose dose changed |
| `change` | category | `Ch` if any diabetes medication changed, else `No` |
| `diabetesMed` | category | Any diabetes medication prescribed (Yes/No) |

See `notebooks/01_data_preparation.ipynb` for the full justification of each cleaning step.
