# Salon Experiment & Causal Analysis

End-to-end data science project for a fictional 22-outlet salon and spa chain in Coimbatore.

> **Data notice:** All records are synthetic and generated for educational purposes. They do not represent a real salon, business, or customer.

## Project objectives
- Clean appointment and retail-sales data, including inconsistent service labels and walk-in records.
- Distinguish no-shows from advance cancellations.
- Design and evaluate an A/B experiment.
- Check sample-ratio mismatch (SRM) and randomisation balance.
- Estimate treatment effects with confidence intervals.
- Evaluate a historical initiative using Difference-in-Differences (DiD) and inspect pre-trends.
- Explore segment effects and regression adjustment.

## Files
- `Salon_Experiment_Analysis.ipynb` — Python analysis notebook.
- `Salon_Experiment_Causal_Analysis_Report.docx` — project report and decision recommendation.
- `Salon_Experiment_Synthetic_Dataset.zip` — synthetic CSV data and data dictionary.

## Run the notebook
1. Download or clone this repository.
2. Ensure Python 3.10+ is installed.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Keep the dataset ZIP beside the notebook and extract it. The extracted folder should be named `Salon_Experiment_Synthetic_Dataset`.
5. Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab and run all cells from top to bottom.

## Main tools
Python, pandas, NumPy, Matplotlib, SciPy, statsmodels, Jupyter Notebook.

## Important interpretation notes
- The dataset is simulated; findings are demonstrations, not real business evidence.
- The A/B experiment is evaluated on the supplied synthetic assignment. A real rollout should randomise at customer level and ensure complete follow-up.
- The historical DiD retention result has a pre-trend warning and should not be treated as definitive causal evidence.
- The recommendation in the report is a cautious monitored pilot, subject to validation with real customer-level outcomes.
