# Inventory Management & Supply Chain Analysis

Two pieces of supply-chain analytics in one repo: **inventory optimisation** for a retail shop, and **time-series demand and price forecasting** with classical, multivariate and deep-learning models.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

## 1. Inventory optimisation (`Optimization/`)

The notebook works out how much a retail shop should order and when, then compares the dashboards before and after.

- **Economic Order Quantity (EOQ)** to balance ordering cost against holding cost
- **Holding cost** and **reorder point** per product
- A scenario for a shop that never closes
- A **Power BI** report (`Inventory_management.pbix`) showing the result

| Before | After optimisation |
|---|---|
| ![Initial dashboard](Optimization/Initial_dashboard.png) | ![Optimized dashboard](Optimization/Optimized_dashboard.png) |

## 2. Time-series forecasting (`TSA/`)

| Notebook | Approach |
|---|---|
| `TSA  (1).ipynb` | Seasonal decomposition, ACF/PACF and **ARIMA** price forecasting |
| `VAR multivariate.ipynb` | Stationarity tests and a **Vector Autoregression** across related series |
| `VARMA model.ipynb` | **VARMAX** and a multivariate **LSTM** forecaster |
| `Time Series Forecasting with Support Vector Regression.ipynb` | **Support Vector Regression** against a decision-tree baseline |
| `TSA in Supply chain-by(Aman).ipynb` | Exploratory supply-chain analysis with Plotly |

## Usage

```bash
git clone https://github.com/palakjain04/Inventory-Management-and-supply-chain-analysis.git
cd Inventory-Management-and-supply-chain-analysis
pip install pandas numpy matplotlib seaborn plotly statsmodels scikit-learn tensorflow jupyter
jupyter notebook
```

Open a notebook in `Optimization/` to see order quantities and reorder points, or one in `TSA/` to compare forecasting models, and run the cells top to bottom. Open `Inventory_management.pbix` in Power BI Desktop to explore the before-and-after dashboards.

---

Made by [Palak Jain](https://github.com/palakjain04) · [LinkedIn](https://www.linkedin.com/in/palak-jain-06a75a218)
