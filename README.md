# Amazon Products Exploratory Data Analysis (EDA)

## 📖 Project Overview

This project presents an Exploratory Data Analysis (EDA) performed on an Amazon products dataset using Python.
The purpose of this project is to explore, clean, analyze, and visualize product data in order to understand pricing behavior, category distribution, and rating patterns.

The analysis transforms raw data into meaningful insights through statistical exploration and visual representation.
This project demonstrates practical data analysis skills including data preprocessing, visualization, and insight extraction.

---

## 🎯 Project Objectives

The main goals of this project are:

* Understand the structure of a real-world dataset
* Perform data cleaning and preprocessing
* Explore relationships between dataset features
* Analyze product pricing and category patterns
* Create visualizations to explain data behavior
* Extract useful insights from analysis results
* Present findings in a clear and professional format

---

## 📂 Dataset Description

The dataset contains information about Amazon products.
Each row represents a single product, while columns describe different product attributes such as:

* Product Name
* Product Category
* Price
* Rating
* Additional product-related attributes (if available)

The dataset was stored inside the **data** folder and loaded using the Pandas library for analysis.

---

## 🛠 Tools and Technologies Used

The project was developed using the following tools:

* Python
* Pandas (Data Analysis & Manipulation)
* Matplotlib (Data Visualization)
* Seaborn (Statistical Visualization)
* Jupyter Notebook
* Visual Studio Code (VS Code)

---

## 🧠 Project Workflow

### 1️⃣ Data Loading

The dataset was imported using Pandas:

```python
import pandas as pd
df = pd.read_csv("../data/AMAZON.csv")
```

Initial exploration steps included:

* Viewing first rows using `df.head()`
* Checking dataset dimensions using `df.shape`
* Understanding column types using `df.info()`
* Reviewing statistics using `df.describe()`

These steps helped understand the dataset before analysis.

---

### 2️⃣ Data Cleaning

Data preprocessing was performed to ensure reliable analysis results.

Cleaning steps included:

* Checking missing values using:

```python
df.isnull().sum()
```

* Removing or handling null values when necessary
* Ensuring correct data types
* Preparing columns for analysis

Data cleaning ensures accurate and meaningful analytical outcomes.

---

### 3️⃣ Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to discover patterns and relationships within the dataset.

Analysis included:

* Price distribution exploration
* Category frequency analysis
* Ratings behavior analysis
* Statistical summaries of numerical columns

EDA helps transform raw data into understandable information.

---

### 4️⃣ Data Visualization

Visualizations were created to clearly present insights:

* Histogram for price distribution
* Count plots for category comparison
* Charts for rating analysis

Visualization makes trends easier to interpret compared to raw numerical tables.

---

### 5️⃣ Insights and Findings

Key observations discovered during analysis:

* Most products fall within a medium price range.
* Certain categories contain significantly more products.
* Product ratings are generally high across the dataset.
* Visual analysis helped identify patterns quickly and clearly.

---

## 📊 Project Structure

```md
Amazon-EDA-Project
│
├── data/
│   └── AMAZON.csv
│
├── notebooks/
│   └── Amazon_EDA.ipynb
│
├── report/
│   └── Amazon_EDA_Report.pdf
│
├── README.md
└── requirements.txt
```

---

## ▶️ How to Run the Project

To reproduce the analysis:

1. Open the project folder using VS Code.
2. Install required libraries:

```python
pip install -r requirements.txt
```

3.Open the notebook:

```md
notebooks/Amazon_EDA.ipynb
```

4.Run all notebook cells sequentially to view the analysis and visualizations.

---

## ✅ Learning Outcomes

This project demonstrates the following skills:

* Working with real datasets
* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Data visualization techniques
* Insight extraction and interpretation
* Professional project organization

---

## 🚀 Future Improvements

Possible future enhancements include:

* Applying machine learning models
* Creating predictive analysis
* Building interactive dashboards
