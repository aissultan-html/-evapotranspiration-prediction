# Predicting Daily Reference Evapotranspiration
SDS 307 • Aissultan Sultangaziyev

## Question
Can historical weather variables estimate daily reference evapotranspiration (ET0) for irrigation planning?
## Data
[Open-Meteo historical weather API](https://archive-api.open-meteo.com/v1/archive). The report describes 18,993 city-day records (2021–2024), 18 raw columns and 22 engineered predictors. [Archived data](https://drive.google.com/file/d/1631pswRMVB1azDpmJOZPvpvE0gGJl9y2/view).
## Method
Ordinary least squares and degree-two polynomial regression; training on 2021–2023 and testing on 2024.
## Main result
The submitted report gives degree-two test R² = 0.9882 and RMSE = 0.2746 mm/day, but the saved notebook gives R² = 0.974754 and RMSE = 0.375075. These conflicting results require a fresh run. The target is a weather-derived estimate, not independently measured water loss.
## What I learned
Nonlinear terms can capture weather relationships, but correlated predictors and numerical instability require careful validation.
## Reproduction
Run the Python analysis after installing numpy, pandas, requests, matplotlib, statsmodels and scikit-learn. Use the archived CSV as weather_raw.csv or retrieve the API data. External data availability and numerical results have not been revalidated.

## Key figure

![Key project figure](figures/weather.png)

The figure is from the prepared portfolio materials. See the analysis source for reproduction.
