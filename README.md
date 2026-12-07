# Toronto DineSafe Restaurant Inspection Dashboard

An interactive Power BI dashboard that analyzes restaurant inspection activity, inspection outcomes, food-safety infractions, and risk trends in Toronto.

## Project Overview

Toronto restaurants are inspected regularly to help protect public health. This project transforms City of Toronto DineSafe open data into a clear, interactive dashboard that helps users explore inspection patterns, identify common food-safety deficiencies, and understand changes over time.

## Dashboard Preview

![Toronto DineSafe Dashboard](dinesafe-dashboard-overview-final.png)

## Business Questions Addressed

- How many restaurant inspections were completed?
- What is the overall pass rate?
- How does inspection activity change by month and year?
- What proportion of inspections had significant infractions?
- Which inspection outcomes occur most frequently?
- What are the most common food-safety deficiency types?
- Which restaurants had significant or crucial infractions?

## Dashboard Features

- KPI cards for total inspections, significant-inspection rate, unique restaurants, and pass rate
- Monthly inspection activity trend
- Monthly significant-inspection-rate trend
- Inspection outcomes comparison
- Food-safety infractions by severity
- Top recorded deficiency types
- Year filter for focused analysis
- Inspection-details page with restaurant records and a map of significant and crucial infractions

## Data Source

**City of Toronto Open Data - [DineSafe](https://open.toronto.ca/dataset/dinesafe/)**

The dataset includes restaurant details, inspection dates, inspection outcomes, deficiencies, severity levels, and geographic coordinates.

## Data Preparation and Analysis

1. Reviewed the DineSafe dataset and selected relevant inspection fields.
2. Cleaned and transformed data using Power Query.
3. Created DAX measures for dashboard KPIs and rates.
4. Built interactive visuals and filters to support exploration by year, outcome, deficiency type, and inspection details.
5. Designed the dashboard to communicate food-safety trends clearly to non-technical users.

## Tools Used

- **Power BI Desktop** - dashboard development and visualization
- **Power Query** - data cleaning and transformation
- **DAX** - KPI measures and calculated rates
- **GitHub** - project documentation and portfolio publication

## How to View the Dashboard

1. Download `Toronto_Restaurant_Inspection_Operations_Dashboard.pbix`.
2. Open the file using **Power BI Desktop**.
3. Use the year filter and interactive visuals to explore inspection activity and outcomes.

## Repository Contents

- `Toronto_Restaurant_Inspection_Operations_Dashboard.pbix` - interactive Power BI dashboard
- `dinesafe-dashboard-overview-final.png` - dashboard preview image
- `README.md` - project documentation

## Skills Demonstrated

- Data cleaning and transformation
- Exploratory data analysis
- KPI development
- DAX measures
- Interactive dashboard design
- Data storytelling
- Public open-data analysis

## Notes

This is an independent portfolio project created for learning and demonstration. The raw dataset is not included in this repository; it remains available through the official City of Toronto Open Data portal.
