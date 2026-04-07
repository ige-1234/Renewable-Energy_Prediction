# Prediction of Renewable Energy Generation

A machine learning web application that forecasts wind turbine energy output over a user-specified date range. The model ingests time-based features extracted from a datetime index and returns a visual prediction of active power generation at 10-minute intervals.

---

## Overview

This project uses an **XGBoost Regressor** trained on SCADA data from a wind turbine to predict future active power generation. A lightweight **Flask** web interface allows users to input a date range and instantly view a plotted forecast.

The dataset covers readings from **December 2017 to April 2020**, recorded every 10 minutes. The model relies purely on temporal features (hour, day, month, etc.) to capture cyclical patterns in energy output.

---

## Project Structure

```
Project Code/ML_Model/
│
├── app/
│   ├── app.py              # Flask application — routes and prediction logic
│   ├── model.py            # Model loading and feature engineering
│   ├── model2.pkl          # Trained XGBoost model (pickle format)
│   ├── model2.json         # Trained XGBoost model (JSON format)
│   ├── static/
│   │   ├── output.png      # Generated prediction chart
│   │   └── style.css       # Dark-themed UI stylesheet
│   └── templates/
│       └── index.html      # Web UI — date input form and chart display
│
├── XGB_energy.ipynb        # Model training and experimentation notebook
├── Turbine_Data.csv        # Raw SCADA dataset (~118,000 rows, 22 columns)
├── model1.json             # Alternative model checkpoint
└── model2.json             # Final model (JSON backup)
```

---

## Dataset

**File:** `Turbine_Data.csv`  
**Records:** ~118,000 rows at 10-minute intervals  
**Date range:** December 2017 – April 2020

| Column | Description |
|--------|-------------|
| `ActivePower` | Target variable — power output (kW) |
| `WindSpeed` | Wind speed at hub height |
| `WindDirection` | Wind direction (degrees) |
| `RotorRPM` | Rotor revolutions per minute |
| `GeneratorRPM` | Generator revolutions per minute |
| `ReactivePower` | Reactive power output |
| `TurbineStatus` | Operational status code |
| `Blade1/2/3PitchAngle` | Pitch angle of each blade |
| `AmbientTemperatue` | Ambient temperature |
| `GearboxOilTemperature` | Gearbox oil temperature |
| *(+ 11 more sensor columns)* | Various temperature and positional readings |

---

## Model

**Algorithm:** XGBoost Regressor (`xgboost.XGBRegressor`)  
**Serialization:** Pickle (`.pkl`) and JSON (`.json`)

### Features Used for Prediction

All features are engineered from the datetime index — no raw sensor data is required at inference time:

| Feature | Description |
|---------|-------------|
| `hour` | Hour of day (0–23) |
| `minute` | Minute of hour (0–59) |
| `day` | Day of month |
| `month` | Month of year |
| `year` | Calendar year |
| `dayofweek` | Day of week (0 = Monday) |
| `dayofyear` | Day of year (1–366) |

This design makes the model capable of forecasting into the future without requiring live sensor feeds.

---

## Web Application

Built with **Flask**. The app accepts a date range, generates a 10-minute frequency datetime index across that range, engineers temporal features, runs inference, and renders the predicted power output as a line chart.

### Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/` | `GET` | Renders the input form |
| `/` | `POST` | Accepts `from_date` and `to_date`, runs prediction, displays chart |

### UI

- Dark-themed interface (black background, white text)
- Font: *Playfair Display* (Google Fonts)
- Prediction output rendered as a `matplotlib` line plot (`output.png`)

---

## Setup & Usage

### Prerequisites

```bash
pip install flask numpy pandas xgboost scikit-learn matplotlib seaborn
```

### Configuration

Before running, update the `base` path in `app/model.py` to match your local directory:

```python
# app/model.py
base = '/your/local/path/to/ML_Model/app'
```

### Run the App

```bash
cd "Project Code/ML_Model/app"
python app.py
```

Then open your browser and go to `http://127.0.0.1:5000`.

### Making a Prediction

1. Enter a **From date** in `yyyy-mm-dd` format.
2. Enter a **To date** in `yyyy-mm-dd` format.
3. Click **Predict**.
4. The app generates and displays a line chart of predicted active power over the specified period.

> **Note:** The dataset's last recorded date is **01/04/2020**. Predictions further into the future will have decreasing accuracy as the model extrapolates beyond its training distribution.

---

## Notebook

`XGB_energy.ipynb` contains the full model development workflow:
- Exploratory data analysis on turbine SCADA data
- Temporal feature engineering
- XGBoost model training and evaluation
- Model export (`.pkl` and `.json`)

---

## Limitations

- Predictions are based solely on time-based features. The model captures temporal patterns (seasonality, time of day) but does not account for real-time weather or turbine condition inputs.
- Forecast accuracy degrades for date ranges far beyond the training period (post April 2020).
- The `base` path in `model.py` is hardcoded and must be updated for each deployment environment.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| ML Model | XGBoost |
| Data Processing | Pandas, NumPy |
| Web Framework | Flask |
| Visualization | Matplotlib, Seaborn |
| Frontend | HTML, CSS (Playfair Display) |
| Model Serialization | Pickle, JSON |
