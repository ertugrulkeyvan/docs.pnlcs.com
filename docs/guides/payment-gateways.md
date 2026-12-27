---
sources:
  - modules/Gateways/
  - app/Http/Controllers/GatewayWebhookController.php
  - app/Http/Controllers/Admin/PaymentNotificationController.php
  - modules/Addons/BankPayments/
  - app/Services/PaymentService.php
  - app/Support/AutoCharge.php
  - app/Services/AutoChargeService.php
  - app/Http/Controllers/Client/PaymentMethodController.php
  - app/Support/formatting.php
  - resources/views/admin/settings/general.blade.php
  - routes/web.php
  - resources/views/admin/config/gateways.blade.php
  - app/Services/ServicePayMethod.php
  - resources/views/client/services/show.blade.php
  - app/Services/PaymentFeeService.php
  - app/Services/InvoiceService.php
  - app/Support/BillingSchedule.php
---

# Payment Gateways

A **gateway** is how you get paid. At least one must be enabled before real
customers can order. Configure them under **Setup → Payment Gateways**: open a
gateway, fill in its keys, save and enable it.

!!! tip "Test before you take real money"
    Every card gateway below has a test or sandbox mode. Place a test order,
    pay it in test mode, and check that the invoice becomes *Paid* and, if you
    sell hosting, that the service is provisioned. Then switch to live keys.
    Checkout must run over HTTPS.

## What each gateway asks for

| Gateway | Fields | Webhook |
|---|---|---|
| **Stripe** | Publishable Key, Secret Key, Webhook Signing Secret | `/gateway/stripe/webhook` |
| **PayPal** | PayPal Email, Client ID, Client Secret, Sandbox Mode, Charge in the invoice's billing currency | `/gateway/paypal/webhook` |
| **Authorize.Net** | API Login ID, Transaction Key, Client Key (Accept.js), Test Mode | `/gateway/authorize/webhook` |
| **Mollie** | Mollie API Key, Test Mode, Charge in the invoice's billing currency | `/gateway/mollie/webhook` |
| **Razorpay** | Key ID, Key Secret, Webhook Secret, Test Mode | `/gateway/razorpay/webhook` |
| **Tpay** (Poland) | Open API Client ID, Open API Client Secret, Security Code, Sandbox Mode | `/gateway/tpay/webhook` |
| **iyzico** (Turkey) | API key, Secret key, Sandbox, Instalments offered, Payment group, Let the customer store their card | none: the result comes back with the customer from iyzico's page |
| **Bank Transfer** | Account holder, up to three banks (shown to customers or not, bank name, currency, IBAN or account number, sort code / routing, SWIFT/BIC), an additional note | none: you confirm payments by hand |

A gateway is offered at checkout only once every required field has a value
and it is enabled. An enabled gateway that is missing one says **Not offered**
on its card, and the card names the fields to fill in.

Every gateway card also has a **Display name**: what the customer sees at
checkout, on invoices and their PDF and in the order confirmation e-mail, and
what the admin area shows for the gateway. Leave it empty to use the translated name, which the field shows
as its placeholder. The name you enter is used for every language, and is cut
to 60 characters.

An order of free products only, with nothing to pay, does not ask for a
payment method: checkout says "This order is free: there is nothing to pay."

## Payment fees

A gateway can charge the customer a fee for paying with it. Every gateway
card has **Fixed payment fee** (an amount in your default currency) and
**Percentage payment fee (%)**. Fill in one or both; left empty, which is the
default, there is no fee.

- The fee is worked out on what is left to pay: the fixed amount plus the
  percentage of it.
- Checkout and the invoice page in the client area show each method's fee
  and the total with it before the customer chooses.
- The fee goes on the invoice as a line of its own, *Payment fee:* and the
  gateway's name, taxed at the rate the invoice's own lines carry. When the
  customer picks another method before paying, the line is replaced with that
  method's fee, or removed if it has none.
- Paying from the credit balance carries no fee. When credit covers part of
  an invoice, the fee is worked out on the rest only.
- When you record a payment with another gateway than the one the fee was
  worked out for, the unpaid fee line is taken off first. Recording it as
  **Manual** leaves the line on.
- A payment for several invoices at once carries no fee.
- Automatic card collection adds no fee. The fee is added when the customer
  chooses the method at checkout or on the invoice page, where they see it
  first; the daily run and **Charge card now** charge the invoice as it
  stands.
- On a refund the fee stays with you: it is not part of what can be
  refunded. Tick **Refund the fee with the payment** on the gateway's card to
  refund it too.

## Webhooks

Card gateways confirm a payment by calling PNLCS back. In the provider's
dashboard, set the webhook address to your PNLCS address followed by the path
in the table, for example:

```
https://example.com/gateway/stripe/webhook
```

For **Stripe**, copy the signing secret the dashboard shows for that endpoint
into **Webhook Signing Secret**. Without it every incoming webhook is refused,
because an unsigned one could claim any invoice was paid. PayPal payments are
also re-checked with PayPal directly before an invoice is marked paid.

The webhook also reports refunds and disputes made at the gateway, once you
enable their events: see [Refunds](#refunds).

## Stripe

1. In the [Stripe dashboard](https://dashboard.stripe.com), copy the
   **Publishable key** and **Secret key** (test mode first).
2. Add a webhook endpoint `https://example.com/gateway/stripe/webhook`, and copy
   its signing secret. For refunds and disputes, add the
   [events they need](#refunds).
3. Paste all three into **Setup → Payment Gateways → Stripe** and enable it.

Test card: `4242 4242 4242 4242`, any future expiry, any CVC.

**Charge in the invoice's billing currency** (off by default). When customers
are billed in another currency (**Setup → Currencies**), Stripe can charge the
card in that currency, at the rate on the invoice, instead of in the shop
currency. The customer's statement then shows the amount on their invoice,
not one their bank converted. The payment is still recorded in the shop
currency, and a refund goes back in the currency the card was charged in.
Stripe must support the currency for your account, and it converts the payout
to your account's currency at its own rate. Renewals charged automatically
from a stored card follow the same setting.

## Mollie

1. In the [Mollie dashboard](https://my.mollie.com), copy an **API key** (test
   key first).
2. Paste it into **Setup → Payment Gateways → Mollie** and enable it. Mollie
   calls `https://example.com/gateway/mollie/webhook` by itself; there is
   nothing to register.

**Charge in the invoice's billing currency** works as it does for Stripe: an
invoice billed in another currency is charged in that currency at the rate on
the invoice, recorded in the shop currency, and refunded in the currency it was
paid in. Mollie must accept the currency (it takes PLN, GBP, CHF, USD and
others, not TRY).

## PayPal

1. Create an app on the [PayPal Developer](https://developer.paypal.com) portal
   and copy its **Client ID** and **Secret** (sandbox first).
2. Fill them in under **Setup → Payment Gateways → PayPal**, choose sandbox or
   live, and enable it.
3. Point a PayPal webhook at `https://example.com/gateway/paypal/webhook`.

**Charge in the invoice's billing currency** works as it does for Stripe: an
invoice billed in another currency is charged in that currency at the rate on
the invoice, by the PayPal buttons and by automatic renewals, recorded in the
shop currency, and refunded in the currency it was paid in. PayPal must take
the currency (it takes PLN, GBP, CHF, USD and others, not TRY), and your PayPal
account must accept payments in it under **Payment receiving preferences**;
otherwise they wait as pending, the customer is told the payment did not go
through, and once you accept one in PayPal you record it on the invoice
yourself. A payment in the shop currency is still taken at face value, and
anything paid above what the invoice owed is converted at today's rate, not
the invoice's.

## Bank Transfer

1. Enable **Bank Transfer** and enter the bank details customers see at
   checkout.
2. The customer is asked to write the invoice's **payment reference** on the
   transfer: a short code such as `INV34` (the prefix and the invoice's
   ID). Change the prefix under **Setup → General Settings → Invoicing →
   Billing currency → Payment reference prefix** (default `INV`, up to 8 characters).
   To have customers write the invoice number instead, set **Bank transfer
   reference** on the same card to *Invoice number*; this suits short
   numbers such as `F270001`.
3. After paying, a customer can send a **payment notification** from the
   invoice, with a receipt if they like. The invoice shows **Payment Pending**
   until you decide.
4. You review it under **Billing → Payment Notifications**:
    - **Approve** records the payment: the invoice is marked paid and whatever
      waits on it (provisioning, for example) runs. When less arrived than the
      invoice owes, the rest stays open on the invoice.
    - **Reject** needs a reason. The invoice goes back to the status it had
      (unpaid or overdue), and the customer gets the reason in the **Payment
      Notification Rejected** email so they can pay again.

    If the invoice was settled in the meantime (by the
    [Bank payments add-on](#bank-payments-add-on) or another member of
    staff), **Approve** records the notification as approved but books no
    second payment, and says so.

## Bank payments add-on

Instead of reading bank statements by hand, the **Bank payments** add-on
reads incoming transfers and matches them to open invoices. It is off until
you switch it on under **Setup → Add-ons** (**Activate**), which also creates
its tables. It then appears as **Billing → Bank payments** for staff with
the permission to manage invoices.

!!! warning "Polish złoty and Nest Bank only, for now"
    The add-on matches only PLN transfers, and only while your default
    currency is PLN; invoices billed in another currency are left for you.
    E-mail notifications can be read from **Nest Bank** only. Statement files
    (CSV, MT940, ISO 20022 camt.053) can come from any bank.

### Where the transfers come from

- **Mailboxes** (needs the permission to manage settings): **Add mailbox**
  with the IMAP host, port, encryption, username, password, folder and the
  **Bank**. The host is a host name such as `imap.example.com` or an IPv4
  address, with no `imap://` or port in it. The server needs the PHP `imap` extension; **Test connection**
  checks the login. Every five minutes the add-on reads new messages
  (`pnlcs:bank-payments:sync`, or **Sync active mailboxes** on the add-on's
  page). The first read goes back **Initial sync history (days)** (7 by
  default). Messages are marked read, if **Mark processed messages as read**
  is on, and never deleted.
- **Statement files**: **Import CSV / MT940 / CAMT.053** on the add-on's
  page. Choose the file and the **Bank / parser**: *Standard (auto)*
  recognises CSV, MT940 or camt.053 from the file itself (a camt.053 file is
  checked against the official schema first), or pick the bank that exported
  it. Importing the same file again adds nothing; two identical transfers in
  one file stay two. A row that matches a transfer already read from the
  bank's e-mails marks it **Confirmed** instead of adding it twice, and
  **Verification only** does nothing else (it needs an active mailbox). A
  *Standard (auto)* file is checked against the transfers of every bank; a
  named bank is checked against its own transfers and those an earlier
  *Standard (auto)* import stored.

### How a transfer is matched

Each transfer is compared with the open invoices (unpaid, overdue, partially
paid, payment pending, collections) and scored out of 90:

| Criterion | Points |
|---|---|
| The invoice number or the payment reference appears in the transfer title | 40 |
| The amount equals what the invoice still owes | 30 |
| The sender's name matches the client, or is a learned payer | 20 |

Invoices scoring 50 or more are proposed, up to five per transfer. Either the
document's number (for example `INV-202611-000042`) or the short payment
reference the Bank Transfer gateway asks customers to write (for example
`INV34`) counts, written as one word.

### Modes

**Mode** in the add-on's settings (**Setup → Add-ons → Bank payments →
Open**):

- **Test — no booking** (the default): transfers are read and matched, and
  nothing is booked. Use it for a few days to see what the add-on would do.
- **Semi-automatic — booking after approval**: every match waits in the
  **Matching queue** for an operator.
- **Automatic — unambiguous matches only**: a transfer read from e-mail is
  booked by itself only when it scores the full 90, is the only candidate,
  pays exactly the invoice balance, and the bank's posting window is open
  (shortly after each of the bank's incoming sessions, on weekdays).
  Everything else, and every transfer imported from a statement file, waits
  for approval.

The add-on's page and its card under **Setup → Add-ons** show the mode it
runs in. The notice that nothing is booked appears only in test mode.

With **Send notifications for matches needing review** on (the default),
staff get one summary e-mail per sync at **Approval notification email**
(or your system address).

### The matching queue

**Approve and book** books the payment through the ordinary payment path,
exactly as **Paid** on the invoice would, with the transfer as its
reference, so one transfer cannot pay twice. You can change the amount for a
partial payment or an overpayment (the rest becomes credit), but not above
what is left of the transfer, so one transfer can be split across invoices.
The booking is refused if the invoice balance changed since the match was
proposed. **Reject** turns one proposed invoice down; the transfer stays in
the queue with the candidates left, or with none, to be assigned by hand.

A transfer with no good candidate can be assigned by hand with **Assign to invoice**:
search the open invoices, assign one, then approve it in the queue. After a
payment you book by hand, the sender's name is remembered for that client
(**Learned payers**, with **Forget** to remove a wrong one).
**Remove** takes a transfer that is not a service payment out of the queue,
with the reason recorded; **Restore** puts it back and matches it again. A
booked transfer can be neither. `pnlcs:bank-payments:rematch` recomputes the
candidates of transfers still waiting.

## Stored cards and automatic payment

Stripe, iyzico and PayPal can store a customer's card at the gateway and
charge it for renewals. Card numbers never pass through PNLCS: the customer
enters them on the gateway's own form.

Nothing is charged until you switch it on under **Setup → General Settings →
Invoicing → Automatic Payment**:

| Setting | Default |
|---|---|
| **Pay invoices with the card the customer has stored** | Off |
| **Charge this many days before the due date** | 3 |
| **Attempts per invoice** | 3 |
| **Days between attempts** | 3 (at least 1) |

The run starts every day 45 minutes after the daily billing run (06:45 by
default; the start is set under **Setup → General Settings → Invoicing →
Invoices**), before overdue services are suspended and reminders go out. It collects every unpaid invoice that is due, not only
renewals, including anything already owed on the day you switch it on. Run
`php artisan pnlcs:auto-charge --dry-run` first to see what the first morning
would charge.

While it is on, customers can store a card and switch **Automatic payment**
on or off for their account under **Payment Methods** in the client area. It
is on for each account until they turn it off. When a charge fails, or the
bank asks the customer to confirm it, they are emailed (**Automatic Payment
Failed**, **Automatic Payment Authentication Required**).

While automatic payment is on, an open invoice also lists the customer's
stored cards, each with a **Pay with** button. The card is charged now, the
way a renewal is: one attempt at a time and recorded once, and if the bank
asks the cardholder to confirm, the invoice page offers that step. Add Funds
invoices and payments for several invoices are paid with the form, not a
stored card.

Staff who use **Login as Client** see the customer's cards but cannot add
one, switch automatic payment on or off, or pay with a stored card for the
customer: those are the cardholder's own decisions. To charge a stored card
yourself, use **Charge card now** on the invoice in the admin area, which
keeps to the customer's choice about automatic payment.

To ask a customer for a card, press **Send card link** on the client's page,
next to **Stored cards** and the number they have. The customer is emailed a
link to their own **Add a card** page (the **Card Setup Request** template)
and enters the card themselves. The button needs the permission to edit
clients. It is shown only while automatic payment is on and a gateway can
store cards.

### A card for each service

Renewals are charged to the customer's default card unless a service names
another one. A customer with two cards or more picks it on the service's page
in the client area: **Paid with**, a card or **Default card**, then **Save**.
This is offered only while automatic payment is on, and to another login on
the account only when it has the `invoices` permission
([Client logins](client-logins-and-permissions.md)). Like storing a card, it
is the cardholder's choice, so staff using **Login as Client** cannot make
it. Staff set it on the service's page in the admin area instead, with **Card
for renewals** on the service form; only the client's active stored cards are
offered.

A service on a card of its own is renewed on an invoice of its own, with its
addons, and that invoice is charged to its card (also by **Charge card
now**). Domains and other charges stay on the invoice for the default card.
An open renewal invoice that carries only that service and its addons moves
to the new card at once; an invoice that also carries something else keeps
its card.

When the customer removes a card, the services that named it go back to the
default card for their next renewals. Invoices already raised for the removed
card are not charged to another card: the customer pays them by hand, or picks
a card for the service again.

## Gateway Logs

**Utilities → System Logs → Gateway Logs** lists what a gateway recorded,
filterable by gateway and date, kept for 90 days by default. Only
**Tpay** (transactions, refunds, refused webhooks) and **iyzico** write
there; the other gateways write to the application log file instead.

## Refunds

A paid invoice can be refunded, fully or in part, from its page in the admin
area. Gateway payments go back through the gateway; bank transfers are
refunded outside PNLCS and recorded.

**Refunds made at the gateway**, in its own dashboard, are recorded on the
invoice when the gateway's webhook reports them. Switch the events on where
you registered the webhook:

| Gateway | Events to enable | Recorded as a refund | Staff are only told |
|---|---|---|---|
| **Stripe** | `charge.refunded`, `charge.dispute.created`, `charge.dispute.closed` | refunds, lost disputes | a dispute is opened or won |
| **PayPal** | `PAYMENT.CAPTURE.REFUNDED`, `PAYMENT.CAPTURE.REVERSED`, `CUSTOMER.DISPUTE.CREATED` | refunds | a payment is reversed or a dispute is opened |
| **Mollie** | nothing to enable | refunds, chargebacks | |
| **Razorpay** | `refund.processed`, `payment.dispute.lost` | refunds, lost disputes | |

Authorize.Net, Tpay and iyzico do not report refunds: refund those payments
from PNLCS.

- Such a refund does what a refund from the invoice page does: the invoice
  status, the affiliate commission and, if switched on, the credit note
  follow. Nothing is sent to the gateway again, and a refund you started in
  PNLCS is not counted twice when the gateway reports it.
- To be told about disputes, add a rule for `payment.disputed` under
  **Setup → Notification Channels** ([Notifications](notifications.md)). The
  message about a lost Stripe dispute uses the same event.
- For **PayPal**, a dispute you lose or a payment that is reversed is not
  recorded by itself. Record it on the invoice with **Refund via gateway**
  unticked.
- Do not also record by hand a refund the webhook reports: a partial refund
  would be on the invoice twice.
- A full refund at the gateway of a payment that carried a
  [payment fee](#payment-fees) is recorded only if **Refund the fee with the
  payment** is ticked for that gateway. Otherwise it is more than the invoice
  allows to be refunded, and only a warning is written to the application
  log. Refund such a payment from PNLCS instead.

With **Issue a credit note on refund** on (**Setup → General Settings →
Invoicing → Invoices**, off by default), a refund on a numbered VAT invoice also
issues its credit note: an invoice in the same series with the invoice's lines
in the negative (each in proportion for a partial refund), paid as it is
issued, naming the invoice it credits in its notes and linked to it on both
admin pages. The credit notes on one invoice never add up to more than the
invoice. A refund on a paid proforma credits the VAT invoice issued from it;
a proforma with no VAT invoice gets none. The customer receives the credit
note by email as a PDF, through the **Credit Note** email template. If the
credit note cannot be issued, the refund still stands and the error is logged.
See [Credit notes](invoices.md#credit-notes).
