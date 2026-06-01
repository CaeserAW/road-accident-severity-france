# Road Accident Severity Prediction in France

This project predicts whether a road accident in France is severe/deadly or light using machine learning. The dataset contains information from four tables: Users, Vehicles, Characteristics, and Locations. The data was cleaned, merged, enriched with engineered features, and used to train classification models including LightGBM and a deep learning neural network.

## Project Objective

The objective of this project is to classify accident-user observations into two classes:

- Class 0: Light accident
- Class 1: Severe or deadly accident

## Project Workflow

1. Data cleaning and preprocessing
2. Exploratory data analysis
3. Feature engineering
4. Data merging
5. Model training and evaluation
6. SHAP model interpretation

## Models Used

Two main models were compared:

- LightGBM
- Deep Learning Neural Network

LightGBM achieved better overall balance, while the deep learning model achieved higher recall for severe/deadly accidents.

## Results

| Model | Accuracy | Precision Class 1 | Recall Class 1 | F1-score Class 1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| LightGBM | 0.78 | 0.62 | 0.77 | 0.69 | 0.85 |
| Deep Learning | 0.74 | 0.55 | 0.81 | 0.66 | 0.83 |

## Key Findings

- Location-based risk and accident hotspot features were highly important.
- Age group was related to accident severity, especially for older users.
- Collision type showed clear differences in severity distribution.
- Lighting condition affected the proportion of severe/deadly accidents.
- Vehicle category was an important predictor of accident severity.

## Model Interpretation

SHAP values were used to interpret the final model. The interpretation showed that municipality risk, hotspot rates, safety equipment, vehicle category, age group, and collision type were among the most influential features.

## Limitations

The model performance is limited by the available features. Some important risk factors were not available in the dataset, such as actual vehicle speed, driver fatigue, distraction, alcohol or drug influence, seat belt usage quality, impact force, and emergency response time.

Because of this, the project focuses not only on accuracy but also on recall for severe/deadly accidents and model interpretability.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- TensorFlow / Keras
- SHAP
- Matplotlib
