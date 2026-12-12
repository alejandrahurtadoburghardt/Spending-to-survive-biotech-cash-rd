# Spending_to_survive_biotech_cash_rd
Exploratory analysis of how cash and R&amp;D spending evolved among Massachusetts biotech companies (2016–2025), using SEC financial data in BigQuery and Python.

# Spending to Survive: How Cash and R&D Evolved in America's Biggest Biotech Hub

Public biotech companies in Massachusetts raised large amounts of cash during the 2020–2021 funding boom. This project studies what happened afterward: how their cash and R&D spending changed between 2016 and 2025, and how many years of research their cash could pay for.

## Overview
The analysis uses annual 10-K filings from SEC data to answer three questions:
1. How have cash, R&D and funding capacity (cash ÷ R&D) changed, and how does this differ by company size?
2. How do companies manage their research funding over time?
3. How do different cash categories compare?

## Live demo
**[spending-to-survive.vercel.app](https://spending-to-survive.vercel.app/)**

An interactive website built from our notebook and SQL results. It lets you explore the findings without technical knowledge, and includes the two Tableau dashboards (Market Overview and Flagship Benchmark) and an R&D runway simulator.

## Data
| Data | Source |
|---|---|
| Financial statements (cash, R&D) | SEC Financial Statement Data Sets (10-K filings), stored in Google BigQuery |
| Public float (company size) | SEC API, EntityPublicFloat |
| Company list | Massachusetts biotech companies (flagship list) |

## Methodology
**1. Data cleaning**
- Kept the latest filing when the same value was reported more than once.
- Joined financial tags by tag and version to avoid duplicated rows.
- Built one master table with company, year, category, value and size.

**2. Definitions**
- R&D = full-year expense from the 10-K (qtrs = 4).
- Cash = balance at fiscal year-end (qtrs = 0). We use Unrestricted Cash, because Total Cash already includes restricted cash.
- Funding capacity = cash ÷ R&D, the years of R&D a company's cash can cover.
- Company size = public float: Large, Mid, Small.

**3. Analysis**
- Yearly totals, averages and growth for cash and R&D, overall and by size.
- Median funding capacity and the share of companies under one year of R&D.
- Following the same 170 companies (at least 3 years of data) over time, and comparing yearly changes in cash with changes in R&D.

## Key findings
- The group grew from 67 companies in 2016 to 145 in 2021, then fell to 102 in 2025.
- R&D more than tripled between 2016 and its peak in 2023, while cash peaked in 2021 and then fell.
- Since 2022, the median company has not had enough cash to fund one year of R&D, and about half of the companies are under one year.
- Company size makes little difference in funding capacity over the full period.
- Following the same companies over time, cash and R&D move in the same direction in only about 6 of every 10 years. We only observe this pattern and do not measure causes.

## Assumptions and limitations
- Years in sample measures how long a company appears in our data (from 2016), not its real age.
- Missing cash or R&D values are treated as missing data, not as zero.
- Results describe patterns in the data and do not show causes.

## Tools
SQL (Google BigQuery), Python (pandas), Jupyter Notebook.

## Repository contents
- `B03-Spending-to-Survive-How-Cash-and-RnD-Evolved-in-Americas-Biggest-Biotech-Hub.ipynb`: full analysis, queries and conclusions.

## Contributors
- Alejandra Hurtado Burghardt
- Pakaporn (Zoe) Leetrairong
- Adrian Marcell
- Alicia Mora
- Sharanya Srinivas
