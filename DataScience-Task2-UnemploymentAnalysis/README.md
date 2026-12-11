# Unemployment Analysis in India (COVID-19 Impact)

## Project Overview
Exploratory data analysis of monthly unemployment rates for Indian states from May 2019 to October 2020, with a focus on regional differences and the impact of the COVID-19 lockdown. This is Task 2 of the Data Science track of the OASIS INFOBYTE Summer Internship Program (OIBSIP).

## Problem Statement
How did unemployment differ across Indian regions and months, and how did it change after the COVID-19 lockdown began?

## Objectives
- Load, inspect and clean the data.
- Analyse region-wise and month-wise trends.
- Chart unemployment over time for several states and rank the top 10 states.
- Examine the correlation between unemployment, employment and labour participation.
- Compare pre-COVID and post-COVID periods.

## Dataset
- **Source:** Kaggle dataset "Unemployment in India" - https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india/data. Licence: Other (specified in description); the description states no usage terms, so the raw files are not redistributed here.
- **File 1** `Unemployment in India.csv`: May 2019 to June 2020, with separate urban and rural rows for 28 states.
- **File 2** `Unemployment_Rate_upto_11_2020.csv`: January to October 2020, one row per state per month (27 states), with a zone column.
- **Columns used:** state, date, estimated unemployment rate (%), estimated employed (a headcount, not a rate), estimated labour participation rate (%), and zone (File 2 only).
- The raw files are **not included in this repository**. Download them from the Kaggle page above and save them, with their original names, in `data/raw/`. The cleaned and combined data used for the analysis is included in `data/processed/`.

## Data Source and Credit
- The data was originally collected by the **Centre for Monitoring Indian Economy (CMIE)**: https://unemploymentinindia.cmie.com/ . The Kaggle dataset used here is a re-upload; its description names CMIE as the source.
- The Kaggle description states no usage terms, so the raw files are **not** redistributed in this repository. Download them from Kaggle.
- **Documentation note:** the Kaggle description says `Estimated Employed` is a percentage, but the values (for example 11,999,139) are headcounts, so they are treated as the number of employed people in this project.
## Technologies Used
Python 3.12, Pandas 2.2.3, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## Project Structure
```
DataScience-Task2-UnemploymentAnalysis/
├── data/
│   ├── raw/                (not tracked: download from Kaggle, see Dataset)
│   └── processed/          (3 cleaned CSV files)
├── notebooks/
│   └── 02_unemployment_analysis.ipynb
├── outputs/
│   └── figures/            (7 charts)
├── screenshots/
└── README.md
```

## Installation
From the repository root (`OIBSIP`):
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
The project was developed with pandas 2.2.3.

## How to Run
1. Download **Unemployment in India** from Kaggle and place `Unemployment in India.csv` and `Unemployment_Rate_upto_11_2020.csv` in `data/raw/` (create the folder if needed).
2. Open `notebooks/02_unemployment_analysis.ipynb` in VS Code or Jupyter and select the `.venv` kernel.
3. Choose **Run All**. Charts and processed files are saved automatically.

## Methodology
1. Load both files and inspect shape, missing values, date ranges, duplicates and coverage.
2. Clean: remove empty rows, rename columns, parse dates (day-first), drop constant columns.
3. Compare the two files and test whether they agree where they overlap.
4. Combine urban and rural rows using labour-force weights, then build one state-level monthly table (File 1 for May-Dec 2019, File 2 for Jan-Oct 2020).
5. Exploratory analysis, correlation analysis and a pre/post-COVID comparison.
6. A sensitivity check using File 1 alone for the lockdown months.

## Data Cleaning and EDA
- 28 completely empty rows were removed from File 1 (768 to 740 rows). The 27 "duplicates" were these blank rows.
- The two files agree for January to April 2020 but differ for several states in May and June 2020; the reason is not documented.
- Rates were combined with labour-force weights, since percentages from groups of different sizes cannot be averaged directly.
- Chandigarh (no rural data) was excluded, and some state-months (for example Sikkim in 2019 and Jammu & Kashmir in April 2020) are missing.
- 11 rows with exactly 0% unemployment were kept and noted as a limitation.
- The final table has 474 rows covering 27 states.

## Key Findings
- **Before the lockdown** the average state unemployment rate was about 8% to 9.4%. It peaked at **23.2% in May 2020** and was back to 8.0% by October 2020.
- **Pre-COVID vs post-COVID:** the average rose from 8.9% to 13.3%, and 23 of 27 states rose. This is mostly the lockdown months: unemployment averaged 18.75% in April to June 2020 and 9.22% in July to October 2020.
- **Labour participation** fell from 44.3% to 38.8% during the shock and only recovered to 42.0%.
- **Regions:** the North had the highest average rate (14.8%); the West (7.3%) and South (7.6%) had the lowest. Tripura (26.2%) and Haryana (25.3%) had the highest state averages.
- **Correlations** are weak when all state-months are pooled, because the employed headcount mostly reflects state size (98% of its variation is between states). Within-state, unemployment vs employed is -0.56.
- **Sensitivity check:** using File 1 alone for the lockdown months gives a similar average rise (10.9 vs 9.8 points) and the same five largest increases (rank correlation 0.94), but individual states can differ.

## Important Visualizations
| | |
|---|---|
| Average unemployment by zone | ![Zones](outputs/figures/01_zone_average_unemployment.png) |
| Monthly trend | ![Monthly trend](outputs/figures/02_monthly_unemployment_trend.png) |
| Selected states over time | ![Selected states](outputs/figures/03_selected_states_time_series.png) |
| Top 10 states | ![Top 10](outputs/figures/04_top10_states_average_unemployment.png) |
| Correlation heatmap | ![Correlation](outputs/figures/05_correlation_heatmap.png) |
| Within-state correlation | ![Within-state](outputs/figures/06_within_state_correlation.png) |
| Pre vs post COVID | ![Pre vs post](outputs/figures/07_pre_vs_post_covid.png) |

## Limitations
- The two source files disagree for May and June 2020, and it is unknown which is more accurate.
- Missing state-months and the exclusion of Chandigarh.
- Averages across states treat every state equally, regardless of population.
- The dataset has an employed headcount, not an employment rate.
- Some zero readings may be placeholders. Puducherry, Jammu & Kashmir and Sikkim changes are low-confidence.
- Descriptive analysis only: it does not explain why unemployment changed.

## Conclusion
Unemployment rose sharply right after the COVID-19 lockdown began and then returned close to its earlier level within a few months, with large differences between states. Splitting the period into phases and testing the effect of the source file made the conclusions more reliable.

## Author
**Abhishek Manoj Bhatgunki**
Final-year B.Tech, Artificial Intelligence and Data Science
OASIS INFOBYTE Data Science Intern (SIP)
 GitHub: https://github.com/abhishekbhatgunki1211