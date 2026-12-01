![Salon Experiment & Causal Analysis](project-cover.png)
Salon Experiment & Causal Analysis

A data science project that evaluates whether a business change improved the performance of a fictional salon chain in Coimbatore using A/B testing and Difference-in-Differences (DiD) analysis.

Project Overview

The objective is to measure the impact of a business intervention on salon revenue and operational performance while distinguishing the observed improvement from general changes over time.

Business Problem

A fictional salon chain introduced a business change and reported improved results. This project investigates whether the improvement is supported by data.

Dataset

- 22 outlets
- 44 observations
- 11 Treatment outlets
- 11 Control outlets
- Pre and Post periods

Key variables include revenue, appointments, average service value, and product revenue.

Methodology

1. Data loading and quality checks
2. Exploratory Data Analysis (EDA)
3. Sample Ratio Mismatch (SRM) check
4. Post-period Welch's t-test
5. Difference-in-Differences (DiD) regression
6. Interpretation and limitations

Key Results

- Treatment outlets had an average post-period revenue of ₹16,254.55.
- Control outlets had an average post-period revenue of ₹13,727.27.
- Welch's t-test p-value: 0.000388.
- Estimated DiD effect: ₹2,490.91.
- DiD p-value: approximately 0.003.
- SRM check found no significant allocation mismatch (p-value = 1.0).

The results suggest a positive treatment effect in this synthetic dataset.

Limitations

- The dataset is synthetic and created for educational purposes.
- Only one pre-treatment time point is available, so the parallel trends assumption cannot be tested.
- The results should not be interpreted as proof of real-world business impact.

Repository Structure

Salon-Experiment-Causal-Analysis/
│
├── data/
│   └── salon_experiment_synthetic_dataset.csv
│
├── Salon_Experiment_Analysis.ipynb
├── Salon_Experiment_Causal_Analysis_Report.docx
├── README.md
├── requirements.txt
└── project-cover.png

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Statsmodels
- Jupyter Notebook / Google Colab

How to Run

1. Clone this repository.
2. Install dependencies:

pip install -r requirements.txt

3. Open "Salon_Experiment_Analysis.ipynb" in Google Colab or Jupyter Notebook.
4. Run the notebook cells.

Author

Gaurav Kumar Yadav

Data Science with Python Analyst Internship Project
