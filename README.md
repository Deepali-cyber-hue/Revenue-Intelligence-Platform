# Revenue Intelligence Platform

## Project Overview

This project analyzes customer orders from the Olist Brazilian E-Commerce Dataset to uncover insights related to:

* Order distribution across states
* Customer review scores
* Delivery performance
* Relationship between delivery time and customer satisfaction

The goal is to simulate a real-world business intelligence workflow using Python, SQL, and Tableau.

---

## Tech Stack

* Python
* Pandas
* NumPy
* SQL (SQLite)
* Tableau
* Jupyter Notebook

---

## Dataset

Source: Olist Brazilian E-Commerce Dataset

The dataset contains:

* Customer information
* Order information
* Delivery timestamps
* Customer reviews

After cleaning and preprocessing, the final dataset contained:

* 99,441 records
* 14 analytical features

---

## Data Processing

### Data Cleaning

* Removed duplicate records
* Handled missing values
* Converted timestamp columns to datetime format
* Created delivery-related metrics

### Feature Engineering

Created:

* delivery_days
* delivery_delay_days

---

## SQL Analysis

Business questions explored:

### 1. Which states generate the highest number of orders?

Result:

* São Paulo (SP) generated the highest order volume.

### 2. Which states have the highest average review score?

Result:

* AM, AP, and PR achieved the highest customer satisfaction scores.

### 3. Which states experience the fastest deliveries?

Result:

* SP showed the lowest average delivery time.

### 4. Does delivery speed impact customer reviews?

Result:

* Faster deliveries generally correspond to higher review scores.

---

## Tableau Dashboard

The dashboard contains:

### Order Volume by State

Visualizes order distribution across customer states.

### Average Review Score by State

Compares customer satisfaction across regions.

### Average Delivery Time by State

Shows delivery performance differences between states.

### Delivery Days vs Review Score

Highlights the relationship between delivery speed and customer satisfaction.

---

## Key Insights

1. São Paulo dominates overall order volume.
2. Faster delivery is associated with better customer reviews.
3. Northern and remote states generally experience longer delivery times.
4. Customer satisfaction decreases as delivery duration increases.

---

## Project Structure

Revenue-Intelligence-Platform/

├── Data

│ ├── raw

│ └── processed

│ └── final_df.csv

├── Notebooks

│ ├── 01_data_exploration.ipynb

│ ├── 02_data_cleaning.ipynb

│ └── 03_sql_analysis.ipynb

├── sql

│ └── business_queries.sql

├── tableau

│ ├── olist_dashboard.twbx

│ └── dashboard.twb

├── docs

│ └── data_understanding.png

├── README.md

└── requirements.txt
