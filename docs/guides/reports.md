---
sources:
  - app/Http/Controllers/Admin/ReportController.php
  - app/Services/ReportManager.php
  - app/Reports/AbstractReport.php
  - resources/views/admin/reports/index.blade.php
  - resources/views/admin/reports/show.blade.php
  - lang/en/reports.php
  - modules/Reports/
---

# Reports

PNLCS includes 27 reports on income, invoices, clients, services, domains,
SSL, support, affiliates and promotions. Each report is a table you can
filter by date where that applies, and export as CSV.

## Where they are

**Reports** in the top bar. Every report needs the **view reports**
permission (see [Staff & Roles](staff-and-roles.md)). The same permission
opens **Billing → Transactions**.

The Reports page groups the reports by category: Financial, Client,
Service, Domain, Support, Affiliate and Promotion. The buttons at the top
show one category, or **All**. Each card is tagged **Date filter** when the
report has one, and **CSV export**.

## Filters

Reports tagged **Date filter** have **From** and **To** fields and a
**Generate** button. They start on the current month: the 1st of the month
to today. Both days are included.

Two reports work on a year or month instead, and start on the current one:

- **Annual Income Report** has a **Year** field.
- **Daily Performance** has a **Year** field and a **Month** list.

Press **Generate** after changing them.

All other reports show what is in the database now.

## Export

**Export CSV** (top right, shown when the report has rows) downloads the
table with the same filters, as `<report>-<date>.csv`. The file has the
column names as its first row. The totals row, and the figures and notes some
reports show under the table, are not included.

## The reports

| Report | Category | Filter | What it shows |
|---|---|---|---|
| **Active Services** | Service | — | Active services with client, product, domain, amount, cycle and next due date, soonest due first (up to 500). |
| **Affiliates Overview** | Affiliate | — | Each affiliate's visitors, balance, withdrawn and total earned, with totals. See [Affiliates](affiliates.md). |
| **Aging Invoices** | Financial | — | Unpaid, overdue and part-paid invoices with their total, the balance still owed and days overdue, in brackets 0-30, 31-60, 61-90 and 90+ days. |
| **Annual Income Report** | Financial | Year | Income, fees, refunds and net per month of the year, with totals. |
| **Clients by Country** | Client | — | Number of clients and active clients per country. |
| **Client Sources** | Client | — | Number of clients who came through an affiliate (*Affiliate referral*) and of those who did not (*Direct/Unknown*). |
| **Customer Retention** | Client | — | Customer churn and revenue churn for this month and the twelve before it, with the accounts as they stand today under the table. See [Customer Retention](#customer-retention). |
| **Daily Performance** | Financial | Month | For each day of the month: active orders, new invoices, paid invoices and new tickets. |
| **Disk Usage Summary** | Service | — | Disk used, limit and usage % per active service from the last usage poll, fullest first (up to 100). |
| **Domain Renewal Reminders** | Domain | — | Active domains expiring in the next 90 days, with registrar, days left and renewal amount. |
| **Domains Overview** | Domain | — | Number of domains and recurring revenue per status and registrar. |
| **Income by Product** | Financial | Dates | Revenue and number of invoices per product, from invoices paid in the period. Only hosting, setup fee and overage lines are credited to a product; domain, addon and upgrade lines are not. Add Funds top-ups and payments for several invoices are left out: the invoices their money pays are counted instead. |
| **Income Forecast** | Financial | — | Renewals due and projected income per month for the next 12 months, from active services. See [Income Forecast](#income-forecast). |
| **Income Summary** | Financial | Dates | Income, fees and refunds per month from transactions in the period. |
| **New Customers** | Client | Dates | New client accounts per month. |
| **Product Suspensions** | Service | — | Suspended services with the suspension reason. |
| **Promotions Usage** | Promotion | — | Each promo code with type, value, uses, limit, status (*Active*, *Expired*, *Maxed*), whether it recurs, and its dates. See [Promotions](promotions-and-addons.md#promo-codes). |
| **Sales Tax Liability** | Financial | Dates | Subtotal, tax, second tax and total per month from invoices paid in the period, without Add Funds top-ups and payments for several invoices. See [Tax Rules](tax-rules.md). |
| **Server Revenue Forecast** | Service | — | Active services and their monthly revenue per server (longer cycles divided into months). |
| **SSL Certificate Monitoring** | Domain | — | SSL certificate orders with status, expiry date and days left, soonest first. |
| **Support Ticket Replies** | Support | Dates | Number of ticket replies per staff member in the period (customer replies as *Client*). |
| **Support Ticket Volume** | Support | Dates | Tickets opened per month, with how many are open, answered and closed. |
| **Ticket Feedback Scores** | Support | — | Number of ratings and average rating per ticket department. |
| **Ticket Ratings by Staff** | Support | — | Number of ratings and average, lowest and highest rating per staff member who replied to the ticket. |
| **Ticket Tags** | Support | — | The 30 most used ticket tags. |
| **Top 10 Clients by Income** | Client | — | The ten clients who paid the most (payments less refunds), with email, company and number of invoices. |
| **Transactions List** | Financial | Dates | Payments in the period with client, gateway, transaction ID, amounts in and out, and fees (up to 500). |

Income figures come from recorded transactions. Affiliate commissions and
payouts are left out of the income reports, but **Transactions List** shows
them. Disk usage is updated by the scheduled usage poll (see
[Scheduled Commands](../reference/scheduled-commands.md)).

### Customer Retention

Each row is a month, newest first; the current one is marked *(so far)*.

- **Customers at Start**: customers with at least one recurring service when
  the month began. Active and suspended services count, on a billing cycle and
  with a price above zero. One-time and free services do not.
- **Customers Lost** and **Customer Churn %**: those who had none left at the
  end of the month, and their share of the customers at the start. Customers
  gained during the month are not in the figure.
- **MRR at Start**: monthly recurring revenue, each price spread over its
  billing cycle, in the default currency.
- **Revenue Lost** and **Revenue Churn %**: what the customers from the start
  of the month pay less at its end. A service replaced by another in the same
  month is not a loss.

Read the figures with these limits in mind:

- Past prices are not stored, so every month is worked out with today's
  prices. Upgrades and price changes do not show.
- Domains and addons are not included.
- Deleting a client removes them from past months too.
- A service that ended with no end date on record is in no month. A note under
  the table counts them, since churn may then be higher than shown.
- A service whose invoices were all left unpaid never counts as a customer
  once it has ended.

The small table underneath shows **Active Clients**, **Inactive/Closed**,
**Accounts Marked Active** and **Avg Client Age (days)**. *Accounts Marked
Active* is not a retention rate: an account keeps that status when its
services end.

### Income Forecast

The forecast runs from today to the same day next year. A service that renews
is counted at every renewal in that time: a monthly service twelve times, a
yearly one once. A service that will not be invoiced again (auto-renew off, a
cancellation waiting, or a one-time price) is counted once, on its due date.

Only active services with a due date from today on are counted, at their
current price. Domains, addons, suspended services and services already past
their due date are not in it.

## Adding a report

Reports are modules: a new report class in the reports folder appears on
the Reports page on its own. See [Writing a module →
Reports](../developer/modules.md#reports).
