# Google Ads ETL Pipeline & Statistical Performance Audit

*[Leer en Español](README.es.md)*

An end-to-end data engineering and statistical audit pipeline designed to evaluate campaign efficiency, data integrity, and the predictive feasibility of linear sales models across digital ad spend metrics.

**Authors:** Federico Alejandro Acevedo Haedo, María del Rosario Cámpora Lorenzo, Sebastián Lazarte

## Tech Stack
* **Data Processing & ETL:** Python (`pandas`, `numpy`)
* **Database & Infrastructure:** PostgreSQL (Docker Compose, `pgAdmin`), SQLite
* **Business Intelligence:** Power BI
* **Statistical Methods:** Pearson Correlation, Chi-Square Test of Independence, IQR Outlier Filtering

## Pipeline Architecture
1. **Ingestion & Cleansing:** Parsed raw advertising campaign records (`google-ads-sales-dataset`), stripping currency formatting, normalizing categorical dimensions (`Device`, `Location`), imputing missing values, and removing statistical outliers via Interquartile Range (IQR) filtering (**2,349 validated records**).
2. **Feature Engineering:** Derived core performance KPIs including `ROI`, `CTR`, `lead_conversion_rate`, and granular temporal attributes.
3. **Containerized Relational Persistence:** Structured a normalized relational schema in **PostgreSQL** deployed via Docker Compose to support scalable SQL aggregation and BI connectivity.
4. **Executive BI & Hypothesis Testing:** Built an interactive Power BI dashboard and executed formal statistical tests to validate funnel assumptions prior to predictive modeling.

## Key Analytical Findings
* **Ad Spend vs. ROI ($r = -0.0192$):** No linear correlation exists between campaign spend and net return, confirming that scaling budget without conversion-rate optimization yields diminishing returns.
* **Cross-Device Homogeneity:** Although mobile achieved the highest nominal conversion rate ($6.41\%$), Chi-Square testing confirmed statistical independence across device segments.
* **Data Integrity & Bias Audit:** Temporal anomaly detection uncovered a synthetic concentration of records on the 11th of each month (excluding November), preventing the deployment of biased linear regression models in production.

## Repository Contents
* `report/Google_Ads_ETL_Audit_Report_EN.pdf` — Full Technical Report (English).
* `report/Informe_Auditoria_ETL_Google_Ads.pdf` — Full Technical Report & Appendices (Spanish).
* `README.es.md` — Project documentation in Spanish.
