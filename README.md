# REPORT ON LOAN DEFAULT PREDICTION MODEL

## Introduction
This project helps predict if someone will pay back a loan or not. It looks at information like their income, age, and credit score, and then tries to guess if they might have trouble paying back. 

Banks and lenders want to know if someone will fail to repay a loan (default) before giving them money. If they can predict this early, they can avoid losing money. This project uses **machine learning** (a type of computer-based prediction) to help solve that problem using past loan data.

---

## Goal
The goal is to build a better model that:
- Can spot people likely to default, not just those who will pay.
- Gives balanced and fair predictions for both defaulters and non-defaulters.
- Is easy to explain and use for real decision-making.

I intend to create a Jupyter Notebook that includes the whole process: data cleaning, training the model, fixing issues, and showing the results clearly.

---

## Methods and Tools

### Tools Used
- **Python & Jupyter Notebooks**: to write and run the code.
- **Pandas**: to read and organize the data.
- **Scikit-learn**: to train and test the model.
- **SMOTE (from imbalanced-learn)**: to fix the issue of too few defaulters in the data.

### Process
- **Loaded and cleaned the data**: removed columns that weren’t useful (like loan ID) and prepared the dataset.  
- **Converted text to numbers**: turned features like education and employment type into numeric format.  
- **Split the data**: used 80% for training and 20% for testing, keeping defaulter ratios consistent.  
- **Trained the first model**: tried Logistic Regression, but it performed poorly in detecting defaulters.  
- **Fixed errors**: increased training steps and scaled features for better learning.  
- **Balanced the data**:  
  - *Class Weight-Balanced*: gave more importance to the minority class (defaulters).  
  - *SMOTE*: generated synthetic examples of defaulters to improve model learning.  

---

## Modeling Techniques Used and Their Results

### 1. Logistic Regression (Baseline)
- **Trained on original data (no balancing)**  
**Results**:  
- Accuracy: **88.6%**  
- Recall (Defaulters): **3%**  
- F1-score (Defaulters): **6%**

---

### 2. Logistic Regression with Class Weight Balanced
- **Gave higher weight to defaulters during training**  
**Results**:  
- Accuracy: **67.5%**  
- Precision (Defaulters): **21.5%**  
- Recall (Defaulters): **67.95%**  
- F1-score (Defaulters): **0.3260**  

**Confusion Matrix**:  
- Correctly predicted defaulters: **4,009**  
- Missed defaulters: **1,891**  

---

### 3. Logistic Regression with SMOTE
- **Used SMOTE to create synthetic defaulter samples**  
**Results**:  
- Accuracy: **66.9%**  
- Precision (Defaulters): **21%**  
- Recall (Defaulters): **66%**  
- F1-score (Defaulters): **0.32**  

**Confusion Matrix**:  
- Correctly predicted defaulters: **3,925**  
- Missed defaulters: **2,006**  

---

## Insights and Results

### 1. Insights from Modeling Techniques
- **Logistic Regression (Baseline)**: poor at identifying loan defaulters; mostly predicted "no default".  
- **Class Weight Balanced**: best model overall; identified most defaulters with the highest F1-score.  
- **SMOTE**: helped balance the dataset but added some noise; slightly weaker than class weight model.  

**Best Model:** Logistic Regression with **Class Weight Balanced**. It found the most defaulters and had the best trade-off between accuracy and usefulness.

---

### 2. Strongest Associations with Loan Default
Key factors linked to default risk:
- Younger borrowers were more likely to default.  
- Lower income increased default chances.  
- Shorter work history (fewer months employed) increased risk.  
- Higher interest rates correlated with more defaults.  
- Larger loan amounts showed slightly higher default risk.  

These patterns can help lenders spot high-risk borrowers and make better loan decisions.  
