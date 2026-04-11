# COVID-19 Tableau Dashboard

## Overview

An interactive Tableau dashboard that visualizes global COVID-19 data, transforming the SQL-based data exploration into compelling charts and geographic maps. The dashboard enables users to explore pandemic trends by country, continent, and over time.

## Tools & Technologies

- **Tableau Desktop / Tableau Public**
- **MySQL** — for data preparation queries
- **Excel / CSV** — cleaned data exports
- Data Source: [Our World in Data – COVID-19 Dataset](https://ourworldindata.org/covid-deaths)

## Repository Structure

```
Covid_Tableau_Project/
│
├── DashBoard/       # Tableau workbook files (.twbx)
├── SQL/             # SQL queries used to prepare data for Tableau
└── data/            # Cleaned and exported CSV/Excel data files
```

## Dashboard Features

The dashboard includes the following visualizations:

| Chart | Description |
|---|---|
| Global Death Count | Total deaths broken down by continent |
| Infection Rate Map | World map showing % of population infected per country |
| Death Percentage | Global death percentage over time |
| Infection Forecast | Countries with highest infection rates vs population, with trend lines |

## How It Works

1. SQL queries (from the [SQL Data Exploration project](https://github.com/mohammedykabonadi-eng/SQL-Data-Exploration)) extract and aggregate the COVID-19 data
2. Results are exported to Excel/CSV
3. Files are imported into Tableau
4. Dashboards are built with interactive filters and geographic visualizations

## Key Insights Visualized

- **Europe and North America** had the highest total death counts globally
- **Countries with high infection rates** did not always correlate with high death rates
- **Vaccination rollouts** in 2021 showed a measurable impact on death rate decline
- Seasonal waves are clearly visible in the time-series charts

## Related Project

This dashboard is built on top of the **[COVID-19 SQL Data Exploration](https://github.com/mohammedykabonadi-eng/SQL-Data-Exploration)** project.

---

**Author:** Mohammed Abo Nadi  
**GitHub:** [mohammedykabonadi-eng](https://github.com/mohammedykabonadi-eng)  
**LinkedIn:** [mohammed-abonadi](https://www.linkedin.com/in/mohammed-abonadi-096b093b5/)
