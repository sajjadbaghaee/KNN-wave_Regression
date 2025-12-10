# 📘 K-Nearest Neighbors (KNN) Regression — Complete Tutorial

This repository contains a **comprehensive, well-annotated Jupyter Notebook** that walks through **K-Nearest Neighbors (KNN) Regression** from intuition to full model selection.  
It is designed for students, researchers, and ML practitioners who want a **clear, visual, and mathematical understanding** of how KNN regression works.

GitHub Repository:  
👉 **https://github.com/sajjadbaghaee/KNN-wave_Regression**
---

## 📌 Overview

The notebook demonstrates KNN regression using the **wave dataset** from `mglearn`, a simple one-dimensional regression dataset that allows precise visualization of model behavior.  
It covers:

- How KNN regression works  
- How predictions are generated using neighbors  
- Effect of choosing different k values  
- Bias–variance trade-off  
- Evaluation using MAE, MSE, and R²  
- Visualization of prediction curves and neighbor relationships  
- Model selection using R² vs k  

---

## 📂 Contents

### ✔️ 1. Dataset Visualization  
A simple synthetic dataset (`make_wave`) is created and plotted to understand the problem structure.

### ✔️ 2. Train–Test Split  
We divide the dataset to evaluate model generalization realistically.

### ✔️ 3. Baseline KNN Regression (k = 3)  
We train a first model and compute:
- **MAE**  
- **MSE**  
- **R²**

### ✔️ 4. Prediction Curve  
We visualize how the KNN model behaves across the full input space.

### ✔️ 5. Neighbor-Based Visualization  
A custom visualization shows:
- Test points  
- Predictions  
- Nearest neighbors  
- Neighbor-to-prediction connection lines  

This provides deep geometric intuition.

### ✔️ 6. Comparing k = 1, 3, 9  
We visualize decisions for three different k values to see the **bias–variance trade-off**.

### ✔️ 7. Model Selection (R² vs k Curve)  
We compute R² for k = 1…20 and highlight the best-performing value.

---

## 🧠 What You Will Learn

You will understand:

- How KNN regression computes predictions  
- Why the number of neighbors controls smoothness  
- What overfitting/underfitting looks like in KNN  
- How to select the optimal k  
- When KNN is useful or not  

---

## 🚀 How to Run

```bash
git clone https://githubgithub.com/sajjadbaghaee/KNN-wave_Regression
pip install numpy matplotlib scikit-learn mglearn
jupyter notebook
```

---

## 🧾 File Structure

```
KNN-wave_Regression/
│
├── knn_regression_notebook.ipynb      # Main tutorial notebook
├── README.md                          # Project documentation
```

---

## ❤️ Acknowledgements

This project uses:

- `scikit-learn`  
- `matplotlib`  
- `mglearn`

---

<p align="center">
  <strong> 🔥📘💻 More Codes and Tutorials are available at:</strong><br>
  <a href="https://github.com/sajjadbaghaee">
    <img src="https://img.shields.io/badge/GitHub-sajjadbaghaee-blue?logo=github">
  </a>
</p>
