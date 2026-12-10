# Business Requirements Brief
**Project:** Supply Chain Delivery & Fulfillment Analytics (Power BI)
**Prepared by:** Ameya Diwate  |  **Date:** 10 Dec 2026
**Stakeholder (fictional):** Head of Supply Chain, DataCo Global
**Note:** This is a portfolio project built on the public DataCo Smart Supply Chain dataset. The stakeholder and company context are fictional.

## 1. Business problem
Management cannot see how reliably orders are delivered, where deliveries fail, or what late deliveries cost. Reporting today is a flat order file with no consistent definition of "on time", no view by market, shipping mode, or product category, and no way for regional managers to see only their own data.

## 2. Objectives
1. Measure on-time delivery performance and track it over time.
2. Find where and why delivery fails: market, region, shipping mode, product category.
3. Quantify revenue and profit attached to late deliveries.
4. Compare current performance with the same period last year.
5. Give each market manager a secure view of only their own data.

## 3. Business questions the report must answer
| # | Question | Where answered |
|---|---|---|
| 1 | What is our overall on-time delivery rate, and is it improving? | Executive Overview |
| 2 | Which markets and regions have the worst delivery performance? | Executive Overview, Logistics |
| 3 | Which shipping modes cause the most delays? | Logistics Performance |
| 4 | How many days late are late orders on average? | Logistics Performance |
| 5 | How much revenue and profit is attached to late orders? | Product & Profit Impact |
| 6 | Which product categories and departments are most affected? | Product & Profit Impact |
| 7 | Which individual orders are late in a given region or category? | Order Details (drillthrough) |

## 4. KPI definitions
| KPI | Definition |
|---|---|
| Total Orders | Distinct count of OrderID |
| Late Line | An order line where actual shipping days > scheduled shipping days (LateFlag = 1) |
| Late Orders | Distinct count of OrderID with LateFlag = 1 |
| On-Time % | (Total Orders - Late Orders) / Total Orders |
| Average Delay Days | Average of (actual - scheduled days) across late lines only |
| Revenue at Risk | Sum of Sales on late lines |
| Profit on Late Orders | Sum of Profit on late lines |
| On-Time % YoY Change | On-Time % minus On-Time % for the same period last year |
| Delivery Band | Excellent >= 95%, Acceptable 85-95%, Critical < 85% |

## 5. Users and access
| User | Needs | Access |
|---|---|---|
| Head of Supply Chain | Full overview, all markets | All data |
| Market managers | Their own market only | Row-level security by Market |
| Operations team | Delivery metrics, no profit figures | Object-level security hides Profit |

## 6. Data scope
- **Source:** DataCo Smart Supply Chain dataset (CSV), about 180k order lines, 2015-2018.
- **Grain:** one row per order item.
- **Connection mode:** Import (dataset is small enough to fit in memory; fastest performance).
- **Excluded:** customer email, password, product image and description columns (masked or not needed).

## 7. Deliverables
- Power BI report with 4 pages: Executive Overview, Logistics Performance, Product & Profit Impact, Order Details (drillthrough)
- Star-schema data model with a marked Date table
- DAX measures table with documented measures
- Row-level and object-level security
- Published report, dashboard, scheduled refresh, and app (where the account allows)
- GitHub repo with README, screenshots, and PDF export

## 8. Success criteria
- Totals reconcile exactly with the raw CSV (rows, orders, sales, late count).
- Every business question in section 3 can be answered from the report within 3 clicks.
- RLS tested with "View as role" for at least two markets.
- Report page load time documented before and after optimization.

## 9. Assumptions and limitations
- "Late" is defined from scheduled vs actual shipping days, not from the dataset's pre-built risk column; the two are reconciled in testing.
- The dataset is historical (2015-2018), so "last year" comparisons use dataset dates, not today's date.
- Dataset values are synthetic or anonymized; findings illustrate method, not a real company.
