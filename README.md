# PivotTables, Summary Statistics and Charts in Excel

**A Better Weekly Order for Aling Nena** · Day 3
DICT SPARK Scholar Program · CALABARZON (Region 4A), Philippines

**Author:** Tristan Jay B. Triñanes

---

## Overview

This repository holds my Day 3 workbook: an analysis of 12 weeks of daily product records for a neighborhood grocery store. I used PivotTables, summary statistics and three purposeful charts to help the owner decide what to change in her next weekly supplier order.

## The Business Question

> **Weekend shortages happen at the same time as weekday frozen-food waste. How can Aling Nena improve availability without creating avoidable waste?**

| | |
|---|---|
| **Period** | 31 Aug to 22 Nov 2026 (12 weeks) |
| **Data** | 3,024 product-day records, 36 products |
| **Focus** | Weekend availability and weekday frozen-goods waste |

## Key Findings

| Measure | Result |
|---|---|
| Weekend stockout rate | **24.07%** |
| Weekday frozen waste | **₱24,978.63** |
| Net sales | **₱426,625.65** |
| Tocino sales | 6.00 packs per weekend day vs 2.88 per weekday |
| Highest-waste week | Week starting 16 Nov (₱2,764.31) |
| Largest frozen-waste share | Tocino 250 g (31.20%) |
| Main cause of weekday frozen waste | Expiry or quality withdrawal (77.34%) |
| Highest weekend stockout | Tomato 250 g (50.00%, 12 of 24 weekend days) |

A stockout here means one product recorded as unavailable on one date, not one shopper.

## Decisions Recommended Before the Next Order

1. **Weekend availability:** Prioritise products with repeated weekend shortages, starting with Tomato 250 g. Check usable stock and confirmed deliveries before setting product-specific top-ups.
2. **Frozen weekday waste:** Review expiry dates and stock rotation, and separate expiry and quality causes from thawing and storage causes.
3. **A monitored trial:** Run a targeted weekend replenishment trial for high-stockout products, such as Tomato 250 g and Hotdogs 500 g. Track stockout days, unfilled requests and waste cost. Do not use one blanket ordering percentage.

## 🛠️ What I Did

1. **Looked up categories** with `VLOOKUP` (exact match) for all 3,024 records.
2. **Built five PivotTables** covering daily sales comparison, weekly frozen waste, frozen-waste shares, tocino receipts and waste, and stockout rate by product and day.
3. **Grouped dates** into seven-day blocks and checked them against the supplied week start.
4. **Calculated summary statistics** for 60 tocino weekdays: mean, median, minimum, maximum, range and standard deviation.
5. **Created three charts**:
   - A clustered bar chart comparing average daily units
   - A line chart of weekly frozen waste
   - A scatter chart of tocino receipts against waste
6. **Added an optional heatmap** of stockout rate by product and day.
7. **Wrote insights and decisions** on a one-page Summary sheet.

## Statistics: Tocino on Weekdays (60 days)

| Statistic | Value |
|---|---|
| Mean | 2.88 packs |
| Median | 3 packs |
| Minimum | 0 packs |
| Maximum | 11 packs |
| Range | 11 packs |

## Limitations

- The scatter chart shows little linear association (r ≈ 0.08). It does **not** show that larger deliveries caused waste.
- Observed sales can understate demand during stockouts.
- Supplier minimums, lead times, freezer capacity and budget were not available.
- Recommendations are for monitored trials, not final order quantities.

## Excel Skills Practised

`VLOOKUP` · `AVERAGE` · `MEDIAN` · `MIN` · `MAX` · `STDEV.P` · `SUM` · PivotTables · PivotCharts · date grouping · Show Values As percentage · bar, line and scatter charts · colour-scale heatmap

## Files

| File | Description |
|---|---|
| [`Aling-Nena-Weekly-Order-Analysis.xlsx`](Aling-Nena-Weekly-Order-Analysis.xlsx) | Raw data, products, PivotTables and one-page Summary |

**Workbook sheets:** `Raw_Data` · `Products` · `Analysis` · `Summary`

## Notes

- The store, products and data are a learning scenario from the program. No real customer data is included.
- Interpretation points are phrased cautiously on purpose: the data shows what happened, not why.

## About the Program

Completed as part of Day 3 of the DICT SPARK Scholar Program (Data Analytics and Visualisation).
