# Yulu--Bike-Rental-Analysis

A data analysis and hypothesis testing case study analyzing bike rental patterns for Yulu's micro-mobility service to improve daily rental numbers and rider experience.

---

## About Yulu

Yulu is a micro-mobility company focused on shared micro-transportation solutions such as e-bikes and scooters to make last-mile commuting sustainable and convenient in urban areas. Yulu's services are often used by students, office-goers, and city dwellers looking for short-distance transportation options.

**Business Objective:** Increase daily bike rentals and improve rider retention by identifying demand drivers like weather, season, time of day, and working day vs holiday effects.

---

## Project Overview

### Problem Statement
Understand the key factors affecting the number of daily bike rentals and generate actionable recommendations to increase usage and reduce churn.

### Objectives
1. Understand dataset structure and quality and perform data cleaning where necessary.
2. Perform univariate, bivariate, and time-of-day analysis to identify trends and drivers of rental counts.
3. Conduct hypothesis testing to validate findings (e.g., working day effect, seasonality, weather impact).
4. Provide data-driven recommendations for operational and marketing improvements.

---

## Dataset Information

### Dataset Columns
- `datetime`: Date and time of the record
- `season`: Season (1: spring, 2: summer, 3: fall, 4: winter)
- `holiday`: Whether day is a holiday (1 if holiday, 0 otherwise)
- `workingday`: 1 if day is neither weekend nor holiday, otherwise 0
- `weather`: Categorized weather condition codes
  - 1: Clear / Few clouds / Partly cloudy
  - 2: Mist / Broken clouds / Mist + Few clouds
  - 3: Light Snow / Light Rain & Thunder / Scattered clouds
  - 4: Extreme (Heavy Rain/Snow/Fog etc.)
- `temp`: Actual temperature (Celsius)
- `atemp`: Feels-like temperature (Celsius)
- `humidity`: Humidity level
- `windspeed`: Wind speed
- `casual`: Count of casual bike users
- `registered`: Count of registered bike users
- `count`: Total rental bikes (casual + registered)

---

## Concepts & Techniques Used
- Basic data cleaning and exploratory data analysis
- Univariate, bivariate, and time-of-day visualizations (histograms, KDE, bar plots)
- Box plots and outlier analysis using IQR method
- Correlation analysis (Spearman for non-normal data)
- Hypothesis tests: t-tests, Kruskal-Wallis, chi-squared tests for categorical independence
- Central Limit Theorem and sampling distribution inspection
- Visual analysis to confirm patterns and guide statistical tests

---

## Key Findings & Insights
- Rentals increase with temperature and drop when humidity becomes high.
- Clear weather and working days have higher rental counts than rough weather and holidays.
- Rentals are concentrated in afternoon hours, with lower usage at night.
- Summer and fall show higher rental volumes; spring shows the least.
- No strong linear correlation across continuous variables, but clear non-linear patterns exist (temp vs count, humidity vs count).
- Weather and season show a significant relationship—impacts rental counts.

---

## Statistical Results
- Working day vs non-working day hypothesis test: Used t-test (or CLT assumptions due to large sample size) to compare mean rentals; results indicate whether working days impact rentals.
- Seasons and weather: Used Kruskal-Wallis tests for non-normal distributions (or ANOVA if assumptions meet) showing seasons/weather significantly affect rental counts.
- Chi-square test shows weather is not independent of season.

---

## Recommendations
- Timing ads and promotions for high-demand hours: morning and evening commuting windows (e.g., 7-9am, 4-7pm) to drive increased conversions.
- Focus on summer and fall for high season promotions and allocate more inventory in these periods.
- Improve rider experience during humid or rainy conditions (e.g., shade/shelter at station hubs, protective gear) or avoid advertising during storms.
- Optimize station placements near offices and universities to cash in on working day demand and high-traffic time windows.
- Use targeted promotions or seasonal offers to increase casual user conversions into registered users.
- Build weather-aware dynamic marketing—reduce ad spend during extreme weather; redirect to retention/maintenance offers instead.

---

## Project Structure
```
Yulu--Hypothesis-Testing/
├── yulu.ipynb           # Main analysis notebook with hypothesis tests and visualizations
├── bike_sharing.csv     # Dataset used for analysis
└── README.md            # Project documentation
```

---

## How to Use
1. Open `yulu.ipynb` and ensure you have the required Python libraries: pandas, numpy, matplotlib, seaborn, statsmodels, scipy.
2. Run the notebook cells sequentially to reproduce the analysis and visualizations.
3. Review the sections for actionable insights and recommendations, then use these to adjust marketing, station placement, or inventory.

---

**Analysis Date:** November 2025
**Author:** Data Analysis Project