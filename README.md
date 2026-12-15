# RBI BSR-2 Scheduled Commercial Banks: Deposit & Account Analysis

An interactive Power BI dashboard, data model and descriptive analysis built on the Reserve Bank of India's Basic Statistical Returns (BSR-2) for Scheduled Commercial Banks, covering financial years 2009-10 to 2017-18.

**Prepared by:** Hariharakumar S.
**Report date:** December 2026

---

## 1. Project Summary

The project turns a large, multi-dimensional RBI dataset (51,539 observations) into a two-page interactive dashboard and an Excel statistical profile. It shows how deposits and accounts are distributed across states, regions, population groups and bank categories, and how deposits have grown year on year.

**Headline results (all years)**

| Measure | Value |
|---|---|
| Total accounts | 11.54bn |
| Total deposits | ₹716.83T |
| Year-on-year deposit growth | 18.98% |
| Average deposit per account | about ₹59.8K |

**Highlights**

- Metropolitan and urban areas hold about 75% of deposits; rural areas hold about 10%.
- Maharashtra (₹168T), Delhi (₹75T) and Uttar Pradesh (₹55T) lead; the top ten states hold about 76% of deposits.
- Nationalised banks and SBI together carry about 63% of the account base.
- Annual deposit additions ranged from ₹6.8T to ₹11.3T, peaking in 2016-17.

---

## 2. Files in This Package

| File | Description |
|---|---|
| `RBI_BSR2_Deposit_Account_Analysis_Report.docx` | Full interactive report in Word format |
| `RBI_BSR2_Deposit_Account_Analysis_Report.pdf` | Same report in PDF format |
| `README.md` | This guide |

---

## 3. Report Structure

1. **Executive Summary**: headline results at a glance
2. **Overview and Objective**: context, scope and goals
3. **Action Taken**: the workflow carried out, stage by stage
4. **Functions and Explanation**: data model, calculated columns, measures, interactivity and statistics
5. **Visual Interpretations**: insight for every dashboard visual
6. **Key Findings, Upcoming Steps and Conclusion**

### How to navigate

- Open the **Contents** page and click any section title to jump to it.
- Use the **Quick links** list to go straight to a specific visual interpretation.
- Click **Back to contents** at the end of each section, or the **Contents** link in the page footer, to return.
- In Word, open the Navigation Pane (View > Navigation Pane) to see all headings. In a PDF reader, use the Bookmarks panel.

---

## 4. Dashboard Overview

### Page 1: Executive Overview
- KPI cards: total accounts, total deposits, year-on-year growth, average deposit per account
- Deposit share by population group (donut)
- Year-on-year increase in deposits (line)
- Accounts by population group (column)
- Bank group share (treemap)
- Top 10 states by deposits (bar)

### Page 2: Regional & Breakdown
- State-wise deposit distribution (bubble map)
- Total accounts by bank category (waterfall)
- Regional and bank category deposit and account summary (table with data bars and indicators)

### Filters
Financial year, bank category, state and region. A selection updates every visual together.

---

## 5. Data Model

A star schema with one fact table and four dimensions, plus a table that stores all measures.

| Table | Role |
|---|---|
| `RBI_Bank_DB` | Fact table: deposits, number of accounts, district, state, region, population group, bank group, year |
| `Geography` | State, region and district hierarchy |
| `Calendar` | Financial year and financial-year start year |
| `PopulationGroup` | Rural, Semi-urban, Urban, Metropolitan |
| `BankGroup` | Bank category and bank group |
| `Measure` | Closing accounts and deposits, previous-year comparatives, growth, CAGR, average deposit per account, state rank |

---

## 6. Coverage

| Dimension | Detail |
|---|---|
| Period | FY 2009-10 to FY 2017-18 |
| Source | RBI BSR-2, Department of Statistics and Information Management |
| Bank categories | FB, Nationalised, PSB, PVT, RRB, SBI, SFB |
| Population groups | Rural, Semi-urban, Urban, Metropolitan |
| Regions | Central, Eastern, North-Eastern, Northern, Southern, Western |
| Records | 51,539 |

---

## 7. Tools Used

- **Power BI**: Power Query for preparation, data modelling, DAX measures, interactive report pages
- **Microsoft Excel**: descriptive statistics for accounts and deposits
- **Microsoft Word / PDF**: interactive report with clickable navigation

---

## 8. Abbreviations

| Term | Meaning |
|---|---|
| BSR-2 | Basic Statistical Returns, return 2 |
| SCB | Scheduled Commercial Banks |
| FB | Foreign Banks |
| PSB | Other Public Sector Banks |
| PVT | Private Sector Banks |
| RRB | Regional Rural Banks |
| SBI | State Bank of India group |
| SFB | Small Finance Banks |
| YoY | Year on year |
| CAGR | Compound annual growth rate |
| KPI | Key performance indicator |

---

## 9. Upcoming Steps

- Extend the dataset with newer RBI BSR-2 releases
- Add state-wise and district-wise deep dives
- Build deposit-growth forecasting
- Study financial-inclusion indicators for rural and semi-urban areas
- Publish to the Power BI Service with scheduled refresh
- Present findings to stakeholders and capture feedback
