# Module 1 — Titanic: EDA + бинарная классификация

**Автор:** Насыров Максим Маратович, АСОиУбз-23-1  
**Дата:** 2026-28-11 


## Результаты

| **Модель**          | **Accuracy** | **F1** | **ROC-AUC** |
| ------------------- | -----------: | -----: | ----------: |
| Logistic Regression |        0.804 |  0.729 |       0.849 |
| Decision Tree       |        0.782 |  0.702 |       0.813 |
| Random forest       |        0.810 |  0.730 |       0.849 |
| XGBoost             |        0.793 |  0.713 |       0.820 |
| LightGBM            |        0.787 |  0.720 |       0.826 |

**Лучшая модель:** Random forest 0.84

## Быстрый старт

git clone https://github.com/FalschPizza/ml-course-nasyrov.git
cd ml-course-course-nasyrov/module-1-titanic
pip install -r requirements.txt
jupyter notebook notebook.ipynb


## Структура модуля

module-1-titanic/
├── README.md
├── notebook.ipynb
├── requirements.txt
├── data/
│   ├── train.csv
│   └── test.csv   
├── models/
│   ├── dt_model.pkl
│   ├── feature_cols.json
│   ├── lgbm_model.pkl
│   ├── lr_model.pkl
│   ├── metrics.json
│   ├── rf_model.pkl
│   ├── scaler.pkl
│   └── sex_mapping.json
│   └── xgb_model.pkl
└── examples/
    ├── eda_plots.png
    ├── predictions_scatter.png
    └── residuals.png