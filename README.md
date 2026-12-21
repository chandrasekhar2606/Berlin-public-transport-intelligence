
# Berlin Public Transport Demand & Delay Intelligence Platform

## Project Overview

An end-to-end Data Science and Machine Learning project designed to analyse public transport operations across Berlin and Brandenburg.

The platform integrates historical GTFS schedules, real-time GTFS-RT feeds and observed passenger occupancy data to investigate service patterns, passenger loads, delay risks and potential crowding.

## Project Objectives

- Analyse historical public transport service patterns.
- Forecast scheduled public transport service volumes.
- Predict passenger loads using machine learning.
- Classify public transport delay risks.
- Identify potential crowding hotspots.
- Develop synthetic forecasting scenarios.
- Visualise transport intelligence through dashboards.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab
- GTFS
- GTFS-Realtime
- Machine Learning
- Time Series Forecasting

## Data Sources

| Dataset | Purpose |
|---|---|
| Historical GTFS 2021–2024 | Scheduled service analysis |
| VBB GTFS-Realtime | Delay analysis |
| DB Regio SAFIRA | Passenger load prediction |
| VBB Occupancy Data | Crowding analysis |
| Synthetic Data | Scenario-based forecasting |

## Machine Learning Models

| Model | Algorithm | Data Type |
|---|---|---|
| Scheduled Service Forecasting | Linear Regression | Real |
| Passenger Load Prediction | Extra Trees | Real |
| Delay Risk Classification | Random Forest | Real |
| Passenger Demand Forecasting | Random Forest | Synthetic |
| Transport Delay Prediction | Random Forest | Synthetic |

## Key Features

- Large-scale transport data processing
- Data cleaning and validation
- Historical service pattern analysis
- Route-level and stop-level analysis
- Feature engineering
- Machine learning model evaluation
- Real-time delay data extraction
- Crowding risk assessment
- Interactive analytical dashboard
- Saved machine learning models

## Research Limitations

Scheduled service intensity represents a proxy for transport demand rather than actual passenger demand.

Historical and real-time trip identifier incompatibility limits historical trip-level delay modelling.

Synthetic forecasting models demonstrate methodological feasibility and are not validated real-world predictions.

## Project Structure

    Berlin-Transport-Intelligence/
    ├── notebooks/
    ├── models/
    ├── outputs/
    ├── visualizations/
    ├── data/
    ├── requirements.txt
    ├── .gitignore
    └── README.md

## Academic Background

Master's Dissertation Project in Data Science

GISMA University of Applied Sciences, Germany

## Author

Chandra Sekhar Anjuri

Data Science | Machine Learning | Data Analytics

## Project Status

Core implementation and machine learning development completed.

Developed for academic research and portfolio demonstration.


## Project Visualizations

### Scheduled Service Analysis
![Scheduled Service](visualizations/01_scheduled_service.png)

### Forecasting Model Comparison
![Forecast Comparison](visualizations/02_forecast_comparison.png)

### Stop-Level Risk Analysis
![Stop Risk](visualizations/03_stop_risk.png)

### Route-Level Crowding Analysis
![Route Crowding](visualizations/04_route_crowding.png)


