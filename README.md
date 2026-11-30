# Health & Bio Data Analysis Portfolio

Ten data analysis projects on real health and biology data, built to practice pandas, SQL, data visualization and machine learning. Each one starts from clear questions and ends with findings, charts and, from Level 2 on, a model.

I'm a software engineer starting a Master's in Bioinformatics in 2027. These projects connect the two: public-health data from the CDC, genomes from NCBI, clinical trials, patient reviews and RNA-seq data from The Cancer Genome Atlas.

## Projects

### Level 1 · pandas and charts

| # | Project | Question | Main skills | Status |
|---|---|---|---|---|
| 1 | [Florida Health Indicators](https://github.com/ElpidioG/florida-health-indicators) | How chronic disease and risk factors differ across Florida's 67 counties, using CDC data. | Filtering, `pivot`, correlation, comparison charts, choropleth maps | ⬜ Not started |
| 2 | [Genome Assembly Stats](https://github.com/ElpidioG/genome-assembly-stats) | How genome size, GC content and gene count vary across bacteria, fungi, plants and animals, from NCBI's catalog of genomes. | Reading real bioinformatics files, log scales, distributions by group, time trends | ⬜ Not started |
| 3 | [Clinical Trials Landscape](https://github.com/ElpidioG/clinical-trials-landscape) | What diseases are being studied, by whom, and how that changed over 20 years of ClinicalTrials.gov. | Cleaning categorical data, `value_counts`, time trends, stacked bar charts | ⬜ Not started |

### Level 2 · cleaning and first ML models

| # | Project | Question | Main skills | Status |
|---|---|---|---|---|
| 4 | [Breast Cancer Diagnosis](https://github.com/ElpidioG/breast-cancer-diagnosis) | Can measurements of cell nuclei from a biopsy image tell a benign tumor from a malignant one? | EDA by class, feature scaling, train/test split, logistic regression, confusion matrix, recall vs precision | ⬜ Not started |
| 5 | [Heart Disease Risk](https://github.com/ElpidioG/heart-disease-risk) | Which patient measurements are linked to heart disease, and can a simple model flag high-risk patients? | Missing values, binarizing a target, decision trees, cross-validation, feature importance | ⬜ Not started |
| 6 | [Diabetes Risk Factors](https://github.com/ElpidioG/diabetes-risk-analysis) | What lifestyle and health factors go with diabetes in 250,000 Americans surveyed by the CDC. | Rates by group, class imbalance, random forests, ROC-AUC, comparing models | ⬜ Not started |
| 7 | [Drug Reviews Analysis](https://github.com/ElpidioG/drug-reviews-analysis) | What 160,000 patient reviews say about drugs for depression, diabetes, birth control and more. | Text cleaning, word frequencies, TF-IDF, text classification | ⬜ Not started |

### Level 3 · machine learning on biomedical data

| # | Project | Question | Main skills | Status |
|---|---|---|---|---|
| 8 | [Cancer Type Classifier](https://github.com/ElpidioG/cancer-type-classifier) | Can gene expression (RNA-seq from TCGA) tell five types of cancer apart? | High-dimensional data, PCA, multi-class classification, feature importance, Streamlit | ⬜ Not started |
| 9 | [Hospital Readmissions](https://github.com/ElpidioG/hospital-readmissions-analysis) | Which diabetic patients are readmitted to the hospital within 30 days, and can we predict it? | Messy real-world data, categorical encoding, class imbalance, gradient boosting, dashboards | ⬜ Not started |
| 10 | [Clinical Trial Outcomes](https://github.com/ElpidioG/clinical-trial-outcomes) | Why do clinical trials stop early? Predicting which trials get terminated from how they are designed. | SQL joins, feature engineering, hypothesis tests, classification, model explanation | ⬜ Not started |

Legend: ⬜ Not started · 🟡 In progress · ✅ Done

## How every project is built

1. Start from 3–4 concrete questions.
2. Download a real public dataset (never committed to the repo; each project's `data/README.md` says where to get it).
3. Clean and explore the data with pandas in a Jupyter notebook.
4. Answer each question with a chart.
5. From Level 2 on: train a simple, explainable model and report how well it works and where it fails.
6. Write the key findings at the top of the project's README.

## Tools

Python · pandas · NumPy · matplotlib · seaborn · Plotly · scikit-learn · SQL · SciPy · Streamlit · Jupyter

## Related

- [Bioinformatics Journey](https://github.com/ElpidioG/bioinformatics-journey): UCSD Bioinformatics Specialization solutions with tests

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
