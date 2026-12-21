
# Data Sources and Reproducibility

## Overview

This project integrates historical public transport
schedules, real-time delay information, observed
passenger occupancy data and synthetic datasets.

## 1. Historical GTFS Data

Provider: Verkehrsverbund Berlin-Brandenburg (VBB)

Website: https://www.vbb.de/

Dataset versions: 2021, 2022, 2023 and 2024

Purpose:
- Historical scheduled service analysis
- Route-level and stop-level analysis
- Scheduled service forecasting
- Service intensity assessment

## 2. GTFS-Realtime Data

Provider: VBB

Purpose:
- Real-time delay extraction
- Arrival and departure delay analysis
- Delay risk classification
- Static and real-time compatibility assessment

The empirical delay model uses snapshot-based data
rather than a continuous historical delay archive.

## 3. DB Regio SAFIRA Data

Purpose:
- Observed passenger load analysis
- Passenger load prediction
- Machine learning regression

## 4. VBB Occupancy Data

Purpose:
- Passenger occupancy analysis
- Route-level crowding assessment
- Capacity utilisation analysis

Duplicate-file detection and data validation were
performed before the final occupancy analysis.

## 5. Synthetic Datasets

Synthetic datasets were generated for:

- Passenger demand forecasting
- Transport delay prediction

These models demonstrate methodological feasibility
and are not validated real-world forecasts.

## Data Availability

Raw datasets and large processed files are excluded
from this repository due to storage requirements
and potential redistribution restrictions.

Researchers should obtain the original datasets
from their respective providers and comply with
applicable licensing conditions.

## Reproducibility Instructions

1. Clone or download this repository.
2. Install dependencies from requirements.txt.
3. Obtain the required datasets.
4. Configure dataset paths in the Jupyter notebook.
5. Open the notebook using Google Colab or Jupyter.
6. Execute the notebook in sequential order.
7. Compare generated results with the evaluation
   reports available in the outputs directory.

Exact real-time results may differ because live
transport feeds change continuously.

## Research Limitations

- Scheduled service intensity is a demand proxy,
  not a direct measurement of passenger demand.
- Historical and real-time trip identifiers are
  not fully compatible.
- Passenger occupancy identifiers limit direct
  integration with the GTFS stop network.
- Synthetic predictions must be interpreted
  separately from empirical model results.
