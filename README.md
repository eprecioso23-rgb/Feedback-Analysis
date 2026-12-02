# Capstone 1: Interactive Data Mining Dashboard

> A Streamlit-based dashboard for exploring, clustering, and predicting from tabular data.

**Author:** _Your Name_
**Course / Program:** _Your Program_
**Adviser:** _Adviser's Name_
**Year:** 2026

---

## 1. Project Overview

_Briefly describe the problem your capstone addresses, who the users are, and why a data mining dashboard helps them._

### Objectives
1. Provide an interactive way to explore and clean a dataset.
2. Discover hidden groups in the data using clustering.
3. Predict an outcome of interest using a supervised model.
4. Allow results to be exported for reporting.

## 2. Features

| Module | Description |
|---|---|
| Data loading | Upload CSV or Excel files, or use built-in demo data |
| Cleaning | Remove duplicates, fill missing values |
| EDA | Histograms, category charts, correlation heatmap, scatter explorer |
| Clustering | K-Means with elbow chart, silhouette score, PCA view |
| Prediction | Random Forest classification or regression with feature importance |
| Export | Download the processed data as CSV |

## 3. Tech Stack

- Python 3.10+
- Streamlit (web interface)
- pandas, NumPy (data handling)
- scikit-learn (clustering and prediction)
- Plotly (interactive charts)

## 4. Project Structure

```
capstone1-dashboard/
├── dashboard.py        # Main Streamlit application
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
├── .gitignore
└── data/               # Place your datasets here (not tracked if large/private)
```

## 5. Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/capstone1-dashboard.git
cd capstone1-dashboard

# 2. (Recommended) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

## 6. Usage

```bash
streamlit run dashboard.py
```

Then open the local URL shown in the terminal (usually http://localhost:8501).

1. Upload your dataset in the sidebar (or use the demo data).
2. Choose cleaning options and filters.
3. Explore the **Overview**, **EDA**, **Clustering**, and **Prediction** tabs.
4. Download results from the **Data & Export** tab.

## 7. Dataset

_Describe your dataset: source, number of records, key columns, and any privacy considerations._

| Column | Type | Description |
|---|---|---|
| _example_col_ | numeric | _what it means_ |

## 8. Methodology

1. **Data collection:** _source and method_
2. **Preprocessing:** duplicate removal, missing-value imputation (median/mode), encoding of categorical variables
3. **Exploratory analysis:** distributions, correlations
4. **Modeling:** K-Means (unsupervised), Random Forest (supervised)
5. **Evaluation:** silhouette score; accuracy, confusion matrix, R², MAE

## 9. Results

_Add screenshots of the dashboard and summarize key findings here._

```
![Overview](docs/overview.png)
```

## 10. Limitations and Future Work

- _e.g., limited dataset size_
- _e.g., add time-series forecasting or association rule mining_

## 11. License

This project is for academic purposes. Add a license (e.g., MIT) if you plan to share it publicly.
