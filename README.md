# Telco Customer Churn Prediction

## Overview
This project uses machine learning to predict customer churn in the telecommunications industry using the Telco Customer Churn dataset.

Three classification algorithms are implemented and compared:
- K-Nearest Neighbours (KNN)
- Logistic Regression
- Random Forest

The project explores customer behaviour, data preprocessing, model development, hyperparameter tuning and model evaluation.

## Dataset
The project uses the [Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

- 7,043 customer records
- 21 columns
- Target variable: `Churn`

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
cm2604-telco-churn/
├── data/
│   └── raw/
│       └── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── docs/
│   └── ai_ethics.md
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   └── 02_model_development.ipynb
└── README.md
```

## Methodology

1. Dataset loading and inspection.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Stratified 80:20 train-test split.
5. Baseline model development.
6. Hyperparameter tuning using GridSearchCV and Stratified 5-Fold Cross-Validation.
7. Model evaluation and comparison.

## Model Evaluation

The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrices

The tuned Random Forest achieved the highest F1-score of **0.6230**, while tuned Logistic Regression achieved the highest churn recall of **0.7834**.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Nethusara/cm2604-telco-churn.git
```

2. Navigate into the project:

```bash
cd cm2604-telco-churn
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Run the notebooks in order:
   - `01_data_understanding.ipynb`
   - `02_model_development.ipynb`

## AI Ethics

The project considers data privacy, data quality, fairness, bias, transparency and accountability. Further details are available in `docs/ai_ethics.md`.

## Academic Context

**Module:** CM2604 – Machine Learning  
**Assessment:** Individual Coursework
