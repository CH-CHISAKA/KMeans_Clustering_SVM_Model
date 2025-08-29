# Mall Customer Segmentation & SVM Classification


## Project Overview

This project segments mall customers using **K-Means Clustering** and trains a **Support Vector Machine (SVM)** to classify them. Useful for customer targeting and marketing.

---

### Dataset Description

| Feature                  | Description |
|--------------------------|-------------|
| `CustomerID`             | Unique ID   |
| `Gender`                 | Male/Female |
| `Age`                    | Years       |
| `Annual Income (k$)`     | In 1000s    |
| `Spending Score (1-100)` | Spending behavior rating |

---



### Key Steps

1. Load and explore dataset.
2. Apply K-Means and assign cluster labels.
3. Train SVM classifier to predict clusters.
4. Predict cluster for new customer input.
5. Save trained model (`joblib`) and download.

---