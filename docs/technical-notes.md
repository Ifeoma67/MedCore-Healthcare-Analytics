# Technical methodology and validation

## Workbook structure
Deliveries (2,153 rows, 28 populated field headers); Pivot Analysis Dashboard 1; Pivot Analysis Dashboard 2; Dashboard 1_Analysis; Dashboard 2_Analysis; Resources. Excel lookup formulas reference external product/customer tables. The supplied analysis workbook has missing cached results for lookup-derived fields including Unit Cost, Product Category, COGS and Profit/Loss; saved pivot results are available. Refresh and validate external references in Excel before distribution.

## Metric definitions
- Revenue = SUM(Sales Value).
- Combined cost (labelled COGS in workbook) = Unit Cost × Quantity Ordered + Delivery Cost.
- Contribution profit = Sales Value − combined cost.
- Contribution margin = SUM(Profit/Loss) / SUM(Sales Value), not mean row margin.
- Average order value = revenue / distinct order count (one row per order here).
- Exact-date on-time rate = count On Time / all orders.
- Delivery variance = actual delivery date − expected delivery date; positive means late. Mean +0.18059 days across 1,999 nonblank records; 154 failed records have no actual date or variance. This is not delivery duration.
- H1 YoY = (424925 − 426206) / 426206.

## Validation findings
- 2,153 unique order IDs; revenue £1,271,532 and delivery cost £113,205.49 independently recalculated from order fields.
- Saved financial pivot totals reconcile: £929,164.49 + £342,367.51 = £1,271,532. Independent recalculation of cost is blocked by missing external lookup values.
- Delivery performance counts reconcile to 2,153.
- Fulfilment status has inconsistent casing; saved pivot combines variants.
- NorthWest and North West are separate source labels; confirm equivalence before merging.
- Monthly pivot groups January–December across both years; January–June have two years of observations, July–December one. Replace with year-month chronology before interpreting MoM growth.
- Rename dashboard card Avg Delivery Days to Avg Delivery Variance (days); clarify exact-date on-time denominator.
- Dashboard date banner is a display date, not the transaction period.
- Customer segment chart measures share of contribution profit, not margin by segment.

## Governance
Do not publish source workbooks or external linked data until redistribution permission is confirmed. Review customer names in dashboard images and mask if needed. Maintain controlled access to commercial data, document transformations and report uncertainty transparently. No claim of implemented enterprise access controls or formal compliance certification is made.
