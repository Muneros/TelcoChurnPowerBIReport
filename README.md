# Telco Customer Churn

Exploratory Power BI dashboard analyzing churn across 7,043 telecom customers by contract type, tenure, spending tier, demographics, and services.

## How It's Set Up

* **PostgreSQL (via DBeaver):** Modeled the Telco dataset and built SQL views/layers feeding the report.
* **Power BI:** Built a 5-page interactive report (*Introduction*, *Demographics*, *Services used*, *Main churn causes*, *Results*) with DAX measures, spending tiers (`Low (Basic)`, `Medium (Standard)`, `High (Premium)`), Key Influencers, and a decomposition tree.

## File Note

Saved as a `.pbit` template, so no raw data rows are bundled inside—only the model, DAX logic, and visuals. Pointing it to a matching source is required to refresh data.

## Tools

PostgreSQL, SQL, Power BI, DAX, DBeaver
