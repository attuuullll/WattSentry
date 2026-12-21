# WattSentry

> Machine Learning-based electricity consumption analytics and non-technical loss detection.

WattSentry is a machine learning project designed to analyse electricity consumption patterns, identify unusual usage behaviour, and support the detection of potential non-technical losses (such as electricity theft) in power distribution networks.

The project explores both **supervised learning** and **unsupervised anomaly detection**. It aims to turn raw smart-meter readings into useful predictions and interpretable insights.

> **Project status:** Work in progress. Model performance, supported features, and deployment details will be updated after implementation and evaluation.

---

## Table of Contents

- [Problem Statement](#-problem-statement)
- [Objectives](#-objectives)
- [Planned Features](#-planned-features)
- [Technology Stack](#-technology-stack)
- [Machine Learning Approach](#-machine-learning-approach)
- [Project Structure](#-project-structure)
- [Dataset](#-dataset)
- [Getting Started](#-getting-started)
- [Running the Project](#-running-the-project)
- [Evaluation](#-evaluation)
- [Explainability](#-explainability)
- [Limitations](#-limitations)
- [Future Improvements](#-future-improvements)

## ⚡ Problem Statement

Electricity distribution networks can experience **non-technical losses (NTL)** when electricity is consumed but not correctly measured, billed, or recorded. Unusual consumption patterns may indicate theft, meter tampering, faulty meters, or legitimate changes in customer behaviour.

Manually inspecting every consumer is difficult. WattSentry explores how machine learning can help prioritise suspicious consumption patterns for further investigation.

A model prediction is an indicator for review—not proof of electricity theft.

## 🎯 Objectives

- Analyse and understand electricity consumption data.
- Clean and prepare smart-meter or consumer-level datasets.
- Engineer useful consumption and time-based features.
- Classify potentially suspicious consumption patterns when labelled data is available.
- Detect unusual behaviour without labels using anomaly-detection techniques.
- Explain model predictions using feature importance and SHAP.
- Present results through an interactive dashboard.

## ✨ Planned Features

| Capability | Description |
|---|---|
| Data preprocessing | Handle missing values, duplicates, inconsistent readings, and outliers. |
| Exploratory analysis | Study consumption distributions, trends, seasonality, and customer segments. |
| Feature engineering | Create time-based, lag, rolling-statistic, and consumption-profile features. |
| Supervised detection | Train classification models when reliable labels are available. |
| Anomaly detection | Flag unusual consumption patterns using unsupervised methods. |
| Model comparison | Compare baseline and tree-based models using suitable validation. |
| Explainability | Inspect feature importance and SHAP explanations. |
| Dashboard | Explore predictions, flagged records, and consumption trends. |

Features will be marked as implemented once they are available in the repository.

## 🧰 Technology Stack

| Area | Tools |
|---|---|
| Language | Python |
| Data processing | NumPy, Pandas |
| Visualisation | Matplotlib, Seaborn, Plotly |
| Machine learning | Scikit-learn |
| Gradient boosting | XGBoost (optional model) |
| Anomaly detection | Isolation Forest, Local Outlier Factor |
| Explainable ML | SHAP |
| Dashboard | Streamlit |
| Development | Jupyter Notebook, Git, GitHub |

## 🧠 Machine Learning Approach

WattSentry is designed around two complementary approaches.

### 1. Supervised learning

If the dataset contains trustworthy labels (for example, normal and confirmed non-technical-loss cases), classification models can be trained to estimate the likelihood that a record belongs to a suspicious class.

Candidate models:

- Logistic Regression — interpretable baseline.
- Decision Tree and Random Forest — non-linear relationships.
- XGBoost — gradient-boosted decision trees.

### 2. Unsupervised anomaly detection

When labels are unavailable or incomplete, anomaly-detection methods can identify consumption patterns that differ from the learned baseline.

Candidate methods:

- Isolation Forest.
- Local Outlier Factor.
- Clustering-based customer profiling.

An anomaly is not necessarily theft. It may also reflect a faulty meter, a change in occupancy, seasonal behaviour, or a data-quality issue.

### 3. Model evaluation

The evaluation strategy will account for class imbalance and avoid data leakage. Where possible, validation will use a time-aware or consumer-aware split rather than relying only on a random split.

Planned metrics include:

- Precision, Recall, and F1-score.
- Confusion matrix.
- PR-AUC and ROC-AUC (where appropriate).
- False-positive rate.
- Anomaly-detection review rate.

No performance numbers are reported until experiments have been run.

## 📁 Project Structure

The repository may follow this structure as development progresses:

```text
WattSentry/
├── data/
│   ├── raw/                 # Original dataset (keep large/private data out of Git)
│   └── processed/           # Cleaned and transformed data
├── notebooks/
│   ├── 01_exploratory_data_analysis.ipynb
│   ├── 02_preprocessing_feature_engineering.ipynb
│   └── 03_model_experiments.ipynb
├── src/
│   ├── preprocessing.py
│   ├── features.py
│   ├── train.py
│   ├── evaluate.py
│   └── predict.py
├── app/
│   └── app.py               # Streamlit dashboard
├── models/                  # Saved model artifacts (if appropriate)
├── reports/                 # Evaluation outputs and plots
├── requirements.txt
├── .gitignore
└── README.md
```

Adjust this structure to match the files that actually exist in the repository.

## 📊 Dataset

The project requires electricity consumption data, ideally with:

- Consumer or meter identifier (anonymised where necessary).
- Timestamp or reading period.
- Energy consumption readings.
- Optional customer or meter metadata.
- Optional verified labels for non-technical losses.

Possible dataset sources to investigate include public smart-meter datasets and electricity-theft research datasets. Check each dataset's licence, permitted use, documentation, and label definitions before using it.

**Dataset note:** Do not commit private consumer information, credentials, or large raw datasets to this repository. Add download instructions or a data-access script where redistribution is not permitted.

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later.
- Git.
- A virtual environment.

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/wattsentry.git
cd wattsentry
```

Replace `<your-username>` with your GitHub username.

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If `requirements.txt` has not been created yet, install the packages as they are added to the implementation, then generate a pinned dependency list:

```bash
pip freeze > requirements.txt
```

## ▶️ Running the Project

Commands depend on which modules have been implemented. For example, once the Streamlit dashboard exists:

```bash
streamlit run app/app.py
```

For notebook-based experiments, launch Jupyter:

```bash
jupyter notebook
```

Update this section with the exact training, evaluation, and inference commands once those scripts are available.

## 📈 Evaluation

The project will compare multiple models against a simple baseline. Evaluation should include:

1. A documented train/validation/test split.
2. Preprocessing fitted only on training data.
3. Appropriate metrics for imbalanced classes.
4. Error analysis, especially false positives.
5. Comparison of supervised and unsupervised approaches where the data supports it.

Results, charts, and selected model details will be added here after experiments are completed.

## 🔍 Explainability

SHAP can be used to investigate which features influence a model's predictions. Explanations should be interpreted carefully: feature importance describes model behaviour and does not establish the cause of unusual consumption.

## ⚠️ Limitations

- Detection quality depends on dataset coverage, label quality, and representativeness.
- Unusual consumption does not automatically mean electricity theft.
- Models may perform differently across regions, seasons, consumer types, and meter technologies.
- False positives can lead to unnecessary inspections; predictions should support human review rather than automatic accusations.
- Results on historical data do not guarantee performance in a live distribution network.

## 🔮 Future Improvements

- Add time-series forecasting of consumer-level energy usage.
- Introduce consumer segmentation and behavioural baselines.
- Evaluate temporal and customer-wise validation strategies.
- Monitor data drift and model performance over time.
- Add model versioning and reproducible experiment tracking.
- Deploy an API and dashboard for batch inference.
- Investigate privacy-preserving learning approaches where suitable.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome. For substantial changes, open an issue first to discuss the proposed improvement.

## 📄 License

Choose and add a licence before distributing the project. Until a licence is added, the repository should not be assumed to permit reuse, modification, or redistribution.
