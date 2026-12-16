# Banking Balance & Customer Segmentation

**Tracy Doan · Excel Analytics Coursework**

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346)
![Domain](https://img.shields.io/badge/Domain-Banking%20Analytics-12304A)
![Scope](https://img.shields.io/badge/Scope-Foundational%20BI-087F69)

## Overview

An early Excel-based banking analytics exercise focused on comparing balance movements, exploring customer groups, and presenting summarized results through pivot tables and charts.

This repository documents foundational business intelligence skills. It is a separate learning project, not a production banking system or a case study from my later banking employment.

## Business questions

- How do ending balances change between October and November?
- Which customer groups contribute to the balance distribution?
- Which records show full withdrawals or additional deposits, according to the exercise?
- How can a dashboard make balance movements easier to review?

## Analytical workflow

```mermaid
flowchart LR
    A[Excel exercise data] --> B[Balance comparisons]
    B --> C[Customer grouping]
    C --> D[Pivot summaries]
    D --> E[Excel dashboard]
```

| Component | Approach |
| --- | --- |
| Balance analysis | Compare opening/ending-period figures and changes using the exercise's original balance fields |
| Segmentation | Explore customer classifications and group-level summaries |
| Reporting | Use Excel pivot tables and charts to communicate patterns |
| Dashboard | Review the existing visualization of ending balances and period differences |

## Repository structure

```text
.
├── data/          # Original exercise workbook
├── workbooks/     # Worked Excel assignment
├── assets/        # Original dashboard image
└── README.md
```

The original files are preserved without modification. The dashboard is not embedded here because it contains record-level labels and staff-name fields.

## How to review

If authorized to access the underlying data, open the original exercise and worked assignment in Microsoft Excel. Inspect the worksheet calculations and pivot summaries, then compare the dashboard with its source data. Refresh pivot tables only after reviewing the workbook's data connections and source ranges.

## Limitations & data handling

- The original materials are learning artifacts; their data provenance and publication permissions are not independently established.
- The source contains customer identifier and staff-name fields. Do not assume that these files are anonymized or synthetic.
- No real customer outcomes, financial impact, production deployment or validated business results are claimed.
- The workbooks and dashboard were retained as supplied; formulas and pivot outputs have not been independently recalculated or validated as part of this documentation update.

## Portfolio context

This project represents the Excel and BI foundation of my progression toward SQL-based analytics, enterprise reporting and analytics engineering.

[GitHub profile](https://github.com/thodoan0208)
