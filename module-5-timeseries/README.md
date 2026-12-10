# 📈 Module 5 - Electricity Load: Временные ряды и прогнозирование

**Автор:** Корнеева Елизавета Андреевна, АСОиУб-23-2  
**Дата:** 2026-12-10  
**Датасет:** ElectricityLoadDiagrams20112014 (UCI, почасовой срез) 

## 📊 Результаты

| Модель | RMSE | MAE | MAPE (%) | sMAPE (%) | MASE | Время обучения |
|--------|------|-----|----------|-----------|------|----------------|
| Naive (Baseline) | 20458.3 | 16996.2 | 50.4 | 63.9 | 4.356 | 0.001 сек |
| **Seasonal Naive** | **5534.5** | **3368.1** | **10.8** | **9.8** | **0.863** | 0.001 сек |
| ETS (Holt-Winters) | 12067.8 | 10708.8 | 40.5 | 54.0 | 2.745 | 3.69 сек |
| SARIMA | 9331.3 | 8531.7 | 37.4 | 52.2 | 2.187 | 34.33 сек |
| ARIMAX + Фурье | 9842.0 | 8822.1 | 43.2 | 63.7 | 2.261 | 74.91 сек |
| Gradient Boosting | 9385.4 | 7948.9 | 31.8 | 29.7 | 2.037 | 17.28 сек |

**Лучшая модель:** Seasonal Naive — MASE = **0.863** (превосходит обычный Naive в 5 раз)

## 📁 Структура модуля

```python
module-5-timeseries/
├── README.md                          
├── notebook.ipynb                     
├── requirements.txt                   
│
├── data/
│   ├── electricity_hourly.csv
│   └── dataset_info.md
│
├── models/
│   ├── best_model.pkl
│   ├── gb_model.pkl
│   ├── ets_model.pkl
│   ├── sarima_model.pkl
│   ├── arimax_params.json
│   ├── train_history.npy
│   ├── feature_cols.json
│   ├── forecast_config.json
│   └── metrics.json
│
└── examples/
    ├── eda_plots.png
    ├── stl_decomposition.png
    ├── acf_pacf.png
    ├── forecast_with_ci.png
    ├── error_by_horizon.png
    └── backtest_folds.png