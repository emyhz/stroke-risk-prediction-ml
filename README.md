# Stroke Risk Prediction (Machine Learning)

## Overview
This project predicts the risk of stroke using machine learning models trained on real-world public health survey data from the CDC. The goal is to explore data preprocessing, class imbalance handling, and model evaluation using multiple classifiers.

All experiments, preprocessing steps, and evaluations are documented in:

stroke_risk_prediction.ipynb

## Dataset
This project uses the 2021 BRFSS (Behavioral Risk Factor Surveillance System) dataset from the Centers for Disease Control and Prevention (CDC).

Due to its size, the dataset is not included in this repository.

Download the dataset from:
https://www.cdc.gov/brfss/annual_data/annual_2021.html

Specifically, download:
2021 BRFSS Data (SAS Transport Format) [ZIP – 64.3 MB]

After downloading and extracting, you will get the file:
LLCP2021.XPT

Place it in the following location:
data/LLCP2021.XPT

## How to Run
1. Install Python 3.10+ and the required libraries:
   - pandas
   - numpy
   - scikit-learn
   - matplotlib
   - seaborn

2. Download and place the dataset as described above.

3. Open the notebook:
stroke_risk_prediction.ipynb

4. Run all cells from top to bottom.

## Notes
- The dataset is large and may take some time to load.
- The project includes preprocessing, feature engineering, handling class imbalance, and multiple machine learning models.

## Data Source
Centers for Disease Control and Prevention (CDC)  
Behavioral Risk Factor Surveillance System (BRFSS) 2021
