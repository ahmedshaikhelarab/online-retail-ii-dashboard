# Online Retail II: revenue dashboard (public dataset)

A dashboard built on a real, public dataset rather than on made-up data: every invoice line of a UK online giftware wholesaler, December 2010 to December 2011. The point of this one is that anyone can download the same file and check every number.

## The data
- Source: UCI Machine Learning Repository, Online Retail II, sheet "Year 2010-2011".
- Dataset page: https://archive.ics.uci.edu/dataset/502/online+retail+ii
- Licence: CC BY 4.0. Shared and adapted here with attribution.
- 541,910 raw invoice lines, 1 Dec 2010 to 9 Dec 2011, from a UK-registered online giftware wholesaler.
- 536,594 lines after cleaning; 527,797 sales lines and 8,797 cancellation lines.

## What the workbook contains
| Sheet | What it holds |
| --- | --- |
| Dashboard | The one page: six KPI cards, revenue by month, the markets outside the UK, the top 10 products by revenue, and four written takeaways. A4 landscape. |
| Summary | The tables behind every chart: monthly revenue, country revenue and share, the KPI block, and the top 10 products. |
| Data_Notes | The source, the licence, the five cleaning rules with the reason for each, and the row counts. |

## The numbers
- Gross revenue £10.30M; cancellations £717k, or 7.0% of gross; net revenue £9.58M.
- 19,778 invoices from 4,334 customers, an average order value of £521.
- The UK carries 85.2% of sales. The largest market outside it is the Netherlands at 2.8%.
- November 2011 is 31.7% above October 2011, and those are the two strongest months in the file.

## The cleaning
Five rules, all documented in Data_Notes with the reason for each: keep rows with a description and a price above zero, drop non-product stock codes such as POST and BANK CHARGES, split cancellations out instead of netting them away, treat December 2011 as partial because the file ends on 9 December, and keep the customer ID only where it exists.

## What is not in the repository
The raw 45 MB file. It is one download from the dataset page, and every figure here can be rebuilt from it with the rules above. Nothing in this workbook is estimated or invented.

## Files
- Online-Retail-II-Dashboard.xlsx: the workbook.
- Online-Retail-II-Dashboard-Preview.pdf: the dashboard page on its own.
