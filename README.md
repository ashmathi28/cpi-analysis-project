# Inflation Trend Analysis in India Using Consumer Price Index (CPI) Data

An exploratory data analysis project studying changes in India's Consumer Price Index (CPI) and inflation patterns from **January 2015 to December 2025**. The project covers data preparation in Microsoft Excel, analysis of CPI and inflation trends, and dashboard-based exploration using Tableau.

## Project question

**How has inflation changed in India over time, and which categories and subgroups show the greatest price pressure or volatility?**

## Project objectives

- Examine the long-term movement of India's CPI and year-on-year inflation.
- Compare Food and Beverages, Fuel and Light, and Housing.
- Explore inflation patterns across food subgroups.
- Examine the COVID-19 period and monthly/seasonal patterns.
- Identify subgroups with comparatively high average inflation and volatility.
- Present the findings through dashboards and a final report.

## Dataset

The project includes the original and cleaned Excel workbooks:

- [Raw CPI dataset](data/cpi_raw_data.xlsx) — 3,696 data rows and 11 columns.
- [Cleaned CPI dataset](data/cpi_cleaned_data.xlsx) — 2,112 data rows and 9 columns, covering 132 months from January 2015 to December 2025.

The cleaned workbook contains fields for Date, Year, Month, State, Sector, Group, Subgroup, CPI and Inflation.

### Data coverage and limitations

The supplied cleaned dataset contains only `All India` for State and `Combined` for Sector. It therefore does **not** support state-wise comparisons or rural-versus-urban comparisons. Some CPI and inflation observations are blank, with the workflow handbook documenting a concentration of missing inflation observations in April and May 2020. These gaps should be treated as missing observations rather than assumed values.

## Workflow

1. **Data collection** — work with the supplied raw CPI workbook.
2. **Data cleaning** — organise and prepare the data in Microsoft Excel; retain a separate cleaned workbook.
3. **Exploratory analysis** — examine overall trends, category differences, subgroup behaviour, COVID-period observations and monthly patterns.
4. **Visualisation** — use the packaged Tableau workbook and exported dashboard PDFs to present the analysis.
5. **Reporting** — communicate the methodology, dashboard interpretations and findings in the final project report.

## Key findings reported in the project

- **Long-term CPI movement:** CPI increased by **38.38%** between January 2015 and December 2025.
- **Latest observation in the report:** December 2025 CPI was **198.0**, and year-on-year inflation was **1.33%**.
- **Category comparison:** Fuel and Light was more volatile than Food and Beverages and Housing; Housing was the most stable of the three.
- **Subgroup averages:** Spices, Oils and Fats, and Meat and Fish were among the subgroups with the highest average inflation; Sugar and Confectionery was the lowest, according to the report.
- **Subgroup volatility:** Vegetables had the highest volatility, with Pulses and Products also showing substantial variation.
- **COVID-period comparison:** Average inflation for the all-India combined series from March 2020 to December 2022 was reported as **6.06%**, compared with **4.71%** for the full 2015–2025 period.
- **Monthly pattern:** Food inflation was reported to peak around January–March and reach lower levels in April–May.

These are findings as documented in the supplied project report and dashboard materials; they are not independently recalculated in this README.

### Raw and cleaned data

| Raw dataset | Cleaned dataset |
|---|---|
| ![Raw CPI data](images/raw_data.png) | ![Cleaned CPI data](images/cleaned_data.png) |

### Dashboard exports

- [Dashboard 1 – Trend and Category Analysis](dashboards/Dashboard%201.pdf)
- [Dashboard 2 – Shocks, Patterns and Outlook](dashboards/Dashboard%202.pdf)
- [Tableau packaged workbook](dashboards/cpi_book_dashboard.twbx)
- [Final project report](reports/cpi_final.pdf)
- [Updated project workflow handbook](reports/CPI_Project_Workflow_Handbook_Updated.pdf)

To explore the packaged workbook interactively, open
`dashboards/cpi_book_dashboard.twbx` using Tableau Desktop or Tableau Reader,
subject to software availability and compatibility.

## Tools used

- **Microsoft Excel** — data organisation and cleaning.
- **Tableau** — dashboard workbook and visual analysis.
- **PDF** — final report and dashboard exports.

## Repository structure

```text
cpi-analysis-project/
├── data/
│   ├── cpi_raw_data.xlsx
│   └── cpi_cleaned_data.xlsx
├── dashboards/
│   ├── cpi_book_dashboard.twbx
│   ├── Dashboard 1.pdf
│   └── Dashboard 2.pdf
├── reports/
│   ├── cpi_final.pdf
│   └── CPI_Project_Workflow_Handbook_Updated.pdf
├── images/
│   ├── raw_data.png
│   └── cleaned_data.png
├── README.md
└── .gitignore
```

## How to use this repository

1. Download or clone this repository.
2. Open the Excel workbooks to inspect the raw and cleaned datasets.
3. Open `dashboards/cpi_book_dashboard.twbx` in Tableau to explore the dashboards.
4. Refer to the dashboard PDFs and final report for the documented analysis and conclusions.

## Project deliverables

The repository preserves the raw dataset, cleaned dataset, Tableau workbook, exported dashboards, workflow handbook and final report so that the data preparation and analysis outputs can be reviewed together.
