# PR-2: Derivable Judgement — A Statistical Decision-Making Model

This repository contains my submission for the **PR-2 "Derivable Judgement"** project
(Mathematics & Advanced Statistics). The goal of the project was to act as a data analyst
at a public health research organization and use inferential statistics to figure out which
factors significantly affect disease occurrence (Diabetes, Hypertension) in a health-records
dataset.

## 📁 Repository Contents

| File | Description |
|---|---|
| `health_records_dataset.csv` | Synthetic health-records dataset (1,500 rows) generated for this project, matching the schema given in the project brief. |
| `generate_dataset.py` | Python script used to generate the dataset, with the assumptions used documented as comments. |
| `Derivable_Judgement_Analysis.ipynb` | Main Jupyter Notebook — the full Part B practical implementation: hypotheses, confidence intervals, z-test, t-test, chi-square test, ANOVA, covariance, correlation, charts, and interpretations. |
| `Theory_Concepts_Derivable_Judgement.pdf` | Part A — theory document covering all the required conceptual definitions (inferential statistics, hypothesis testing, CI, p-value, Type I/II errors, z/t/chi-square/ANOVA, covariance, correlation). |
| `README.md` | This file. |

## 🎯 Objective

To apply inferential statistics — hypothesis testing, confidence intervals, z/t-tests,
chi-square test, ANOVA, covariance, and correlation — to a health-records dataset in order to
derive data-backed judgements about factors affecting disease occurrence.

## 🧩 Dataset

Since a real dataset wasn't provided, I generated a synthetic dataset (`health_records_dataset.csv`,
1,500 records) that follows the schema given in the project brief:

`record_id, age_group, age, weight, gender, region, smoking_status, exercise_frequency, bmi,
blood_pressure, diabetes, hypertension, cholesterol_level, glucose_level, visit_date`

The data was generated with **realistic, built-in relationships** (e.g., smokers have a
higher rate of diabetes, BMI rises with age, blood pressure rises with BMI) so that the
statistical tests below have meaningful, interpretable results — this is explained in detail
inside `generate_dataset.py`.

## 🔬 Hypotheses Tested

1. **Chi-square test:** H0: Smoking status has no effect on diabetes prevalence.
2. **Independent t-test:** H0: Mean BMI is equal for smokers and non-smokers.
3. **ANOVA:** H0: Mean BMI is equal across all age groups.
4. **Z-test:** H0: Population mean blood pressure = 120 mmHg (clinical reference value).

Each test's results (statistic, critical value, p-value, and Accept/Reject decision) are
reported and interpreted inside the notebook, along with a final summary table.

## 🛠️ Tools & Libraries Used

- Python 3
- NumPy, Pandas
- SciPy (`scipy.stats`)
- Statsmodels
- Matplotlib

## ▶️ How to Run

1. Clone this repository.
2. Install the dependencies:
   ```bash
   pip install numpy pandas scipy statsmodels matplotlib jupyter
   ```
3. (Optional) Regenerate the dataset:
   ```bash
   python generate_dataset.py
   ```
4. Open and run the notebook:
   ```bash
   jupyter notebook Derivable_Judgement_Analysis.ipynb
   ```

## 📌 Key Findings

- Smoking status is **significantly associated** with diabetes prevalence (chi-square test).
- Mean BMI is **significantly different** between smokers and non-smokers (t-test).
- Mean BMI **significantly differs** across age groups, generally increasing with age (ANOVA).
- Mean blood pressure in the sample is **significantly different** from the 120 mmHg
  reference value (z-test).
- Age and BMI are **positively correlated**; BMI and blood pressure are also **positively
  correlated**.

## 🙋 Author's Note

This project was completed as part of my coursework to practice applying inferential
statistics (hypothesis testing, confidence intervals, and various statistical tests) to a
realistic dataset. All code, analysis, and interpretations in this repository are my own
work, done as per the project instructions.
