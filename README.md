# spending-to-survive-biotech-cash-rd
Exploratory analysis of how cash and R&amp;D spending evolved among Massachusetts biotech companies (2016–2025), using SEC financial data in BigQuery and Python.

# Spending to Survive: How Cash and R&D Evolved in America's Biggest Biotech Hub

Exploratory analysis of how cash holdings and R&D spending changed among public biotech companies in Massachusetts between 2016 and 2025.

## Questions
- How have cash, R&D and funding capacity (cash ÷ R&D) changed over time, and how does this differ by company size?
- How do companies manage their research funding over time?
- How do different cash categories compare?

## Data
- SEC Financial Statement Data Sets (10-K filings), stored and cleaned in Google BigQuery.
- Company size is based on public float, pulled from the SEC API with pandas.
- R&D = full-year expense (qtrs = 4). Cash = balance at fiscal year-end (qtrs = 0).

## Tools
SQL (BigQuery), Python (pandas), Jupyter Notebook.

## Repository contents
- `B03-Spending-to-Survive....ipynb`: full analysis, queries and conclusions.

## Team
BA777 group project, Boston University (MSBA).
- Alejandra Hurtado Burghardt
- (add your teammates)

## Notes
The data comes from public SEC filings. Results describe patterns in the data and do not show causes.
