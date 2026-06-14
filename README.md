# CardioSense AI

CardioSense AI is a Streamlit-based heart disease risk prediction application. It uses a trained KNN model and preprocessing pipeline to estimate whether a patient is at low or high risk of heart disease based on medical input values.

## Features
- Interactive web interface built with Streamlit
- Predicts heart disease risk from patient health indicators
- Uses trained model files saved in the project folder
- Displays simple results: low risk or high risk

## Project Files
- app.py - Main Streamlit application
- KNN_heart.pkl - Trained machine learning model
- scaler.pkl - Feature scaling model
- columns.pkl - Expected input columns for prediction
- ML Work/heart.csv - Dataset used for model development
- ML Work/heart.ipynb - Jupyter notebook for analysis and model work

## Requirements
Install the following Python packages:

```bash
pip install streamlit pandas joblib scikit-learn
```

## How to Run
1. Open the project folder in your terminal.
2. Run the app with:python -m streamlit run app.py
3. Open the local URL shown in the terminal in your browser.

## Usage
Enter the patient details in the form, then click Predict to see the risk result.

## Developer
Developed by Prem Chougule
