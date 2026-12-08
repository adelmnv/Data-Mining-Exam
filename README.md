# Predicting Heart Disease from Personal Health Indicators

## Team

- Malgonussova Adel
- Rinatkyzy Kamilla
- Manarbekov Kuanysh

## Problem

Heart disease is one of the leading causes of death, and many people do not know they are at risk. We use answers from a telephone health survey (age, BMI, smoking, sleep, other diseases, self-rated general health) to predict whether a person has heart disease (HeartDisease: Yes / No).

Objectives:

1. Find which personal factors relate to heart disease
2. Build a classification model that predicts heart disease
3. Compare several models and choose the best one with honest metrics

## Dataset

Personal Key Indicators of Heart Disease (CDC BRFSS 2020 survey, cleaned version) https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease

- File: heart_2020_cleaned.csv (folder 2020 in the Kaggle dataset)
- 319 795 rows, 18 columns: 17 features and the target HeartDisease
- Only 8.6% of people have heart disease (imbalanced classes)

## Setup

Requirements: Python 3.11 or newer, Jupyter Notebook, JupyterLab, VS Code or Google Colab.

```
pip install -r requirements.txt
```

## File structure

```
heart-disease-project/
├── README.md
├── requirements.txt              # Python libraries
├── heart_disease_project.ipynb   # all code
└── heart_2020_cleaned.csv        # dataset (download from Kaggle)
```

## Run order

1. Install the libraries: pip install -r requirements.txt
2. Download heart_2020_cleaned.csv from Kaggle and put it in the same folder as heart_disease_project.ipynb. The notebook reads it with pd.read_csv("heart_2020_cleaned.csv"). In Google Colab, upload the CSV to the session files panel
3. Open heart_disease_project.ipynb
4. Run all cells from top to bottom. The notebook sections go in this order:
   1. Imports and data loading
   2. Dataset description
   3. Data preprocessing
   4. Exploratory data analysis and statistical tests
   5. Feature engineering, train / validation / test split, feature selection, scaling, PCA
   6. Modeling with GridSearchCV
   7. Model comparison on the validation set and choice of the final model
   8. Final evaluation on the test set
   9. Interpretation: feature importance, correct and incorrect predictions

A full run takes several minutes, most of it is GridSearchCV. All random steps use random_state=42, so the results are reproducible. The final model (HistGradientBoostingClassifier) reaches ROC-AUC 0.835, PR-AUC 0.345 and recall 0.79 on the test set.
