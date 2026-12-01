# Daikibo Factory Analysis | Deloitte Data Analytics Internship

This repository contains my work for the Deloitte Data Analytics internship program, based on a case study of **Daikibo**, a fictional manufacturing company with factories in Japan, Germany and China. The project has two parts: monitoring the health of factory devices from telemetry data, and assessing equality across job roles in each factory.

## Repository Contents

| File | Description |
|------|-------------|
| `Daikibo.twb` | Tableau workbook visualizing factory IoT telemetry (`daikibo-telemetry-data`). Analyzes device status, device type, temperature and location (country, city, factory, area, section) to spot unhealthy devices. |
| `Daikibo_final_result.xlsx` | Excel workbook with an Equality Score and Equality Class for each job role across four factories. |

## Part 1: Telemetry Dashboard (Tableau)

- **Data source:** JSON telemetry feed with Device ID, Device Type, Status, Temperature, Timestamp, and factory location hierarchy (Country → City → Factory → Area → Section).
- **Analysis:** A calculated "unhealthy" field flags devices by status, and the sheets compare unhealthy devices across factories and device types.
- **Goal:** Help management see where equipment problems concentrate so maintenance can be prioritized.

## Part 2: Workforce Equality Analysis (Excel)

Covers 38 factory/role combinations across four sites: **Factory Meiyo, Factory Seiko, Berlin and Shenzhen**, and job roles from Machine Operator up to C-Level.

Each role receives an **Equality Score**, classified as:
- **Fair**: scores near or above zero
- **Unfair**: moderately negative scores
- **Highly Discriminative**: strongly negative scores

**Key observations**
- Engineering and machine operator roles are mostly rated *Fair* in every factory.
- Management roles (Jr. Manager up to Sr. Manager) are frequently rated *Unfair* or *Highly Discriminative*.
- Senior leadership at Meiyo (C-Level, VP) and Operational Support at Meiyo score as *Highly Discriminative*.
- Berlin shows the most balanced results overall.

## Tools Used
- Tableau Desktop
- Microsoft Excel

## How to Use
1. Open `Daikibo.twb` in Tableau Desktop. You may need to re-point the data source to `daikibo-telemetry-data.json`, which isn't included in this repo.
2. Open `Daikibo_final_result.xlsx` in Excel to view the equality results.

## Disclaimer
This is a simulated project completed as part of a Deloitte internship program. Daikibo is a fictional company and all data is for educational purposes only.
