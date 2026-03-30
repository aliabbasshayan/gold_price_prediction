# Gold Price Prediction

This project uses historical gold market data to build a regression model that predicts gold prices. The notebook loads the dataset from `gld_price_data.csv`, inspects and visualizes the data, trains a `RandomForestRegressor`, and evaluates model performance using test data.

## Project Overview

- Load the gold price dataset from `gld_price_data.csv`
- Perform exploratory data analysis with summary statistics, missing value checks, and correlation analysis
- Visualize relationships using a heatmap and distribution plot
- Prepare the dataset by selecting features and the target variable
- Split the data into training and test sets
- Train a `RandomForestRegressor` model
- Evaluate the model using R² score and compare predicted values with actual gold prices

## Files

- `gold_price_prediction.ipynb` - main notebook with data loading, visualization, model training, and evaluation
- `gld_price_data.csv` - dataset used for training and testing

## How to Run

1. Open `gold_price_prediction.ipynb` in Jupyter Notebook or VS Code
2. Ensure Python dependencies are installed (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`)
3. Run the notebook cells in order

## Notes

- The model drops the `Date` column and predicts `GLD` from the remaining numeric features.
- The notebook compares actual and predicted values visually to help understand model performance.
# Gold Price Prediction

This project uses historical gold market data to build a regression model that predicts gold prices. The notebook loads the dataset from `gld_price_data.csv`, inspects and visualizes the data, trains a `RandomForestRegressor`, and evaluates model performance using test data.

## Project Overview

- Load the gold price dataset from `gld_price_data.csv`
- Perform exploratory data analysis with summary statistics, missing value checks, and correlation analysis
- Visualize relationships using a heatmap and distribution plot
- Prepare the dataset by selecting features and the target variable
- Split the data into training and test sets
- Train a `RandomForestRegressor` model
- Evaluate the model using R² score and compare predicted values with actual gold prices

## Files

- `gold_price_prediction.ipynb` - main notebook with data loading, visualization, model training, and evaluation
- `gld_price_data.csv` - dataset used for training and testing

## How to Run

1. Open `gold_price_prediction.ipynb` in Jupyter Notebook or VS Code
2. Ensure Python dependencies are installed (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`)
3. Run the notebook cells in order

## Notes

- The model drops the `Date` column and predicts `GLD` from the remaining numeric features.
- The notebook compares actual and predicted values visually to help understand model performance.
