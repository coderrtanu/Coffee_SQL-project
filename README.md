# Monday Coffee: Sales & Market Expansion Analysis (SQL Project)

## Project Overview
This project focuses on analyzing the sales data of **Monday Coffee**, a rapidly growing coffee company, to provide data-driven recommendations for its market expansion strategy. The company aims to identify the top three potential Indian cities to open new corporate outlets based on consumer demand, population dynamics, profitability, and operational costs.

---

## Dataset Structure
The project utilizes a relational database consisting of four interconnected tables:

1. **`city`**: Details about cities, their population, and estimated coffee consumers.
2. **`customers`**: Profiles of unique customers linked to their respective cities.
3. **`products`**: Coffee product catalog containing product IDs, names, and pricing.
4. **`sales`**: Transactional records capturing sales IDs, order dates, customer IDs, product IDs, and quantities sold.
5. The project datasets are available on [Google Drive](https://drive.google.com/drive/folders/1EUJzYiT-F7DlFlK5Vu5X0vhcc9yljB13?usp=drive_link).
---

## Business Problems Addressed
The SQL scripts in this repository solve key business questions, including:
* Identifying the total number of unique coffee consumers per city.
* Calculating total revenue generated from coffee sales across different regions.
* Analyzing product performance and identifying top-selling coffee variations.
* Assessing average order values (AOV) to understand consumer spending behavior.
* Evaluating city population data alongside active customer counts to determine market penetration.
* Factoring in operational metrics (like average rent and profit margins) to finalize expansion recommendations.

---

## Core SQL Techniques Demonstrated
* **Joins & Aggregations:** Utilizing `INNER JOIN`, `LEFT JOIN`, `GROUP BY`, and aggregate functions (`COUNT`, `SUM`, `AVG`).
* **Data Filtering:** Applying conditional logic using `WHERE`, `HAVING`, and `CASE WHEN`.
* **Advanced Analytics:** Implementing **Common Table Expressions (CTEs)** and **Window Functions** (`RANK()`, `DENSE_RANK()`) to isolate top-performing markets.
* **Data Typcasting & Formatting:** Rounding values and casting data types for clean, presentation-ready reporting.

---

## Final Recommendations & Insights
Based on the data analysis, the top three recommended cities for Monday Coffee's next expansion phase are:

1. **Delhi:** Represents the **highest potential in total sales volume and revenue generation**, driven by a massive market size.
2. **Pune:** Offers **decent market potential paired with the highest profitability margins** due to lower overall operational and establishment costs.
3. **Chennai:** Provides an excellent **strategic balance** of strong consumer demand and highly affordable commercial rent rates.

---

## How to Use This Repository
1. **Database Setup:** Run the schema creation script provided in the `/database` directory to set up the tables in your local PostgreSQL or MySQL instance.
2. **Data Import:** Import the raw datasets (`.csv` format) into their respective tables using the standard import wizard or `COPY` command.
3. **Run Queries:** Execute the sequential problem-solving script located in `analysis_queries.sql` to replicate the business analysis.

---

### Acknowledgments
* Project inspired by and structured around the [Zero Analyst](https://www.youtube.com/watch?v=ZZEP4ZRnDaU&list=PLuCTRl2rPt4YqUlRoomXnKm1ef8CA2H75) SQL Portfolio Series. 
* Datasets originally sourced from the [Monday Coffee Sales Analysis](https://github.com/najirh/Monday-Coffee-Sales-Analysis) repository.
