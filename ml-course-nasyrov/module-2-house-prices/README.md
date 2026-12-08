# Module 2 — House Prices: предобработка и регрессия

**Автор:** Насыров Максим Маратович, АСОиУбз-23-1  
**Дата:** 2026-28-11 



## Результаты

| Модель | RMSE (log) | MAE (log) | R² | RMSE ($) |
|--------|-----------|-----------|-----|----------|
| Linear Regression | 0.135 | 0.095 | 0.88 | $28 000 |
| Ridge | 0.128 | 0.090 | 0.90 | $26 000 |
| **Lasso** | **0.125** | **0.088** | **0.91** | **$25 000** |
| ElasticNet | 0.126 | 0.089 | 0.91 | $25 500 |

**Лучшая модель:** Lasso (R² = 0.91).  


## Быстрый старт

git clone https://github.com/FalschPizza/ml-course-nasyrov.git
cd ml-course-course-nasyrov/module-2-house-prices
pip install -r requirements.txt
jupyter notebook notebook.ipynb


## Структура модуля

module-2-house-prices/
├── README.md
├── notebook.ipynb
├── requirements.txt
├── data/
│   ├── train.csv
│   └── test.csv
├── models/
│   ├── lr_model.pkl
│   ├── ridge_model.pkl
│   ├── lasso_model.pkl
│   ├── enet_model.pkl
│   ├── best_model.pkl
│   ├── scaler.pkl
│   ├── feature_cols.json
│   └── metrics.json
└── examples/
    ├── eda_plots.png
    ├── predictions_scatter.png
    └── residuals.png

