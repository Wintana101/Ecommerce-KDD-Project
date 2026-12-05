# E-Commerce Data Analysis and Customer Segmentation

## Project Overview

This project analyzes the Brazilian Olist E-Commerce dataset to understand sales performance, customer purchasing patterns, seller performance, and delivery operations.

It also applies the K-Means clustering algorithm to identify groups of products based on price and freight value.

## Business Analysis

The project investigates seven business questions:

1. What are the monthly sales trends?
2. Which products and categories generate the highest sales?
3. Which customer locations have the most orders?
4. Which sellers contribute the most to sales?
5. What is the average delivery time?
6. How frequently are orders delivered late?
7. What is the order cancellation rate?

## Machine Learning: K-Means Clustering

K-Means clustering is used to group order items based on:

- Product price
- Freight value

The project uses Min-Max scaling, a random sample of 25,000 records, and silhouette scores to evaluate different cluster counts.

The final model uses three clusters to identify different price and freight-value patterns.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

```text
Ecommerce-KDD-Project/
│
├── Dataset/
│   ├── olist_customers_dataset.csv
│   ├── olist_orders_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_products_dataset.csv
│   └── olist_sellers_dataset.csv
│
├── Dec_3_K_Means_Clustering.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Open `Dec_3_K_Means_Clustering.ipynb`.
5. Run the notebook cells from beginning to end.

## Dataset Source

Brazilian E-Commerce Public Dataset by Olist.

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Project Purpose

This project demonstrates practical applications of data analysis, data preprocessing, visualization, business intelligence, and unsupervised machine learning.