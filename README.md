# ⚖️ Class Imbalance Strategies in Medical Data
## A Comparative Analysis of Techniques for Minority Class Detection

## 📌 Overview

Class imbalance is one of the most common and challenging problems in 
real-world machine learning — especially in healthcare, where positive 
cases (e.g. disease) are often rare but critically important.

This project presents a **comparative analysis of five strategies** to 
handle class imbalance, evaluating their impact on model performance 
using appropriate metrics for imbalanced data.

Rather than applying a single technique, this work focuses on understanding:
- How different imbalance strategies affect performance
- The trade-offs between precision and recall
- Which approaches are more suitable depending on the real-world cost of errors

---

## 🎯 Objective

To evaluate and compare different techniques for handling class imbalance 
in a clinical prediction task, using metrics that reflect minority class 
performance.

---

## ⚠️ Why Class Imbalance Matters

In medical datasets:
- Positive cases (disease) are often rare
- Standard metrics like accuracy can be **misleading**
- Missing a positive case (false negative) can have **serious consequences**

👉 This project focuses on **detecting the minority class effectively**, 
rather than maximizing overall accuracy.

---

## 📊 Dataset

- **Source:** NHANES (National Health and Nutrition Examination Survey)
- **Type:** Real-world clinical dataset
- **Task:** Binary classification (diabetes prediction)
- **Class distribution:** 89.5% No diabetes, 10.5% Yes diabetes

⚠️ The dataset is highly imbalanced, making it ideal for studying 
imbalance handling strategies.

---

## 🧪 Strategies Compared

| # | Strategy | Description |
|---|---|---|
| 1 | **No Balancing** | Baseline — no imbalance handling |
| 2 | **Class Weights** | Minority class penalized 9x more heavily |
| 3 | **SMOTE** | Synthetic minority oversampling within CV folds |
| 4 | **Undersampling** | Majority class randomly reduced |
| 5 | **SMOTE + Weights** | Hybrid approach |

---

## 🏗️ Experimental Design

- Stratified 80/20 train/test split
- 5-fold cross-validation for robust evaluation
- All preprocessing performed inside CV pipeline
- Consistent model architecture (Random Forest) across methods

👉 Ensures a **fair comparison** between strategies.

---

## 📈 Evaluation Metrics

| Metric | Why it matters |
|---|---|
| **PR-AUC** 🔥 | Most informative for imbalanced data |
| **Sensitivity (Recall)** | Critical for clinical screening |
| **F1 Score** | Balances precision and recall |
| **ROC-AUC** | Overall discriminative ability |

---

## 📊 Results Summary

| Strategy | ROC-AUC | PR-AUC | Sensitivity | Specificity | F1 |
|---|---|---|---|---|---|
| No Balancing | 0.794 | 0.345 | 14.7% | 98.8% | 0.235 |
| Class Weights | 0.778 | 0.313 | 12.6% | 98.1% | 0.197 |
| SMOTE | 0.791 | 0.301 | 44.2% | 89.1% | 0.373 |
| Undersampling | 0.797 | 0.325 | 81.1% | 67.2% | 0.352 |
| SMOTE + Weights | 0.765 | 0.245 | 46.3% | 86.5% | 0.355 |

---

## 🧠 Key Insights

- **Without balancing:** high accuracy but misses 85% of diabetic cases ❌
- **SMOTE:** best F1 balance — recommended for diagnostic support ✓
- **Undersampling:** highest sensitivity — recommended for screening ✓
- **Class weights:** surprisingly underperformed vs resampling strategies
- **No single method is universally best** — depends on clinical objective

---

## ⚖️ Clinical Recommendations

| Clinical Context | Recommended Strategy | Reason |
|---|---|---|
| Population screening | Undersampling | Sensitivity = 81.1% |
| Diagnostic support | SMOTE | Best F1 = 0.373 |
| Minimize false alarms | No Balancing | Specificity = 98.8% |

---

## ⚠️ Limitations

- Results specific to this dataset — may not generalize
- Only Random Forest tested
- SMOTE variants (ADASYN, Borderline-SMOTE) not explored
- No external validation dataset

---

## 🚀 Future Work

- Compare SMOTE variants (ADASYN, Borderline-SMOTE, SVM-SMOTE)
- Test strategies with XGBoost and Logistic Regression
- Apply cost-sensitive learning with explicit misclassification costs
- Validate on independent clinical datasets

---

## 🛠️ Tech Stack

- R 4.5.3
- `tidyverse`, `caret`, `randomForest`
- `themis` (SMOTE), `pROC`, `precrec`, `MLmetrics`

## 📁 Files

- `class_imbalance_analysis.Rmd` — R Markdown source code
- `class_imbalance_analysis.html` — Full rendered report

---

## 💼 Why This Project Matters

✔ Work with real-world imbalanced datasets
✔ Apply and compare multiple modeling strategies
✔ Choose appropriate evaluation metrics
✔ Understand trade-offs in model performance
✔ Translate results into practical clinical insights

---

## 👩‍💻 Author

**Noelia Caba Martin**
Junior Data Analyst / Biostatistician
Interested in health data, bioinformatics and applied machine learning

⭐ Feel free to star the repo or connect!
