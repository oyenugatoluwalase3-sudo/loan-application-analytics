# Loan Application Performance & Credit Decision Analytics

This project is an Excel-based analysis of loan applications for a fictional bank, SmartFinance Bank. It was completed as part of the SmartBizCrux Technologies Excel Study Group.

The goal was to take raw loan application data, clean and organise it, and turn it into something useful for decision-making. I worked through the entire process, from data cleaning and modelling to writing DAX measures and building a 3-page interactive dashboard.

**Special thanks to Coach Timothy and the SmartBizCrux Excel Study Group for their guidance throughout this project.**

## Business Problem

The bank had a large amount of loan application data but lacked a clear way to understand what was happening across its loan products.

Management wanted answers to questions such as:

- Which loan products have the highest approval rates?
- How much credit is involved in the applications?
- What are the most common reasons for loan refusals?
- Does the timing of an application have any relationship with its outcome?

The project focuses on answering these questions and presenting the findings in a way that is easy to understand.

## Dataset

The dataset contains **1,000 loan applications across 21 columns**. It includes information such as contract type, loan amounts, application status, rejection reasons, application dates, and decision days.

## Tools Used

- **Microsoft Excel:** Main tool for the analysis.
- **Power Query:** Data cleaning and transformation.
- **Power Pivot (Data Model):** Building relationships between tables.
- **DAX:** Creating calculated measures for the analysis.
- **PivotTables and PivotCharts:** Exploring and presenting the data.
- **Slicers:** Making the dashboard interactive.

## What I Did

I approached the project in stages, starting with understanding the data before moving on to the actual analysis.

1. **Data profiling:** Examined the raw dataset and documented data quality issues, including missing values, XNA/XAP placeholders, repeated IDs, and zero loan amounts.

2. **Data cleaning:** Used Power Query to handle actual null values, correct data types, and make the data easier to work with.

3. **Feature creation:** Added analytical columns such as approval flags, Credit Gap, amount bands, decision speed, and time bands to support further analysis.

4. **Data modelling:** Built a star schema consisting of one fact table and six dimension tables.

5. **DAX calculations:** Created 17 measures and checked them against known totals to make sure the calculations were consistent.

6. **Dashboard development:** Used PivotTables and PivotCharts to build a 3-page interactive dashboard with eight slicers.

## Key Findings

A few findings stood out during the analysis:

- Out of the 1,000 applications, **65.1% were approved**, 18.1% were refused, 14.8% were canceled, and 2.0% were unused offers.

- Consumer loans had the highest approval rate at **85.7%**, compared to 40.2% for cash loans and 43.3% for revolving loans.

- The rejection code **HC appeared in 63.5% of refused applications** (115 out of 181). This is a pattern worth investigating further.

- Only 73 applications fell into the Very High credit band, but they accounted for approximately **43% of all credit**. Their refusal rate was 38.4%.

- Only **3.3% of applications** had a recorded loan purpose, leaving very little information available for analysing why customers were applying for loans.

## Dashboard

I divided the dashboard into three pages to make it easier to explore different aspects of the loan application data.

![Dashboard Page 1](Screenshots/page_01.png)

![Dashboard Page 2](Screenshots/page_02.png)

![Dashboard Page 3](Screenshots/page_03.png)

## Data Model

Below is the data model I created for the project. It uses a star schema, with one central fact table connected to six dimension tables.

![Data Model](Documentation/gift_2_data_model.png)

## Limitations and Things to Note

There were a few limitations I had to keep in mind while working on this project:

- The dataset does not explain what the XAP/XNA placeholders or rejection reason codes mean. Rather than assume their definitions, I focused on reporting the patterns I could actually observe.
- Decision days are measured relative to the current application.
- The dataset does not specify a currency. Naira is used for this case study.
- This analysis focuses on loan application patterns and overall trends. It does not make claims about the creditworthiness of any individual applicant.

## Repository Structure

The repository is organised into the following folders:

- `Excel/` – The completed Excel workbook.
- `Data/` – The cleaned dataset.
- `Documentation/` – Supporting project documentation.
- `Screenshots/` – Dashboard pages and the data model diagram.

## Author

**Oyenuga Toluwalase**

- [LinkedIn](https://www.linkedin.com/in/oyenuga-toluwalase-1751a23a1/)
- [Portfolio](https://oyenugatoluwalase3-sudo.github.io/Tolu_portfolio_website/)
