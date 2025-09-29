# README.md

# Diabetes Prediction Web App

This project is a web application for predicting the likelihood of diabetes using machine learning. Users can enter their medical information, and the app will predict whether they are likely to have diabetes.

## Features

- User-friendly web interface for inputting medical data
- Machine learning model (Logistic Regression or similar) for prediction
- Scaled input features for accurate results
- Informative home page with diabetes information and prevention tips

## Project Structure

```
app.py
diabetes_model.pkl
scaler.pkl
diabetes.csv
templates/
    home.html
    index.html
static/
    klipartz.com (3).png
    klipartz.com (4).png
```

## How It Works

- The backend is built with Flask ([`app.py`](app.py)).
- The model and scaler are loaded from pickle files (`diabetes_model.pkl`, `scaler.pkl`).
- User inputs are collected via a web form ([`templates/index.html`](templates/index.html)), sent to the `/predict` endpoint, scaled, and passed to the model for prediction.
- The home page ([`templates/home.html`](templates/home.html)) provides educational content about diabetes.

## Setup Instructions

1. **Clone the repository** and navigate to the project directory.

2. **Install dependencies**:
    ```sh
    pip install flask flask-cors numpy scikit-learn
    ```

3. **Ensure the following files are present**:
    - `diabetes_model.pkl` (trained model)
    - `scaler.pkl` (fitted scaler)
    - `diabetes.csv` (dataset, optional for retraining)

4. **Run the application**:
    ```sh
    python app.py
    ```

5. **Open your browser** and go to [http://127.0.0.1:5000/](http://127.0.0.1:5000/).

## Usage

- Go to the home page for information about diabetes.
- Click "Go to Prediction Page" to enter your medical data and get a prediction.

## Input Fields

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

## Model Training (Optional)

If you want to retrain the model, use the code and workflow in the Jupyter notebook (`Diabetes_Prediction-checkpoint.ipynb`) and save the new model and scaler as pickle files.

## License

This project is for# Diabetes_Prediction
# Diabetes-Prediction-Using-ML
