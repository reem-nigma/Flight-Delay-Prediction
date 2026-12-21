# Power BI – Flight Delay Intelligence Dashboard

## Overview

This directory contains the completed interactive Power BI dashboard developed for the Flight Delay Prediction project.

The dashboard analyzes flight performance, airline performance, flight routes, and temporal delay patterns using aggregated flight data.

## Project File

- `Flight_Delay_Dashboard.pbix` — Final Power BI dashboard.

## Dashboard Pages

### 1. Overview
- Total flights and delayed flights.
- Overall delay and cancellation rates.
- Monthly delay rate trends.
- Delay rate comparison by airline.

### 2. Airline Analysis
- Airline performance comparison.
- Delay, cancellation, and diversion rates.
- Airline performance scorecard.
- Conditional formatting for performance evaluation.

### 3. Route Analysis
- Top 10 busiest flight routes.
- Top 10 routes by delay rate.
- Route-level performance indicators.
- Minimum flight-volume filtering to reduce misleading delay percentages.

### 4. Temporal Analysis
- Delay rate by scheduled departure hour.
- Delay rate by day of the week.
- Identification of peak delay periods.

## Key Performance Indicators

| KPI | Definition |
|---|---|
| Total Flights | Total number of flights |
| Delayed Flights | Number of delayed flights |
| Delay Rate | Delayed flights / Eligible flights |
| Cancellation Rate | Cancelled flights / Total flights |
| Diversion Rate | Diverted flights / Total flights |

## Data Model

The dashboard uses the following tables:

- `flight_summary`
- `route_summary`
- `DimDate`
- `DimAirline`

DAX measures are used to calculate dynamic performance indicators based on the selected filters.

## Interactive Features

- Year, Month, and Airline slicers.
- Dynamic KPI calculations.
- Cross-filtering between visuals.
- Top N filtering.
- Conditional formatting.
- Page navigation between all four report pages.

## How to Open the Dashboard

1. Download or clone the project repository.
2. Install Microsoft Power BI Desktop.
3. Navigate to the `power_bi` directory.
4. Open `Flight_Delay_Dashboard.pbix`.
5. Use the slicers and navigation buttons to explore the dashboard.

In Power BI Desktop, use Ctrl + Click to activate page navigation buttons.

## Data Refresh

If the original data-source paths are unavailable:

1. Open Transform Data.
2. Select Data Source Settings.
3. Update the source paths to the corresponding local data files.
4. Apply the changes and refresh the report.

## Documentation

Additional measure definitions, data-source details, and analysis results should be maintained in [Results and Conclusions](../docs/06_Results_and_Conclusions.md).

## Rules

- Use outputs from the validated cleaned dataset and analysis workflow.
- Do not publish confidential or restricted data.
- Ensure dashboard values match the final analysis outputs.

## Project Status

- Dashboard development: Completed.
- GitHub integration: Completed.
- Merge into main branch: Completed.
- Cross-device data refresh verification: Pending.
