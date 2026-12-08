# Customer Segmentation and Behavioral Pattern Analysis

A customer behavioral analysis project that applies **RFM (Recency, Frequency, Monetary)** analysis and **K-Means Clustering** to identify customer segments based on their purchasing behavior. The project also includes an interactive dashboard built with Streamlit for exploring customer segmentation results.

## Project Overview

Understanding customer purchasing behavior is essential for developing effective marketing strategies and improving customer retention. This project analyzes historical retail transactions to identify distinct customer groups based on their transaction recency, purchase frequency, and monetary value.

The resulting customer segments can help businesses identify high-value customers, understand purchasing patterns, and develop more targeted marketing strategies.

## Objectives

- Analyze customer purchasing behavior using transaction data.
- Perform exploratory data analysis (EDA) to understand transaction patterns.
- Build customer-level features using RFM analysis.
- Apply K-Means clustering to identify customer segments.
- Evaluate clustering performance using internal validation metrics.
- Develop an interactive Streamlit dashboard to visualize segmentation results.

## Dataset

**Online Retail Dataset**

The dataset contains historical transactions from a UK-based online retail business.

| Feature | Description |
|---|---|
| InvoiceNo | Transaction invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Quantity of products purchased |
| InvoiceDate | Transaction date and time |
| UnitPrice | Price per product |
| CustomerID | Customer identification number |
| Country | Customer's country |

## Methodology

### 1. Exploratory Data Analysis

EDA is performed to understand transaction characteristics and customer purchasing patterns through data visualizations, including:

- Transaction distribution by country.
- Product sales distribution.
- Quantity and unit price distributions.
- Monthly transaction trends.
- Customer purchase frequency.
- Customer spending distribution.

### 2. Data Cleaning

The preprocessing stage includes:

- Removing duplicate records.
- Handling missing customer identifiers.
- Excluding cancelled transactions.
- Removing invalid unit prices.
- Converting transaction dates into datetime format.

### 3. Feature Engineering

Transaction-level data is transformed into customer-level features.

| Feature | Description |
|---|---|
| Recency | Number of days since the customer's last purchase |
| Frequency | Total number of unique transactions |
| Monetary | Total customer spending |
| TotalQuantity | Total quantity of products purchased |
| UniqueProducts | Number of distinct products purchased |
| AvgOrderValue | Average spending per transaction |
| AvgItemsPerOrder | Average quantity per transaction |
| CustomerTenure | Duration between first and last purchase |

### 4. Feature Preparation

RFM features are selected for clustering:

- Recency
- Frequency
- Monetary

Log transformation using `np.log1p()` is applied to Frequency and Monetary to reduce right-skewness.

`RobustScaler` is then used to scale the features and reduce sensitivity to extreme values.

### 5. Customer Segmentation

K-Means clustering is applied to group customers based on their RFM characteristics.

The optimal number of clusters is explored using:

- Elbow Method
- Silhouette Score

The selected configuration uses **3 clusters**, with a Silhouette Score of **0.4220**.

### 6. Model Evaluation

Clustering performance is evaluated using:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index
- Cluster distribution
- Customer profiling

Customer profiling uses the original customer-level features to interpret the behavioral characteristics of each cluster.

## Dashboard

An interactive dashboard built with Streamlit provides:

- Customer segmentation overview.
- Customer distribution by cluster.
- Monetary and purchase frequency analysis.
- Customer behavior visualization.
- Customer profiling.
- Customer-level segmentation details.

## Tech Stack

- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly
- **Machine Learning:** Scikit-learn
- **Dashboard:** Streamlit

## Project Structure

```text
customer-segmentation/
│
├── data/
│   └── customer_segmentation_result.csv
│
├── notebooks/
│   └── customer_behavorial.ipynb
│
├── dashboard/
│   └── app.py
│
├── requirements.txt
└── README.md
```

## Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/USERNAME/customer-segmentation.git
cd customer-segmentation
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate the environment:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Streamlit dashboard**

```bash
streamlit run dashboard/app.py
```

The dashboard will be available at:

```text
http://localhost:8501
```

## Deployment

The dashboard is designed to be deployed using **Streamlit Community Cloud** with a GitHub repository.

## Project Status

Completed: customer-level feature engineering, RFM-based clustering, and initial dashboard implementation.

