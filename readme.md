# Breast Cancer Classifier using K-Nearest Neighbors (KNN)

## Overview
This is a beginner-level machine learning project that implements a **K-Nearest Neighbors (KNN) classifier** on the popular **Breast Cancer Wisconsin dataset** from `scikit-learn`. The goal is to predict whether a tumor is **malignant** or **benign** based on 30 numeric features extracted from cell nuclei.

---

## Dataset
- **Source:** `scikit-learn` (`load_breast_cancer`)  
- **Number of samples:** 569  
- **Number of features:** 30  
- **Classes:** 
  - `0 = malignant`  
  - `1 = benign`

---

## Methods
1. **Data Loading** – Load dataset with `sklearn.datasets.load_breast_cancer`.  
2. **Train/Test Split** – Split data into training and validation sets (`80/20`).  
3. **Feature Scaling** – Standardize features using `StandardScaler` for KNN.  
4. **KNN Classifier** – Test K values from 1 to 100 and record validation accuracy.  
5. **Visualization** – Plot validation accuracy vs K to find the best K.

---

## Usage

### Install dependencies
```bash
pip install scikit-learn pandas matplotlib


