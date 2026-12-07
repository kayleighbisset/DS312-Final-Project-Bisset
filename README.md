# DS312-Final-Project-Bisset
# Stock Market Price Prediction Using LSTM Neural Networks

**Author:** Kayleigh Bisset  
**Course:** DS 312 - Machine Learning  
**University:** Embry-Riddle Aeronautical University

## Project Overview
This project investigates the effectiveness of a Long Short-Term Memory (LSTM) neural network, a type of Recurrent Neural Network (RNN), in predicting the next trading day's closing price of Apple Inc. (AAPL). The model uses historical stock market data and is compared against a baseline forecasting method that uses the previous trading day's closing price.

## Dataset
The dataset was obtained from Yahoo Finance and contains 2,514 daily trading records from January 2016 through December 2025.

The five numerical features are:

- Open
- High
- Low
- Close
- Volume

The target variable is the next trading day's closing price.

**Dataset source:** https://finance.yahoo.com/quote/AAPL/history/

## Methodology
- Min-Max normalization
- Chronological 80/20 training and testing split, with a portion of the training data reserved for validation
- Sliding window of 60 trading days
- Two LSTM layers with 50 units each
- Dropout rate of 20%
- One dense output layer
- Adam optimizer
   Mean Squared Error loss function
- Maximum of 50 epochs with early stopping
- Batch size of 32
- Random seed of 42

The model contains 31,451 trainable parameters.

## Evaluation metrics
- Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE)

## Requirements
- Python
- Jupyter Notebook or VS Code with Jupyter extension
- TensorFlow
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- yfinance

Install the required libraries using:
`pip install tensorflow numpy pandas matplotlib scikit-learn yfinance`

## Execution Instructions
1. Download the Jupyter notebook from this repository.
2. Install the required Python libraries using the command above.
3. Open the notebook and run all cells in order.
5. Review the generated graphs, predictions, and evaluation metrics.

The notebook automatically downloads the historical stock market data from Yahoo Finance.
