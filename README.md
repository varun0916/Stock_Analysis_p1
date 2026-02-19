Stock Analysis Project
-----------------------------

This project analyzes historical stock data for AAPL, MSFT, and GOOG to identify trading patterns, evaluate performance, and generate insights using Python, Pandas, and MySQL.

Features:
-------------

Loads and cleans stock price CSV data (date, symbol, open/high/low/close/volume).

Computes daily returns, UP/DOWN trends, 7/30-day moving averages.

Data quality checks: fills missing lows/highs, ensures high >= open/close >= low.

Technical analysis: volatility (std dev), volume-price correlation, best performer by avg returns.

Visualizations: closing price trends, volatility bars.

ETL pipeline loads cleaned data to MySQL stockprices table.
​

Files
---------

      File	                              Description
aapl_stock_prices.csv	              AAPL historical data (~6000 rows).
​
msft_stock_prices.csv	              MSFT historical data (~6000 rows).
​
goog_stock_prices.csv	              GOOG historical data (~6000 rows).
​
Varun_Stock_Analysis_p1.ipynb	      Main Jupyter notebook: ETL, analysis, plots.
​
mysql_ddl.sql	                      Creates stockdb database and stockprices table with index.
​
Problem-Statement-Stock-Analysis.txt  Requirements: trends, volatility, correlations, insights.
​
Stock-Analysis-P1.docx	              Project overview, objectives, tools (Pandas, Matplotlib, SQL).

​
Prerequisites:
------------------

Python 3.10+ with Pandas, NumPy, Matplotlib/Seaborn, SQLAlchemy (mysql-connector-python).

MySQL server (localhost:3306, user: root, pass: Root, db: stockdb).
​

Quick Start:
-----------------

1. Run mysql_ddl.sql to setup database.
​
2. Open Varun_Stock_Analysis_p1.ipynb in Jupyter/VSCode.

3. Execute cells: loads CSVs, cleans/transforms, analyzes, visualizes, loads to MySQL.

   Combines ~18k rows across stocks (2020-2036).
​
4.View outputs: plots (closing trends, volatility), tables (volatility, correlations).
​

Key Insights Generated:
--------------------------

Volatility: AAPL highest std dev of returns (~59%).
​
Best Performer: AAPL avg daily return ~177% (data-specific).
​
Correlations: Low volume-return corr (AAPL +0.019).
​
No abnormal volume spikes detected.
​

Technologies:
----------------
Backend:         Python (Pandas/NumPy), SQL (MySQL).

Visualization:   Matplotlib/Seaborn.

Deployment:      Github.
