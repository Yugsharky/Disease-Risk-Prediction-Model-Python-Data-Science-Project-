# Disease-Risk-Prediction-Model-Python-Data-Science-Project-

This project builds a predictive machine learning model that estimates the risk of disease using patient clinical features.
It uses the Breast Cancer Wisconsin Diagnostic Dataset, a widely used real-world medical dataset containing measurements of tumour cell nuclei.

The project demonstrates the full workflow of a health data science pipeline:

Data loading & preprocessing

Feature scaling

Model training (Logistic Regression & Random Forest)

Model evaluation (Accuracy, AUC, Precision/Recall, F1-score)

Feature importance analysis

Saving trained models


Breast Cancer Wisconsin Dataset (Scikit-learn)
569 patient samples
30 clinical features (texture, radius, smoothness, etc.)
Binary target:
0 = malignant
1 = benign

Model typical results:
| Model               | Accuracy | ROC-AUC |
| ------------------- | -------- | ------- |
| Logistic Regression | ~0.95    | ~0.98   |
| Random Forest       | ~0.96    | ~0.99   |


Source: Built into scikit-learn.
