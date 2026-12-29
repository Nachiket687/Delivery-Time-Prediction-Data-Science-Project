# Delivery Time Prediction Using Data Science

## Business Question

Can we predict food delivery times accurately enough to provide customers with reliable estimated delivery times?

## Answer in Short

Our delivery-time prediction model achieved an average absolute error of **4.8 minutes** on 400 test deliveries, compared with 8.6 minutes for a simple average baseline.

## Data

The dataset contains 2,000 made-up food delivery records covering January to June 2026.

Each row represents one delivery and includes:
- Delivery ID
- Order time
- Delivery zone
- Distance
- Weather
- Traffic level
- Number of items
- Vehicle type
- Actual delivery time

Weather information is missing in 53 records and traffic information in 40 records.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Machine Learning

## Run It

1. Download or clone this repository.
2. Open the notebook in Google Colab or Jupyter.
3. Upload `ds_delivery_times_v1.csv` alongside the notebook.
4. Install the required packages:

```bash
pip install -r requirements.txt
```

5. Run all notebook cells from top to bottom.

## Results

| Metric | Result |
|---|---:|
| Total deliveries | 2,000 |
| Training deliveries | 1,600 |
| Testing deliveries | 400 |
| Model MAE | 4.8 minutes |
| Baseline MAE | 8.6 minutes |
| Error reduction | Approximately 44% |

## Key Findings

- The prediction model performs better than the simple average baseline.
- Prediction errors are higher during heavy rain and in the Old City.
- The model needs additional information about restaurant waiting time and road conditions.

## Recommendation

Use wider delivery-time estimates during heavy rain and in the Old City. Collect additional real-world delivery data to improve prediction accuracy.

## Limitations

- The dataset contains made-up practice data.
- Heavy-rain test samples are limited.
- Restaurant waiting time and road closures are not included.
- The model should not be used to rate or penalise delivery riders.

## Project Files

| File | Description |
|---|---|
| README.md | Project documentation |
| requirements.txt | Python dependencies |
| ds_delivery_times_v1.csv | Delivery dataset |
| Task_3_Delivery_Time_Model.ipynb | Model development |
| Task_6_Model_Explainability.ipynb | Model explainability and error analysis |
| Task_7_Slide_Charts.ipynb | Presentation charts |
| charts/ | Exported presentation charts |

## Project Status

Completed as part of the Workora Data Science Internship Tasks.
