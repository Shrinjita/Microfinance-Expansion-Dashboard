# Microfinance Expansion Dashboard

Interactive Power BI dashboard analyzing global microfinance expansion opportunities using World Bank datasets.

## Problem Statement

Microfinance institutions (MFIs) require **short-term, data-driven guidance** for expansion decisions rather than long-term macro forecasts.
This dashboard provides actionable **risk-adjusted opportunity insights** across 200+ countries using standardized economic indicators.

## Architecture

<img width="852" height="540" alt="_- visual selection" src="https://github.com/user-attachments/assets/455cd106-9fb6-4688-a79f-0ad6896dff64" />


## Data Processing

All transformations were performed inside **Power Query**:

1. Imported multiple CSV files downloaded from the World Bank database.
2. **Unpivoted** columns to normalize year-wise data.
3. **Dropped** irrelevant or redundant columns.
4. **Merged** datasets using country code as a common key.
5. Loaded the transformed model into Power BI for visualization and analysis.

## Key Components

* **Data Source:** World Bank Open Data (CSV format)
* **ETL:** Power Query (no external scripts or APIs)
* **Visualization:** Power BI (custom DAX measures, filters, and interactive visuals)
* **Refresh:** Manual refresh through Power BI Desktop

## Indicators Used

| Indicator           | Code              | Frequency |
| ------------------- | ----------------- | --------- |
| Poverty Ratio       | SI.POV.DDAY       | Annual    |
| Unemployment        | SL.UEM.TOTL.ZS    | Quarterly |
| Inflation           | FP.CPI.TOTL.ZG    | Monthly   |
| GDP Growth          | NY.GDP.MKTP.KD.ZG | Quarterly |
| Credit Access       | FS.AST.PRVT.GD.ZS | Annual    |
| Financial Inclusion | FX.OWN.TOTL.ZS    | Annual    |

## KPIs

**Microfinance Opportunity Score**

```
Score = Poverty + Unemployment - Inflation + Credit_Access + GDP_Growth
```

**Risk-Adjusted Score**

```
Risk_Adjusted = Opportunity_Score / Inflation_Volatility
```

## Dashboard Features

* **Global Opportunity Map:** Choropleth visualization of opportunity scores
* **Country Drill-Down:** Year-wise trends and comparative analysis
* **Decision Table:** Ranked list of countries by risk-adjusted score
* **Interactive Controls:** Region, year, and income-group filters
