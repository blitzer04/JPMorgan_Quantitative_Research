# Credit Risk and Gas Storage Pricing — Forage Simulation

This repository contains my analysis for the JPMorgan Chase Quantitative Research job simulation on Forage. It is an educational simulation, not employment at JPMorgan Chase or a production system.

## Project Modules

### 1. Credit Risk & Expected Loss Modeling

This module predicts the probability of default for personal loan borrowers to estimate potential financial losses.

* **Core Script**: `credit_risk_model.py` builds and evaluates multiple machine learning models, including Logistic Regression, Random Forest, and Gradient Boosting, to identify high risk profiles.
* **FICO Quantization**: `fico_quantization.py` implements optimal binning of FICO scores using Mean Squared Error (MSE) minimization and Log-Likelihood maximization through dynamic programming to maximize information about default probability.
* **Rating Assignment**: `fico_rating_assignment.py` provides a utility to map FICO scores to discrete credit ratings (1 to 5) and risk profiles, ranging from "Excellent" to "Very Poor" based on historical default rates.
* **Feature Engineering**: Includes custom logic for Debt-to-Income (DTI) ratios, FICO score binning, and employment stability indicators.
* **Calculator**: `expected_loss_calculator.py` demonstrates expected loss using `EL = PD x EAD x LGD`.
* **Analytics**: Generates comprehensive risk distributions, feature importance plots, and ROC curves to compare model performance.

### 2. Natural Gas Analysis & Storage Pricing

This module analyzes historical natural gas price trends and prices complex storage contracts using seasonal arbitrage strategies.

* **Price Forecasting**: `nat_gas_analysis.py` fits a seasonal model using linear trends and sinusoidal patterns to estimate prices for any future date.
* **Storage Valuation**: `pricing_model.py` calculates the value of storage contracts by modeling the revenue from sales minus costs for storage rental, injection, withdrawal, and transportation.
* **Trading Interface**: `quick_pricer.py` serves as a simplified script for a trading desk to evaluate specific contract scenarios and return a recommendation.

## Tech Stack

* **Language**: Python 3.x
* **Data Science**: Pandas, NumPy, Scikit-learn
* **Optimization**: SciPy (Curve Fitting)
* **Visualization**: Matplotlib, Seaborn

## Project Structure

* `credit_risk_model.py`: Main model training and evaluation script.
* `fico_quantization.py`: Module for finding optimal FICO score bucket boundaries.
* `fico_rating_assignment.py`: Helper script for assigning credit ratings to individual scores.
* `expected_loss_calculator.py`: Interface for individual and portfolio loss estimation.
* `nat_gas_analysis.py`: Historical price modeling and forecasting.
* `pricing_model.py`: Core logic for storage contract valuation.
* `quick_pricer.py`: Simplified tool for rapid contract pricing.

## Getting Started

Use Python 3.11 and run these commands from the repository root, alongside the two included simulation CSVs:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export MPLBACKEND=Agg
python credit_risk_model.py
python expected_loss_calculator.py
python fico_quantization.py
python fico_rating_assignment.py
python nat_gas_analysis.py
python pricing_model.py
python quick_pricer.py
```

Training produces `expected_loss_calculator.pkl`, which the calculator demo loads. Only load an artifact you generated locally; pickle files from untrusted sources are unsafe. The scripts also write PNGs to the working directory.

## Interpreting the outputs

- **Credit risk:** Compare ROC-AUC, average precision, precision, recall and F1 on the held-out split. For the expected-loss demo, inspect the assumed recovery rate and verify that EL equals PD times exposure times loss given default. Results from this simulation dataset do not validate performance on a real loan portfolio.
- **Gas storage:** Inspect the historical observations against the fitted seasonal curve and separately assess the extrapolation; the chart does not report out-of-sample forecasting performance. Review the contract's cash flows and how the valuation changes with storage, transport and handling costs.

## Visualizations

The models generate automated charts to provide financial insights:

* **Credit Analysis**: Default rates segmented by FICO and income levels.
<img width="2683" height="1783" alt="credit_risk_analysis" src="https://github.com/user-attachments/assets/0e4a3593-52f5-406b-be9c-cc77617a7d02" />

* **Quantization Analysis**: Comparison of MSE and Log-Likelihood binning methods for FICO scores.
<img width="2683" height="2083" alt="fico_quantization_analysis" src="https://github.com/user-attachments/assets/55b5b27b-20ad-46bc-8c8d-9540e22cbe39" />

* **Commodity Trends**: Historical prices versus fitted seasonal models with one year extrapolations.
<img width="1934" height="2212" alt="nat_gas_analysis" src="https://github.com/user-attachments/assets/0f3e83dc-8752-4ee7-87db-eb0d6aaeab54" />

---

*Developed by Alex Lin as part of the Forage JPMorgan Chase Quantitative Research program.*
