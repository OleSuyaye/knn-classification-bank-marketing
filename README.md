
# Bank Marketing Campaign Response Prediction Using KNN

## Project Overview
This project develops a K-Nearest Neighbors (KNN) classification model to predict whether a bank customer is likely to subscribe to a term deposit.

The project follows an end-to-end machine learning workflow, from data understanding and preprocessing to model evaluation and business recommendations.

## Business Objective
Help a bank's marketing team identify customers more likely to subscribe to term deposits, enabling more targeted marketing campaigns.

## Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset:** Bank Marketing
- **Observations:** 45,211
- **Target variable:** `y` (yes/no)
- **Problem type:** Binary Classification

Dataset: https://archive.ics.uci.edu/dataset/222/bank+marketing

The dataset contains historical marketing campaign records from a Portuguese banking institution.

## Data Understanding and Initial Findings

### Dataset Overview

The project uses the Bank Marketing dataset from the UCI Machine Learning Repository. It contains 45,211 observations, 16 input features, and one target variable (`y`), indicating whether a customer subscribed to a term deposit.

### Key Findings

- **Class Distribution:** The target variable is imbalanced. Approximately 88.30% of customers did not subscribe, while 11.70% subscribed.
- **Missing Values:** No null values were detected during the initial data-quality assessment.
- **Duplicate Records:** No exact duplicate rows were identified.
- **Unknown Categories:** Four categorical columns contain `"unknown"` values:
  - `job`: 288 (0.64%)
  - `education`: 1,857 (4.11%)
  - `contact`: 13,020 (28.80%)
  - `poutcome`: 36,959 (81.75%)
- **Previous Campaign History:** Of the 36,959 records with an unknown previous campaign outcome, 36,954 (99.99%) had zero previous contacts. This suggests that most unknown outcomes are associated with no recorded earlier contact.

### Implications for Machine Learning

- Class imbalance will be considered during model evaluation. Precision, recall, F1-score, ROC-AUC, and Average Precision will be assessed alongside baseline performance.
- Unknown categories will be preserved during initial exploration. Their appropriate treatment will be determined during preprocessing.
- The model is intended to predict customer subscription likelihood before a new marketing campaign.
- Features such as `duration` and `campaign`, which contain information generated during the campaign being predicted, will be excluded from the pre-contact prediction model.
- Other contact-related features will be reviewed for potential data leakage before model development.

## Methodology
The planned workflow includes:
1. Data understanding and exploratory analysis
2. Data preprocessing and feature engineering
3. Baseline model development
4. KNN classification and hyperparameter tuning
5. Model evaluation and threshold selection
6. Business interpretation and recommendations


## Project Status

- [x] Project initialization and environment setup
- [x] Dataset loading and initial inspection
- [x] Preliminary data-quality assessment
- [x] Investigation of unknown categorical values
- [x] Exploratory Data Analysis (EDA)
- [x] Feature selection and preprocessing
- [ ] KNN model development
- [ ] Hyperparameter tuning and cross-validation
- [ ] Final model evaluation
- [ ] Final documentation and conclusions


## Setup
Create and activate a Python virtual environment, then install dependencies using:

`python -m pip install -r requirements.txt`

Download `bank-full.csv` from the UCI dataset page and place it in `data/raw/`.

The original datasets are excluded from Git.

## Author
Kevin Ng'ang'a
