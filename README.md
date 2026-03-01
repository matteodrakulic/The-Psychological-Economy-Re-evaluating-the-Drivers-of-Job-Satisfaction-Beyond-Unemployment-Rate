# The Psychological Economy: Re-evaluating the Drivers of Job Satisfaction Beyond Unemployment Rate

## Abstract
Recent scholarship suggests job satisfaction counterintuitively rises during recessions due to reduced alternative job opportunities, yet these macroeconomic models exhibit notably low explanatory power. This study extends the research of Bianchi, Martin, and Li (2023) by shifting the investigative lens from objective environmental conditions to internal psychological mediation. Analyzing General Social Survey data extended through 2024 (N=17,499), I utilized OLS regression and Random Forest machine learning to evaluate the primary drivers of worker sentiment.

Results indicate that while a lagged moving average of unemployment offers slightly better predictive value than contemporaneous rates, objective macroeconomic indicators are significantly overshadowed by subjective factors. Specifically, financial satisfaction predicts job satisfaction **eleven times more effectively** than actual income. Furthermore, self-employed individuals report significantly higher professional fulfillment. By prioritizing affective perception over objective reality, the expanded models increased explanatory power significantly, raising the $R^2$ from a baseline of **2.2%** to **9.5%**. This confirms that while a "recession effect" exists, it is substantively secondary to a worker's affective state and professional agency.

## Code
The analysis and models are implemented in [notebook.ipynb](notebook.ipynb).

![Feature Importance](feature_importance.png)

## Installation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/matteodrakulic/The-Psychological-Economy-Re-evaluating-the-Drivers-of-Job-Satisfaction-Beyond-Unemployment-Rate.git
cd PsychologicalEconomy
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Data
This project utilizes two primary data sources:
- **General Social Survey (GSS)**: The file `gss7224_r2.dta` (1972-2024) is required. Due to size constraints, it is not included in this repository. You can download it from the [GSS Data Explorer](https://gss.norc.org/Get-The-Data) (Stata format). Place it in `data/GSS_stata/`.
- **Unemployment Data**: Bureau of Labor Statistics data is included in `data/SeriesReport-20251121130904_c93102.xlsx`.

### 4. Run the analysis
Open the Jupyter Notebook:
```bash
jupyter notebook notebook.ipynb
```
Run all cells to reproduce the regression models and Random Forest analysis.
