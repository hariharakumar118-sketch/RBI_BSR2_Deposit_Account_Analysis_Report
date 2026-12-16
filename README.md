<a id="top"></a>

# 🏦 RBI BSR-2 Scheduled Commercial Banks: Deposit & Account Analysis

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-1F5FB4)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Prep-0B2A4A)
![Excel](https://img.shields.io/badge/Excel-Descriptive%20Analysis-217346?logo=microsoftexcel&logoColor=white)
![Word](https://img.shields.io/badge/Word-Report-2B579A?logo=microsoftword&logoColor=white)
![Period](https://img.shields.io/badge/FY-2009--10%20to%202017--18-0B2A4A)

📊 An interactive Power BI dashboard, data model and descriptive analysis built on the Reserve Bank of India's Basic Statistical Returns (BSR-2) for Scheduled Commercial Banks, covering financial years 2009-10 to 2017-18.

**👤 Prepared by:** Hariharakumar S. | **📅 Report date:** December 2026

---

## 🧭 Contents

Click any item to jump to that section.

1. [📌 Project Summary](#-1-project-summary)
2. [🖼️ Dashboard Preview](#️-2-dashboard-preview)
   - [Page 1: Executive Overview](#page-1-executive-overview)
   - [Page 2: Regional & Breakdown](#page-2-regional--breakdown)
3. [📁 Files in This Package](#-3-files-in-this-package)
4. [📖 Report Structure and Navigation](#-4-report-structure-and-navigation)
5. [✨ Dashboard Features](#-5-dashboard-features)
6. [🧩 Data Model](#-6-data-model)
7. [🌍 Coverage](#-7-coverage)
8. [🛠️ Tools Used](#️-8-tools-used)
9. [🔤 Abbreviations](#-9-abbreviations)
10. [🚀 Upcoming Steps](#-10-upcoming-steps)

---

## 📌 1. Project Summary

The project turns a large, multi-dimensional RBI dataset (51,539 observations) into a two-page interactive dashboard and an Excel statistical profile. It shows how deposits and accounts are distributed across states, regions, population groups and bank categories, and how deposits have grown year on year.

| Measure | Value (all years) |
|---|---|
| 👥 Total accounts | 11.54bn |
| 💰 Total deposits | ₹716.83T |
| 📈 Year-on-year deposit growth | 18.98% |
| 🧾 Average deposit per account | about ₹59.8K |

**💡 Highlights**

- 🏙️ Metropolitan and urban areas hold about 75% of deposits; rural areas hold about 10%.
- 🗺️ Maharashtra (₹168T), Delhi (₹75T) and Uttar Pradesh (₹55T) lead; the top ten states hold about 76% of deposits.
- 🏛️ Nationalised banks and SBI together carry about 63% of the account base.
- 📉 Annual deposit additions ranged from ₹6.8T to ₹11.3T, peaking in 2016-17.

[⬆️ Back to top](#top)

---

## 🖼️ 2. Dashboard Preview

Click an image to open it at full size.

### Page 1: Executive Overview

<img width="1331" height="747" alt="Executive Overview" src="https://github.com/user-attachments/assets/dea4a193-bae6-4bf1-8063-e4c18f246e30" />


KPI cards, deposit share by population group, year-on-year deposit increase, accounts by population group, bank group share and the top 10 states by deposits.

### Page 2: Regional & Breakdown

<img width="1331" height="742" alt="Regional   Breakdown" src="https://github.com/user-attachments/assets/7e7c8d39-b4b4-439f-8ecc-825baf37c7a0" />

State-wise deposit map, total accounts by bank category (waterfall) and the regional and bank category summary table.

[⬆️ Back to top](#top)

---

## 📁 3. Files in This Package

### 🗂️ Repository structure

```text
📦 RBI-BSR2-SCB-Deposit-Account-Analysis
├── 📂 Data/                                   Source dataset
├── 📂 Screenshots/                            Dashboard page images
├── 📊 RBI BSR-2 Scheduled Commercial Banks (SCB) ... .pbix    Power BI dashboard file
├── 📗 RBI BSR-2 Scheduled Commercial Banks (SCB) ... .xlsx    Excel workbook (descriptive analysis)
├── 📕 RBI_BSR2_Deposit_Account_Analysis_Report.pdf            Full report
└── 📝 README.md                                               This guide
```

| Item | Type | Description |
|---|---|---|
| 📂 Data | Folder | Source dataset used for the analysis |
| 📂 Screenshots | Folder | Dashboard page images shown in this README |
| 📊 RBI BSR-2 Scheduled Commercial Banks (SCB) ... | `.pbix` | Power BI file: data model, measures and the two-page interactive dashboard. Open it in Power BI Desktop. |
| 📗 RBI BSR-2 Scheduled Commercial Banks (SCB) ... | `.xlsx` | Excel workbook with the descriptive statistical analysis of accounts and deposits |
| 📕 [RBI_BSR2_Deposit_Account_Analysis_Report.pdf](RBI_BSR2_Deposit_Account_Analysis_Report.pdf) | `.pdf` | Full interactive report with clickable navigation |
| 📝 [README.md](README.md) | `.md` | This guide |

[⬆️ Back to top](#top)

---

## 📖 4. Report Structure and Navigation

<details open>
<summary><b>📚 Report sections</b></summary>

1. **Executive Summary**: headline results at a glance
2. **Overview and Objective**: context, scope and goals
3. **Action Taken**: the workflow carried out, stage by stage
4. **Functions and Explanation**: data model, calculated columns, measures, interactivity and statistics
5. **Visual Interpretations**: insight for every dashboard visual
6. **Key Findings, Upcoming Steps and Conclusion**

</details>

<details>
<summary><b>🧭 How to navigate the report</b></summary>

- Open the **Contents** page and click any section title to jump to it.
- Use the **Quick links** list to go straight to a specific visual interpretation.
- Click **Back to contents** at the end of each section, or the **Contents** link in the page footer, to return.
- In Word, open the Navigation Pane (View > Navigation Pane) to see all headings. In a PDF reader, use the Bookmarks panel.

</details>

[⬆️ Back to top](#top)

---

## ✨ 5. Dashboard Features

<details>
<summary><b>📊 Page 1: Executive Overview visuals</b></summary>

- KPI cards: total accounts, total deposits, year-on-year growth, average deposit per account
- Deposit share by population group (donut)
- Year-on-year increase in deposits (line)
- Accounts by population group (column)
- Bank group share (treemap)
- Top 10 states by deposits (bar)

</details>

<details>
<summary><b>🗺️ Page 2: Regional & Breakdown visuals</b></summary>

- State-wise deposit distribution (bubble map)
- Total accounts by bank category (waterfall)
- Regional and bank category deposit and account summary (table with data bars and indicators)

</details>

<details>
<summary><b>🎛️ Filters</b></summary>

Financial year, bank category, state and region. A selection updates every visual together.

</details>

[⬆️ Back to top](#top)

---

## 🧩 6. Data Model

A star schema with one fact table and four dimensions, plus a table that stores all measures.

<details open>
<summary><b>📋 Tables and their roles</b></summary>

| Table | Role |
|---|---|
| `RBI_Bank_DB` | Fact table: deposits, number of accounts, district, state, region, population group, bank group, year |
| `Geography` | State, region and district hierarchy |
| `Calendar` | Financial year and financial-year start year |
| `PopulationGroup` | Rural, Semi-urban, Urban, Metropolitan |
| `BankGroup` | Bank category and bank group |
| `Measure` | Closing accounts and deposits, previous-year comparatives, growth, CAGR, average deposit per account, state rank |

</details>

[⬆️ Back to top](#top)

---

## 🌍 7. Coverage

| Dimension | Detail |
|---|---|
| 📅 Period | FY 2009-10 to FY 2017-18 |
| 🏛️ Source | RBI BSR-2, Department of Statistics and Information Management |
| 🏦 Bank categories | FB, Nationalised, PSB, PVT, RRB, SBI, SFB |
| 🏘️ Population groups | Rural, Semi-urban, Urban, Metropolitan |
| 🧭 Regions | Central, Eastern, North-Eastern, Northern, Southern, Western |
| 🔢 Records | 51,539 |

[⬆️ Back to top](#top)

---

## 🛠️ 8. Tools Used

| Icon | Tool | How it was used |
|---|---|---|
| ![Power BI](https://img.shields.io/badge/-Power%20BI-F2C811?logo=powerbi&logoColor=black) | Power BI (.pbix) | Two-page interactive dashboard, slicers, map, waterfall, treemap and table |
| ![Power Query](https://img.shields.io/badge/-Power%20Query-0B2A4A) | Power Query | Cleaning, standardising and preparing the BSR-2 data |
| ![DAX](https://img.shields.io/badge/-DAX-1F5FB4) | DAX | Measures for closing values, YoY growth, CAGR, average deposit per account and state rank |
| 🧩 | Data modelling | Star schema with a fact table, four dimensions and a measure table |
| ![Excel](https://img.shields.io/badge/-Excel-217346?logo=microsoftexcel&logoColor=white) | Microsoft Excel (.xlsx) | Descriptive statistics for accounts and deposits |
| ![Word](https://img.shields.io/badge/-Word-2B579A?logo=microsoftword&logoColor=white) | Word / PDF | Interactive report with clickable navigation (PDF published in the repository) |
| ![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white) | Markdown | README documentation |

[⬆️ Back to top](#top)

---

## 🔤 9. Abbreviations

<details>
<summary><b>📖 Show abbreviations</b></summary>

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

</details>

[⬆️ Back to top](#top)

---

## 🚀 10. Upcoming Steps

- [ ] 🔄 Extend the dataset with newer RBI BSR-2 releases
- [ ] 🗺️ Add state-wise and district-wise deep dives
- [ ] 🔮 Build deposit-growth forecasting
- [ ] 🌱 Study financial-inclusion indicators for rural and semi-urban areas
- [ ] ☁️ Publish to the Power BI Service with scheduled refresh
- [ ] 🎤 Present findings to stakeholders and capture feedback

[⬆️ Back to top](#top)
