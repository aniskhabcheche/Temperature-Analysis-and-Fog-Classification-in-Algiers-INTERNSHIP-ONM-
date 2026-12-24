# Temperature Analysis and Fog Classification in Algiers

## Overview

This project was carried out during a 15-day internship at Algeria's National Meteorology Office (ONM), Dar El Beïda. It covers time series analysis of air temperature and a LightGBM model that separates fog from mist using weather observations.

## Theoretical Study

- Time series decomposition, stationarity and autocorrelation.
- Linear regression trends and residual analysis.
- ARIMA forecasting.
- Gradient boosting with LightGBM.

## Practical Implementation

- **Temperature:** extraction from ECMWF GRIB data, exploratory analysis, regression and ARIMA modeling.
- **Fog:** extraction of weather variables from METAR reports of Algiers airport (DAAG), and classification of fog versus mist.

## Technologies Used

- Python, Jupyter Notebook and MATLAB
- Pandas, NumPy and SciPy
- Xarray and cfgrib
- Statsmodels, Scikit-learn and LightGBM
- Matplotlib and Seaborn

## Key Results (Fog Model)

- Accuracy: 81.21% on 1,900 test observations.
- Fog precision: 0.72.
- Fog recall: 0.48, so about half of fog cases are missed.

## Repository Structure

**data/**
- `asos2.txt`: METAR observations.
- `processed_metar_data.csv`: Processed data for the fog study.
- `1980_2003.grb`: ECMWF temperature data (not included because of its size).

**notebooks/**
- `01_temperature_time_series.html`: Temperature analysis and ARIMA models.
- `02_fog_classification.pdf`: METAR processing and LightGBM model.

**reports/**
- `Internship report (ONM).pdf`: Internship report.

## Authors

- Anis Khabcheche
- Mohamed Seghir Saoudi

**Supervisor:** Mr. Walid Chikhi

National Higher School of Mathematics (NHSM), Algeria
