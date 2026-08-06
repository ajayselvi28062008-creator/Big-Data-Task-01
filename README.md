# Big Data Analytics (BDA) - Task 1
## Data Preprocessing and Exploratory Data Analysis (EDA) using the Sample Superstore Dataset

---

## Project Description

This project was developed as **Task 1** for the **Big Data Analytics (BDA)** course.

The objective of this task is to perform **Data Preprocessing** and **Exploratory Data Analysis (EDA)** on the **Sample Superstore Dataset** using Python. The project demonstrates how to load a dataset, inspect its structure, clean and transform data, create new features, and visualize business insights through charts.

---

## Objectives

- Load the Sample Superstore dataset.
- Explore the dataset structure.
- Perform statistical analysis.
- Convert date columns into datetime format.
- Create a new feature called **Delivery Days**.
- Check for missing values.
- Analyze sales based on product categories.
- Visualize data using graphs.
- Understand business insights from the dataset.

---

## Software & Libraries Used

### Software
- Google Colab
- Jupyter Notebook

### Programming Language
- Python 3

### Python Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Project Files

```
Task_1_BDA
│
├── Task_1_BDA.ipynb
├── task_1_bda.py
├── samplesuperstore.csv
└── README.md
```

---

## Dataset

**Dataset Name:** Sample Superstore Dataset

The dataset contains information about:

- Orders
- Customers
- Products
- Categories
- Sales
- Profit
- Quantity
- Shipping Details
- Regions

---

## Implementation Steps

### Step 1
Import the required Python libraries.

### Step 2
Load the Sample Superstore dataset using Pandas.

### Step 3
Display the first few rows of the dataset.

### Step 4
Understand the dataset using `info()`.

### Step 5
Generate statistical information using `describe()`.

### Step 6
Convert **Order Date** and **Ship Date** into datetime format.

### Step 7
Create a new column named **Delivery Days** by calculating the difference between Ship Date and Order Date.

### Step 8
Display the unique product categories.

### Step 9
Check for missing values in the dataset.

### Step 10
Calculate total sales for each product category.

### Step 11
Visualize category-wise sales using a Bar Chart.

### Step 12
Visualize sales distribution using a Histogram.

---

## Visualizations

### Sales by Category
- Bar Chart
- Displays total sales for each product category.

### Sales Distribution
- Histogram
- Shows the distribution of sales values across all orders.

---

## Features

- Data Loading
- Data Exploration
- Data Preprocessing
- Date Conversion
- Feature Engineering
- Missing Value Analysis
- Category-wise Sales Analysis
- Data Visualization

---

## Expected Output

- Dataset Preview
- Dataset Information
- Statistical Summary
- Delivery Days Calculation
- Missing Value Report
- Category-wise Sales Summary
- Sales by Category Chart
- Sales Distribution Histogram

---

## Learning Outcomes

After completing this task, we can:

- Understand the structure of a dataset.
- Perform basic data preprocessing.
- Convert data into suitable formats.
- Create new features from existing data.
- Perform exploratory data analysis.
- Generate meaningful visualizations.
- Interpret business insights from data.

---

## Future Scope

- Profit Analysis
- Region-wise Sales Analysis
- Monthly Sales Trend Analysis
- Customer Segmentation
- Correlation Analysis
- Interactive Dashboard using Power BI or Tableau

---

## How to Run

1. Install the required Python libraries.

```
pip install pandas numpy matplotlib seaborn
```

2. Open **Task_1_BDA.ipynb** in Google Colab or Jupyter Notebook.

3. Keep the **samplesuperstore.csv** dataset in the same working directory.

4. Run all the cells sequentially.

---

## Conclusion

This project successfully demonstrates the fundamentals of **Data Preprocessing** and **Exploratory Data Analysis (EDA)** using the Sample Superstore Dataset.
Through data exploration, feature engineering, and visualization, the project provides meaningful insights into sales performance and serves as a foundation for 
advanced Big Data Analytics tasks.
