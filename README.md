# Countries Data Pipeline & Population Forecasting (Microsoft Fabric)

## Overview

This project demonstrates an **end-to-end data engineering and analytics pipeline** built using **Microsoft Fabric**, integrating:

* REST API Data Ingestion
* Data Cleaning & Transformation
* Lakehouse Storage (Delta Tables)
* Population Forecasting using Machine Learning
* Interactive Dashboard (Power BI)

The project provides a complete workflow from **raw API data → structured dataset → predictive insights → visual dashboard**.

---

## Project Architecture

```
REST Countries API
        ↓
Data Ingestion (Notebook)
        ↓
Data Cleaning & Transformation
        ↓
Lakehouse Storage (Delta Table)
        ↓
Feature Dataset (Excel/Files)
        ↓
Regression Forecasting Model
        ↓
Power BI Dashboard
```

---

## Repository Structure

```
├── REST_Countries_Ingestion.ipynb     # API ingestion & data cleaning
├── Regression_Forecasting.ipynb       # ML forecasting model
├── Countries_Fabric_Dashboard.pbix    # Power BI dashboard
├── README.md                          # Project documentation
```

---

## Features

* ✔️ Automated data ingestion from REST API
* ✔️ Structured data transformation pipeline
* ✔️ Lakehouse integration using Delta format
* ✔️ Machine learning-based forecasting
* ✔️ Interactive Power BI visualization
* ✔️ Scalable and reusable workflow

---

## Technologies Used

* **Microsoft Fabric (Lakehouse)**
* **Python (Pandas, NumPy, Scikit-learn)**
* **PySpark**
* **REST API (REST Countries)**
* **Power BI**

---

## Data Ingestion (Stage 1)

The pipeline fetches country-level data from:

```
https://restcountries.com/v3.1/all
```

### Key Attributes Extracted:

* Country Name
* Region / Subregion
* Population
* Area
* Capital
* Languages
* Currencies
* Timezones

### Sample Code:

```python
import requests
import pandas as pd

url = "https://restcountries.com/v3.1/all?fields=name,region,population,area,capital"
response = requests.get(url)

data = response.json()
df = pd.json_normalize(data)
```

---

## Data Cleaning & Transformation (Stage 2)

* Flatten nested JSON fields
* Extract readable language & currency values
* Handle missing/null values
* Normalize columns

### Example:

```python
df_clean["country"] = df_clean["name.common"]

df_clean["capital"] = df_clean["capital"].apply(
    lambda x: x[0] if isinstance(x, list) else None
)
```

---

## Data Storage (Stage 3)

Cleaned data is stored in **Microsoft Fabric Lakehouse** as a Delta Table:

```python
spark_df = spark.createDataFrame(df_final)

spark_df.write \
    .mode("overwrite") \
    .format("delta") \
    .saveAsTable("countries")
```

---

## Machine Learning: Population Forecasting

A **Linear Regression model** is used to forecast population trends.

### Model Logic:

* Input: Population data of top countries
* Model: Self-regressive baseline
* Output: Forecast for future years

### Code Snippet:

```python
from sklearn.linear_model import LinearRegression
import numpy as np

X = np.array(top10['population']).reshape(-1, 1)
y = np.array(top10['population'])

model = LinearRegression().fit(X, y)
```

### Forecasting:

```python
years = [2025, 2026, 2027, 2028, 2029]
```

Output is saved as:

```
Population_Forecast.csv
```

---

## Power BI Dashboard

The `.pbix` file provides:

* Country-wise population analysis
* Regional comparisons
* Forecast trends
* Interactive filters & visuals

### Dashboard Highlights:

* Top populated countries
* Region-based distribution
* Forecasted growth trends

---

## Setup Instructions

### Prerequisites:

* Microsoft Fabric workspace
* Python environment
* Power BI Desktop

### Steps:

1. Clone repository:

```bash
git clone https://github.com/your-username/your-repo.git
```

2. Upload notebooks to Fabric workspace

3. Run notebooks in sequence:

   * `REST_Countries_Ingestion.ipynb`
   * `Regression_Forecasting.ipynb`

4. Open `.pbix` file in Power BI

---

## Use Cases

* Data Engineering Pipelines
* API Integration Projects
* Predictive Analytics
* Business Intelligence Dashboards
* Academic / Research Projects

---

## Future Enhancements

* Real-time data pipeline
* Advanced ML models (ARIMA, LSTM)
* Deployment automation
* Enhanced dashboard storytelling

---

## Author

**Your Name Here**

* Data Engineering | Machine Learning | Analytics

---

## License

This project is open-source and available under the **MIT License**.

---

## Support

If you found this project useful:

* Star this repository
* Fork it
* Share it

---

## Final Note

This project demonstrates a **complete modern data workflow**, combining:

> Data Engineering + Machine Learning + Business Intelligence

A strong foundation for **real-world analytics solutions** 
