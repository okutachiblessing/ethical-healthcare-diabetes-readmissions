# Ethical Analytics in Healthcare: 30-Day Diabetes Readmission Analysis

Exploratory and ethical analytics case study examining 30-day hospital readmission risk, healthcare utilization distributions, and structural bias considerations across **101,766 hospital encounters** (**71,518 unique patients**) in the Diabetes 130-US Hospitals dataset (1999–2008).

---

## Project Objectives
- **Descriptive Baseline & Feature Engineering:** Construct transparent binary indicators for 30-day readmission (`readmit_30`), prior inpatient utilization (`prior_inpatient`), and older adult encounters (`age_70_plus`).
- **Utilization Distribution Analysis:** Evaluate central tendency, dispersion, and right-tail skewness across inpatient length of stay (`time_in_hospital`) and medication volume (`num_medications`).
- **Visual Exploration:** Compare length of stay by readmission status and 30-day readmission rates by prior inpatient utilization.
- **Ethical Governance & Bias Audit:** Assess subgroup disparities, `'?'`-encoded missingness across demographic and administrative attributes, repeat-patient clustering (`patient_nbr`), and healthcare-access proxy risks.

---

## Key Analytical Findings
- **30-Day Readmission Baseline:** **11.16%** (`11,357` of `101,766` encounters) result in readmission within 30 days, establishing an ~89% / 11% class imbalance.
- **Prior Inpatient & Age Prevalence:** **33.54%** of encounters involve patients with at least one inpatient visit in the preceding year, and **45.26%** involve patients aged 70+.
- **Right-Skewed Utilization:** Length of stay averages **4.40 days** (median **4.00**, max **14**), while medication count averages **16.02** (median **15.00**, max **81**).
- **Risk Separation:** Encounters with prior inpatient history show nearly double the 30-day readmission rate compared to encounters without prior inpatient stays.

---

## Ethical Guardrails for Downstream Modeling
1. **Prevent Patient-Level Data Leakage:** Use grouped splitting (`GroupShuffleSplit` or `GroupKFold` on `patient_nbr`) so repeat encounters from the same patient do not span training and test sets.
2. **Preserve `'?'` as an Explicit Category:** Retain `'?'` entries in `race`, `payer_code`, and `medical_specialty` rather than dropping incomplete rows, avoiding selection bias against specific hospital systems or patient groups.
3. **Mitigate Access-Proxy Bias:** Treat `prior_inpatient` carefully—inpatient history reflects insurance coverage, ambulatory access, and admission thresholds alongside clinical severity.
4. **Audit Subgroup Calibration & Error Rates:** Evaluate sensitivity and false-negative rates across age (`age_70_plus`), `race`, and `gender` before deploying risk scores for post-discharge outreach.

---

## Repository Contents
- `ethical_analytics_diabetes_readmission_v3 (1).ipynb` — Executed Jupyter Notebook with full code, tables, Seaborn visualizations, and ethical audit commentary.

## Tools & Libraries
- **Language:** Python 3
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`
- **Data Source:** UCI Machine Learning Repository — *Diabetes 130-US Hospitals for Years 1999–2008* (`diabetic_data.csv`)
