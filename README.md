# Air Quality Insights – Instrument Anomaly Detection

In March 2025, Schneider Electric launched its "Air Quality Insights" hackathon. I joined as a participant, intrigued by the challenge of working with sensor-based data. However, at that time, I didn’t feel fully prepared to tackle it. Months later, I decided to complete it on my own as a portfolio project — no longer as a competitor, but as a personal challenge. I’m proud to say I learned a great deal about time series forecasting and anomaly detection.

## 📁 Dataset Description

The project was based on three datasets:

- `measurement_data.csv`: Contains hourly air pollution readings (e.g., SO2, NO2, CO, PM10) from multiple sensor stations.
- `instrument_data.csv`: Logs the operational status of the sensors, including known error codes and abnormal conditions.
- `pollutant_data.csv`: Maps pollutant codes to names and air quality classification thresholds.

## 📊 Task Overview

### 🧹 Data Processing

I carried out extensive preprocessing:
- Merged datasets by station and timestamp
- Handled missing values and NaNs
- Created temporal features (`hour`, `day`, `month`, `weekend`, etc.)
- Generated lag and rolling average features to enrich temporal patterns

### 🔍 EDA & Analysis

Performed:
- Univariate and bivariate analysis to understand pollutant behavior
- Seasonal trends, distribution of anomalies, and correlation between instruments and pollution levels

### Task 1: Analytical Questions

Responded to six key questions:
1. Average daily SO2 concentration across all districts
2. Seasonal variation of CO in station 209
3. Hour with highest O3 variability (standard deviation)
4. Station with most “Abnormal data” readings
5. Station with most non-normal measurements (`!= 0`)
6. PM2.5 air quality category distribution per station

### Feature Engineering

To enrich the dataset and improve model performance, I engineered time-based and lag-based features:
Parsed Measurement date to datetime format

Extracted temporal components: hour, dayofweek, month, day, year, is_weekend

Sorted data chronologically by station and timestamp

Created lag features and rolling averages

### Task 2: Forecasting Model

Developed hourly pollutant forecasting models using XGBoost Regressor for the following stations:

```text
206 | SO2   | 2023-07
211 | NO2   | 2023-08
217 | O3    | 2023-09
219 | CO    | 2023-10
225 | PM10  | 2023-11
228 | PM2.5 | 2023-12
```

### Task 3: Instrument Anomaly Detection
To detect malfunctioning or anomalous instrument behavior, I developed a two-stage pipeline combining regression, error analysis, and multiclass classification:

 Step 1: Forecast pollutant levels
Trained an XGBoost Regressor to predict expected pollutant concentrations

Used the same time-based and lag-based features from the forecasting task

 Step 2: Detect anomalies
Computed the error as |predicted - actual|

Defined anomalies where the error exceeded the threshold: mean + 3 * std

Labeled each row as:

0 = Normal

1 = Anomaly

 Step 3: Classify instrument status
Trained an XGBoost Classifier to predict the Instrument status

Input features included pollutant readings, lagged variables, rolling means, time components, and the anomaly label

Cleaned the target column by removing missing values and mapping status codes into consecutive class labels.

``` Stations and periods evaluated
205 | SO2   | 2023-11
209 | NO2   | 2023-09
223 | O3    | 2023-07
224 | CO    | 2023-10
226 | PM10  | 2023-08
227 | PM2.5 | 2023-12
```