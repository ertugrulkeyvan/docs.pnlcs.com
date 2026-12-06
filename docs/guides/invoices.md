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
cancel, send or remind them in one go.

## Create an invoice by hand

**Add New → New Invoice**, or **Add invoice** on the **Invoices** tab of a
client's page (staff with the permission to create invoices), which opens the
same form with that client chosen:

1. **Select Client**.
2. Add the **Line Items**. Typing a **Description** suggests your active
   products (at their cheapest billing cycle) and your catalogue items; picking
   one fills in the price, unit and tax. Each line has a **Qty**, a **Unit**,
   a **Tax** rate and a **Price** before tax. **+ Add Item** adds a line.
3. **Notes** are printed on the invoice.
4. **Dates**: the **Invoice Date** is today and the **Due Date** is today plus
   **Default payment due (days)**; change either.
5. **Payment Method**: your enabled gateways, **Bank Transfer** and
   **Manual**. The customer's default is preselected.
6. Check the **Summary** (net, tax per rate, gross) and press **Create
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
| **Cancel** | anything not Paid, Cancelled or Refunded | Voids the invoice |
| **Delete proforma** | proformas (greyed out unless the proforma is unused) | Removes the proforma ([Delete an unused proforma](#delete-an-unused-proforma)) |
| **Send** | always | Emails the invoice again |
| **Remind** | Unpaid, Overdue, Partially Paid, Payment Pending | Sends a payment reminder now |
| **Charge card now** | open invoices, with automatic payment on and a stored card | [Stored cards and automatic payment](payment-gateways.md#stored-cards-and-automatic-payment) |
| **Download PDF** | always | The PDF the customer gets |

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

## Numbering

**Setup → General Settings → Invoicing → Invoices**:

| Setting | Default |
|---|---|
| **Invoice numbering scheme** | `INV-{year}{month}-{num}` |
| **Reset numbering each year** | Off |
| **Default payment due (days)** | 14 |
| **Default Payment Method for New Clients** | |

The scheme takes `{year}`, `{yy}`, `{month}`, `{day}` and `{num}`; `{num}` is
six digits with leading zeros. To use another width, write it after a colon:
`{num:4}` gives `0042` (any width from 1 to 9). The width only pads: a number
that has more digits is written in full, and changing the width continues the
same series. This works in the proforma scheme too. The number continues from the highest one
already issued, so changing the scheme does not restart the count. With
**Reset numbering each year**, only this year's invoices count, so each
January starts again at 1. The card shows the **Last invoice** and a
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
`INV34`.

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
  the customer's address later does not change old invoices;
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
