# Netflix Global Production Spend Intelligence

This project simulates a real-world **production finance analytics workflow**, inspired by global content production environments.  
It focuses on integrating payroll and production spend data across multiple EMEA markets to support financial insight, reporting, and decision-making.

The project demonstrates end-to-end data analysis skills including **data modelling, transformation, validation, visualisation, and insight generation**.

---

## Project Objectives

- Integrate payroll, vendor spend, and production metadata into a unified analytical model
- Enable accurate market-level and production-level spend analysis
- Resolve common Power BI modelling challenges such as ambiguous relationships
- Deliver executive-ready dashboards with clear KPIs and interactive exploration
- Automate data aggregation and insight summarisation using Python

---

## Data Overview

The project uses **simulated but structurally realistic datasets**, representing typical production finance systems:

- **Payroll data** – employee-level payroll costs by market and production
- **Vendor spend data** – external production and service costs
- **Production metadata** – show-level and market-level attributes
- **Market dimension** – EMEA countries and regions

All datasets are designed to reflect real reporting challenges such as:
- multi-market aggregation
- payroll reconciliation
- cross-table validation

---

## Data Model

A **star schema** was implemented in Power BI to ensure scalable and accurate reporting.

### Fact Tables
- `fact_payroll`
- `fact_gsr_spend`

### Dimension Tables
- `dim_date`
- `dim_employee`
- `dim_market`
- `dim_show`
- `dim_vendor`

Key modelling considerations:
- One-to-many relationships from dimensions to fact tables
- Resolution of ambiguous relationship paths
- Validation of aggregation logic using DAX measures

---

## Tools & Technologies

- **Python** – data cleaning, aggregation, and automated insight generation
- **Power BI** – data modelling, DAX, dashboards, and visual storytelling
- **Excel** – exploratory analysis and validation
- **DAX** – market-filtered measures, reconciliation logic, KPI calculations

---

## Key Features

- Market-level and production-level spend analysis across **10 EMEA markets**
- Reusable DAX measures for:
  - payroll validation
  - spend reconciliation
  - market-filtered totals
- Interactive dashboards with:
  - slicers (market, production, vendor)
  - geographic maps
  - KPI cards and trend visuals
- Python scripts to generate summary insights from payroll and spend data

---

## Example Insights

- Identification of regional spend concentration across EMEA markets
- Comparison of payroll versus vendor spend by production
- Validation of payroll totals under different market filters
- Detection of data quality issues caused by ambiguous relationships



