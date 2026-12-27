---
sources:
  - routes/console.php
  - app/Services/InvoiceGenerationService.php
  - app/Services/BillingCycleHelper.php
  - app/Console/Commands/PaymentReminderCommand.php
  - app/Console/Commands/SuspensionCommand.php
  - app/Console/Commands/TerminationCommand.php
  - app/Console/Commands/UnsuspendOnPaymentCommand.php
  - app/Services/UnsuspendOnPaymentService.php
  - app/Listeners/UnsuspendOnPaymentListener.php
  - app/Console/Commands/LateFeeCommand.php
  - app/Console/Commands/ProcessCancellationsCommand.php
  - app/Services/AutoChargeService.php
  - app/Support/AutoCharge.php
  - app/Listeners/RenewOnPaymentListener.php
  - app/Services/PaymentService.php
  - resources/views/admin/settings/general.blade.php
  - app/Services/InvoiceLineDescription.php
  - app/Services/AddonService.php
  - app/Services/ServicePayMethod.php
  - app/Services/InvoiceService.php
  - app/Console/Commands/RenewalNoticeCommand.php
  - app/Console/Commands/InvoiceGenerationCommand.php
  - app/Console/Commands/TaxRatesUpdateCommand.php
  - app/Support/BillingSchedule.php
  - resources/views/admin/products/edit.blade.php
---

# The Billing Lifecycle

This page explains what PNLCS does *on its own*, on a schedule, without you
lifting a finger — how a service goes from active to renewed, or from unpaid to
suspended to terminated.

!!! important "This all depends on the cron runner"
    Every automated step below is driven by the scheduled task runner. If cron
    isn't running, none of this happens. See
    [Scheduled Commands](../reference/scheduled-commands.md).

The settings named below are on **Setup → General Settings**: the Invoices,
Automatic Payment and Late Fees cards on the **Invoicing** tab, the Automation
card on the **Automation** tab.

## Recurring billing

Each active service has a **next due date**. **Raise renewal invoices (days
before due)** (Invoices card, default 14) before that date, PNLCS generates a
**renewal invoice** and emails it to the customer. One invoice per customer
collects everything of theirs that falls due in the same run: services, addons
and domains. Renewals on different dates are invoiced on their own days, so a
customer can get several small invoices. A service the customer has set to
be charged to a card other than their default is invoiced apart, with its
addons ([A card for each service](../guides/payment-gateways.md#a-card-for-each-service)).
The invoice is due after **Default
payment due (days)** (default 14), so with the defaults it falls due on the
service's due date. The due date can also move to the end of the month, and a
client can have payment terms of their own
([Due dates and payment terms](../guides/invoices.md#due-dates-and-payment-terms)).

With **Prepare renewal invoices as drafts, issued by staff** ticked (Invoices
card, off by default), the run prepares drafts instead: they get no number
and are not emailed until staff issue them
([Draft renewal invoices](../guides/invoices.md#draft-renewal-invoices)).

The run starts once a day at the time set in **Daily billing run starts at**
(Invoices card), 06:00 by default. The label names the time zone the time is
in, UTC unless your server's configuration says otherwise. The jobs that
belong to the run move with it ([What runs when](#what-runs-when)). Staff can
also start it by hand, for every client or for one, with **Generate due
invoices now** ([Invoices](../guides/invoices.md#generate-due-invoices-now)).
Only one run goes at a time, whoever started it.

With **Invoice each renewal separately** ticked, each service (with its own
addons), each domain and each lone addon gets an invoice of its own, so a
customer can renew one and let another lapse.

### One invoice a month

Set **Consolidated billing day** to a day of the month (1–28) to bill each
customer once a month instead. On that day everything due before the same day
next month, plus the lead above, goes on one invoice per customer. With the
1st and 0 days, the invoice raised on 1 December covers everything renewing in
December; with the 1st and 31 days it covers January too, so customers pay a
month ahead. Between billing days PNLCS raises only what would otherwise be
invoiced late, such as a service ordered since the last billing day, at the
usual lead. Renewal dates do not move to the billing day: each service and
domain keeps its own due date, only its invoice comes earlier.

**Billing day reaches ahead (months)** (1 to 3, off by default) counts in
whole calendar months instead of days, since months are not all the same
length: with the 1st and 1 month, the invoice raised on 1 February covers
everything due up to 31 March.

No renewal invoice is raised for a service whose customer turned auto-renew
off, or that has a cancellation request waiting. Paying the renewal invoice
moves the service's next due date on by one billing cycle.

A renewal is paid in advance. The service's line on the renewal invoice names
the period it pays for: from the current due date to the last day before the
date the payment moves it to. A monthly service due on 27 November reads
`2026/11/27 - 2026/12/26`. Whether a line shows this date range, the billing
cycle, or both (the default) is set with **Invoice line period description**
on the Invoices card ([Invoices](../guides/invoices.md#what-a-recurring-line-says)).

An addon bought for a running service takes the service's due date: its
first invoice charges only the days left in the period the service is already
paid for, and it renews with the service from then on
([Product addons](../guides/promotions-and-addons.md#how-addons-are-sold-and-billed)).

Supported cycles: monthly, quarterly, semi-annually, annually, biennially,
triennially, and a term of any length from 1 to 12 months (for example seven
months) on products whose module sets such terms, such as
[Panelica licenses](../guides/sell-panelica-licenses.md).
A term renews for the same length.

### Renewal notice

Set **Renewal notice day** (Invoices card; 1–28, off by default, and only
with a consolidated billing day) to email each customer, on that day of the month, the list of what the next billing day
will invoice them for: each service, addon and domain with its renewal date
and amount, and the total with the tax the invoice will add. The customer has
until the day before the billing day to cancel a service or switch a domain's
automatic renewal off; what they keep needs nothing from them. The list comes
from the same query the billing run uses, so it is what they are invoiced for,
less what they cancel in between.

The notice goes out once a month (`pnlcs:renewal-notice`, daily, at 09:30 by
default, does nothing on other days).
`php artisan pnlcs:renewal-notice --dry-run` prints
what it would send, on any day. The wording is the **Renewal Notice** email
template, with `{billing_date}`, `{cancel_by}`, `{account_name}` and
`{renewal_list}`.

## Payment reminders

Unpaid invoices get **reminder emails** at fixed points: **7, 3 and 1 day**
before the due date, and **1, 3, 7 and 30 days** after it. **First payment
reminder** (Invoices card) sets where they start: *7 days before due* (the
default), *3 days before due*, *1 day before due* or *Only after the due
date*. With short payment terms, such as 7 days, choose *3 days before due*.
No reminder goes out on the day the invoice was created, and none for a
draft. Each invoice remembers the last reminder it got, so a reminder is
never sent twice; if the scheduler missed a day, the next run sends the latest
reminder due. When staff move an invoice's due date, its reminders start
again for the new date
([Move a due date](../guides/invoices.md#move-a-due-date)).

## Overdue → Suspend → Terminate

If an invoice isn't paid:

1. **Overdue** — the day after its due date, an unpaid or partially paid
   invoice is marked overdue, and the reminders after the due date go out.
2. **Auto-suspend** — once the invoice has been overdue for more than
   **Suspend after (days overdue)** (Automation card, default 3), the
   customer's active services are **suspended** on the server (the site goes
   offline, the account still exists). By default this suspends every active
   service of that customer, not only the one on the invoice; tick **Suspend
   only the services on the overdue invoice** to suspend just those (the
   service, its overage and its addons). To hold one service back, set **Do
   not suspend until** on the service's page.
3. **Auto-terminate** — off by default. With **Automatically terminate
   services suspended for non-payment** ticked, a service that has been
   suspended for **Terminate after (days suspended)** (default 30) while the
   customer still has an overdue invoice is **terminated** (the account and
   its data are deleted). A service staff suspended by hand is left alone;
   only a suspension made by auto-suspend counts. `php artisan pnlcs:auto-terminate --dry-run` lists
   what it would terminate.

**A product can keep its own periods.** **Suspend after (days overdue)** and
**Terminate after (days suspended)** on the product's edit page (Product
details card) override the general settings for its services; left empty,
the Automation card applies. A product with its own *terminate after* is
terminated on that schedule even while automatic termination is off for the
rest. Set **Suspend after (days overdue)** to `-1` to never suspend the
product's services for non-payment; no suspension email is sent for them
either.

**A product can promise a notice before termination.** Set **Notice before
termination (days)** on the product's edit page (1 to 365; empty, the
default, means no notice). The customer of a service suspended for
non-payment is then emailed the date the service ends, that many days ahead
(the **Service Termination Notice** email template), and the service is not
terminated before that date. Paying before the date switches the service
back on and it does not end. A notice sent during an earlier suspension does
not count, and a service whose customer has no email address is not
terminated. The notice is sent by the same daily run that terminates
(`pnlcs:auto-terminate`), so it needs automatic termination switched on, or
the product's own **Terminate after (days suspended)**.

Once the customer has paid, a service suspended for non-payment is
**automatically unsuspended** as soon as the payment is booked, provided
nothing on it is still unpaid and the customer has no other invoice overdue
past the suspension grace period. A check every 30 minutes catches anything
the payment did not switch back on, such as a service that was still waiting
on another debt.
A bank-transfer notice that moves an invoice to *Payment Pending* is not a
payment: the service stays suspended until the money is in, recorded by you
or by the [Bank payments add-on](../guides/payment-gateways.md#bank-payments-add-on).

While a service is suspended the customer can still open it and download what
is theirs, but the panel login, the module buttons and the hosting tabs are
refused.

## Late fees

You can add a **late fee** to overdue invoices (Late Fees card). **Charge**:
*Do not charge late fees* (the default), *A fixed amount*, or *A percentage of
the invoice* (of what its lines add up to, after discounts and before any
credit), with the **Amount** and **Days overdue before
charging** (default 3). The fee is added once per invoice, as an untaxed line.

## Auto-renew and automatic payment

Services and domains **auto-renew** unless the customer turns it off: PNLCS
raises the renewal invoice, and the customer pays it.

PNLCS charges a stored card only when **Automatic Payment** is switched on
(Automatic Payment card; off by default). Then, every day, each unpaid
invoice due within **Charge this many days before the due date** (default 3),
or already past due however old, is charged to the customer's stored card
(the default one, or the card chosen for the service), at most **Attempts per invoice**
(default 3) times, **Days between attempts** (default 3) apart. It works with
cards stored through Stripe, iyzico or PayPal, and never for a customer who
turned **Automatic payment** off on their **Payment Methods** page. The invoice
of a new order (paid at checkout), Draft, *Payment Pending* and *Collections*
invoices are never charged.
`php artisan pnlcs:auto-charge --dry-run` shows what the next run would
charge.

## Cancellations

A customer can ask to cancel a service, **Immediate** or at the **End of
Billing Period**. The nightly run ends the service on the day the request asks
for (terminating the account on its server) and marks it **Cancelled**.

**Cancelling a renewal invoice** does not stop the renewal: the next billing
run raises it again. That is what you want when the invoice was wrong and you
expect a corrected one. When it should not come back, choose **Cancel, Do Not Raise
Again** instead, on the invoice (shown when it bills a renewal) or as a bulk
action on the invoice list. Over the API, send
`stop_rebill` with `status=cancelled` to `updateinvoice`.

The service, addon or domain then keeps its due date, and **nothing is invoiced
for it while that date stands**. The cancelled invoice says so. Once the date
moves on, because a renewal is paid or staff change it, the next invoice is
raised as usual. To bill the item without waiting for that,
[create an invoice](../guides/invoices.md#bill-a-clients-services-add-ons-and-domains)
for the client and tick it there; the client can also press **Renew now** on
the page of an active service or domain. Until then the service keeps running
unpaid: a cancelled invoice suspends nothing.

To stop billing a service for good, switch its auto-renew off or cancel the
service. PNLCS can email the customer some days before such a service ends:
see [Service Expiry Notice](../guides/service-expiry-notice.md).

## Refunds

You can **refund** a paid invoice — fully or partially — through the original
gateway or offline for bank transfers. Once everything paid on it has been
refunded, the invoice moves to *Refunded*; after a partial refund a paid
invoice stays *Paid* (and a *Partially Paid* one stays *Partially Paid*). The
money is returned via the gateway. A refund can also issue a credit note
(off by default; [Credit notes](../guides/invoices.md#credit-notes)).

## What runs when

The times are the defaults. Tasks marked * belong to the daily billing run:
they move with **Daily billing run starts at** and keep their order and their
distance from it. Which start times are refused, and when a change takes
effect, is in [Scheduled Commands](../reference/scheduled-commands.md).

| Task | Schedule |
|------|----------|
| Process cancellations | Daily, 02:00 |
| Database backup * | Daily, 04:30 |
| EU VAT rate update (only when switched on) * | Daily, 05:20 |
| Currency rate update * | Daily, 05:30 |
| Generate renewal invoices * | Daily, 06:00 |
| Mark overdue invoices * | Daily, 06:30 |
| Automatic payment (only when switched on) * | Daily, 06:45 |
| Auto-suspend unpaid services * | Daily, 07:00 |
| Apply late fees * | Daily, 07:30 |
| Payment reminders * | Daily, 08:00 |
| Auto-terminate (only when switched on) * | Daily, 08:00 |
| Service expiry notice (only when switched on) | Daily, 08:45 |
| Renewal notice (only on the renewal notice day) * | Daily, 09:30 |
| Unsuspend on payment (check for what the payment did not switch back on) | Every 30 minutes |
| Retry failed provisioning | Every 5 minutes |
| Add-on fulfilment queue (does nothing unless switched on) | Every 5 minutes |
| Read bank mailboxes (Bank payments add-on, while active) | Every 5 minutes |
| Import support mailboxes | Every 5 minutes |

Full list and command names: [Scheduled Commands](../reference/scheduled-commands.md).

## You're always in control

Every automated action can also be done **manually** from the admin panel —
create an invoice, mark it paid, suspend a service, issue a refund, accept an
order. Automation just handles the routine so you don't have to.
