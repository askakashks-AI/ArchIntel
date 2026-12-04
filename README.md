# ArchIntel

**Business Intelligence & Strategic Analytics for Architecture Consultancy**

An end-to-end BI portfolio project that integrates fragmented departmental data into an executive decision-support solution for a multidisciplinary architecture consultancy.

[View the executive dashboard][([./ArchIntel_Executive_Dashboard.html](https://askakashks-ai.github.io/ArchIntel/ArchIntel_Executive_Dashboard.html)](https://askakashks-ai.github.io/ArchIntel/ArchIntel_Executive_Dashboard.html)) · [Explore the analytical notebook](./ArchIntel_Edifice_BI_Pipeline.ipynb) · [Download the synthetic source data](./Architecture_BI_Synthetic_Source_Pack.zip)

> **Data disclaimer:** ArchIntel is an independent proof of concept built entirely with synthetic data. It does not represent the actual financial, commercial or operational performance of Edifice Consultants or any other architectural consultancy.

## Business context

Architecture consultancies generate revenue primarily through professional expertise, employee time and design services. Profitability depends on project pricing, resource deployment, delivery efficiency, scope control, billing and collections.

When Finance, HR, Operations, Design and Business Development maintain separate records, leadership may lack a consistent view of project economics and emerging business risks. ArchIntel addresses this challenge by integrating departmental data, establishing consistent KPI definitions and translating analytical findings into prioritized management actions.

## Project scope

| Parameter | Coverage |
|---|---:|
| Source datasets | 18 |
| Raw source records | 19,086 |
| Business units | 9 |
| Projects | 54 |
| Employees | 90 |
| Reporting period | Dec 2025 – Nov 2026 |
| Executive KPI cards | 12 |
| Interactive analytical figures | 10 |
| Management interventions | 7 |

The simulated business units cover Healthcare, Corporate, Scientific, Hospitality, Residential, Education, Airports, Industrial and Retail.

## Analytical capabilities

| Business dimension | Analysis implemented |
|---|---|
| Project financial performance | Recognized revenue, direct costs, contribution, margin and project-level exceptions |
| Workforce utilization and labor economics | Hours-based and cost-weighted utilization, labor costing, fee realization and financial multiplier proxies |
| Project budgeting and forecasting | Budget consumption, earned value management (EVM), CPI, SPI, estimate at completion (EAC) and forecast margin erosion |
| Design quality and scope management | Approval performance, revision frequency, rework, additional fee requests and incremental contribution |
| Billing and working capital | Invoice-level aging, collections, DSO proxy and revenue-to-billing gaps |
| Commercial performance | Opportunity conversion, probability-weighted pipeline, contracted backlog and revenue coverage |
| Specialist capacity planning | Role-level planned demand, available capacity and historical utilization-based scenarios |
| Organizational and BU profitability | Operating profit, overhead recovery, break-even labor multiplier and illustrative BU overhead allocation |

## Solution architecture

```mermaid
flowchart TD
    A[18 departmental CSV extracts] --> B[Bronze: DuckDB source tables]
    B --> C[Silver: SQL and Pandas cleaning and validation]
    C --> D[Gold: Integrated analytical datasets and KPIs]
    D --> E[Plotly charts and executive insights]
    E --> F[Standalone HTML dashboard and management action register]
```

The solution uses an ELT workflow and a logical medallion-inspired architecture. Raw tables and cleaned timesheets are persisted in DuckDB; intermediate and business-ready datasets are primarily developed using SQL and Pandas. It is a lightweight analytical solution, not a production data warehouse.

Data controls include source inventory reconciliation, duplicate detection, approved project identifier mapping, exclusion of pending timesheets, exception handling and labor cost reconciliation against Finance records. Business unit operating profit is reconciled to organizational operating profit.

**Technology stack:** Python · SQL · DuckDB · Pandas · Plotly · HTML/CSS · Google Colab

## Selected executive findings

All findings below relate to the fictional enterprise and reporting period.

| Finding | Management implication |
|---|---|
| Annual recognized revenue of ₹24.37 crore and operating profit of ₹4.03 crore (16.55% margin). Monthly operating margin declined from 44.94% in August to 13.63% in November. | Investigate project economics, fee realization and external expenditure rather than relying solely on utilization targets. |
| Nine of 22 ongoing projects forecast to exceed approved cost budgets, with ₹68.39 lakh in combined forecast overruns. | Prioritize high-exposure project recovery plans and validate remaining delivery costs. |
| ₹3.19 crore overdue out of ₹6.14 crore in outstanding receivables; annual DSO proxy of 67.06 days. | Target older and high-value invoices through coordinated collection reviews. |
| ₹58 lakh in pending additional fee requests; 17 of 18 pending requests older than 90 days. | Improve scope approval controls, commercial follow-up and pricing of additional work. |
| On-time design approval rate of 27.52%, with 91 outstanding overdue approvals. | Investigate approval dependencies, client coordination and revision causes. |
| November aggregate capacity surplus of 1,868.72 hours masks role-specific shortages; the productive capacity scenario estimates 1,825.92 hours of combined specialist shortages. | Align resources by role and project requirements before committing to recruitment. |
| Contracted backlog of ₹5.60 crore (2.76 months of historical revenue), alongside a ₹7.86 crore probability-weighted pipeline. | Strengthen commercial continuity and align prospective work with delivery capacity. |

The dashboard translates these findings into seven management interventions with supporting evidence, suggested owners, initial review windows and success measures.

## Executive dashboard

The standalone HTML dashboard includes financial performance, project delivery and risk, workforce capacity, working capital, commercial performance and a consolidated management action register.

Download `ArchIntel_Executive_Dashboard.html` and open it in a web browser. Plotly JavaScript is embedded in the file, enabling offline chart interaction without Python or a database connection. GitHub's file preview may show HTML source rather than render the interactive dashboard.

## Repository structure

```text
ArchIntel/
├── README.md
├── ArchIntel_BI_Pipeline.ipynb
├── ArchIntel_Executive_Dashboard.html
└── Architecture_BI_Synthetic_Source_Pack.zip
```

The source archive includes 18 CSV datasets, a data dictionary, a fixed-seed synthetic data generator and validation controls.

## Reproduce the analysis

1. Download the notebook and synthetic source archive.
2. Open `ArchIntel_BI_Pipeline.ipynb` in Google Colab using a fresh runtime.
3. Run all cells in sequence. The notebook installs DuckDB and initializes the analytical database.
4. Upload the source ZIP when prompted. The notebook extracts the files, loads the source tables and runs the analytical pipeline.
5. Review the reconciliation outputs, executive visualizations and management recommendations.
6. Download the regenerated `ArchIntel_Executive_Dashboard.html` and open it in a browser.

## Assumptions and limitations

- All monetary values are in INR and exclude GST. The source does not model opening receivables, credit notes, write-offs or complete cash outflows.
- Revenue follows a synthetic progress-based rule. NSR, fee realization and DSO use explicitly defined proxies.
- BU overhead allocations are illustrative, not evidence of avoidable costs.
- Pipeline probabilities are assumed; won opportunities are not directly linked to executed contracts. Backlog coverage is not a time-phased revenue forecast.
- Specialist capacity scenarios use historical utilization rather than approved future staffing targets. Forecast exposures are not realized losses.
- The dashboard is an interactive reporting snapshot, not a live-connected BI application. Data changes require notebook execution and dashboard regeneration.

## Project takeaway

ArchIntel demonstrates how industry-specific business understanding, cross-functional data integration, financial modeling and executive communication can turn departmental records into a coherent management decision-support framework. The emphasis is on business relevance, transparent calculations and actionable insights rather than technical complexity for its own sake.
