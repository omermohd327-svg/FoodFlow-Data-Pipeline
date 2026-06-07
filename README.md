#  FoodFlow: End-to-End Food Delivery Analytics & Delivery Time Prediction

Transforming raw food delivery data into actionable business insights and predictive intelligence through data validation, SQL analytics, visualization, and machine learning.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![SQL](https://img.shields.io/badge/SQLite-Database-green)
![ML](https://img.shields.io/badge/Machine%20Learning-PyTorch-orange)
![CI](https://github.com/omermohd327-svg/FoodFlow-Data-Pipeline/actions/workflows/python.yml/badge.svg)
---

#  Project Highlights

| Metric | Value |
|:---|---:|
| Dataset Size | **45,593 Records** |
| Invalid Records Identified | **91** |
| Data Pipeline Stages | **8** |
| Engineered Features | **5+** |
| SQL Business Queries | **6+** |
| Analytical Visualizations | **7** |
| Database | **SQLite** |
| Prediction Model | **PyTorch ANN** |

---

#  Project Overview

FoodFlow is an end-to-end food delivery analytics project built using a real-world delivery dataset. The project demonstrates the complete data lifecycle from raw data ingestion and quality checks to SQL-based business analytics and delivery time prediction.

The project focuses on solving practical business problems by combining **data engineering, analytics and machine learning** into a single workflow.

---

#  Project Workflow

```
Raw Dataset
     │
     ▼
Data Validation
     │
     ▼
Data Cleaning
     │
     ▼
Feature Engineering
     │
     ▼
SQLite Database
     │
     ▼
SQL Analytics
     │
     ▼
Data Visualization
     │
     ▼
Business Insights
     │
     ▼
Delivery Time Prediction
```

---

#  Tech Stack

| Category | Tools |
|:---|:---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Database | SQLite |
| Analytics | SQL |
| Visualization | Matplotlib |
| Machine Learning | Scikit-learn, PyTorch |
| Development | Git, GitHub |

---

#  Features

## Data Engineering

- Data quality assessment
- Missing value analysis
- Duplicate detection
- Invalid record validation
- Data cleaning

## Feature Engineering

- Age groups
- Rating categories
- Delivery speed classification
- Delivery distance calculation
- Distance categories

## Business Analytics

- SQLite integration
- SQL queries
- Delivery performance analysis
- Vehicle performance analysis
- Order pattern analysis

## Machine Learning

- Data preprocessing
- Feature scaling
- EDA
- Neural network implementation
- Delivery time prediction
- Model evaluation

---

#  Analytics Dashboard

## Delivery Distance Categories

![Distance Categories](images/distance_categories.png)

*Distribution of delivery distances across operational categories.*

---

## Vehicle Type vs Average Delivery Time

![Vehicle Analysis](images/vehicle_avg_time.png)

*Comparison of average delivery performance across vehicle types.*

---

## Delivery Partner Rating Distribution

![Rating Distribution](images/rating_distribution.png)

*Understanding delivery partner rating trends.*

---

## Feature Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

*Relationships between numerical features.*

---

#  Prediction Dashboard

## Training vs Validation Loss

![Loss Curve](images/loss_curve.png)

*Monitoring neural network learning performance.*

---

## Actual vs Predicted Delivery Time

![Actual vs Predicted](images/actual_vs_predicted.png)

*Comparing model predictions against actual delivery times.*

---

#  Key Results

- Processed and analyzed **45K+ delivery records**.
- Identified and Removed 91 invalid records across two quality checks(ratings + age validation).
- Cleaned and transformed raw operational data.
- Engineered analytical features for business intelligence.
- Built a SQLite-backed analytics pipeline.
- Executed SQL-based business analysis.
- Generated operational insights through visualization.
- Developed a neural network model for delivery time prediction.

---

#  Project Structure

```
FoodFlow-Data-Pipeline/

├── data/
│   ├── deliverytime.csv
│   └── cleaned_dataset.csv
│
├── database/
│   └── foodflow.db
│
├── notebooks/
│   ├── FoodFlow.ipynb
│   └── Delivery_Time_Prediction.ipynb
│
├── reports/
│   └── data_quality_report.csv
│
├── images/
│   ├── distance_categories.png
│   ├── vehicle_avg_time.png
│   ├── rating_distribution.png
│   ├── correlation_heatmap.png
│   ├── loss_curve.png
│   └── actual_vs_predicted.png
│
├── models/
│   └── delivery_model_base.pt
│   └── preprocessor.joblib
│
├── .github/
│   └── workflows/
│       └── python.yml
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

#  Skills Demonstrated

### Data Engineering

- Python
- Pandas
- NumPy
- SQLite
- SQL

### Data Analytics

- Data Validation
- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- Business Analytics

### Machine Learning

- Scikit-learn
- PyTorch
- Neural Networks
- Model Evaluation

### Development

- Git
- GitHub
- Agile Development
- CI/CD Awareness

---

#  Getting Started

## Clone the repository

```bash
git clone https://github.com/omermohd327-svg/FoodFlow-Data-Pipeline.git
cd FoodFlow-Data-Pipeline
```

## Install dependencies

```bash
pip install -r requirements.txt
```

## Run the notebooks

### Data Pipeline & Analytics

```
notebooks/FoodFlow.ipynb
```

### Delivery Time Prediction

```
notebooks/Delivery_Time_Prediction.ipynb
```

---


##  Author

**Mohammed Omer**

⭐ If you found this project useful, consider starring the repository!