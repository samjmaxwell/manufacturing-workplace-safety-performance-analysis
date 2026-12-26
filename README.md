# Manufacturing Safety Analytics Dashboard

**Power BI portfolio project | Excel data modeling | Operational safety KPI reporting**

A decision-support dashboard that transforms manufacturing safety data into executive views of incident trends, lost-time events, payroll activity, and audit performance. This project demonstrates an end-to-end BI workflow: source data preparation, relationship modeling, DAX-based KPI development, and dashboard design in Microsoft Power BI.

![Executive safety dashboard](<Dashboard%20Images/Executive%20Overview%20.png>)

## Why This Project Matters

Safety teams need a concise way to identify where incidents occur, understand severity patterns, and monitor performance over time. This prototype turns raw Excel records into an accessible dashboard for operational and executive review.

The project showcases:

- **Business intelligence development** — building a connected analytical model in Power BI
- **DAX measures** — calculating incident, severity, and compliance indicators
- **Data modeling** — connecting operational safety, lost-time, and payroll datasets
- **Executive reporting** — presenting KPIs and trends in a clear decision-oriented layout
- **Data storytelling** — translating operational records into actionable visual insights

## Dashboard Preview

### Executive Overview

![Executive Overview](<Dashboard%20Images/Executive%20Overview%20.png>)

Provides a high-level view of safety performance for leadership review.

### Data Model

![Power BI data model](<Dashboard%20Images/Data%20Modeling%20View.png>)

Shows the relationships used to connect the source data and support cross-filtered reporting.

## Analytical Scope

The prototype brings together multiple operational data areas:

- Safety review records and business-level incident information
- Lost-time reporting
- Payroll system activity
- Incident severity and trend analysis
- Audit, compliance, and quarterly performance views

> The repository contains a prototype with sample or anonymized operational data. It is intended to demonstrate analysis and dashboard-design skills, not to represent a validated production reporting system.

## Data and Model

```text
Raw Excel workbooks
        │
        ├── Business Safety Review.xlsx
        ├── Lost-Time Sheet.xlsx
        └── Payroll System Log.xlsx
        │
        ▼
Power Query / Excel-based source connection
        │
        ▼
Power BI data model
        │
        ├── Relationships
        ├── DAX measures
        └── Calculated KPIs
        │
        ▼
Executive and operational dashboard views
```

## Key Dashboard Components

| Component | Business purpose |
|---|---|
| Executive overview | Summarize safety KPIs for leadership review |
| Incident trends | Examine changes in incident activity over time |
| Severity breakdown | Identify the distribution and concentration of severity |
| Audit and compliance tracking | Monitor reporting and completion status |
| Quarterly metrics | Compare performance across reporting periods |

## Tools and Techniques

- **Microsoft Power BI Desktop** — dashboard development and data visualization
- **Microsoft Excel** — source data storage and data preparation
- **Power Query** — source extraction and transformation
- **DAX** — KPI measures and analytical calculations
- **Relational data modeling** — table relationships and filter behavior
- **Dashboard design** — executive-oriented layout and data storytelling

## Repository Structure

```text
.
├── Dashboard Images/
│   ├── .pbi
│   ├── Business Safety Review.pbix
│   ├── Data Modeling View.png
│   └── Executive Overview .png
├── Raw Files/
│   ├── .xlsx
│   ├── Business Safety Review.xlsx
│   ├── Lost-Time Sheet.xlsx
│   └── Payroll System Log.xlsx
└── README.md
```

The purpose of the `.pbi` and `.xlsx` entries is not documented. They are retained as-is; confirm whether they are intentional before renaming or removing them.

## Opening the Project

### Prerequisites

- Microsoft Power BI Desktop
- Microsoft Excel
- Windows operating system

### Run the dashboard

1. Clone this repository:

   ```bash
   git clone https://github.com/samjmaxwell/manufacturing-workplace-safety-performance-analysis.git
   cd manufacturing-workplace-safety-performance-analysis
   ```

2. Open `Dashboard Images/Business Safety Review.pbix` in Power BI Desktop.

3. If prompted to update or verify source paths, confirm that the Excel files in `Raw Files/` are selected as the data sources.

4. Select **Refresh** in Power BI Desktop to load the workbook data.

5. Explore the dashboard pages and use report slicers to filter the views.

> File names in the `.pbix` may contain existing absolute or relative source paths. If refresh fails, update the Excel connection paths in Power Query to match the location of this repository on your machine.

> Before redistributing this project, verify that every workbook and report contains only synthetic or appropriately anonymized data and that you have permission to publish it. Do not add confidential source records.

## Resume Highlights

- Designed a Power BI safety dashboard using multiple Excel-based operational datasets.
- Built a relational model and DAX measures to support executive-level KPI reporting.
- Developed incident, lost-time, severity, and compliance views for operational decision-making.
- Presented source relationships and analytical outputs through clear, business-oriented visualizations.

## Recommended Portfolio Improvements

- Replace synthetic or anonymized records with clearly documented sample data.
- Publish a public Power BI sample or short dashboard walkthrough video.
- Add a data dictionary and document source fields, refresh behavior, and DAX measures.
- Include validation checks for data quality and refresh failures.
- Improve file naming and folder structure to remove accidental placeholder files.
- Add a methodology section with KPI definitions and calculation formulas.

## Known Limitations

- This repository is a BI prototype rather than a production safety system.
- The workbook source and refresh configuration should be reviewed before redistribution or reuse.
- The README does not currently define every source field or KPI formula.
- No automated tests or data-validation pipeline are included.

## License

No license has been added to this repository. If the project is intended for public reuse or collaboration, add an appropriate open-source license and confirm that all included data is suitable for sharing.

## Author

**Samuel John-Maxwell**  
Charlottetown, Prince Edward Island, Canada  
Data Analytics & Process Improvement
