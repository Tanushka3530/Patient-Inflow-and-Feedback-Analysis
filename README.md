# Patient Inflow Forecasting and Feedback Analysis

## Project Overview

This project focuses on improving healthcare operations and patient care through data analytics and machine learning.

It analyzes historical patient admission data, forecasts future patient inflow, and evaluates patient feedback using sentiment analysis and machine learning techniques.

The project aims to support healthcare organizations in understanding admission trends, monitoring patient feedback, and making data-driven operational decisions.

## Key Features

- **Patient Data Analysis:** Analyze patient admission records and medical conditions.
- **Patient Inflow Forecasting:** Predict future patient admissions using LSTM.
- **ARIMA Forecasting:** Implement ARIMA as a time-series forecasting approach for comparison.
- **Sentiment Analysis:** Classify patient feedback into Positive, Negative, and Neutral categories using TextBlob.
- **Text Classification:** Apply TF-IDF and Random Forest for feedback classification.
- **Disease-wise Analysis:** Analyze patient inflow and feedback across different medical conditions.
- **Data Visualization:** Generate charts, graphs, pie charts, and heatmaps to understand healthcare trends.
- **30-Day Forecasting:** Generate future patient inflow predictions for different medical conditions.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Deep Learning | TensorFlow, Keras, LSTM |
| Time-Series Forecasting | ARIMA, Pmdarima |
| Sentiment Analysis | TextBlob |
| Machine Learning | Scikit-learn, Random Forest |
| Text Processing | TF-IDF |
| Environment | Google Colab |

## Project Workflow

1. Load and preprocess healthcare admission data.
2. Perform exploratory data analysis.
3. Analyze daily patient admission trends.
4. Develop an LSTM model for patient inflow forecasting.
5. Apply ARIMA forecasting for comparison.
6. Analyze patient feedback using TextBlob.
7. Extract text features using TF-IDF.
8. Train a Random Forest classification model.
9. Visualize disease-wise patient inflow and feedback patterns.
10. Generate 30-day patient inflow forecasts.

## Project Structure

```text
Patient-Inflow-and-Feedback-Analysis/
│
├── Patient_Inflow_and_Feedback_Analysis.ipynb
├── README.md
└── requirements.txt
```

## Installation

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

## Execution

1. Open the Jupyter Notebook in Google Colab.
2. Upload or connect the required healthcare CSV datasets.
3. Update the dataset file paths according to your Google Drive location.
4. Install the required dependencies.
5. Execute the notebook cells sequentially.
6. View the forecasting results, sentiment analysis, and visualizations.

## Dataset

The project uses healthcare admission records and patient feedback datasets.

The CSV datasets are not included in this repository. Use an appropriately licensed, de-identified dataset and configure its paths in your Google Colab environment.

## Future Enhancements

- Develop an interactive healthcare analytics dashboard.
- Improve forecasting accuracy through model optimization.
- Integrate real-time patient admission monitoring.
- Extend feedback analysis with advanced NLP techniques.

## Author

**Tanushka Kodale**

Information Technology Student

[GitHub Profile](https://github.com/)
