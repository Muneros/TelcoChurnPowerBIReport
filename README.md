# Telco Customer Churn

A quick project looking at how customer churn in the Telco dataset lines up with contract type, tenure, and how much people spend.

## How It's Set Up

I didn't want Power BI doing heavy cleanup or hitting messy source data directly, so I split it up:

* **raw schema:** dumped the original Telco CSV data here as a baseline.
* **analytics schema:** cleaned things up in pgAdmin into a table/view (`data_for_powerbi_full`)—fixing blank `TotalCharges` values before casting to numbers, sorting out column naming, and turning flags like `SeniorCitizen` into something easier to read.
* **Power BI:** pulled from `analytics` and wrote DAX measures and spending tiers to slice churn by contract, tenure, and spending level.

## A Quick Note on the File

The report is saved as a `.pbit` template, so there's no raw dataset packed inside it—just the layout, model, and DAX logic.It expects a matching PostgreSQL source with that `analytics` layer.

## Tools

PostgreSQL, SQL, Power BI, DAX
