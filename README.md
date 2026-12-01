# Salon Experiment & Causal Analysis

![Salon Experiment & Causal Analysis](project-cover.png)

A practical data analytics project evaluating the impact of a business change at a fictional salon and spa chain in Coimbatore using A/B testing concepts and Difference-in-Differences (DiD) analysis.

## Project Overview

This project compares Treatment and Control outlets across Pre and Post periods to estimate whether a business intervention was associated with an increase in revenue.

## Dataset

- 22 outlets: 11 Treatment and 11 Control
- 44 outlet-period observations
- Two periods: Pre (January 2026) and Post (April 2026)
- Synthetic educational data; not real customer or business records

## Methodology

1. Data loading and quality checks
2. Treatment/control allocation and Sample Ratio Mismatch (SRM) check
3. Exploratory Data Analysis (EDA)
4. Post-period Welch's independent-samples t-test
5. Difference-in-Differences (DiD) regression with HC3 robust standard errors
6. Interpretation and limitations

## Key Results

| Metric | Result |
|---|---:|
| Treatment outlets | 11 |
| Control outlets | 11 |
| SRM p-value | 1.000 |
| Treatment revenue change | ₹3,290.91 |
| Control revenue change | ₹800.00 |
| Estimated DiD effect | ₹2,490.91 |
| Welch post-period p-value | 0.000388 |
| DiD p-value | 0.003 (approximately) |

The estimated DiD effect is positive: Treatment outlets increased revenue by approximately ₹2,490.91 more than Control outlets between the two observed periods.

## Statistical Interpretation and Limitations

- The SRM check found no evidence of an unequal 50:50 allocation.
- The post-period Welch test identifies a difference in group means; it is not, by itself, causal evidence.
- The DiD estimate is positive and statistically significant in this synthetic dataset.
- There is only one pre-treatment time point. Therefore, the parallel-trends assumption cannot be assessed.
- The data are synthetic and the small number of outlets limits generalisation. Treat the estimate as an educational demonstration, not proof of real-world impact.

## Repository Structure

```text
Salon-Experiment-Causal-Analysis/
├── data/
│   └── salon_experiment_synthetic_dataset.csv
├── Salon_Experiment_Analysis.ipynb
├── Salon_Experiment_Causal_Analysis_Report.docx
├── requirements.txt
├── project-cover.png
└── README.md
```

## Technologies

Python, Pandas, NumPy, Matplotlib, SciPy, Statsmodels, and Jupyter Notebook.

## Run the Project

Install dependencies:

```bash
pip install -r requirements.txt
```

Open `Salon_Experiment_Analysis.ipynb` in Google Colab or Jupyter Notebook and run the cells from top to bottom. The notebook clones the repository automatically when the dataset is not already available in the working directory.

## Project Files

- **Notebook:** data checks, visualisations, statistical tests, and DiD regression.
- **Dataset:** synthetic salon outlet-period data.
- **Report:** written summary of methods, findings, and limitations.
- **Requirements:** Python dependencies.
- **Cover image:** project banner.

## Author

GitHub: [gky11432-ai](https://github.com/gky11432-ai)

---

*Created for practical learning in business analytics, experimentation, and causal inference.*
