
<div align="center">

<!-- Purple Data Science Identity -->
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=35&duration=3500&pause=1000&color=A78BFA&center=true&vCenter=true&width=800&height=65&lines=SALES+PREDICTION;PREDICTIVE+ANALYTICS;MACHINE+LEARNING+LAB" />

<br/>

<sub>DATA SCIENCE PROJECT / CODSOFT INTERNSHIP / TASK 04</sub>

<br/><br/>

<img src="https://img.shields.io/badge/PROJECT-SALES%20PREDICTION-7C3AED?style=for-the-badge&labelColor=17122B"/>
<img src="https://img.shields.io/badge/INTERNSHIP-CODSOFT-A78BFA?style=for-the-badge&labelColor=17122B"/>

<br/><br/>

<img src="https://skillicons.dev/icons?i=python,numpy,pandas,sklearn"/>

<br/>

**Forecasting product sales through advertising expenditure and machine learning.**

</div>

---

## 01 — Project Overview

Sales Prediction Using Python is a machine learning project developed as **Task 4 of the CodSoft Data Science Internship**.

The project explores the relationship between advertising expenditure and product sales across three major advertising channels:

- Television (TV)
- Radio
- Newspaper

Using regression algorithms, the project predicts sales based on advertising budgets and compares different models to identify the best-performing approach.

The objective is to transform advertising data into predictive insights that can support business decision-making.

---

## 02 — Dataset Intelligence

<sub>DATASET PROFILE / ADVERTISING ANALYTICS</sub>

| Dataset Attribute | Details |
|:---|:---|
| Dataset | `advertising.csv` |
| Records | 200 |
| Features | 3 |
| Total Columns | 4 |
| Missing Values | 0 |
| Target | Sales |

### Feature Description

| Feature | Description |
|:---|:---|
| `TV` | TV advertising expenditure ($000) |
| `Radio` | Radio advertising expenditure ($000) |
| `Newspaper` | Newspaper advertising expenditure ($000) |
| `Sales` | Product sales (target variable) |

### Statistical Overview

| Feature | Minimum | Maximum | Mean |
|:---|---:|---:|---:|
| TV | 0.7 | 296.4 | 147.04 |
| Radio | 0.0 | 49.6 | 23.26 |
| Newspaper | 0.3 | 114.0 | 30.55 |
| Sales | 1.6 | 27.0 | 15.13 |

---

## 03 — Machine Learning Pipeline

<sub>FROM RAW DATA TO PREDICTIVE INTELLIGENCE</sub>

```mermaid
flowchart TD
    A(["📂 Advertising Dataset"]) --> B["📥 Data Loading"]
    B --> C["🔍 Data Quality Check"]
    C --> D["📊 Exploratory Data Analysis"]
    D --> E["⚙️ Feature & Target Selection"]
    E --> F["✂️ Train-Test Split (80:20)"]

    F --> G["📈 Linear Regression"]
    F --> H["🌳 Random Forest"]
    F --> I["⚡ Gradient Boosting"]

    G --> J["📊 Model Evaluation"]
    H --> J
    I --> J

    J --> K["MAE · RMSE · R² · Cross-Validation"]
    K --> L["🏆 Model Comparison"]
    L --> M(["🔮 Sales Prediction"])

    style A fill:#312e81,color:#fff,stroke:#a78bfa
    style L fill:#6d28d9,color:#fff,stroke:#c4b5fd
    style M fill:#4c1d95,color:#fff,stroke:#c4b5fd
```

---

## 04 — Exploratory Data Analysis

<sub>UNDERSTANDING ADVERTISING PATTERNS</sub>

The dataset was explored using statistical analysis and visualizations to understand how different advertising channels relate to product sales.

### Analysis Performed

- TV advertising vs Sales scatter plot with trend line.
- Radio advertising vs Sales scatter plot with trend line.
- Newspaper advertising vs Sales scatter plot with trend line.
- Sales distribution histogram.
- Correlation heatmap.
- Average advertising expenditure by channel.

### Visualization Gallery

<div align="center">

**EDA Analysis — Six Visualizations**

<img src="eda_sales.png" width="95%" alt="Sales EDA visualization"/>

<sub>File: eda_sales.png</sub>

</div>

---

## 05 — Regression Models

<sub>MODEL DEVELOPMENT / PERFORMANCE COMPARISON</sub>

Three regression algorithms were trained and evaluated.

| Model | MAE | RMSE | R² Score | CV R² |
|:---|---:|---:|---:|---:|
| Linear Regression | 1.2748 | 1.7052 | 0.9059 | 0.8954 |
| Random Forest | 0.9180 | 1.1989 | 0.9535 | 0.9417 |
| **Gradient Boosting** | **0.8301** | **1.1204** | **0.9594** | 0.9386 |

<sub>CV R² represents the mean score from 5-fold cross-validation.</sub>

### Model Performance Comparison

```mermaid
xychart-beta
    title "R² Score Comparison"
    x-axis ["Linear Regression", "Random Forest", "Gradient Boosting"]
    y-axis "R² Score" 0.85 --> 1.0
    bar [0.9059, 0.9535, 0.9594]
```

### 🏆 Best Performing Model

<div align="center">

<img src="https://img.shields.io/badge/BEST%20MODEL-GRADIENT%20BOOSTING-7C3AED?style=for-the-badge&labelColor=17122B"/>

# 95.94%

**R² Score**

Model explains approximately 95.9% of the variation in sales on the test dataset.

</div>

Gradient Boosting achieved the highest test R² score and lowest MAE and RMSE among the three models.

---

## 06 — Understanding Evaluation Metrics

| Metric | Explanation | Ideal Direction |
|:---|:---|:---:|
| MAE | Average absolute prediction error | ↓ Lower |
| RMSE | Penalizes larger prediction errors | ↓ Lower |
| R² | Explains variance in the target variable | ↑ Higher |
| CV R² | Average R² across five validation folds | ↑ Higher |

These metrics provide a broader understanding of prediction quality rather than relying on a single performance measure.

---

## 07 — Sample Predictions

<sub>TESTING THE MODEL WITH NEW ADVERTISING BUDGETS</sub>

| TV ($000) | Radio ($000) | Newspaper ($000) | Predicted Sales |
|---:|---:|---:|---:|
| 200 | 40 | 30 | **20.28** |
| 150 | 20 | 15 | **13.83** |
| 50 | 10 | 5 | **10.02** |
| 100 | 30 | 20 | **14.23** |

These examples demonstrate how the trained model estimates sales using different advertising expenditure combinations.

---

## 08 — Model Results Visualization

<div align="center">

**Model Evaluation Dashboard**

<img src="model_results_sales.png" width="95%" alt="Model results and comparison charts"/>

<sub>Actual vs Predicted · R² Comparison · Feature Importance</sub>

</div>

---

## 09 — Key Findings

<sub>DATA-DRIVEN OBSERVATIONS</sub>

**01 / Television Advertising**

TV advertising has the strongest predictive contribution to sales among the three advertising channels.

**02 / Radio Advertising**

Radio advertising demonstrates a moderate positive relationship with sales.

**03 / Newspaper Advertising**

Newspaper advertising has the weakest predictive contribution among the available features.

**04 / Model Performance**

Gradient Boosting delivered the best test-set performance with an R² score of 0.9594.

### Business Perspective

The results suggest that businesses should investigate the potential of TV and radio advertising when allocating marketing budgets.

However, feature importance and predictive relationships do not establish causal effects. Actual budget decisions should also consider campaign costs, profit margins, and further validation.

---

## 10 — Technology Stack

<div align="center">

| Technology | Application |
|:---|:---|
| Python 3 | Core programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Regression and evaluation |

<br/>

<img src="https://skillicons.dev/icons?i=python,numpy,pandas,sklearn,vscode,github"/>

</div>

---

## 11 — Project Structure

```text
CodSoft-Task4-SalesPrediction/
│
├── advertising.csv
│
├── sales_prediction.py
│
├── eda_sales.png
│
├── model_results_sales.png
│
└── README.md
```

---

## 12 — Installation & Execution

### Step 01 — Clone Repository

```bash
git clone https://github.com/jahangir-zahid/CodSoft-Task4-SalesPrediction.git
```

### Step 02 — Navigate to Project

```bash
cd CodSoft-Task4-SalesPrediction
```

### Step 03 — Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Step 04 — Execute the Project

```bash
python sales_prediction.py
```

---

## 13 — Skills Demonstrated

- Data Cleaning and Preparation
- Exploratory Data Analysis
- Statistical Analysis
- Regression Modeling
- Model Evaluation
- Cross-Validation
- Feature Importance Analysis
- Data Visualization
- Predictive Analytics

---

## 14 — Internship Information

<div align="center">

<img src="https://img.shields.io/badge/CODSOFT-DATA%20SCIENCE%20INTERNSHIP-7C3AED?style=for-the-badge&labelColor=17122B"/>

**Task 04 — Sales Prediction Using Python**

</div>

This project was completed as part of the CodSoft Data Science Internship, providing practical experience in developing and evaluating machine learning regression models.

---

## 15 — Developer

<div align="center">

### JAHANGIR ALI

*Data Science Enthusiast | Aspiring Machine Learning Engineer*

<br/>

<a href="https://github.com/jahangir-zahid">
<img src="https://img.shields.io/badge/GitHub-Visit%20Profile-242038?style=for-the-badge&logo=github"/>
</a>

<a href="https://www.linkedin.com/in/jahangir-ali-51b8a036b/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

</div>

---

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=600&lines=Predict+with+Data.;Learn+through+Experimentation.;Build+with+Machine+Learning."/>

<br/><br/>

<sub>CODSOFT DATA SCIENCE INTERNSHIP · TASK 04</sub>

<br/>

⭐ If you find this project useful, consider giving it a star!

</div>
