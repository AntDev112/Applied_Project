Natural Gas Price Prediction Applied Project

Imperial College London, MSc FinTech Applied Project Due: 26 August 2026

Overview

This project builds a machine learning model to predict natural gas price movements, using a staged approach that starts simple and adds complexity incrementally. The end goal is not just predictive accuracy but a tradeable strategy: the best-performing model is used to backtest a trading strategy, evaluated on risk-adjusted returns.

Approach

The modeling is built in two stages:

Stage 1 — Baseline: Storage surprise (the deviation between actual and expected weekly natural gas storage figures) is used as the sole predictive feature.
Stage 2 — Extended model: Additional features are layered in, including weather data and supply-side data. All features are combined into a single model rather than tested one at a time, given the project's word-count constraints.

The best-performing model between the two stages is selected and carried forward into a trading strategy backtest.

Data
Market and reference data sourced via Bloomberg Terminal.
Storage surprise figures (actual vs. consensus/expected weekly storage).
Weather data (as a demand-side proxy).
Supply-side natural gas data.
Trading Strategy Evaluation

The selected model is used to drive a simple trading strategy, backtested and assessed using:

Sharpe ratio
Annualised returns
(add further metrics here as finalised, e.g. max drawdown, hit rate)
Repository Structure
.
├── data/               # Raw and processed datasets
├── notebooks/          # Exploratory analysis and model development
├── src/                # Reusable code (feature engineering, model training, backtest)
├── results/            # Model outputs, performance metrics, plots
└── README.md

(Adjust the structure above to match how your files are actually organised — happy to tailor this once I know your folder layout.)

Constraints
Final write-up is capped at 3,000 words, which shapes how much of the staged modeling and backtest can be discussed in the essay itself — this README/repo can hold the fuller detail that doesn't fit in the essay.
