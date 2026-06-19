# Unsupervised Machine Learning for Managing Safety Accidents in Railway Stations

## Project Overview

Railway stations are crowded environments where safety incidents such as slips, falls, overcrowding, unauthorized access, and abnormal activities can occur. Traditional monitoring systems rely heavily on manual surveillance, which can be time-consuming and prone to human error.

This project uses **Unsupervised Machine Learning** techniques to automatically identify unusual patterns and potential safety accidents in railway stations without requiring labeled training data. The system analyzes historical and real-time data to detect anomalies and generate alerts for safety management teams.

---

##  Objectives

- Detect abnormal events and safety incidents in railway stations.
- Reduce dependency on manual monitoring.
- Improve passenger safety through early risk detection.
- Analyze crowd behavior and station activity patterns.
- Generate alerts for unusual situations in real-time.

---

##  Technologies Used

- Python 3.x
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

##  Project Structure
unsupervised-ml-for-managing-safety-accidents-in-railway-stations/
│
├── data/
│ ├── railway_safety_data.csv
│
├── notebooks/
│ ├── data_preprocessing.ipynb
│ ├── anomaly_detection.ipynb
│
├── models/
│ ├── trained_model.pkl
│
├── src/
│ ├── preprocessing.py
│ ├── train.py
│ ├── predict.py
│
├── results/
│ ├── anomaly_reports/
│ ├── visualizations/
│
├── requirements.txt
├── README.md
└── LICENSE

---

## 📊 Dataset Description

The dataset contains railway station operational and safety-related information such as:

- Passenger count
- Crowd density
- Platform occupancy
- Entry and exit records
- CCTV-derived activity metrics
- Incident logs
- Time and location information

### Sample Features

| Feature | Description |
|----------|-------------|
| Passenger_Count | Number of passengers present |
| Crowd_Density | Density of people in a station area |
| Platform_ID | Platform identifier |
| Entry_Rate | Passenger entry rate |
| Exit_Rate | Passenger exit rate |
| Timestamp | Date and time of observation |

---

##  Machine Learning Approach

Since safety accident labels are often unavailable, this project applies **Unsupervised Learning** methods.

### Algorithms Used

#### 1. K-Means Clustering
Groups similar operational patterns and identifies unusual observations.

#### 2. DBSCAN
Detects outliers and abnormal crowd behavior.

#### 3. Isolation Forest
Identifies anomalies by isolating rare events.

#### 4. Principal Component Analysis (PCA)
Reduces dimensionality and visualizes abnormal patterns.

---

## Workflow

```text
Data Collection
       ↓
Data Cleaning
       ↓
Feature Engineering
       ↓
Data Scaling
       ↓
Unsupervised Learning
       ↓
Anomaly Detection
       ↓
Alert Generation
       ↓
Visualization & Reporting

