# World's Largest Banks: ETL Data Pipeline

## Project Overview
This project is an end-to-end Data Engineering ETL (Extract, Transform, Load) pipeline built in Python. It automatically extracts financial data from Wikipedia, performs currency transformations, and loads the processed data into both a local CSV and a SQLite Database for downstream querying.

## Tech Stack
* **Language:** Python
* **Libraries:** `pandas`, `BeautifulSoup`, `requests`, `sqlite3`, `numpy`
* **Concepts:** Web Scraping, Data Transformation, Relational Databases, SQL Querying, System Logging

## Pipeline Architecture
1. **Extract:** Uses `requests` and `BeautifulSoup` to bypass web blockers via HTTP headers and scrape the tabular data of the world's top 10 largest banks by market capitalization from Wikipedia.
2. **Transform:** Converts the initial USD market capitalization values into GBP, EUR, and INR using a CSV exchange rate lookup table and Pandas list comprehensions. 
3. **Load (CSV):** Saves the transformed DataFrame into a finalized `.csv` file for basic reporting.
4. **Load (Database):** Connects to a local SQLite database (`Banks.db`) and dynamically generates a relational table (`Largest_banks`) containing the finished data.
5. **Query:** Executes SQL `SELECT` and `AVG` queries directly from Python using `pd.read_sql` to verify the database payload.
6. **Log:** Automatically timestamps and logs every major execution step to a local `code_log.txt` file to monitor pipeline health.

## How to Run
1. Clone the repository.
2. Ensure you have the required libraries installed (`pip install pandas bs4 requests lxml`).
3. Run the script: `python banks_project.py`
4. The script will automatically generate the database, CSV, and log files in your active directory, and print the SQL query results to your terminal.