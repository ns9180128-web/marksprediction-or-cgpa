# GradPath — Student CGPA & College Predictor

An interactive machine-learning web application that predicts a student's expected **College CGPA** (10.0 & 4.0 scales), **Admission Tier probabilities**, and **matched college recommendations** from board/subject marks, entrance exam percentiles, and study habits.

## Features
- **Interactive Marks Entry**: Enter Class 10 % and Class 12 subject marks (Mathematics, Science/Physics, Chemistry/Elective, English, Computer Science/Core), entrance percentile, weekly study hours, attendance %, and extracurricular score.
- **Live What-If Simulator**: Adjust sliders to see predicted CGPA, confidence band, tier probabilities, and matched colleges update in real time.
- **College Matching**: Categorizes representative colleges in your chosen stream into **Safe**, **Target**, and **Reach** with match probabilities.
- **Batch CSV Mode**: Download a sample CSV template and upload up to 250 student records for bulk predictions.
- **Model Benchmarking**: Compares Ridge Regression, Random Forest Regressor, and Gradient Boosting Regressor on held-out test records alongside feature importances.

## Project Structure
- `data/generate_dataset.py` — Generates synthetic student benchmark data (`data/student_records.csv`).
- `ml/features.py` — Shared feature engineering and college catalog matching.
- `ml/train_model.py` — Trains CGPA regression and College Tier classification pipelines and saves artifacts under `artifacts/`.
- `ml/inference.py` — Loads trained models and handles single/batch prediction and input validation.
- `app.py` — Flask server and REST endpoints (`/`, `/api/predict`, `/api/predict-batch`, `/api/sample-csv`, `/api/health`).
- `templates/index.html`, `static/styles.css`, `static/app.js` — Responsive web frontend.
- `tests/test_app.py` — Automated unit and API integration tests.

## Quick Start
1. Train models (optional; `app.py` will auto-train if `artifacts/` are missing):
   ```powershell
   python -m ml.train_model
   ```
2. Run tests:
   ```powershell
   python -m unittest discover -s tests -v
   ```
3. Start the web app:
   ```powershell
   python app.py
   ```
   Then open `http://127.0.0.1:5000` in your browser.
