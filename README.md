# AI-Based Predictive House Price Estimation

A Streamlit web application that uses machine learning models to predict house prices based on the Ames Housing dataset. The app features XGBoost and Linear Regression models, automatically selecting the best performing model for predictions.

## Features

- **Interactive Web Interface**: Built with Streamlit for easy user interaction
- **Machine Learning Models**: Supports XGBoost and Linear Regression
- **Automatic Model Selection**: Chooses the best model based on RMSE performance
- **Data Analysis Script**: Command-line tool for dataset exploration and baseline modeling
- **Docker Support**: Containerized deployment for easy setup
- **Feature Engineering**: Handles categorical encoding and missing value imputation

## Project Structure

```
.
├── app.py                 # Main Streamlit application
├── analyze.py             # Data analysis and baseline modeling script
├── data.csv               # Ames Housing dataset
├── requirements.txt       # Python dependencies
├── Dockerfile             # Docker container configuration
├── docker-compose.yml     # Docker Compose setup
└── README.md             # This file
```

## Installation

### Local Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd PA
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Docker Installation

1. Build and run with Docker Compose:
   ```bash
   docker-compose up --build
   ```

   The app will be available at `http://localhost:8501`

## Usage

### Running the Web App

```bash
streamlit run app.py
```

Navigate to the provided URL (usually `http://localhost:8501`) in your browser.

### Data Analysis

Run the analysis script to explore the dataset and train baseline models:

```bash
python analyze.py
```

This will:
- Display dataset statistics
- Show missing value analysis
- Generate price distribution plots
- Train LightGBM baseline model (if available)
- Display feature importance

## Dataset

The application uses the Ames Housing dataset (`data.csv`), which contains information about residential properties in Ames, Iowa. The target variable is `SalePrice` (house price).

Key features include:
- Numerical: bedrooms, bathrooms, square footage, etc.
- Categorical: neighborhood, house style, quality ratings, etc.

## Models

- **XGBoost**: Gradient boosting algorithm for superior performance
- **Linear Regression**: Baseline linear model
- **LightGBM**: Used in analysis script for baseline and feature importance

## Requirements

- Python 3.11+
- Dependencies listed in `requirements.txt`:
  - streamlit
  - pandas
  - numpy
  - scikit-learn
  - xgboost
  - lightgbm
  - matplotlib
  - seaborn

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source. Please check the license file for details.