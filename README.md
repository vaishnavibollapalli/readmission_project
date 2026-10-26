# Predicting 30-Day Hospital Readmission in Diabetic Patients

Vishnavi Abhishikta Bollapalli · Amrutha Natasha Kodali · Om Swaroop Reddy Udumula
3780 Fundamentals of Data Science, Fall 2026

## Presentation

**Who Comes Back in 30 Days?** (interactive 3D slide deck)

- Online: https://claude.ai/artifact/PPMRREw8uNibYWBB5jp6En (shared link; ask the team for access if it doesn't open)
- Offline: open `presentation/readmission_3d_standalone.html` in any browser. It is a single file with every
  figure and the 3D charts built in, so it works without internet.

Keys: ← → or Space to move between slides, O for the overview, D for speaker notes ("Go deeper").

## Folder layout

```
data/
  raw/          diabetic_data.csv, IDS_mapping.csv, diabetes.zip   (original UCI download, unmodified)
  processed/    diabetes_readmission_clean.csv                      (output of notebook 01)
                preparation_log.csv                                 (row/column counts after each step)
notebooks/
  01_data_preparation.ipynb   data description, quality checks, cleaning and recoding
  02_eda.ipynb                exploratory analysis, statistical tests, adjusted logistic regression
  03_modeling.ipynb           baselines + logistic regression, random forest, gradient boosting
  04_interactive_results.ipynb  interactive 3D surface and threshold explorer (Plotly)
figures/        all figures used in the report (written by notebooks 02 and 03)
results/        summary tables (CSV/JSON) written by notebooks 02 and 03
  interactive/  readmission_3d_surface.html, threshold_explorer.html: open in any browser
report/         final report: Readmission_Final_Report.docx (editable Word version)
                and Readmission_Final_Report.pdf
presentation/
  readmission_3d_standalone.html  the slide deck as one self-contained file (use this one)
  readmission_3d.html             same deck, loads figures from img/ and fonts/3D library online
  readmission_3d_offline.html     same as above with a full HTML wrapper
  img/                            figures used by the deck
requirements.txt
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
