# Home Credit Default Risk

## Objective
Predict customer default risk using machine learning techniques on the Home Credit dataset.
Built using Python, pandas, scikit-learn, and gradient boosting techniques.

## Project Structure

```text
home_credit_default_risk/
├── notebooks/
├── data/
│   ├── raw/
│   └── processed/
├── src/
├── README.md
├── requirements.txt
└── .gitignore
```

## Workflow
- Data cleaning
- Exploratory Data Analysis
- Feature engineering
- Model training
- Evaluation

## Models Used
- HistGradientBoostingClassifier
- Logistic Regression
- Random Forest

## Results
The Tuned and Recalibrated Random Forest classifier achieved the best validation performance among the tested models.
Accuracy: 0.8277319805537942
Precision: 0.21508097165991902
Recall: 0.42799597180261834
F1-score: 0.2862916807005726
ROC-AUC: 0.7400305730619839

## Dataset
The original dataset is not included because of file size limitations.

Place datasets inside:

```text
data/raw/
data/processed/
```

## Installation

```bash
pip install -r requirements.txt
```