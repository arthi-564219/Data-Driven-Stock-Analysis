# 📊 Data-Driven Stock Analysis

### Organizing, Cleaning, and Visualizing Market Trends

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-black?logo=github)](https://github.com/arthi-564219/Data-Driven-Stock-Analysis)
[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Dashboard-Streamlit-red?logo=streamlit)](https://streamlit.io/)
[![Power BI](https://img.shields.io/badge/Dashboard-Power%20BI-yellow)](https://powerbi.microsoft.com/)

---

## 📌 Project Overview

Data-Driven Stock Analysis is a data analytics project that analyzes historical NIFTY 50 stock market data from November 2023 to November 2024.

The project uses Python, Pandas, NumPy, MySQL, Streamlit, and Power BI to extract, clean, transform, analyze, and visualize stock market data.

It provides interactive dashboards and analytical reports to explore stock performance, market trends, volatility, sector-wise returns, and stock correlations.

### Key Features

- Top 10 stock gainers and losers
- Market overview and summary statistics
- Stock volatility analysis
- Cumulative returns analysis
- Sector-wise performance
- Stock correlation matrix and heatmap
- Monthly top 5 gainers and losers
- Interactive Streamlit dashboard
- Power BI dashboard with five report pages

---

## 🖥️ Dashboard Previews

### 1. Streamlit Dashboard

An interactive dashboard developed using Python, Pandas, MySQL, and Streamlit.

#### 🏠 Market Overview

![Streamlit Dashboard](streamlit_dashboard/streamlit_dashboard.png)

![Market Overview - Monthly Data](streamlit_dashboard/streamlit_market_overview_monthly_data.png)

![Market Overview - Sector Table](streamlit_dashboard/streamlit_market_overview_sector_table.png)

#### 📉 Stock Volatility

![Stock Volatility Chart](streamlit_dashboard/streamlit_volatility_chart.png)

![Stock Volatility Table](streamlit_dashboard/streamlit_volatility_table.png)

#### 📈 Cumulative Returns

![Cumulative Returns Chart](streamlit_dashboard/streamlit_cumulative_returns_chart.png)

![Cumulative Returns Table](streamlit_dashboard/streamlit_cumulative_returns_table.png)

#### 🏢 Sector Performance

![Sector Performance Chart](streamlit_dashboard/streamlit_sector_performance_chart.png)

![Sector Performance Table](streamlit_dashboard/streamlit_sector_performance_table.png)

#### 🔗 Stock Correlation

![Stock Correlation Heatmap](streamlit_dashboard/streamlit_stock_correlation_heatmap.png)

![Stock Correlation Matrix](streamlit_dashboard/streamlit_stock_correlation_matrix.png)

#### 📅 Monthly Gainers and Losers

![Monthly Gainers and Losers](streamlit_dashboard/streamlit_monthly_gainers_losers_chart.png)

![Monthly Analysis Data](streamlit_dashboard/streamlit_monthly_data.png)

---

### 2. Power BI Dashboard

An interactive Power BI report containing five pages for NIFTY 50 stock market analysis.

#### 📊 Dashboard Previews

**1. Stock Market Overview**

![Stock Market Overview](powerbi_dashboard/01_Stock_Market_Overview.png)

**2. Average Yearly Return by Sector**

![Average Yearly Return by Sector](powerbi_dashboard/02_Average_yearly_return_by_sector.png)

**3. Top 10 Volatility Stocks**

![Top 10 Volatility Stocks](powerbi_dashboard/03_Top_10_Volatility_Stocks..png)

**4. Cumulative Returns Comparison**

![Cumulative Returns Comparison](powerbi_dashboard/04_Cumulative_Returns_Comparison..png)

**5. NIFTY 50 Stock Correlation Heatmap**

![NIFTY 50 Stock Correlation Heatmap](powerbi_dashboard/05_NIFTY_50_Stock_Correlation_Heatmap..png)

---

## 🎯 Project Objectives

- Extract historical stock market data from YAML files.
- Clean and transform raw stock market data.
- Convert YAML data into structured CSV datasets.
- Organize data for 50 NIFTY 50 stocks.
- Store processed analytical data in MySQL.
- Calculate stock returns and market statistics.
- Identify top-performing and underperforming stocks.
- Analyze stock volatility and cumulative returns.
- Compare average yearly returns across sectors.
- Calculate correlations between stock movements.
- Identify monthly top 5 gainers and losers.
- Develop interactive dashboards using Streamlit and Power BI.

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Data Extraction | PyYAML |
| Database | MySQL |
| Database Connectivity | SQLAlchemy, PyMySQL |
| Interactive Dashboard | Streamlit |
| Business Intelligence | Power BI |
| Version Control | Git, GitHub |

---

## 📂 Dataset

- **Market:** NIFTY 50
- **Number of stocks:** 50
- **Analysis period:** November 2023 – November 2024
- **Data source:** [Project Dataset Folder](https://drive.google.com/drive/folders/1JH7DBYk1uSvkYCxoMA11EI5KM8uXJAI6?usp=sharing)

### Data Fields

- Date
- Ticker
- Open
- High
- Low
- Close
- Volume
- Month

---

## 🔄 Project Workflow

```text
Raw YAML Data
      |
      v
Data Extraction
      |
      v
Data Cleaning and Transformation
      |
      v
CSV Datasets for 50 Stocks
      |
      v
MySQL Database
      |
      v
Stock Market Analysis
      |
      +--------------------------+
      |                          |
      v                          v
Streamlit Dashboard         Power BI Dashboard
      |                          |
      v                          v
Interactive Analysis        Business Intelligence
```

---

## 📊 Key Analysis

### 1. Top 10 Gainers and Losers

Identifies and ranks stocks based on their returns to highlight the best and weakest performers.

### 2. Market Summary

Provides an overview of market performance, including stock counts, green and red stocks, average closing price, and trading volume.

### 3. Stock Volatility

Measures stock price fluctuations using daily returns and standard deviation.

**Daily Return Formula:**

```text
(Current Close - Previous Close) / Previous Close
```

### 4. Cumulative Returns

Analyzes stock performance over time and compares cumulative returns to identify top-performing stocks.

### 5. Sector-wise Performance

Groups stocks by sector and compares their average yearly returns using visualizations.

### 6. Stock Correlation

Uses Pandas correlation calculations to analyze relationships between stock price movements and displays the results through a correlation matrix and heatmap.

### 7. Monthly Gainers and Losers

Groups stock data by month and identifies the top five gainers and top five losers for each month.

---

## 🗄️ Database

The project uses MySQL to store processed stock market analysis results.

**Database:** `stock_analysis`

### Database Tables

| Table Name | Purpose |
|---|---|
| `stock_volatility` | Stock volatility and related market data |
| `top_5_cumulative_returns` | Cumulative return analysis |
| `sector_performance` | Sector-wise performance |
| `stock_correlation` | Stock correlation results |
| `monthly_gainers_losers` | Monthly top gainers and losers |

### Database Connectivity

- MySQL
- SQLAlchemy
- PyMySQL

MySQL must be installed and configured for database-connected features of the application to work.

---

## 📁 Project Structure

```text
Data_Driven_Stock_Analysis/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── Data_Driven_Stock_Analysis_Dashboard.pbix
│
├── data/
│   └── csv_files/
│       ├── nifty_50/
│       └── monthly_charts/
│
├── powerbi_dashboard/
│   ├── 01_Stock_Market_Overview.png
│   ├── 02_Average_yearly_return_by_sector.png
│   ├── 03_Top_10_Volatility_Stocks..png
│   ├── 04_Cumulative_Returns_Comparison..png
│   └── 05_NIFTY_50_Stock_Correlation_Heatmap..png
│
├── streamlit_dashboard/
│   ├── streamlit_dashboard.png
│   ├── streamlit_market_overview_monthly_data.png
│   ├── streamlit_market_overview_sector_table.png
│   ├── streamlit_volatility_chart.png
│   ├── streamlit_volatility_table.png
│   ├── streamlit_cumulative_returns_chart.png
│   ├── streamlit_cumulative_returns_table.png
│   ├── streamlit_sector_performance_chart.png
│   ├── streamlit_sector_performance_table.png
│   ├── streamlit_stock_correlation_heatmap.png
│   ├── streamlit_stock_correlation_matrix.png
│   ├── streamlit_monthly_gainers_losers_chart.png
│   └── streamlit_monthly_data.png
│
├── scripts/
│   ├── 01_read_companies.py
│   ├── 01_yaml_to_csv.py
│   ├── 02_read_csv.py
│   ├── 02_store_to_sql.py
│   ├── 03_calculate_returns.py
│   ├── 03_market_analytics.py
│   ├── 03_market_analytics_backup.py
│   ├── 04_moving_average.py
│   ├── 05_volatility.py
│   ├── 06_stock_summary.py
│   ├── 07_read_nifty.py
│   ├── 07_top_stocks.py
│   ├── 08_top_gainers_losers.py
│   ├── 09_market_summary.py
│   ├── 10_top_volatility.py
│   ├── 11_cumulative_return.py
│   ├── 12_sector_performance.py
│   ├── 13_stock_correlation.py
│   ├── 14_market_visualization.py
│   ├── 15_monthly_gainers_losers.py
│   ├── 16_monthly_gainers_losers_visualization.py
│   ├── 16_split_by_symbol.py
│   ├── 17_volatility_standard.py
│   ├── 18_stock_return.py
│   └── check_order.py
│
└── yaml_files/
    ├── 2023-10/
    ├── 2023-11/
    ├── 2023-12/
    ├── 2024-01/
    ├── 2024-02/
    ├── 2024-03/
    ├── 2024-04/
    ├── 2024-05/
    ├── 2024-06/
    ├── 2024-07/
    ├── 2024-08/
    ├── 2024-09/
    ├── 2024-10/
    └── 2024-11/
```

*Note: This structure highlights the main project files and directories. Python cache files are excluded from Git using `.gitignore`.*

---

## ⚙️ Installation and Setup

### Prerequisites

- Python
- MySQL
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/arthi-564219/Data-Driven-Stock-Analysis.git
```

### Step 2: Open the Project Folder

```bash
cd Data-Driven-Stock-Analysis
```

### Step 3: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 4: Configure MySQL

Install and configure MySQL, then set the required database connection details locally before running the application.

Do not upload database passwords or other secret credentials to GitHub.

### Step 5: Run the Streamlit Dashboard

```bash
python -m streamlit run app.py
```

Open the local URL displayed in the terminal. It is usually:

```text
http://localhost:8501
```

---

## 📦 Key Project Outputs

- Processed stock market CSV datasets
- Market summary and statistics
- Top 10 gainers and losers
- Stock volatility analysis
- Cumulative returns analysis
- Sector performance analysis
- Stock correlation matrix and heatmap
- Monthly gainers and losers
- Streamlit dashboard
- Power BI dashboard
- MySQL analytical tables

---

## 🎓 Skills Demonstrated

- Python programming
- Data extraction and cleaning
- Data transformation
- Exploratory data analysis
- Financial data analysis
- Statistical analysis
- Data visualization
- SQL and MySQL database management
- Dashboard development
- Streamlit application development
- Power BI reporting
- Git and GitHub

---

## 📌 Project Deliverables

- Processed stock market datasets
- Python analysis scripts
- MySQL database integration
- Streamlit dashboard
- Power BI dashboard
- Project documentation
- Public GitHub repository

---

## 💼 Business Use Cases

- Compare stock performance over a selected period.
- Review market-level statistics.
- Identify stocks with high volatility.
- Compare sector-wise performance.
- Explore relationships between stock price movements.
- Review monthly stock gainers and losers.

---

## 👤 Author

**Aarthi R**

B.Sc. Computer Science

[GitHub Repository](https://github.com/arthi-564219/Data-Driven-Stock-Analysis)

---

## ⚠️ Disclaimer

This project is developed for educational and data analytics purposes only. Historical stock market analysis is not financial or investment advice.
