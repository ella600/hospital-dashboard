# hospital-dashboard 

# Hospital Patient & Visits Dashboard

An interactive Power BI dashboard analysing patient demographics and hospital visit patterns — built to explore wait times, readmissions, bed occupancy, and department-level activity.

## About this project

This project was completed as part of the **Code Institute Professional Certificate in Data Analytics**. It uses a patient/visits dataset to practise dashboard design, DAX measures, and data storytelling in Power BI.

## What it covers

- **Patient demographics**: gender and age distribution across ~125 patients
- **Visit patterns**: department load, visit dates, and patient type (inpatient vs outpatient)
- **Operational metrics**: wait times by department, bed occupancy by ward, readmission rates and causes
- **Clinical breakdown**: diagnosis and treatment type analysis

## Dashboard features

- KPI cards for headline metrics
- Funnel and gauge visuals for tracking flow and targets
- Clustered bar/column charts comparing departments and wards
- Donut charts for categorical splits (e.g. readmission causes)
- Line chart for visit trends over time
- Interactive slicers to filter by department, ward, patient type, and date
- Two-page layout: overview page + detail table page

## Tools used

Power BI Desktop, Excel (data prep)

## Files

- `Hospital_Dashboard.pbit` — Power BI template file
- `data/Patients_Visits.xlsx` — source data (Patients and Visits sheets)

## Note on data

This uses a mock/practice dataset for learning purposes — it does not represent real patient records.

## What I'd improve next

- Add year-over-year comparison once more historical data is available
- Build out a readmission-cause deep dive page
- Add row-level security to demonstrate access control by department
