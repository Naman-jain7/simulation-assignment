This generates synthetic data using non linear reactor simulation in gekko and compares multiple ML models to predict the reactor's final concentration.

# Methodology

- CSTR model was implemented
- 6 parameters were chosen and their lower and upper bounds were defined
- 1000 simulations were run with random parameters
- ML models were trained and compared using R2 score, RMSE

# Result

| Model          | R²      | RMSE   |
| -------------- | ------- | ------ |
| Decision Tree  | 0.559   | 0.0075 |
| Gradient Boost | 0.445   | 0.0084 |
| Ridge          | 0.253   | 0.0098 |
| Linear         | 0.252   | 0.0098 |
| KNN            | 0.242   | 0.0098 |
| Random Forest  | -0.617  | 0.0144 |
| SVR            | -58.536 | 0.0872 |

- Decision Tree performed best in this experiment.
- Linear models didn't perform well as system is non linear
- Random forest and SVR gave negative R2
