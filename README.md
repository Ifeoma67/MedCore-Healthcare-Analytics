# MedCore Health Supplies | Commercial & Operational Analytics

**Ifeoma Edeh | Microsoft Excel · Pivot Tables · Healthcare Supply Chain Analytics · Financial Intelligence**

## Overview
A portfolio case study evaluating a UK medical supplies distribution business. The analysis covers 2,153 unique orders from January 2025 to June 2026. It is simulated commissioned client work.

## Business objectives
Evaluate revenue, contribution profitability, product and customer concentration, regional performance and delivery efficiency to support commercial and operational decisions.

## Key performance indicators

| KPI | Result |
|---|---:|
| Revenue | £1,271,532 |
| Contribution profit (cached pivot) | £342,367.51 |
| Product and delivery cost (cached pivot) | £929,164.49 |
| Contribution margin | 26.93% |
| Average order value | £590.59 |
| Orders | 2,153 |
| Average delivery cost | £52.58 |
| Exact-date on-time rate | 55.36% |
| Average signed delivery variance | +0.18 days |

## Revenue and profitability
![Revenue and profitability dashboard](images/revenue-profitability.png)

- All six product categories fall below the case-study 40% margin target; Medical Equipment leads at 29.39%.
- Medical Equipment and Patient Monitoring account for 88.2% of revenue.
- H1 revenue decreased 0.30% from £426,206 in 2025 to £424,925 in 2026.
- Clinics contribute 25.34% of recorded contribution profit (not a segment margin).

## Operational performance
![Operational performance dashboard](images/operational-performance.png)

- 1,192 on time, 393 early, 414 late and 154 failed orders. Late or failed orders represent 26.38% of all orders.
- Scotland leads recorded regional revenue at £181,735.
- Review logistics performance and product pricing/costs before making changes.

## Methodology and limitations
Excel lookup formulas, derived financial metrics, Pivot Tables, charts and slicers support the two dashboards. Revenue and delivery metrics were checked against encounter-independent order records. Financial results were checked against saved pivot totals. The screenshots are dashboard exports.

The workbook combines calendar months across unequal year coverage.

## Documentation
- [Analytical case study](docs/case-study.md)
- [Technical methodology and validation](docs/technical-notes.md)

## Data governance
Raw workbooks and the original brief are not redistributed. The dashboard screenshots contain case-study customer names and are not live patient data.
