# Data Analysis Portfolio

Ten data analysis projects I'm building to practice pandas, SQL and data visualization on real public datasets. Each one starts from a business question and ends with clear findings and charts.

The projects go from basics to business analytics. Several use South Florida data (Miami 311, MIA flights, local home values and short-term rentals), and others cover banking, e-commerce, product A/B testing and healthcare.

## Projects


### Level 1 · pandas basics

| # | Project | Question | Main skills | Status |
|---|---|---|---|---|
| 1 | [Superstore Sales Analysis](https://github.com/ElpidioG/superstore-sales-analysis) | Find which regions, categories and products drive a retailer's revenue and which ones lose money. | DataFrames, filtering, `groupby` and aggregation, date handling, bar and line charts | ⬜ Not started |
| 2 | [Miami 311 Service Requests](https://github.com/ElpidioG/miami-311-requests-analysis) | What Miami residents report to 311, where, and how fast the city responds. | Datetime math, `value_counts`, median vs mean, categorical charts, public data | ⬜ Not started |
| 3 | [South Florida Home Values](https://github.com/ElpidioG/south-florida-home-values) | How home values in Miami, Fort Lauderdale and West Palm Beach changed over 25 years, compared with the US. | Wide vs long data (`melt`), time series, percent change, rolling averages | ⬜ Not started |

### Level 2 · cleaning, joins and maps

| # | Project | Question | Main skills | Status |
|---|---|---|---|---|
| 4 | [Broward County Airbnb Market](https://github.com/ElpidioG/broward-airbnb-market-analysis) | What drives Airbnb prices and occupancy around Fort Lauderdale. | Data cleaning, string-to-number conversion, outliers, `merge`, interactive maps | ⬜ Not started |
| 5 | [MIA Flight Delays](https://github.com/ElpidioG/mia-flight-delays-analysis) | Which airlines, routes and times of day have the most delays at Miami International Airport. | Combining many files (`concat`), large datasets, pivot tables, heatmaps | ⬜ Not started |
| 6 | [Data Analyst Job Market](https://github.com/ElpidioG/data-analyst-jobs-analysis) | Which skills US data analyst job postings ask for most, and which ones pay more. | Working with list columns (`explode`), text cleaning, salary distributions, box plots | ⬜ Not started |
| 7 | [Bank Customer Churn](https://github.com/ElpidioG/bank-customer-churn-analysis) | Which bank customers leave, and what they have in common. | Segmentation, binning (`pd.cut`), rates by group, distributions, correlation | ⬜ Not started |

### Level 3 · business analytics

| # | Project | Question | Main skills | Status |
|---|---|---|---|---|
| 8 | [E-commerce Cohort Retention](https://github.com/ElpidioG/ecommerce-cohort-retention) | How many customers of an online store come back each month, and who the best customers are. | Cohort analysis, RFM segmentation, SQL with pandas, pivot tables, heatmaps, dashboards | ⬜ Not started |
| 9 | [Mobile Game A/B Test](https://github.com/ElpidioG/mobile-game-ab-test) | Should a mobile game move its first gate from level 30 to level 40? A real A/B test with 90,000 players. | A/B testing, bootstrapping, hypothesis tests, confidence intervals, communicating results | ⬜ Not started |
| 10 | [Hospital Readmissions Analysis](https://github.com/ElpidioG/hospital-readmissions-analysis) | Which diabetic patients are readmitted to the hospital within 30 days, across 130 US hospitals. | Messy real-world data, code-to-label mapping, rates by group, interactive charts, dashboards | ⬜ Not started |

Legend: ⬜ Not started · 🟡 In progress · ✅ Done

## How every project is built

1. Start from 3–4 business questions.
2. Download a real public dataset (never committed to the repo; each project's `data/README.md` says where to get it).
3. Clean and explore the data with pandas in a Jupyter notebook.
4. Answer each question with a chart.
5. Write the key findings at the top of the project's README.

## Tools

Python · pandas · NumPy · matplotlib · seaborn · Plotly · SQL (SQLite) · SciPy / statsmodels · Streamlit · Jupyter

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
