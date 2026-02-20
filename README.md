This generates synthetic data using non linear reactor simulation in gekko and compares multiple ML models to predict the reactor's final concentration.

# Methodology

- CSTR model was implemented
- 6 parameters were chosen and their lower and upper bounds were defined
- 1000 simulations were run with random parameters
- ML models were trained and compared using R2 score, RMSE

# Result

- Decision Tree performed best in this experiment.
- Linear models didn't perform well as system is non linear
- Random forest and SVR gave negative R2
