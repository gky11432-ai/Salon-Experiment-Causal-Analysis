![Salon Experiment & Causal Analysis](project-cover.png)
Salon Experiment & Causal Analysis

"Salon Experiment & Causal Analysis" (project-cover.png)

A practical data analytics project evaluating the impact of a business change at a fictional salon and spa chain in Coimbatore using A/B testing concepts and Difference-in-Differences (DiD) analysis.

Project Overview

This project investigates whether a business intervention improved salon revenue or whether the observed increase could be explained by general changes over time.

The analysis compares Treatment and Control groups across Pre and Post periods.

Business Problem

A fictional salon and spa chain in Coimbatore introduced a business change and claimed that it improved performance. This project evaluates the available data to estimate the intervention's impact.

Dataset

- 22 outlets
- 44 observations
- 11 Treatment outlets
- 11 Control outlets
- Pre and Post periods
- Synthetic educational dataset

Note: This dataset is synthetic and does not represent real customer or business records.

Methodology

1. Data loading and quality checks
2. Treatment and Control group validation
3. Sample Ratio Mismatch (SRM) check
4. Exploratory Data Analysis (EDA)
5. Post-period Welch's t-test
6. Difference-in-Differences (DiD) analysis
7. Interpretation and limitations

Key Results

Metric| Result
Treatment outlets| 11
Control outlets| 11
SRM p-value| 1.000
Treatment revenue increase| ₹3,290.91
Control revenue increase| ₹800.00
Estimated DiD effect| ₹2,490.91
DiD p-value| Approximately 0.003

The estimated DiD effect is positive, suggesting that the intervention may have increased average revenue by approximately ₹2,490.91.

Statistical Interpretation

- No significant Sample Ratio Mismatch was detected.
- The post-period Welch's t-test showed a statistically significant difference between groups.
- The DiD model estimated a positive treatment effect.
- Only one pre-treatment time point is available, so the parallel-trends assumption cannot be tested.

Important limitation: These results are based on synthetic data. The estimated effect should not be treated as definitive causal proof.

Repository Structure

Salon-Experiment-Causal-Analysis/
├── data/
│   └── salon_experiment_synthetic_dataset.csv
├── Salon_Experiment_Analysis.ipynb
├── Salon_Experiment_Causal_Analysis_Report.docx
├── requirements.txt
├── project-cover.png
└── README.md

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Statsmodels
- Jupyter Notebook

How to Run

Install the required dependencies:

pip install -r requirements.txt

Open "Salon_Experiment_Analysis.ipynb" in Jupyter Notebook or Google Colab and execute the cells.

Project Files

- Notebook: Complete analysis and statistical calculations.
- Dataset: Synthetic salon experiment data.
- Report: Detailed project findings and interpretation.
- Requirements: Python dependencies.
- Cover Image: Project banner.

Author

Data Analytics Project

GitHub: "gky11432-ai" (https://github.com/gky11432-ai)

---

Created for practical learning in business analytics, experimentation, and causal inference.
