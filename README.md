# Electoral Turnout Prediction using Neural Networks

A comprehensive machine learning project that predicts voter turnout across Indian states using historical election data from 1977-2014. The model analyzes voting trends and forecasts future participation patterns with approximately **12% prediction error (MAE)**.

##  Project Overview

This project implements a multi-layer Artificial Neural Network (ANN) with backpropagation to predict electoral turnout based on historical Indian national election data. The model processes large-scale datasets spanning multiple decades and provides insights into voting behavior patterns across different regions.

##  Key Features

- **Data Processing**: Large-scale dataset handling with encoding and preprocessing pipelines
- **Neural Network Architecture**: Multi-layer ANN with ReLU activation and dropout regularization
- **Performance**: Achieves ~12% Mean Absolute Error (MAE) in turnout predictions
- **Forecasting**: Provides 2028 turnout predictions for all Indian states
- **Visualization**: Comprehensive charts and comparison analysis
- **Model Optimization**: Learning rate experimentation and hyperparameter tuning

##  Model Performance

### Neural Network Results:
- **Best Learning Rate**: 0.001
- **Training MAE**: 0.67%
- **Test MAE**: 10.64%
- **Early Stopping**: Implemented at epoch 83

### Multivariate Regression Baseline:
- **MAE**: 5.69%
- **Comparison MAE (2014)**: 11.28%

##  Technical Implementation

### Data Processing
- Historical election data from 1977-2014 (73,081 records)
- Label encoding for categorical variables (state names)
- Manual standardization for numerical features
- Train-test split with 80-20 ratio

### Neural Network Architecture
- Input Layer (3 features) → Hidden Layers (16, 32, 64 neurons) → Output Layer (1)
- Activation: ReLU for hidden layers, Linear for output
- Regularization: Dropout (0.25)
- Optimization: Manual backpropagation implementation
- Loss Function: Mean Squared Error

### Key Features Used
- **Year**: Election year (standardized)
- **State**: Encoded state identifiers
- **Historical Turnout**: Previous turnout percentages

##  Technical Highlights
- **From-scratch Implementation**: Custom neural network without external deep learning frameworks
- **Optimization**: Learning rate tuning from 0.0001 to 0.01
- **Regularization**: Dropout for generalization
- **Validation**: Use of MAE with early stopping
- **Baseline Comparison**: Multivariate regression baseline present
