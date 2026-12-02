# 🇨🇷 Costa Rica Weather Analysis
> An end-to-end Data Analytics portfolio project using Excel, Tableau, and Python.

---

## Overview
This project analyzes historical weather data collected across the seven provinces of Costa Rica during the first semester of 2026 (January–June).
The objective is not to conduct a meteorological investigation, but to demonstrate a complete Data Analytics workflow using real-world climate data.
The project combines descriptive analytics, dashboard development, exploratory data analysis (EDA), and introductory predictive modeling.

---

## Project Objectives
The project aims to answer the following research questions.

### Descriptive Analysis
- Which month recorded the highest rainfall?
- Which month recorded the highest average temperature?
- Which province was the warmest?
- Which province accumulated the most rainfall?
- Which province experienced the coldest nights?
- Which province had the highest average humidity?
- Which province recorded the strongest wind gusts?
- Which province recorded the highest sustained wind speed?

### Exploratory Data Science
- Were the most humid months also the rainiest?
- Is there a relationship between humidity and precipitation?
- What can be expected during the following months based on the observed data?

---

## Dataset
Coverage:
- Costa Rica (7 provinces)

Study Period:
- January 1, 2026
- June 20, 2026

Climate Variables:
- Maximum Temperature
- Minimum Temperature
- Precipitation
- Relative Humidity
- Wind Speed
- Wind Gusts

---

## Technologies
- Microsoft Excel
- Tableau
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels

---

## Project Structure
```
Costa_Rica_Weather_Analysis/
│
├── data/
│
├── excel/
│
├── notebooks/
│
├── tableau/
│
├── python/
│
├── screenshots/
│
├── report/
│
├── README.md
│
└── requirements.txt
```

---

## Excel Dashboards

### Executive Dashboard

This dashboard consolidates the semester's key climate metrics into a single view. The top section highlights overall KPIs — the rainiest and warmest months, monthly precipitation and temperature trends, and semester rainfall totals — alongside province-level rankings for the hottest, rainiest, most humid, and coldest provinces, as well as the strongest winds and gusts. The bottom section breaks these metrics down further with province-by-province comparisons across all seven provinces of Costa Rica.

![Executive Dashboard](screenshots/Dashboard_excel.png)
![Executive Dashboard - Part 2](screenshots/Dashboard_excel_2.png)


---

### Climate Explorer

This interactive dashboard allows users to filter and explore climate data by province using a slicer control. It displays geographic reference data (latitude, longitude, and elevation) alongside monthly comparisons of maximum and minimum temperature, average relative humidity, maximum wind speed, and maximum precipitation across all seven provinces, enabling a detailed month-by-month view of each region's climate behavior.

![Climate Explorer](screenshots/Climate_Explorer_Excel.png)
![Climate Explorer - Part 2](screenshots/Climate_Explorer_Excel_2.png)

---

## Tableau Dashboards

### Climate Analytics

The "Climate Analytics" view in Tableau provides deeper statistical exploration of the dataset. A scatter plot with per-province trend lines visualizes the correlation between relative humidity and precipitation across all provinces. An outlier detection chart uses a jitter/box plot to identify unusual wind speed readings by province, while a temperature distribution histogram shows the frequency of maximum temperature values across the entire semester.

![Climate Analytics](screenshots/Climate_Analytics_Tableau.png)
![Climate Analytics - Part 2](screenshots/Climate_Analytics_Tableau_2.png)

---

### Meteorological Summary

This dashboard presents the semester's key performance indicators at a glance — total rainfall, maximum and minimum temperature, maximum wind gusts, and average humidity — followed by monthly trends comparing maximum temperature against total rainfall from January to June. A regional breakdown highlights the warmest and rainiest provinces, making it easy to compare Costa Rica's climate extremes side by side.

![Meteorological Summary](screenshots/Meteorological_summary_Tableau.png)
![Meteorological Summary - Part 2](screenshots/Meteorological_summary_Tableau_2.png)

---

### Province Explorer

This dashboard features an interactive map of Costa Rica's seven provinces, allowing users to select a region and explore its climate profile in detail. It combines a province timeline showing relative humidity and wind speed trends across the semester with a temperature range breakdown, comparing monthly maximum and minimum temperatures side by side.


![Province Explorer](screenshots/Province_explorer_Tableau.png)

---

## Python Analysis
The Python notebook includes:
- Data loading
- Data cleaning
- Data merging
- Exploratory Data Analysis (EDA)
- Climate visualizations
- Correlation analysis
- Ordinary Least Squares (OLS) Linear Regression
- Dynamic project conclusions

---

## Python Notebook results

### Monthly Comparison

This dual-axis chart compares average relative humidity (bars) against average precipitation (line) across the six months of the study period, allowing a visual comparison of both variables' seasonal behavior side by side.


![Monthly Comparison](screenshots/Monthly_comparison_Python.png)

---

### Humidity vs Precipitation Analysis

This scatter plot displays the relationship between average relative humidity and daily precipitation across all observations, with a fitted linear regression line overlaid to visualize the trend estimated by the OLS model.

![Humidity vs Precipitation Analysis](screenshots/HumidtyVSprecipitation_python.png)


---
## Python Enviroment Installation and Setup

Follow these steps to set up the Python environment and run the Jupyter Notebooks locally.

### 1. Clone the repository

```bash
git clone https://github.com/Gerardo2408/costa-rica-weather-analysis-2026.git

cd costa-rica-weather-analysis-2026/Costa_Rica_Weather_Analysis
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Alternatively, you can open the project in Visual Studio Code and select the newly created virtual environment as your Python interpreter.

### 6. Run the notebooks

Navigate to the `notebooks/` directory and open the desired `.ipynb` file.

Make sure the virtual environment is activated and selected as the notebook kernel before running the cells. 
---

## Project Limitations
- The analysis covers only the first six months of 2026.
- The predictive model is intended for educational purposes.
- Weather conditions are influenced by many variables beyond humidity.
- The regression model should not be interpreted as a complete forecasting system.

---

## Data Source
Open-Meteo Historical Weather API
https://open-meteo.com/en/docs/historical-weather-api

---

## Author
Gerardo Trejos Marín
LinkedIn:
www.linkedin.com/in/gerardo-trejos-marín
GitHub:
https://github.com/Gerardo2408/costa-rica-weather-analysis-2026.git

---

## License
MIT License
