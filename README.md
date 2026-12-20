# personal-trainer-pricing-analysis
Python-based exploratory data analysis of personal training pricing formats and website representation across the UK and USA (2026).
# Personal Trainer Pricing Analysis 2026 | UK vs USA

### Exploratory Data Analysis | Python | Business Intelligence | Market Research

An exploratory data analysis project examining personal training pricing formats across the United Kingdom and the United States. This project investigates pricing patterns, service formats, website representation and business insights using Python.

---

## Project Overview

Understanding how services are priced across different markets can help businesses make more informed pricing and positioning decisions.

This project analyses the **Personal Trainer Price Index 2026** dataset, comparing seven personal training service formats across the UK and USA.

The analysis focuses on understanding pricing distributions, identifying the highest and lowest priced service formats, examining website representation and translating numerical findings into practical business insights.

**Project Type:** Exploratory Data Analysis (EDA)  
**Industry:** Fitness and Personal Training  
**Markets:** United Kingdom and United States  
**Year:** 2026  
**Dataset Size:** 7 observations, 5 columns

---

## Business Objectives

The primary objectives of this analysis are:

1. Examine median prices across different personal training formats.
2. Identify the highest and lowest priced service categories.
3. Compare pricing distributions within each country.
4. Analyse website representation across coaching formats.
5. Calculate descriptive statistics, including mean, median and standard deviation.
6. Identify patterns and potential business opportunities.
7. Develop evidence-based business recommendations.

---

## Dataset Description

The dataset contains seven personal training service formats and five columns.

| Column | Description |
|---|---|
| `format` | Personal training service format |
| `uk_median_gbp` | Median UK price in GBP |
| `uk_sites` | UK website count for the format |
| `us_median_usd` | Median US price in USD |
| `us_sites` | US website count for the format |

### Dataset Source

Original dataset: Personal Trainer Price Index 2026

Researcher: Dan Salcumbe  
Publisher: Institute of Personal Trainers

- [Original Kaggle Dataset](https://www.kaggle.com/datasets/danielsalcumbe/personal-trainer-price-index-2026)
- [Original Research and Methodology](https://instituteofpersonaltrainers.com/blog/personal-trainer-price-index)

Dataset licence: CC BY 4.0. Please retain the original research attribution.

---

## Tools and Technologies

| Technology | Application |
|---|---|
| Python | Programming and analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Interactive analysis |

---

## Project Methodology

The analysis was conducted through the following stages:

### 1. Data Loading and Inspection
- Imported the CSV dataset using Pandas.
- Examined dataset dimensions and column names.
- Reviewed data types and statistical summaries.

### 2. Data Quality Assessment
- Checked missing values.
- Checked duplicate records.
- Reviewed numerical data types.
- Confirmed the dataset was suitable for the planned exploratory analysis.

### 3. Descriptive Statistical Analysis
Calculated:
- Mean
- Median
- Standard deviation
- Minimum and maximum
- Quartiles
- Price range

### 4. Pricing Analysis
- Identified the highest and lowest priced coaching formats.
- Compared median prices within each country.
- Examined pricing distributions using box plots.
- Calculated descriptive price differences.

### 5. Website Representation Analysis
- Examined website counts across seven service formats.
- Calculated format-level website representation percentages.
- Identified the most represented service categories in both markets.

### 6. Data Visualisation
Created visualisations using Matplotlib and Seaborn to communicate the findings.

---

## Key Findings

### 1. Highest and Lowest Priced Formats

| Coaching Format | UK Median | USA Median |
|---|---:|---:|
| 12-week online coaching package | £337.50 | $611.00 |
| Single group class | £7.00 | $15.00 |

The 12-week online coaching package has the highest reported median price in both markets, while the single group class has the lowest.

### 2. Descriptive Statistics

| Metric | UK (GBP) | USA (USD) |
|---|---:|---:|
| Mean | 135.08 | 229.37 |
| Median | 95.00 | 189.50 |
| Minimum | 7.00 | 15.00 |
| Maximum | 337.50 | 611.00 |
| Standard Deviation | 136.20 | 224.09 |
| Price Range | 330.50 | 596.00 |

These statistics describe each country's reported format-level prices. Monetary values are expressed in different currencies and should not be interpreted as direct economic comparisons.

### 3. Website Representation

The sum of format-level website counts is:

- UK: 154
- USA: 114

Monthly online coaching has the highest representation in both samples:

- UK: 25.97%
- USA: 33.33%

These percentages describe the composition of format-level website observations, not customer demand or market share.

---

## Business Insights and Recommendations

Based on the exploratory findings:

1. Monthly online coaching deserves further investigation because it has the highest website representation in both country samples.
2. Longer-term coaching packages represent a higher reported price point than single group classes.
3. Personal trainers could investigate different service and package structures when developing their pricing strategies.
4. Pricing comparisons should be made between similar service formats.
5. Further research using customer volumes, operating expenses and actual sales would be needed to assess profitability.

---

## Research Limitations

This analysis has several limitations:

- The dataset contains only seven aggregated observations.
- Prices represent format-level medians, not individual customer transactions.
- GBP and USD cannot be directly compared without currency conversion.
- Website counts across formats may overlap.
- Website representation does not establish market demand or market share.
- The dataset does not include operating costs, customer volumes or profitability.
- Findings should not be generalised to the entire personal training industry.

This project is exploratory and does not attempt to build a predictive machine-learning model.

---

## Repository Structure

```text
personal-trainer-pricing-analysis/
│
├── Personal_Trainer_Price_Analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── data/
    └── price_index_by_format_2026.csv
```

---

## How to Run This Project

### Prerequisites

- Python 3.x
- Jupyter Notebook

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Load the Dataset

Place the original CSV file inside the `data` directory and use:

```python
import pandas as pd

df = pd.read_csv("data/price_index_by_format_2026.csv")
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Personal_Trainer_Price_Analysis.ipynb` and execute the notebook cells.

---

## What I Learned

Through this project, I strengthened my practical understanding of:

- Data loading and inspection using Pandas.
- Data quality assessment.
- Descriptive statistics.
- DataFrame transformations using `melt()`.
- Aggregation, ranking and percentage calculations.
- Data visualisation using Matplotlib and Seaborn.
- Business interpretation of analytical findings.
- Documenting research methodology and limitations.

---

## Author

**Ramiz Saiyed**

Aspiring Data Analyst | Python | Data Analytics | Machine Learning

Interested in solving practical business problems through data analysis, statistical thinking and machine learning.

---

## Project Links

- GitHub Repository: This repository
- Original Dataset: [Kaggle Dataset](https://www.kaggle.com/datasets/danielsalcumbe/personal-trainer-price-index-2026)

---

*This project is developed for educational, analytical and portfolio purposes. Original dataset attribution is retained.*
