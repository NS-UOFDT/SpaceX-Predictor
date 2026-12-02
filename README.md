# 🚀 SpaceX Predictor

A Machine Learning project that predicts the landing success of SpaceX Falcon 9 first-stage boosters using historical launch data.

The project includes data preprocessing, feature engineering, model training, evaluation, and deployment-ready artifacts such as trained models and preprocessing pipelines.

## 📌 Project Overview

SpaceX's reusable Falcon 9 boosters significantly reduce launch costs. Predicting whether a booster will successfully land can be valuable for mission analysis, operational planning, and educational machine learning applications.

This project builds classification models to predict landing outcomes using launch-related features.

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Jupyter Notebook

## 📂 Repository Structure

```text
SpaceX-Predictor/
│
├── spacex_predictor.ipynb      # Complete ML workflow
├── spacex_rf_model.joblib      # Trained Random Forest model
├── spacex_svm_model.joblib     # Trained Support Vector Machine model
├── spacex_scaler.joblib        # Saved feature scaler
├── model_columns.joblib        # Feature column metadata
└── README.md
```

## ⚙️ Machine Learning Pipeline

The notebook follows a typical end-to-end ML workflow:

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Model Serialization using Joblib

## 🤖 Models Used

### Support Vector Machine (SVM)
A robust classifier effective for high-dimensional feature spaces.

### Random Forest Classifier
An ensemble learning algorithm that improves prediction performance and reduces overfitting.

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/NS-UOFDT/SpaceX-Predictor.git
cd SpaceX-Predictor
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib jupyter
```

## ▶️ Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
spacex_predictor.ipynb
```

Run all notebook cells to reproduce the data analysis, training process, and model evaluation.

## 📊 Model Artifacts

The repository includes pre-trained models:

| File | Purpose |
|--------|----------|
| spacex_rf_model.joblib | Random Forest model |
| spacex_svm_model.joblib | SVM model |
| spacex_scaler.joblib | Feature scaling transformer |
| model_columns.joblib | Model feature schema |

These files can be loaded directly for inference without retraining.

Example:

```python
import joblib

model = joblib.load("spacex_rf_model.joblib")
scaler = joblib.load("spacex_scaler.joblib")

prediction = model.predict(sample_data)
print(prediction)
```

## 📈 Potential Improvements

- Hyperparameter tuning
- Cross-validation
- XGBoost implementation
- Model explainability with SHAP
- Flask/FastAPI deployment
- Streamlit dashboard

## 🎯 Future Work

- Real-time launch prediction dashboard
- API deployment
- Automated data refresh pipeline
- Enhanced feature engineering using launch telemetry

## 📜 License

This project is intended for educational and research purposes.

## 👨‍💻 Author

Developed by **NS-UOFDT**

GitHub: https://github.com/NS-UOFDT
