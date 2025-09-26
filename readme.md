# Heart Disease Prediction Project

This project implements a **Comprehensive Machine Learning Pipeline** on the UCI Heart Disease (Cleveland) dataset.

## Project Structure
Heart_Disease_Project/
│── data/
│ ├── processed.cleveland.data
│── notebooks/
│ ├── 01_data_preprocessing.ipynb
│ ├── 02_pca_analysis.ipynb
│ ├── 03_feature_selection.ipynb
│ ├── 04_supervised_learning.ipynb
│ ├── 05_unsupervised_learning.ipynb
│ ├── 06_hyperparameter_tuning.ipynb
│ ├── 07_export_final_model.ipynb
│── models/
│ ├── final_model.pkl
│── results/
│ ├── evaluation_metrics.txt
│── README.md
│── requirements.txt
│── .gitignore

## Steps Implemented
1. Data Preprocessing & Cleaning  
2. PCA Dimensionality Reduction  
3. Feature Selection (Random Forest Importance, RFE, Chi-Square)  
4. Supervised Learning (Logistic Regression, Decision Tree, Random Forest, SVM)  
5. Unsupervised Learning (KMeans, Hierarchical Clustering)  
6. Hyperparameter Tuning (GridSearchCV, RandomizedSearchCV)  
7. Export Final Model (Random Forest)  

## Dataset
- Source: [UCI Heart Disease Dataset](https://archive.ics.uci.edu/ml/datasets/heart+disease)  
- Used: `processed.cleveland.data`  

## Final Deliverables
- Cleaned dataset with selected features  
- PCA & Feature Selection results  
- Trained classification models with performance metrics  
- Clustering results (KMeans & Hierarchical)  
- Hyperparameter tuned best model  
- Final model saved as `models/final_model.pkl`  
- Evaluation metrics in `results/evaluation_metrics.txt`  

## How to Run
1. Place the dataset file in `data/` (already included: processed.cleveland.data).  
2. Run the notebooks in order (01 → 07).  
3. The final model is saved automatically in `models/final_model.pkl`.  
4. Check results in `results/evaluation_metrics.txt`.  

---
