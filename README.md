# Improved DDoS Detection in SDN Environments

A stacked ensemble (XGBoost, Random Forest, SVM, with a Logistic Regression meta-learner)
for separating attack flows from benign flows on CICDDoS2019.

## Pipeline
1. Remove identifier columns and rows with missing or infinite values
2. Stratified 70/30 train/test split
3. Remove outliers (±3 standard deviations) from the training set only
4. XGBoost gain-based feature selection (threshold 1%) on the training set
5. Z-score scaling and SMOTE, fitted on training data only
6. Stacked ensemble with 10-fold stratified cross-validation

## Dataset
Download CICDDoS2019 from https://www.unb.ca/cic/datasets/ddos-2019.html
(the data is not included in this repository).

## Usage
```bash
pip install -r requirements.txt
python ddos_detection.py DrDoS_LDAP.csv --sample-frac 0.05
```
Metrics, figures and the trained model are written to `results/`.

## Scope
This repository covers the offline machine-learning detector.
The Mininet/POX deployment test is not included.
