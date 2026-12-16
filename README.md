> *English README for recruiters & ATS — Modelo de previsão de churn de clientes.*

# Customer Churn Prediction

A supervised machine learning notebook (`churn (1).ipynb`) predicting customer churn on `CSV/train_churn.csv` using **scikit-learn** preprocessing (`LabelEncoder`, `MinMaxScaler`, class balancing) and a 3-layer **TensorFlow / Keras** neural network.

---

## Stack

- **Python** · **Pandas** · **NumPy** · **scikit-learn** · **TensorFlow / Keras** · **Seaborn**

## How to Run

```bash
pip install pandas numpy scikit-learn tensorflow seaborn matplotlib jupyter
jupyter notebook "churn (1).ipynb"
```

## Honest Limitations

- Single-notebook ML experiment without cross-validation pipelines, hyperparameter tracking (e.g., MLflow), or a serving API.
