# Advanced Time Series Forecasting with Deep Learning and Attention Mechanisms

## Project Overview
This project implements and evaluates deep learning models for multivariate time series forecasting.  
The goal is to move beyond traditional forecasting approaches by building and comparing:

1. A baseline Long Short-Term Memory (LSTM) model  
2. An Attention-based LSTM model (LSTM + Self-Attention)

The project focuses on building production-quality code, applying hyperparameter tuning, and evaluating performance using standard forecasting metrics.

---

## Objectives
- Perform multivariate time series forecasting using deep learning
- Implement a baseline LSTM model
- Implement an LSTM model enhanced with a self-attention mechanism
- Tune hyperparameters using grid search
- Compare baseline and attention models using evaluation metrics
- Visualize actual vs predicted values

---

## Features
- Multivariate time series preprocessing
- Data scaling using MinMaxScaler
- Sequence/window creation for time series
- Baseline LSTM implementation
- Self-Attention layer implementation
- Attention-based LSTM model implementation
- Hyperparameter tuning using grid search
- Evaluation using RMSE, MAE, and MAPE
- Prediction visualization

---

## Project Structure
This repository contains a single Python script/notebook cell implementation.  
Main components included in the code:

- Data preprocessing and scaling
- Sequence generation
- Model building functions
- Custom self-attention layer
- Grid search for hyperparameter tuning
- Model evaluation and comparison
- Result plotting

---

## Requirements
Install the following libraries before running the project:

- Python 3.8 or above
- numpy
- pandas
- matplotlib
- scikit-learn
- tensorflow
