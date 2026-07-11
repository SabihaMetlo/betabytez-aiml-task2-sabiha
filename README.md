# BetaBytez AI/ML Internship 2026 — Task 2
## Model Training on Two Datasets with Comparison

**Intern:** Sabiha Metlo  
**Track:** AI/ML Full Stack Engineering  
**Week:** 2

---

## Datasets Used

### Dataset 1: Pima Indians Diabetes (Medical)
- **Source:** UCI ML Repository / Kaggle
- **Rows:** 768 | **Features:** 8
- **Task:** Classify whether a patient has diabetes
- **Challenge:** Hidden missing values disguised as zeros

### Dataset 2: Bank Marketing (Financial)
- **Source:** UCI ML Repository / Kaggle
- **Rows:** 41,188 | **Features:** 20
- **Task:** Predict whether a customer will subscribe to a term deposit
- **Challenge:** Severe class imbalance (89% No vs 11% Yes)

---

## Key Finding
Random Forest generalized better across both datasets with higher Recall on the minority class. Class imbalance was the biggest challenge — especially in Bank Marketing where accuracy was misleading (91%) but Recall was only 43% before applying class_weight='balanced'.

---

## Models Trained
- Logistic Regression
- Random Forest Classifier
- Improved Logistic Regression (class_weight='balanced')

---

## Results Summary

| Dataset | Best Model | Accuracy | Recall (minority) |
|---------|-----------|----------|-------------------|
| Diabetes | Random Forest | 75.9% | 0.69 |
| Bank Marketing | RF + balanced LR | 91.3% | 0.90 (after fix) |

---

## Repository Structure
betabytez-aiml-task2-sabiha/
├── diabetes_analysis.ipynb
├── bankmarketing_analysis.ipynb
├── data/
│   ├── diabetes.csv
│   └── bank-additional-full.csv
└── README.md