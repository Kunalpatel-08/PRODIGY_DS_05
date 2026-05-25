# 🚦 PRODIGY_DS_05 — Analyzing Traffic Accident Patterns in the United States

> **Prodigy InfoTech Data Science Internship — Task 5**  
> Exploratory data analysis and interactive visualization of U.S. traffic accident data (2016–2020).

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Repository Files](#repository-files)
- [Key Analyses](#key-analyses)
- [Technologies Used](#technologies-used)
- [Installation & Setup](#installation--setup)
- [How to Run](#how-to-run)
- [Key Findings](#key-findings)
- [Interactive Features](#interactive-features)
- [References](#references)

---

## Project Overview

Road accidents are a major public safety concern in the United States, causing loss of life, injuries, and economic damage every year. This project analyzes historical traffic accident data to identify patterns and trends related to **time**, **location**, and **weather conditions**.

**Objectives:**
- Analyze the distribution of traffic accidents across all U.S. states.
- Identify accident trends by year, month, weekday, and hour of day.
- Examine how weather conditions influence accident occurrence.
- Visualize accident patterns using graphs and interactive maps.
- Enable drill-down accident lookup by **city** and **ZIP code**.

---

## Repository Files

```
PRODIGY_DS_05/
│
├── PRODIGY_DS_05_Analyzing_United_States_Traffic_Accident.ipynb   # Main analysis notebook
├── County_FIPS.xlsx          # U.S. county FIPS codes (3,000+ counties)
├── County_Population.xlsx    # U.S. county population estimates (2010–2019)
└── README.md
```

### File Descriptions

**`County_FIPS.xlsx`**  
Contains FIPS (Federal Information Processing Standard) codes for every county in the United States, with three columns: `FIPS`, `Name` (county name), and `State` (state abbreviation). This file is merged with the accident dataset to enable county-level choropleth map visualizations.

**`County_Population.xlsx`**  
Contains annual resident population estimates for all U.S. counties from April 1, 2010 to July 1, 2019, sourced from the U.S. Census Bureau. The notebook uses the 2016–2019 columns to compute an average county population, which is used for per-capita accident rate comparisons.

**`PRODIGY_DS_05_Analyzing_United_States_Traffic_Accident.ipynb`**  
The main Jupyter Notebook containing all data cleaning, analysis, and visualization code, organized into four sections:
1. Data Cleaning & Preprocessing
2. DateTime Analysis
3. Location Analysis
4. Weather Analysis & Interactive Dashboards

> **Note:** The primary accident dataset (`US_Accidents_2016_2020.csv`, ~1 GB, ~3.5 million records) is not included due to its size. Download it from [https://smoosavi.org/datasets/us_accidents](https://smoosavi.org/datasets/us_accidents) and place it in the project root before running the notebook.

---

## Key Analyses

### 1. 🕐 DateTime Analysis
- Monthly accident trend (2016–2020) with a **3-month moving average**.
- Monthly and daily frequency rate distributions.
- Accident breakdown by **day of week** and **hour of day**.
- Seasonal classification (Spring, Summer, Autumn, Winter).

### 2. 📍 Location Analysis
- State-level accident totals on a **U.S. choropleth map**.
- County-level accident density maps using the FIPS codes from `County_FIPS.xlsx`.
- Population-adjusted accident rates using data from `County_Population.xlsx`.
- Top cities ranked by accident frequency.

### 3. 🌦️ Weather Analysis
- Accident distribution across weather conditions (Clear, Cloudy, Rain, Snow, etc.).
- Temperature and visibility effects on accident rates.
- Word cloud of the most common weather descriptions at accident scenes.

### 4. 🔍 Interactive Dashboards
- **City Lookup** — enter any U.S. city to retrieve its accident history, top streets, weekday/hour heatmap, and a scatter map.
- **ZIP Code Lookup** — generates a full multi-panel dashboard including a monthly polar chart, weather condition breakdown, temperature histogram, point-of-interest analysis, day × hour treemap, and a scatter map of all recorded accident locations.

---

## Technologies Used

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning, and aggregation |
| `numpy` | Vectorized operations and seasonal classification |
| `matplotlib` | Static charts and plots |
| `plotly` / `plotly.express` | Interactive charts, choropleth maps, scatter maps |
| `dash` | Interactive web-based components |
| `wordcloud` | Weather condition word clouds |
| `PIL` (Pillow) | Image handling for word cloud masks |
| `re` | Regex-based cleaning of ZIP codes and county names |

---

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/PRODIGY_DS_05.git
   cd PRODIGY_DS_05
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib plotly dash wordcloud pillow openpyxl
   ```

3. **Download the main accident dataset**  
   Download `US_Accidents_June20.csv` from [https://smoosavi.org/datasets/us_accidents](https://smoosavi.org/datasets/us_accidents), place it in the project root, and rename it to `US_Accidents_2016_2020.csv`.

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

---

## How to Run

Open `PRODIGY_DS_05_Analyzing_United_States_Traffic_Accident.ipynb` and run all cells in order. The notebook is self-contained and will guide you through each section sequentially.

---

## Key Findings

- **Accident volume is rising year over year.** Even during COVID-19 travel restrictions, the first half of 2020 saw nearly 100,000 more accidents than the same period in 2019.
- **June and October** are the most accident-prone months. The **12th and 13th** of each month also show elevated counts.
- **Weekday rush hours** are high-risk periods. Friday afternoons and Saturday/Sunday afternoons (1–2 PM) see spikes in accidents.
- **Winter nights** are disproportionately dangerous despite lower overall traffic.
- **Clear and cloudy weather** account for the majority of accidents — not just extreme weather — highlighting the danger of complacency in ordinary conditions.
- **Accidents cluster in high-population areas.** Los Angeles (CA), Houston (TX), and Charlotte (NC) top the list.
- **Traffic signals, junctions, and crossings** are the most common points of interest at accident sites.

---

## Interactive Features

### 🏙️ City Lookup
```python
City_Accident_Information("Los Angeles")
```
Returns total accident count, top streets, weekday/hour heatmap, weather breakdown, and an interactive accident map.

### 📮 ZIP Code Lookup
```python
Historical_Record_Information(20001)
```
Returns a multi-panel dashboard — monthly polar chart, weather polar chart, temperature histogram, POI breakdown, day × hour treemap, and a scatter map of all recorded accidents.

---

## References

- Moosavi, S., et al. ["A Countrywide Traffic Accident Dataset."](https://arxiv.org/abs/1906.05409) arXiv:1906.05409 (2019).
- Moosavi, S., et al. ["Accident Risk Prediction based on Heterogeneous Sparse Data."](https://arxiv.org/abs/1909.09638) ACM SIGSPATIAL 2019.
- U.S. Census Bureau — County Population Totals 2010–2019
- USDA NRCS — County FIPS Codes
- Folium US Counties GeoJSON

---

*This project was completed as part of the **Prodigy InfoTech Data Science Internship** (Task 5).*
