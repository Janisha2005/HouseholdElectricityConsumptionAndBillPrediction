# Household Electricity Consumption and Bill Prediction

A Streamlit application that predicts household electricity consumption from monthly electrical measurements and estimates a bill using a project-defined slab calculation.

## Problem

Households can use historical electricity measurements to understand consumption patterns and estimate potential monthly usage costs. This project demonstrates a regression-based prediction workflow with an interactive interface.

## Application Inputs

The current Streamlit interface accepts:

- Global intensity
- Voltage
- Global reactive power
- Sub-metering 1, 2, and 3
- Month
- Year

The application loads a trained model from `rfmodel.pkl`, predicts monthly consumption in kWh, and passes that prediction to a bill-calculation function.

## Bill Estimate

The current code uses the following illustrative slab rates: first 100 units at ₹5, next 100 at ₹6, next 300 at ₹7, and remaining units at ₹8. These hard-coded values are part of the project implementation; they should not be treated as current official utility tariffs.

## Model Evaluation

The existing project notes report the following test metrics:

| Metric | Test value |
|---|---:|
| MAE | 31.25 |
| RMSE | 37.91 |
| R² | 0.94 |

These values are reproduced from the project's existing evaluation notes and should be checked against the final evaluation notebook before being used in a formal report.

## Technology

Python, Pandas, NumPy, Scikit-learn, Joblib, Streamlit.

## Run Locally

1. Clone the repository.
2. Install the dependencies listed in `requirements.txt`.
3. Ensure `rfmodel.pkl` is present in the project directory.
4. Run `streamlit run app.py`.

## Limitations

- Predictions depend on the training data and the exact feature schema used to train `rfmodel.pkl`.
- The bill calculation uses fixed example rates and does not account for current tariff rules, taxes, subsidies, or customer-specific billing categories.
- This is an educational prototype, not a utility billing system.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha) · [Portfolio](https://janisha2005.github.io/Janisha-S-Portfolio/)
