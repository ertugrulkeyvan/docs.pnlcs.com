---
sources:
  - app/Http/Controllers/Admin/InvoiceController.php
  - app/Services/InvoiceService.php
  - app/Services/PaymentService.php
  - app/Services/ProformaService.php
  - app/Hooks/proforma.php
  - app/Http/Controllers/Admin/ClientCreditController.php
  - app/Http/Controllers/Client/InvoiceController.php
  - app/Http/Controllers/Client/FundsController.php
  - app/Http/Controllers/Admin/ProductController.php
  - app/Services/InvoicePdfService.php
  - app/Listeners/SendNotificationListener.php
  - app/Support/formatting.php
  - app/Support/TaxNotice.php
  - resources/views/admin/invoices/create.blade.php
  - resources/views/admin/invoices/show.blade.php
  - resources/views/admin/clients/credit.blade.php
  - resources/views/admin/settings/general.blade.php
  - resources/views/pdf/invoice.blade.php
  - resources/views/admin/products/invoice-items.blade.php
  - resources/views/admin/clients/show.blade.php
  - app/Models/Invoice.php
  - app/Services/InvoiceLineDescription.php
  - app/Mail/InvoicePaidMail.php
  - app/Services/ServicePayMethod.php
  - app/Services/UnsuspendOnPaymentService.php
  - app/Services/InvoiceGenerationService.php
  - app/Services/InvoiceSelectedItems.php
  - app/Services/PaymentFeeService.php
  - app/Http/Controllers/Admin/BulkActionController.php
  - app/Support/BillingAddressRequirement.php
  - resources/views/admin/invoices/index.blade.php
  - resources/views/admin/clients/edit.blade.php
  - app/Services/InvoiceMergeService.php
---

# Invoices, Credit and Refunds

Most invoices raise themselves: one when a customer orders, then one for each
renewal ([The Billing Lifecycle](../concepts/billing-lifecycle.md)). This page
covers what staff do by hand: writing an invoice, recording a payment,
cancelling, refunding and managing a customer's credit balance. What each
status means is on
[Products, Services, Orders & Invoices](../concepts/products-services-orders-invoices.md#invoice-the-bill).

**Billing → Invoices** opens on the **Unpaid** tab, overdue invoices included.
The other tabs are **All**, **Awaiting approval** (bank transfers a customer
reported), **Paid**, **Overdue**, **Cancelled** and **Drafts**, plus **Needs
checking** when automatic payment is on. Tick invoices to mark them paid,
cancel, send or remind them in one go, or to
[merge them](#merge-open-invoices). Click a column heading (number,
client, date, due date, total or status) to sort the list by it; click again
to turn the order round.

## Generate due invoices now

Renewal invoices are raised once a day, at 06:00 by default
([The Billing Lifecycle](../concepts/billing-lifecycle.md#recurring-billing)).
**Generate due invoices now** starts the same run at once, with the same
rules about what is due and how it is split into invoices:

- on **Billing → Invoices**, for every client (it asks first);
- on the **Invoices** tab of a client's page, for that client only.

Both need the permission to create invoices. When the run ends, a message
lists the invoices it created, or says that nothing was due. Only one run
goes at a time: the button, the daily run and the API's `geninvoices` share
one lock, so the same renewal is never invoiced twice. If a run is already
going you are told *An invoice run is already in progress. Try again in a few
minutes.*

## Create an invoice by hand

**Add New → New Invoice**, or **Add invoice** on the **Invoices** tab of a
client's page (staff with the permission to create invoices), which opens the
same form with that client chosen:

1. **Select Client**.
2. To bill things the client already has, open **Services, add-ons and
   domains** and tick them
   ([Bill a client's services, add-ons and domains](#bill-a-clients-services-add-ons-and-domains)).
3. Add the **Line Items**. Typing a **Description** suggests your active
   products (at their cheapest billing cycle) and your catalogue items; picking
   one fills in the price, unit and tax. Each line has a **Qty**, a **Unit**,
   a **Tax** rate and a **Price** before tax. **+ Add Item** adds a line.
4. **Notes** are printed on the invoice.
5. **Dates**: the **Invoice Date** is today and the **Due Date** follows the
   client's payment terms ([Due dates and payment terms](#due-dates-and-payment-terms));
   it moves when you pick another client or invoice date. Change either.
6. **Payment Method**: your enabled gateways, **Bank Transfer** and
   **Manual**. The customer's default is preselected.
7. Check the **Summary** (net, tax per rate, gross) and press **Create
   Invoice**.

The **Tax** list offers the tax rules that apply to the customer's country,
the rates your [catalogue](#the-catalogue) items carry (so a catalogue item
can be sold at its own rate to a customer in another country), and 0%. A
catalogue item saved with a rate but no tax label is offered under its tax
rule's name, or else under the rate itself (for example `23%`). Each line
keeps the rule it was built with, so lines under one rule
share one row in the tax breakdown. Tax is worked out line by line. For a
customer marked tax exempt, a line with a rate above 0% is written at 0%
whatever you pick ([Tax Rules](tax-rules.md#invoices-you-build-by-hand)).

Once saved, the invoice gets the next number, any credit balance the customer
has is put towards it, and it is emailed to them (**Invoice Created**). A
customer with a group discount gets the discount as a line of its own, one
per tax rate on the invoice.

### Bill a client's services, add-ons and domains

A line you type is only text and an amount: paying it renews nothing. To
bill a service, an add-on or a domain itself, tick it in **Services, add-ons
and domains** on the form. The block starts closed; **Show** opens it once a
client is chosen, and what you ticked is still sent when you close it again.

Each ticked item is billed as a renewal, with the line, price and period the
daily run would write: paying the invoice renews it and moves its next due
date on. You can do this before the item is due, or for a service whose
customer turned auto-renew off. Typed lines can go on the same invoice.

The list offers:

- services that are active or suspended;
- add-ons that are still billed, on a service that is not pending,
  terminated, cancelled or fraud;
- domains that are active or in their grace period;

each only when it has a next due date and a price above zero. An item that is
already on an open invoice is greyed out with *On open invoice #...* and
cannot be ticked: pay or cancel that invoice first.

You can also start from the client's page: tick rows on its **Services** or
**Domains** tab and press **Invoice selected items**. The form opens with
that client and those items chosen.

An invoice made this way is issued at once, also when renewal invoices are
[prepared as drafts](#draft-renewal-invoices).

### The catalogue

Goods and services you bill often, but do not sell in the shop, go in the
catalogue: **Setup → Invoice items → Add Invoice Item**, with a **Product
Name**, **Price**, **Unit**, a **Group** and one of your tax rates. They are
offered in the description box of a new invoice.

The **Invoice items** page lists them 25, 50 or 100 to a page, filtered by
group and sorted by group, name or price. **Groups and subgroups** on the
same page sorts them into groups, each with at most one level of subgroups
(**New group**, with the **Type** *Group* or *Subgroup* and, for a subgroup,
its **Parent group**). Deleting a group leaves its items without a group; a
group that still has subgroups cannot be deleted until they are.

## Change an invoice

On the invoice's page, each line's description, quantity, unit, price and tax
rule can be edited in place (press Enter to save), **+ Add Item** adds a blank line
and **×** deletes one. Totals are recalculated each time.

The lines of a **Paid**, **Cancelled** or **Refunded** invoice cannot be
changed: the controls are hidden, and PNLCS answers *Line items cannot be
changed on a paid, cancelled or refunded invoice.* Correct such an invoice
with a refund or a new invoice. A **Partially Paid** invoice stays editable,
and the customer may already have its PDF.

The buttons at the top depend on the status:

| Button | Shown for | What it does |
|---|---|---|
| **Paid** | Unpaid, Overdue, Partially Paid, Payment Pending | Records a payment (below) |
| **Refund** | Paid, Partially Paid | Opens the refund form ([Refunds](#refunds)) |
| **Issue** | Draft | Numbers the draft and sends it ([Draft renewal invoices](#draft-renewal-invoices)) |
| **Delete draft** | Draft without a number | Removes the draft |
| **Cancel** | anything not Paid, Cancelled, Refunded or Draft | Voids the invoice |
| **Cancel, Do Not Raise Again** | the same, when the invoice bills a renewal | Voids the invoice and holds its renewals back ([Cancel](#cancel)) |
| **Delete proforma** | proformas (greyed out unless the proforma is unused) | Removes the proforma ([Delete an unused proforma](#delete-an-unused-proforma)) |
| **Send** | anything but a Draft | Emails the invoice again |
| **Remind** | Unpaid, Overdue, Partially Paid, Payment Pending | Sends a payment reminder now |
| **Charge card now** | open invoices, with automatic payment on and a stored card | [Stored cards and automatic payment](payment-gateways.md#stored-cards-and-automatic-payment) |
| **Download PDF** | always | The PDF the customer gets |

### Due dates and payment terms

A new invoice is due **Default payment due (days)** after its date (default
14; **Setup → General Settings → Invoicing → Invoices**). Two things change
that:

- **Move the due date to the end of that month (e.g. 30 days end of month)**,
  on the same card, off by default. With it on, the days are counted first
  and the due date then moves to the last day of the month it lands in: with
  30 days, an invoice of 1 February is due on 31 March.
- **A client's own terms.** On the client's form (**Clients → the client →
  Edit Client**), **Payment terms (days)** and **Due at the end of the
  month** (*As the general setting*, *Yes* or *No*) replace the general
  settings for that client. Each one left empty falls back to the general
  setting.

Renewal invoices, invoices you create by hand, the first invoice of an add-on
ordered later and the invoice of an order you set back to Pending all take
their due date this way.

### Move a due date

When you agree a later date with a customer, press **Change** next to the
**Due Date** on the invoice's page, pick the date and save. This works for a
Draft, Unpaid, Overdue, Partially Paid or Payment Pending invoice, needs the
permission to manage invoices, and the new date cannot be before the invoice
date.

Reminders, automatic suspension and card charges all follow the new date.
The reminders start again for it, an Overdue invoice given a date that is
not past goes back to Unpaid, and the change is written to the activity log.

### Record a payment

**Paid** opens **Mark Invoice as Paid**: the **Gateway** it came through, a
**Transaction ID (optional)** and the **Amount**.

- Less than is owed: the invoice becomes **Partially Paid**.
- More than is owed: the invoice is paid and the rest goes to the customer's
  credit balance.
- A transaction ID already recorded for the same gateway is never counted
  twice.

The amount is pre-filled with what is still owed; change it to what you
actually received. Choosing **Credit** as the gateway pays from the customer's
credit balance, at most the balance and what is owed; it is refused when the
customer has no credit (see [Use credit](#use-credit)).

Paying an invoice in full sets off everything that follows a payment: the
order is accepted, services are set up or renewed, and a service that was
suspended for non-payment is unsuspended straight away once the customer owes
nothing more that would suspend it.

For bank transfers in złoty, the
[Bank payments add-on](payment-gateways.md#bank-payments-add-on) can match
incoming transfers to invoices and record the payment for you.

### Cancel

**Cancel** voids an unpaid invoice. Anything paid on it, and any credit
balance that was applied to it, goes back to the customer's credit balance. A
paid invoice cannot be cancelled; refund it.

On an invoice that bills a renewal, **Cancel** lets the next billing run raise
the renewal again. **Cancel, Do Not Raise Again** holds it back until the
item's due date changes, and the cancelled invoice says so
([Cancellations](../concepts/billing-lifecycle.md#cancellations)). Both are
also buttons for the invoices ticked in the list. If you used plain **Cancel**
by mistake, tick the invoice on the **Cancelled** tab and press **Cancel, Do
Not Raise Again** there, before the next run.

### Merge open invoices

When a customer has several open invoices, make them one: tick them on
**Billing → Invoices** and press **Merge** (staff need the permission to
manage invoices).

- The lines, orders and billable items move to the oldest invoice, which keeps
  its number. Its due date becomes the earliest of the merged ones.
- The others are cancelled and keep their numbers. The activity log records
  where their lines went.
- Paying the merged invoice does what paying each one would have done: it
  renews the services, or accepts the orders.
- The customer is not emailed. Press **Send** on the merged invoice if they
  should get it.

All of them are merged or none: when one cannot be, a message says which and
why. The invoices must

- belong to one customer, and be **Unpaid** or **Overdue**;
- carry no payment, refund or credit, no payment the customer has reported, and
  no card charge that is under way or waiting for review;
- not be credit notes, not have been sent to KSeF, and not be part of a payment
  the customer has started for several invoices;
- be all proformas or all invoices, in the same currency, at the same exchange
  rate and with the same tax;
- be all from new orders or all not: an order's invoice cannot be merged with a
  renewal invoice.

A merge cannot be undone.

### Delete an unused proforma

On a [proforma](#proformas-and-vat-invoices), **Delete proforma** removes the
document for good, where **Cancel** keeps it. It works
only on a proforma that is a draft, unpaid, overdue or cancelled, and has
nothing attached to it: no credit applied, no payment or transaction, no card
charge attempt, no payment notification, no VAT invoice issued from it, no
KSeF submission and no billable item. Otherwise the button is greyed out.

Orders that pointed at the proforma are kept and detached from it; the
confirmation names them, and they need a new invoice. The deletion is written
to the activity log. The button needs the permission to manage invoices.

## Refunds

**Refund** on a paid or part-paid invoice opens **Refund Invoice**:

- **Refund Amount**: empty for everything paid; less for a partial refund.
- **Reason (optional)**: kept on the refund record.
- **Refund via gateway** (ticked): sends the money back through the gateway
  that took the payment. Untick it to record a refund you made yourself.

Payments by **Bank Transfer**, **Manual** or **Credit** are always recorded
as offline refunds: you return the money outside PNLCS. If the gateway refuses
the refund, nothing is recorded and the error is shown.

The part of the invoice that was paid from the customer's credit balance goes
back to the balance first; only the rest goes back as money. Refunding an
**Add Funds** invoice takes the added credit off the balance again (as much
of it as is left), and affiliate commission on the refunded amount is taken
back. The invoice becomes **Refunded** once nothing is left paid on it. After
a partial refund a **Paid** invoice stays Paid, so the customer is not asked
again for money they already handed over; a Partially Paid one stays
Partially Paid.

A refund does not touch the services the invoice paid for: cancel them
yourself if they should end.

A refund you make in the gateway's own dashboard, or a dispute you lose there,
is also recorded on the invoice for some gateways, once the gateway's webhook
reports it: see [Payment Gateways](payment-gateways.md#refunds).

A [payment fee](payment-gateways.md#payment-fees) the customer paid is not
part of what can be refunded, unless its gateway has **Refund the fee with
the payment** ticked.

### Credit notes

With **Issue a credit note on refund** ticked (**Setup → General Settings →
Invoicing → Invoices**, off by default), a refund on a numbered VAT invoice
also issues a **credit note**: a document in the invoice series, with the
next number, carrying the invoice's lines as negative amounts. A full refund
takes back every line in full; a partial refund takes each line in
proportion. The credit notes of one invoice never add up to more than the
invoice.

- Its notes name the invoice it credits (*Credit note for invoice ... of
  ...*), followed by the refund's reason when you gave one.
- It is marked Paid from the start: nothing is owed on it.
- The invoice's page lists its credit notes under **Credit note**, and the
  credit note links back under **Invoice credited**.
- The customer gets it by email as a PDF (the **Credit Note** template) and
  sees it among their invoices. The PDF is headed *CREDIT NOTE*.
- A refund on a paid proforma credits the VAT invoice issued from it. A
  proforma with no VAT invoice (an Add Funds top-up) gets no credit note.
- If the credit note cannot be issued, the refund still stands and the error
  is written to the application log.

The invoice's **Payment History** lists each refund as a negative amount next
to the payments. The descriptions PNLCS writes on payment, refund and credit
records are in the customer's language (or your default language when they
have none set), whoever was signed in when they were made.

## Credit balance

Each customer has a **credit balance**, in your default currency, shown on
the client's page as **Credit Balance**. It grows from:

- the customer topping up on **Add Funds**;
- overpayments, and money arriving on an invoice that is already paid,
  cancelled or refunded;
- payments and applied credit handed back when an invoice is cancelled;
- credit you add.

### Add or remove credit

**Manage** next to the balance on the client's page (staff need the
permission to manage invoices) opens **Credit**: choose **Add credit** or
**Remove credit**, an **Amount** and a **Description**, then **Save**. You
cannot remove more than the balance. **History** lists every change with its
description.

### Use credit

- **New invoices** take the balance automatically, up to their total; an
  invoice the balance covers in full is marked paid at once.
- At **checkout**, a signed-in customer with a balance sees it as **Account
  balance** with the **Amount to pay** under it. When the balance covers the
  whole order there is no payment method to choose: the order is paid from
  the balance.
- For an **invoice that already exists**, the customer presses **Use my
  account credit** on the invoice in the client area. Staff use **Paid** with
  **Credit** as the gateway ([Record a payment](#record-a-payment));
  integrations use the API's [`applycredit`](../api/clients.md#applycredit).

Add Funds invoices never take credit, which would move it in a circle.

Credit is a payment, not a discount. The invoice's **Total** stays its full
value, the credit spent on it is shown on a line of its own, and **Amount
due** is what is left: an invoice of 120 paid from the balance reads 120 with
120 credited, on the page and on the PDF.

### Add Funds

Customers top up under **Billing → Add Funds** in the client area: a quick
amount (10, 25, 50, 100, 250 or 500) or their own, between 5 and 10,000, and a
payment method. PNLCS raises an untaxed invoice for it, due the same day, with
no group discount. When it is paid, the amount is added to the balance. When
customers are billed in another currency, they enter the amount in that
currency ([Currencies](currencies.md#rounding)).

A top-up is a payment on account, not a sale. Tax is charged later, on the
invoices the credit pays. With the [proforma scheme](#proformas-and-vat-invoices)
on, an Add Funds invoice is a proforma, and paying it issues no VAT invoice.

## Draft renewal invoices

By default a renewal invoice is numbered and emailed the moment the daily
run raises it. If you want to check renewals first, tick **Prepare renewal
invoices as drafts, issued by staff** (**Setup → General Settings →
Invoicing → Invoices**, off by default). The renewal run, also when started
with [**Generate due invoices now**](#generate-due-invoices-now), then
prepares **drafts**: they have no number, are not emailed, the customer does
not see them and no credit is put towards them.

Review them on the **Drafts** tab of **Billing → Invoices**:

- **Issue**, on the draft's page or for the ticked drafts on the tab, gives
  the draft the next number and emails it to the customer; credit is applied
  then. Ticked drafts are numbered in the order they were prepared. A draft
  dated before today is dated today, and its due date moves with it.
- **Delete draft** removes a draft for good. It never had a number, so the
  number series has no gap. One-off charges it carried wait for the next
  invoice. What it billed is due again, so the next run prepares it again
  unless you also change the service (cancel it, or move its due date).

A draft cannot be marked paid, cancelled, sent or reminded. Its lines can
still be edited, and its due date moved.

## Proformas and VAT invoices

Some countries want a payment request first and the tax invoice only once the
money arrives. Tick **Enable Proforma scheme** under **Setup → General
Settings → Invoicing → Invoices**:

- New invoices are **proformas**, numbered with the **Proforma numbering
  scheme** (default `PRO-{year}/{month}-{num}`).
- When a proforma is paid, PNLCS issues the **VAT invoice**: the same lines and
  totals, the buyer details and exchange rate the proforma had, the next
  number of the invoice series, dated and paid that day, and linked to the
  proforma (**Refers to proforma**). Its notes add *For proforma no.:* and the
  proforma's number. It is emailed to the customer.
- **Send one combined email after a proforma is paid** (off by default)
  decides how many emails the customer gets. Off, they get the payment
  confirmation for the proforma and, separately, the email with the VAT
  invoice. On, one email confirms the payment, names both numbers and has the
  VAT invoice attached as a PDF. It uses the **Invoice Payment Confirmation**
  template. An Add Funds top-up, which has no VAT invoice, keeps the ordinary
  payment confirmation, and so does a proforma whose VAT invoice could not be
  issued.
- **Hide paid proformas** (on by default) leaves paid proformas out of the
  invoice lists, for you and for the customer, so each sale shows once. A
  paid proforma with no VAT invoice (an Add Funds top-up) stays listed.
- **Proforma for new orders only** (off by default) keeps the scheme to new
  purchases. Orders and Add Funds top-ups still raise a proforma; renewals,
  plan changes and invoices written by staff are VAT invoices issued at
  once.

## Numbering

**Setup → General Settings → Invoicing → Invoices**:

| Setting | Default |
|---|---|
| **VAT invoice numbering scheme** | `INV-{year}{month}-{num}` |
| **First number** | empty (starts at 1) |
| **Reset numbering each year** | Off |
| **Default payment due (days)** | 14 |
| **Default Payment Method for New Clients** | |

The scheme takes `{year}`, `{yy}`, `{month}`, `{day}` and `{num}`; `{num}` is
six digits with leading zeros. To use another width, write it after a colon:
`{num:4}` gives `0042` (any width from 1 to 9). The width only pads: a number
that has more digits is written in full, and changing the width continues the
same series. This works in the proforma scheme too.

Where the count goes on from depends on where `{num}` stands:

- **`{num}` last, with no digit right before it**, like the default, or `{num}`
  on its own: from the highest number already issued, so changing the scheme
  does not restart the count. With **Reset numbering each year**, only this
  year's invoices count, so each January starts again at 1.
- **`{num}` first**, like `{num:1}/{year}` (`1/2026`): from the highest number
  with the same text behind it. With the year in that text the count starts
  again at 1 every January, with the month every month, even with **Reset
  numbering each year** off.
- **Text after `{num}`, or a digit right before it**, like `{year}{num}`: from
  the highest number that begins with the same text, so here too a new year or
  month in that text starts the count again.

**First number** is for a series you continue from another system: the lowest
`{num}` it issues. Enter only the part that `{num}` stands for: after
`INV-2026-000411`, with the scheme `INV-{year}-{num}`, enter `412`. Once the
series has issued that number or a higher one, the setting has no more effect,
so with a yearly reset the next January still starts at 1. It never lowers a
count that is already higher. Proformas have their own **First proforma
number**.

The card shows the **Last invoice** and a
**Preview** of the next; with the proforma scheme on, its own **Last
proforma** and **Preview** are shown under it.

### What a recurring line says

**Invoice line period description** (same card) decides how the lines PNLCS
writes for services, addons, domain registrations and domain renewals
describe what they pay for:

- *Billing cycle only*: `Web Hosting (Monthly) — example.com`
- *Date range only*: `Web Hosting — example.com — 2026/12/01 - 2026/12/31`
- *Billing cycle and date range* (the default): both.

The date range runs from the due date to the last day the payment covers. A
domain line names its term in years instead of a cycle. The wording is in
the customer's language. Invoices already issued keep the text they had.

Lines written by older releases may still carry an English cycle name or
domain wording. Two commands, run by hand, rewrite them on open invoices in
the document's language: `pnlcs:translate-invoice-cycles` and
`pnlcs:translate-domain-lines` (both with `--dry-run`; see
[Scheduled Commands](../reference/scheduled-commands.md#running-a-command-by-hand)).

For bank transfers, customers quote a short reference instead of the invoice
number: **Payment reference prefix** (**Setup → General Settings → Invoicing
→ Billing currency**, default `INV`) followed by the invoice's internal ID, for example
`INV34`. If your invoice numbers are already short, set **Bank transfer
reference** on the same card to *Invoice number* (the default is *Short code
(prefix + id)*): the reference is then the invoice number itself.

## The PDF

Staff download it with **Download PDF**; customers from the invoice in the
client area, and it comes with the invoice email. It shows:

- your logo (**Setup → Appearance**) and company details, with the registered
  company name from **Legal identity** when it differs from the brand
  ([Legal Pages and Consent](legal-pages.md#what-the-documents-fill-in-from-your-settings)),
  and the bank accounts of **Bank Transfer**. These are copied onto the
  invoice when it is issued (a draft when it is published), the logo as a
  file of its own, so changing your company details or logo later does not
  change invoices already issued. Invoices issued before 1.31.0 have no such
  copy and still print your current details;
- the customer's details as they were when the invoice was issued: changing
  the customer's address later does not change old invoices. Who has to give
  a street, city and postcode is set with **Billing address required**
  (**Setup → General Settings → Invoicing → Invoices**): *Everywhere, the
  admin forms included*, *On the client's own forms (registration, checkout,
  profile)* (the default) or *Nowhere*;
- the payment method: the one on the invoice, or else the customer's
  default, under the gateway's **Display name** when you set one
  ([Payment Gateways](payment-gateways.md#what-each-gateway-asks-for));
- each line with its tax rate, the tax per rate, any credit applied and the
  total. The **Unit** column is printed only when a line has a unit. In a
  line PNLCS wrote, the part after the first `—` (the domain and the period) is printed on a second, smaller line;
- the amount in the billing currency and the rate, when there is one
  ([Currencies](currencies.md#on-the-invoice-pdf));
- on an invoice that carries no tax, your **Notice on documents without tax**
  ([Tax Rules](tax-rules.md#a-notice-on-documents-without-tax));
- the invoice's notes.

Invoices outlive the customer's account. When a client is deleted for good,
their invoices stay, with the customer details copied onto them; only the
link to the account is cleared.

That is the built-in design. To use your own, upload an HTML template per
language under **Language templates** (**Setup → General Settings →
Invoicing → Invoices**); see
[General Settings](../reference/general-settings.md). The tax notice goes in
a template as `{tax_notice}`.

## Late fees

A fee for overdue invoices is set under **Setup → General Settings →
Invoicing → Late Fees**; see [The Billing Lifecycle](../concepts/billing-lifecycle.md#late-fees).
