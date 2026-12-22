# Household Electricity Consumption and Bill Prediction

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Random_Forest-Regression-228B22?style=flat-square" alt="Random Forest Regression">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
</p>


A Streamlit application that estimates household electricity consumption from monthly electrical measurements and calculates an illustrative bill using a project-defined slab function.

## Problem statement

Households may use historical electricity measurements to understand consumption patterns and estimate potential monthly usage costs. This project demonstrates a regression workflow with an interactive prediction interface.

## Application inputs

The current app accepts eight features:

| Feature | Unit / meaning |
|---|---|
| Global intensity | Average current intensity (A) |
| Voltage | Average voltage (V) |
| Global reactive power | Average reactive power (kVAR) |
| Sub-metering 1 | Energy sub-meter reading (Wh as labelled in app) |
| Sub-metering 2 | Energy sub-meter reading (Wh as labelled in app) |
| Sub-metering 3 | Energy sub-meter reading (Wh as labelled in app) |
| Month | Month number (1–12) |
| Year | Calendar year |

The application loads the serialized Random Forest model from `rfmodel.pkl`, predicts monthly consumption in kWh, and passes the result to the bill calculator.

## Reported model evaluation

The project's existing evaluation notes report:

| Metric | Value |
|---|---:|
| MAE | 31.25 |
| RMSE | 37.91 |
| R² | 0.94 |

These values are reproduced from the project's recorded metrics and have not been independently regenerated from the current repository snapshot. Confirm the evaluation split and target units before using the figures in formal reporting.

## Illustrative bill calculation

The current code applies these fixed rates:

| Consumption slab | Rate used by the app |
|---|---:|
| First 100 units | ₹5 per unit |
| Next 100 units | ₹6 per unit |
| Next 300 units | ₹7 per unit |
| Remaining units | ₹8 per unit |

These values are hard-coded examples, not verified current Tamil Nadu or other state utility tariffs. The estimate excludes customer-specific tariff categories, fixed charges, taxes, subsidies, and other billing adjustments.

## Technology

Python, Pandas, NumPy, Scikit-learn, Joblib, and Streamlit.

## Run locally

```bash
git clone https://github.com/Janisha2005/HouseholdElectricityConsumptionAndBillPrediction.git
cd HouseholdElectricityConsumptionAndBillPrediction
python -m venv .venv
# Activate the environment, then:
pip install -r requirements.txt
streamlit run app.py
```

The trained `rfmodel.pkl` file is included in the repository. Use the same dependency versions and feature order as the model's training environment when reproducing predictions.

## Limitations

- Predictions depend on the original training data, feature definitions, and preprocessing used to create the saved model.
- The README metrics should be rechecked against the original evaluation process.
- The bill calculator is an illustrative slab calculation, not an official electricity bill estimator.
- This is an educational prototype and should not be used for utility billing decisions.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha) · [Portfolio](https://janisha2005.github.io/Janisha-S-Portfolio/)
