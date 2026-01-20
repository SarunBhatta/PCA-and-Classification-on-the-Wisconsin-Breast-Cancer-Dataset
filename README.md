
# Principal Component Analysis (PCA) and Classification on the Wisconsin Breast Cancer Dataset

## Project Overview
This project applies **Principal Component Analysis (PCA)** to the Wisconsin Breast Cancer dataset to reduce dimensionality and analyze the structure of highly correlated medical features. Classification models are trained **exclusively on the PCA-transformed feature space** to evaluate how well reduced-dimensional representations preserve class separability between malignant and benign tumors.

The project emphasizes **data preprocessing, feature transformation, and analytical evaluation**.

---

## Dataset
- **File:** `data.csv`
- **Observations:** 569
- **Target Variable:** `diagnosis`
  - `M` – Malignant  
  - `B` – Benign  

### Data Notes
- `id` is a unique identifier and removed prior to analysis
- `Unnamed: 32` contains only missing values and is dropped
- Remaining variables are numerical tumor measurements such as radius, texture, perimeter, area, and smoothness

---

## Objectives
- Clean and preprocess the dataset
- Examine feature correlations and redundancy
- Apply PCA for dimensionality reduction
- Visualize explained variance and reduced feature space
- Train and evaluate classifiers using PCA-transformed features

---

## Exploratory Data Analysis (EDA)
- Summary statistics and feature distributions
- Correlation analysis revealing strong multicollinearity
- Visual comparison of malignant vs benign cases

---

## Data Preparation
- Removal of non-informative columns
- Encoding of the target variable
- Standardization of numerical features prior to PCA

---

## Principal Component Analysis (PCA)
- PCA applied on standardized features
- Principal components selected based on cumulative explained variance
- Visualization of data in reduced-dimensional space
- Evaluation of information retention after dimensionality reduction

---

## Classification Models
The following models are trained **only on the PCA-transformed dataset**:

- Logistic Regression  
- Support Vector Machine (SVM)  
- Random Forest  

This approach evaluates whether dimensionality-reduced features retain sufficient discriminatory information for classification.

---

## Evaluation Metrics
- Accuracy
- Confusion Matrix

### Interpretation of High Accuracy
The consistently high accuracy across models indicates that PCA preserves the most informative variance in the dataset. The principal components capture dominant patterns that separate malignant and benign cases, allowing strong classification performance even after dimensionality reduction.

---

## Project Structure
```
├── PCA.ipynb        # Data preprocessing, PCA, and classification analysis
├── data.csv         # Dataset
└── README.md        # Project documentation
```

---

## Key Findings
- Tumor measurement features are highly correlated
- PCA effectively reduces dimensionality while preserving class separation
- Reduced feature space maintains strong classification performance
- Multiple models perform well using the same PCA-transformed inputs

---

## Conclusion
This project demonstrates that PCA is an effective dimensionality reduction technique for highly correlated medical datasets. Training classifiers on PCA-transformed features shows that reduced representations can retain meaningful structure and support accurate classification.

---

### Resume-Ready Summary
Applied PCA to the Wisconsin Breast Cancer dataset and evaluated classification performance using Logistic Regression, SVM, and Random Forest on transformed features.
