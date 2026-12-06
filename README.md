# Car Price Prediction

This project explores different regression techniques to analyze vehicle characteristics and predict car prices.

## Models

- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression (Degrees 2–5)
- Power Regression
- Exponential Regression
- Logarithmic Regression
- Sigmoid Regression

## Evaluation Metrics

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- text-to-num
- ML-Tools (custom library)

## Dataset

The project uses the Car Price Assignment dataset.

- [Dataset – Kaggle](https://www.kaggle.com/datasets/hellbuoy/car-price-prediction)
- Number of observations: 205
- Number of features: 26
- Target variable: `price`

## Project Structure

- `Car_Price_Prediction.ipynb`: Main project notebook
- `CarPrice_Assignment.csv`: Dataset
- `requirements.txt`: Required Python libraries
- `.gitignore`: Files excluded from version control
- `README.md`: Project documentation

## Installation

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy text-to-num
```

Install the custom ML-Tools library:

```bash
pip install git+https://github.com/Farid-Dev-13/ML-Tools.git
```

## Note

This project is an educational exercise. The models are evaluated using a single train-test split, so their results should not be interpreted as a guarantee of real-world prediction accuracy.
