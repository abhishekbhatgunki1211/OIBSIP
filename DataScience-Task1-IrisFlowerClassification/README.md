# Iris Flower Classification

## Project Overview
This project classifies iris flowers into three species (*setosa*, *versicolor* and *virginica*) using four measurements of the flower. Three machine learning models are trained, evaluated and compared. This is Task 1 of the Data Science track of the OASIS INFOBYTE Summer Internship Program (OIBSIP).

## Problem Statement
Given the sepal length, sepal width, petal length and petal width of an iris flower, predict its species.

## Objectives
- Explore the dataset and understand which features separate the species.
- Train at least two classification models.
- Evaluate them with accuracy, precision, recall, F1-score and a confusion matrix.
- Compare the models fairly and select the best one.

## Dataset
- **Name:** Iris dataset (introduced by R. A. Fisher, 1936; available from the UCI Machine Learning Repository).
- **Source used:** the copy included with scikit-learn (`sklearn.datasets.load_iris`).
- **Size:** 150 rows, 4 numeric features, 1 target.
- **Features:** sepal length (cm), sepal width (cm), petal length (cm), petal width (cm).
- **Target:** species (setosa, versicolor, virginica), with 50 flowers each.
- The raw data is saved unchanged in `data/raw/iris_raw.csv`. The cleaned copy is in `data/processed/iris_clean.csv`.

## Technologies Used
Python 3.12, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook.

## Project Structure
```
DataScience-Task1-IrisFlowerClassification/
├── data/
│   ├── raw/iris_raw.csv
│   └── processed/iris_clean.csv
├── notebooks/
│   └── 01_iris_classification.ipynb
├── outputs/
│   ├── figures/            (7 charts)
│   ├── model_comparison.csv
│   └── cross_validation_results.csv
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

## How to Run
1. Open `notebooks/01_iris_classification.ipynb` in VS Code or Jupyter.
2. Select the `.venv` Python kernel.
3. Choose **Run All**. Outputs and figures are saved in the `outputs/` folder.

## Methodology
1. Load the data and save an untouched raw copy.
2. Inspect size, types, missing values, duplicates and class balance.
3. Exploratory data analysis: pairplot, scatter plots, box plots, correlation heatmap.
4. Stratified 80/20 train/test split (`random_state=42`).
5. Train Logistic Regression, K-Nearest Neighbors (k=5) and a Decision Tree (max depth 3). Logistic Regression and KNN use a pipeline with `StandardScaler`, so the scaler is fitted on training data only.
6. Evaluate on the test set, then compare with 5-fold stratified cross-validation.

## Data Cleaning and EDA
- No missing values. All four features are numeric.
- One duplicate row was found and **kept**, because measurements are rounded to 0.1 cm and identical readings from different flowers are plausible.
- A few outliers appear in the box plots. They are within plausible flower measurements, so they were kept.
- Setosa is clearly separated from the other two species. Versicolor and virginica overlap.
- Petal length and petal width are the most useful features. They are strongly correlated with each other (0.96).

## Model Development
| Model | Why it was chosen |
|---|---|
| Logistic Regression | Simple baseline |
| K-Nearest Neighbors | Distance-based, intuitive |
| Decision Tree | Easy to interpret, no scaling needed |

## Evaluation Results

| Model | Test accuracy | Precision (macro) | Recall (macro) | F1 (macro) | CV accuracy (5-fold) | CV std |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.933 | 0.933 | 0.933 | 0.933 | 0.953 | 0.045 |
| K-Nearest Neighbors | 0.933 | 0.944 | 0.933 | 0.933 | **0.973** | 0.025 |
| Decision Tree | **0.967** | 0.970 | 0.967 | 0.967 | 0.960 | 0.025 |

The test set has only 30 flowers, so one extra mistake changes accuracy by 3.3 percentage points. The models were therefore also compared with 5-fold cross-validation on all 150 flowers.

**Selected model: K-Nearest Neighbors**, because it had the highest cross-validation accuracy. The differences between the models are small (about 2 to 3 flowers out of 150), so all three can be considered comparable.

## Important Visualizations
| | |
|---|---|
| Pairplot | ![Pairplot](outputs/figures/01_pairplot.png) |
| Scatter plots | ![Scatter plots](outputs/figures/02_scatter_plots.png) |
| Box plots | ![Box plots](outputs/figures/03_box_plots.png) |
| Correlation heatmap | ![Heatmap](outputs/figures/04_correlation_heatmap.png) |
| Confusion matrices | ![Confusion matrices](outputs/figures/05_confusion_matrices.png) |
| Model comparison | ![Model comparison](outputs/figures/06_model_comparison.png) |
| Feature importance | ![Feature importance](outputs/figures/07_feature_importance.png) |

## Key Findings
- Setosa was classified correctly by every model.
- All mistakes were between versicolor and virginica.
- The Decision Tree relied only on petal length (about 58%) and petal width (about 42%).
- A single train/test split gave a different model ranking than cross-validation, so one small split should not decide which model is best.

## Limitations
- Small dataset and a very small test set, so small differences are not reliable.
- Clean, well-separated classes, so these scores may not carry over to harder problems.
- No hyperparameter tuning was performed (k=5 and max depth 3 were fixed).

## Conclusion
Iris species can be predicted very accurately from petal measurements. K-Nearest Neighbors was selected as the final model, with 97.3% cross-validation accuracy, although all three models performed similarly.

## Author
**Abhishek Manoj Bhatgunki**
Final-year B.Tech, Artificial Intelligence and Data Science
OASIS INFOBYTE Data Science Intern (SIP)