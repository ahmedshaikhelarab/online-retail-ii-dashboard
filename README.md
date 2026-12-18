# Online Retail II: revenue dashboard (public dataset)

A dashboard built on a real, public dataset rather than on made-up data: every invoice line of a UK online giftware wholesaler, December 2010 to December 2011. The point of this one is that anyone can download the same file and check every number.

## The data
- Source: UCI Machine Learning Repository, Online Retail II, sheet "Year 2010-2011".
- Dataset page: https://archive.ics.uci.edu/dataset/502/online+retail+ii
- Licence: CC BY 4.0. Shared and adapted here with attribution.
- 541,910 raw invoice lines, 1 Dec 2010 to 9 Dec 2011, from a UK-registered online giftware wholesaler.
- 534,130 rows after cleaning. 19,960 invoices, 4,371 customer IDs, 38 countries.

## The preview
`Online-Retail-II-Dashboard-Preview.pdf` is five A4-landscape pages, one question each:

| Page | What it answers |
| --- | --- |
| 1 Summary | Net revenue, invoices, customers, average order, cancellation rate, November against October, and revenue by month. |
| 2 Markets | The twelve largest markets outside the UK in alphabetical order, with share and the change over the last 90 days. |
| 3 Products | The ten largest and ten smallest products by revenue, and a Pareto of the 3,901 goods SKUs with the 80/20 line. |
| 4 Time | Monthly revenue from a zero axis, month-on-month change, average order value by month, and the seasonality the file actually shows. |
| 5 Method | Source, licence, the eight cleaning steps in order, the calculation rules, and what the sample does not claim. |

## What the workbook contains
One sheet per page, plus the clean table:

| Sheet | What it holds |
| --- | --- |
| Summary | The KPI block, monthly revenue, country revenue and share, and the top ten products. |
| Countries | All 38 markets with revenue, share and the 90-day change. |
| Products | Top ten, bottom ten and the Pareto figures by SKU. |
| Time | Monthly revenue, month-on-month change and average order value by month. |
| Method | The cleaning steps, the rules and the row counts, written out. |
| Clean_Data | The first 100,000 clean rows, so the workbook stays openable; the rest is one download away from the raw file. |

## The numbers
- Gross revenue £10.64M; cancellations £894k, or 8.4% of gross; net revenue £9.75M.
- 19,960 invoices from 4,371 customers, an average order value of £488.
- The UK carries 92.3% of net revenue. The largest market outside it is the Netherlands at 2.9%; the smallest of the twelve is Portugal at 0.3%.
- November 2011 is 30.6% above October 2011, and those are the two strongest months in the file. December 2011 stops on the 9th, so it is a part month and is labelled as one.
- The largest 780 goods SKUs, 20% of the catalogue, carry 82.8% of net revenue.

## The cleaning
Eight steps, all listed on the Method page and in the Method sheet: read 541,910 rows; drop 1,454 rows with no description; drop 2,517 rows at a price of zero or below; no zero-quantity rows needed dropping; drop 5,268 exact duplicate rows; keep the 10,624 cancellation lines as negative revenue instead of deleting them; keep blank customer IDs in revenue and exclude them from the customer count; recompute revenue as quantity times price on every line. Result: 534,130 rows.

Two rules worth knowing before comparing with anyone else's figures: cancellations are counted separately so net revenue is the number to quote, and postage, manual, bank-charge and discount lines are left out of the product ranking, so it ranks goods rather than services.

## What is not in the repository
The raw 45 MB file. It is one download from the dataset page, and every figure here can be rebuilt from it with the rules above. Nothing in this workbook is estimated or invented. There is no cost column in the dataset, so there is no margin or profit figure anywhere here.

## Files
- Online-Retail-II-Dashboard-Preview.pdf: the five-page preview.
- Online-Retail-II-Dashboard.xlsx: the workbook behind it.
