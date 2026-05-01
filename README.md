# India Event-Driven Hotel Demand Forecasting

A time series forecasting project that predicts hotel search demand across
major Indian cities using Google Trends data enriched with India-specific
events like IPL, UPSC exams, religious festivals, and pilgrimages.

---

## Problem Statement

Standard forecasting models fail to capture demand spikes caused by
India-specific events like IPL finals, Kumbh Mela, Diwali, and government
exams. This project builds an event-aware forecasting pipeline that
explicitly models these spikes.

---

## Project Workflow

Data Collection → EDA → Feature Engineering → Modelling → Evaluation

---

## Project Structure
## 📁 Project Structure

```
Event_hotel_demand_forecsting/
├── 01_data_collection.ipynb
├── 02_eda_and_visualization.ipynb
├── 03_feature_engineering.ipynb
├── 04_baseline_models.ipynb
│
├── google_trends_raw.csv
├── india_events_2024.csv
├── master_dataset.csv
├── engineered_dataset.csv
├── model_scorecard.csv
│
├── final_comparison.png
├── heatmap_city_month.png
├── covid_impact.png
├── feature_importance.png
├── naive_forecast.png
├── sarima_forecast.png
├── prophet_forecast.png
│
├── requirements.txt
└── README.md
```
---

## Dataset

Built entirely from scratch — no Kaggle datasets used!

| Source | Details |
|---|---|
| Google Trends | Weekly hotel search interest, 6 cities, 2019–2024 |
| IPL Schedule | Match dates, venues, playoff rounds |
| UPSC / SSC CGL | Exam dates across major cities |
| Religious Events | Diwali, Durga Puja, Ganesh Chaturthi, Kumbh Mela |
| Pilgrimage | Char Dham Yatra, Tirupati peak seasons |
| Tourism | Summer holidays, long weekends, New Year |

### Cities Covered
Mumbai · Delhi · Bangalore · Chennai · Hyderabad · Kolkata · Tirupati

---

## Feature Engineering

| Feature Group | Features |
|---|---|
| Time | week, month, quarter, year |
| Events | is_cricket, is_festival, is_pilgrimage, is_govt_exam, is_tourism, intensity |
| Anomaly | is_covid |
| Lag | demand_lag_1, demand_lag_2, demand_lag_4, demand_lag_52 |
| Rolling | rolling_mean_4, rolling_mean_12, rolling_std_4 |

---

## Model Results — Mumbai 2024

| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| Naive Baseline | 7.28 | 9.06 | 8.67% |
| SARIMA | 8.22 | 10.50 | 10.28% |
| Prophet | 6.87 | 8.74 | 8.42% |
| **XGBoost** | **5.38** | **7.02** | **6.65%** |

XGBoost outperforms all models on every metric!

---

## Key Visualizations

### All Models vs Actual — Mumbai 2024
![Final Comparison](final_comparison.png)

### Hotel Demand Heatmap by City and Month
![Heatmap](heatmap_city_month.png)

### COVID Impact on Hotel Demand
![COVID](covid_impact.png)

### XGBoost Feature Importance
![Features](feature_importance.png)

---

## Key Insights

1. **XGBoost beats all models** with MAE of 5.38 and MAPE of 6.65%
2. **demand_lag_1 is the strongest predictor** — hotel demand is highly
   sticky week over week
3. **COVID flag ranks 2nd in importance** — the 2020 lockdown was the
   single biggest anomaly in 5 years of data
4. **December is peak month** for all metro cities — Christmas and
   New Year drive the highest demand
5. **Tirupati behaves uniquely** — drops in summer heat, peaks in
   winter pilgrimage season unlike any metro city
6. **Event flags need multi-year data** to show full impact — a key
   area for future improvement

---

## How to Run

```bash
# clone the repo
git clone https://github.com/YOUR_USERNAME/hotel_demand_forecasting.git
cd hotel_demand_forecasting

# create virtual environment
python -m venv .venv
.venv\Scripts\activate

# install dependencies
pip install -r requirements.txt

# run notebooks in order
jupyter notebook
```

---

## Tech Stack

- Python 3.13.5
- pandas · numpy · matplotlib · seaborn
- statsmodels · prophet · xgboost
- pytrends · scikit-learn · jupyter

---

## Future Improvements

- Expand event calendar to 2019–2024 for all years
- Add city-specific models for Tirupati and Kolkata
- Try LSTM for sequence modelling
- Add real hotel pricing data as target variable

---

## Author

**Vivek D H**