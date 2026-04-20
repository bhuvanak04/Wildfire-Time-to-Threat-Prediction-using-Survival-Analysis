# Wildfire Time-to-Threat Prediction | WiDS Datathon 2026

This repository contains a machine learning pipeline developed for the **WiDS Global Datathon 2026**. The project focuses on predicting the "Time-to-Threat" for evacuation zones using survival analysis techniques transformed into multi-horizon classification.

## 🎯 Project Overview
Predicting when a wildfire will reach a specific evacuation zone is a critical challenge for emergency management. This solution provides probabilistic estimates for four time horizons: **12h, 24h, 48h, and 72h**.

* **Public Leaderboard Score:** 0.93803
* **Validation AUC:** 0.958

## 🛠️ Technical Stack
* **Language:** Python
* **Libraries:** Scikit-Learn, Pandas, NumPy
* **Models:** Gradient Boosting Classifier, Logistic Regression
* **Validation:** Stratified K-Fold Cross-Validation

## 🚀 Key Contributions

### 1. Multi-Horizon Prediction Pipeline
Developed a modular pipeline that treats survival analysis as a series of binary classification tasks. This allows for independent optimization of each time horizon while maintaining a unified data flow.

### 2. Censor-Aware Data Engineering
Implemented a custom preprocessing script to handle **right-censored data**. This ensures that wildfire incidents that had not yet reached a threshold within the observation window were correctly penalized or weighted during training.

### 3. Probability Calibration & Constraints
To ensure logical consistency (e.g., the probability of a threat at 48h must be ≥ the probability at 24h), I implemented:
* **Monotonicity Constraints:** Post-processing logic using NumPy to enforce logical probability growth.
* **Clipping:** Prevented extreme probability estimates to improve model generalization.

### 4. Experiment Tracking
In alignment with professional AI research workflows, I systematically tracked:
* **Metric Monitoring:** Evaluated performance using Area Under the ROC Curve (AUC) and Brier scores.
* **Feature Importance:** Analyzed early-incident signals to identify the most predictive variables for rapid fire spread.

## 🛠️ How to Run
1. Clone the repo: `git clone https://github.com/bhuvanak04/Wildfire-Time-to-Threat-Prediction-using-Survival-Analysis.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/WiDS_Wildfire_Prediction.ipynb` in Jupyter or VS Code.

