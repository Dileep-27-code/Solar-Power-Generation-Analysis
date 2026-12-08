# Solar Power Generation Analysis & Anomaly Detection

## 📌 Overview
This project analyzes solar power generation and weather data from two solar plants, each containing 22 inverters. It focuses on exploratory data analysis, inverter performance comparison, power forecasting, and anomaly detection using Machine Learning.

Random Forest and XGBoost are used for forecasting, while residual-based analysis identifies potential power generation anomalies.

## 📂 Repository Structure

```text
Solar-Power-Analysis/
│
├── dataset/
│   ├── Plant_1_Generation_Data.csv
│   ├── Plant_1_Weather_Sensor_Data.csv
│   ├── Plant_2_Generation_Data.csv
│   └── Plant_2_Weather_Sensor_Data.csv
│
├── main.py
├── solar.ipynb
├── Solar Power Generation Analysis – Project Report.pdf
├── README.md
└── LICENSE
```

## 📊 Dataset
- **Source:** Solar Power Generation Data (Kaggle)
- **Period:** 15 May – 17 June 2020
- **Sampling Interval:** 15 minutes
- **Plant 1 Records:** 68,778
- **Plant 2 Records:** 67,698
- **Missing Values:** 0

## 🔍 Key Findings
- Irradiation has the strongest correlation with AC power (0.94).
- DC-to-AC conversion efficiency: 97.80% for both plants.
- Daytime zero-power events: 0 in Plant 1 and 9 in Plant 2.
- Higher module heating observed in Plant 1 (20.70°C vs. 18.21°C).

## 🏆 Forecasting Results

**Plant 1**

| Model | MAE (kW) | R² Score |
|---|---:|---:|
| Random Forest (4 Features) | 244.97 | 0.9957 |
| Random Forest (8 Features) | 240.74 | 0.9962 |
| XGBoost (Default) | 210.45 | 0.9970 |
| **XGBoost (Tuned)** | **205.82** | **0.9971** |

**Plant 2**

| Model | MAE (kW) | R² Score |
|---|---:|---:|
| XGBoost (Plant 1 Parameters) | **503.22** | **0.9240** |
| XGBoost (Tuned) | 510.40 | 0.9214 |

## ⚠️ Anomaly Detection

Residual-based anomaly detection using:

`Actual Power - Predicted Power < -2,000 kW`

| Metric | Plant 1 | Plant 2 |
|---|---:|---:|
| Flagged Intervals | 13 | 51 |
| Largest Power Drop | 6,055 kW | 16,560 kW |

## 🛠️ Technologies Used
Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn, Jupyter Notebook.

## 🚀 How to Run

```bash
git clone https://github.com/your-username/Solar-Power-Analysis.git

cd Solar-Power-Analysis

pip install numpy pandas scikit-learn xgboost matplotlib seaborn

jupyter notebook solar.ipynb
```

Ensure the dataset CSV files are placed inside the `dataset/` folder and file paths are configured correctly.

## 📄 Project Report
[View Complete Project Report](./Solar%20Power%20Generation%20Analysis%20%E2%80%93%20Project%20Report.pdf)

## 👨‍💻 Author
**Dileep Kumar P.**

Indian Institute of Information Technology (IIIT), Sri City

**Project:** Solar Power Generation Analysis & Anomaly Detection

---

⭐ If you find this project useful, consider giving the repository a star!
