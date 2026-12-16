# Restaurant Sales Analysis and Demand Forecasting

End-to-end analysis of restaurant transaction data to uncover demand patterns and forecast future item-level demand using Python and XGBoost.

## Project Overview

This project consolidates and validates 109,600 transactions across 6 restaurants and 100 menu items (2019–2021), explores sales patterns through time-series EDA, and builds machine learning models to forecast demand for 2022. The goal is to support inventory, staffing and menu planning with data-driven insights.

## Key Insights

- **Demand concentration:** Bob's Diner drove ~99% of unit sales, and the top 10 menu items accounted for ~93% of volume.
- **Growth:** Total sales volume grew 15.7% from 2019 to 2021.
- **Weekly cycle:** Thursday to Saturday generated ~56% of units sold.
- **Seasonality:** Q2 demand ran 53% above Q4.

## Forecasting Results

- Engineered calendar features and benchmarked 3 models on a chronological holdout (Jul–Dec 2021).
- **XGBoost reduced RMSE to 6.60, 64% lower than the linear baseline (18.43).**
- Generated a 2022 forecast for 36,500 restaurant-item-date combinations.

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Jupyter Notebook

## Methodology

1. **Data consolidation and validation:** combined the source files into one clean, analysis-ready dataset (no nulls or duplicates).
2. **Exploratory data analysis:** time-series analysis of demand by restaurant, item, weekday and quarter.
3. **Feature engineering:** calendar features such as day of week, month and quarter.
4. **Modelling:** compared 3 models, with a linear baseline and XGBoost, on a chronological train/test split to avoid data leakage.
5. **Forecasting:** generated the 2022 item-level demand forecast.

## Repository Structure

```
├── data/              # Raw and cleaned datasets
├── notebooks/         # Jupyter notebook(s) with the full analysis
├── outputs/           # Charts and the 2022 forecast file
├── requirements.txt   # Python dependencies
└── README.md
```

## How to Run

```bash
git clone https://github.com/Srishti-Analytics/<repository-name>.git
cd <repository-name>
pip install -r requirements.txt
jupyter notebook
```

Open the notebook in the `notebooks/` folder and run all cells.

## Author

**Srishti** | Data Analyst
[LinkedIn](https://www.linkedin.com/in/srishtir0810) | [GitHub](https://github.com/Srishti-Analytics)
