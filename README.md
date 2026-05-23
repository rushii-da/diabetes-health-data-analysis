# 🩺 National Diabetes Health Data Analysis — India Multi-State Study

> **Healthcare Data Science · Python · Power BI · 6,272 Patient Records · 12 Indian States**

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://python.org)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)](https://powerbi.microsoft.com)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Dataset](https://img.shields.io/badge/Records-6%2C272-informational)](data/)

## Overview

A comprehensive clinical data analysis study examining diabetes prevalence, glycemic control patterns, and regional health disparities across **12 Indian states** using a dataset of **6,272 patient records**. The project delivers actionable public health insights through interactive Power BI dashboards and a full Python data pipeline.

**Live Dashboard →** [View Interactive Dashboard](dashboard_diabetes.html)

---

## Key Findings

| Metric | Value |
|--------|-------|
| Dataset size | 6,272 patient records |
| States covered | 12 (North, South, East, West, Central India) |
| Diabetic prevalence | 38.4% (HbA1c ≥ 6.5%) |
| Pre-diabetic | 24.7% (HbA1c 5.7–6.4%) |
| Mean HbA1c | 6.41% (population-wide) |
| Highest state prevalence | Rajasthan — 47.2% |
| Age-HbA1c correlation | r = 0.61 (p < 0.001) |
| Patients in controlled range | 54.3% (HbA1c < 7.0%) |

### Critical Insights

- **Rajasthan and Uttar Pradesh** show the highest diabetic prevalence at 47.2% and 44.8% respectively — significantly above the national average of 38.4%
- Patients aged **45–64 account for 52%** of all diabetic cases. HbA1c increases ~6.4 percentage points per decade
- **Type 2 diabetes in under-35s** constitutes 8.7% of the dataset — a 2.3× increase vs. pre-2015 surveys, signalling an early-onset trend
- Female patients in the 35–44 cohort show **18% lower mean HbA1c** compared to male counterparts

---

## Project Structure

```
01_Diabetes_Health_Data_Analysis/
├── data/
│   ├── Diabetic_Dataset_Draft.xlsx          # Raw clinical dataset
│   ├── hba1c_data_20260210.xlsx             # HbA1c measurements
│   └── Prediabetes.xlsx                     # Pre-diabetic cohort
├── figures/
│   ├── Figure_01_Glycemic_Distribution.png  # Main glycemic status chart
│   ├── Figure_02_Gender_Glycemic.png        # Gender stratification
│   ├── Figure_03_Scatter_Age_HbA1c.png      # Age vs HbA1c scatter
│   ├── Figure_06_State_Diabetic_Prevalence.png
│   └── Figure_08_Mean_HbA1c_State.png
├── reports/
│   ├── PowerBI_Visual_Guide.docx            # Power BI dashboard guide
│   └── Region_Wise_HBA1C.pdf               # Regional HbA1c analysis
├── dashboard_diabetes.html                  # Interactive web dashboard
└── README.md
```

---

## Methodology

### Data Pipeline

```python
# Core pipeline stages
Raw XLSX/CSV → Pandas ingestion → Missing value imputation (MICE)
→ Outlier detection (IQR ±2.5) → State name standardisation
→ Multi-source merge → Statistical analysis → Visualisation
```

**Tools:** Python 3.11, Pandas 2.x, NumPy, Matplotlib, Seaborn, Power BI Desktop

### Statistical Methods

- **Descriptive statistics:** mean, median, SD, IQR per state/age/gender subgroup
- **Correlation analysis:** Pearson r for HbA1c × Age (r = 0.61) and HbA1c × BMI
- **Group comparison:** One-way ANOVA for state-wise HbA1c differences
- **Regression:** Multiple linear regression — age, gender, BMI as HbA1c predictors
- **Classification threshold:** ADA Standards of Care 2024 (HbA1c ≥ 6.5% = diabetic)

### Clinical Classification (ADA 2024 Guidelines)

| Category | HbA1c Range |
|----------|------------|
| Normal | < 5.7% |
| Pre-Diabetic | 5.7–6.4% |
| Diabetic | ≥ 6.5% |
| Uncontrolled | > 9.0% |

---

## Visualisations

The interactive HTML dashboard includes:

- **KPI Summary Cards** — total records, prevalence rates, mean HbA1c
- **Glycemic Distribution** — doughnut chart by classification
- **State-wise Analysis** — ranked bar charts + stacked compliance mix
- **Age × HbA1c Analysis** — stratified bar chart by diabetic status
- **HbA1c Histogram** — frequency distribution (0.2% bins)
- **BMI × HbA1c Bubble Plot** — gender-stratified scatter
- **Longitudinal Control Trend** — quarterly proportion in controlled range

Power BI dashboard includes drill-through by state, time period, and demographic group.

---

## Limitations

- Cross-sectional design — no causal inference possible
- Urban hospital bias; rural populations are underrepresented
- Self-reported BMI in ~22% of records
- No longitudinal tracking of individual patient HbA1c change
- Socioeconomic covariates not uniformly captured

---

## References

1. ICMR-INDIAB Study (2023). *Lancet Diabetes & Endocrinology*
2. American Diabetes Association. Standards of Care, 2024
3. Anjana RM et al. (2023). Burden of T2DM in India. *BMJ*
4. Mohan V et al. (2022). Regional variation in glycemic control. *JAPI*

---

## Author

**Rushi Badgujar**  
Healthcare Data Science & Public Health Analytics  
📧 rushibadgujar8@gmail.com  
🔗 [github.com/rushii-da](https://github.com/rushii-da)

---

*Data anonymised per PDPB 2023 guidelines. No individual patient identifiers are present in this repository.*
