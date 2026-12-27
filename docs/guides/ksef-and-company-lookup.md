---
sources:
  - modules/Addons/Ksef/
  - modules/Ksef/
  - modules/Addons/CompanyLookup/
  - modules/CompanyLookup/
  - app/Listeners/SendNotificationListener.php
  - app/Services/InvoicePdfService.php
  - app/Mail/KsefInvoiceIssuedMail.php
  - resources/views/admin/ksef/index.blade.php
  - resources/views/admin/ksef/imported-show.blade.php
  - app/Services/AdminMenuRegistry.php
  - resources/views/admin/config/addon-output.blade.php
  - resources/views/components/company-lookup.blade.php
  - app/Http/Controllers/Admin/AddonController.php
  - app/Services/InvoiceService.php
  - modules/Addons/Ksef/hooks.php
---

# Polish E-Invoicing (KSeF) and Company Lookup

Two addons for selling in Poland:

- **KSeF (e-Invoices)** hands paid invoices to KSeF, the Polish national
  e-invoicing system, and emails the customer the invoice with its KSeF
  number. It also reads back the sales and purchase invoices KSeF holds for your
  NIP.
- **Company Lookup (PL)** fills in a Polish company's name and address from
  its NIP (tax number) on the admin client form.

They are independent: use either one, or both. Both are off on a fresh
install.

## Switch an addon on

Addons live on the **Add-ons** page: **Setup → Add-ons**, also in the
sidebar of the **Setup** pages (see [Modules](modules.md#add-ons)). Press
**Activate** next to the
addon, then **Open** to reach its settings. Settings can only be saved while
the addon is active. They are stored encrypted in the database.

Both pages need the **manage products** permission.

## KSeF (e-Invoices)

### What it does

1. An invoice is paid.
2. If it is a VAT invoice (not a proforma), PNLCS queues it for KSeF. Unpaid
   invoices are never sent.
3. In the background, PNLCS signs in to KSeF with your certificate, sends the
   invoice in the FA(2) format, and waits for KSeF's answer.
4. When KSeF gives the invoice a number, PNLCS emails the customer's billing
   address "e-Invoice (KSeF) - #*invoice number*" with the PDF attached. The
   PDF now carries the KSeF number and a verification QR code.

!!! warning "Invoice emails change while KSeF is on"
    While the addon is active, customers get **no "invoice created" email**
    for VAT invoices. The only email with the invoice is the KSeF one, sent
    after payment once KSeF has numbered it. Proforma invoices keep the
    normal email. Payment confirmations are not affected. With
    [one combined email after a proforma is paid](invoices.md#proformas-and-vat-invoices)
    switched on, that email already attaches the VAT invoice, before KSeF
    has numbered it; the KSeF email still follows.

### What you need

- The **NIP** your invoices are issued under.
- A **qualified seal or signature certificate from MCU**, KSeF's certificate
  module, with its **private key**, both in PEM format. KSeF 2.0 signs in
  with this certificate; there is no separate API token.
- Your company name and address filled in under **Setup → General Settings →
  Company → Company Information**: they are the seller name and address on
  the invoice. They are taken from the seller details frozen on the invoice
  when it was issued ([Invoices](invoices.md#the-pdf)), so a later change to
  your company details does not change what is sent for an older invoice.
  The seller NIP is always the **Taxpayer NIP** below, the one the KSeF
  session signs in with, not the tax ID in General Settings.
- Your customers' NIP in their **Tax ID / VAT Number** field. Prefixes and
  dashes are dropped. A customer without one, or with a number that is not a
  valid NIP, is sent as a buyer with no tax number.
- Each line's **Unit** is sent as the unit of measure; a line without one is
  sent as `szt.`.
- A working [queue](../reference/scheduled-commands.md#the-queue). With
  `QUEUE_CONNECTION=database` the submission runs within a minute of the
  payment. With `sync` it runs while the payment is being recorded, which
  can make that request take up to a minute.

### Settings

**Setup → Add-ons → KSeF (e-Invoices) → Open → Settings**

| Setting | What to enter |
|---|---|
| **Taxpayer NIP** | Your NIP, the seller: 10 digits, without the `PL` prefix. |
| **Environment** | **Integration** (test system with test data, no legal effect; the default), **Demo** (pre-production, no legal effect) or **Prod** (real invoices). |
| **Private key (PEM)** | The private key of your MCU certificate. One field per environment. |
| **Private key passphrase** | Only if the key is protected by one. Left empty on a later save, the stored one is kept. One field per environment. |
| **Certificate (PEM)** | The MCU certificate. One field per environment. |
| **Connect timeout (seconds)** | Default `10`. |
| **Request timeout (seconds)** | Default `60`. |

Each environment has its own private key, passphrase and certificate, in a
section of the form that opens when you click its name. Only those of the
chosen **Environment** are used, so you can enter all of them and switch
between test and production without pasting anything again. The NIP is shared.

!!! important "If you set KSeF up before version 1.40.0"
    The one certificate and key you saved then stay in use in every
    environment that has none of its own, although the new fields look empty.
    As soon as one field of an environment is filled in, only that
    environment's own fields count, so enter its certificate, private key and,
    if the key has one, passphrase together. With the certificate alone, KSeF
    counts as not configured and nothing is sent.

NIP, private key and certificate are all required; without them nothing is
sent and the connection test says so. Once saved, the private key is never
shown again: its box stays empty, and leaving it empty on a later save keeps
the stored key. The certificate, which is public, is shown in its box.

Save, then press **Test connection** at the top of the page. It signs in to
the chosen environment and reports `Connection to the KSeF API works.`, or
KSeF's reason for refusing.

Start on **Integration**, pay a test invoice, check the result (below), and
only then switch to **Prod**.

### Follow the submissions

**Billing → KSeF** (shown only while the addon is active, to staff with the
**manage products** permission; also the **KSeF** button on the addon page)
opens the **KSeF (e-Invoices)** screen. Its **Test connection** button is here
too. The screen has three tabs, **Sent invoices**, **Sales invoices** and
**Purchase invoices**, and a **Year** and **Month** filter. The line under the
tabs names the environment in use.

**Sent invoices** lists the invoices PNLCS handed to KSeF in the chosen month
by the date they were sent, newest first, 20 to a page, starting with the
current month: invoice, client, amount, status,
KSeF number and when it was sent. A submission that has no sent date yet,
because it is still **Pending** or failed with **Error** on its first
attempt, is listed in the month it was queued, with its **Resend** button. A failed submission shows KSeF's error message under its
row.

| Status | Meaning |
|---|---|
| **Pending** | Queued, not sent yet. |
| **Accepted** | KSeF accepted the invoice and gave it a KSeF number. |
| **Sent** | KSeF took the invoice but had not finished processing it within about 20 seconds. PNLCS does not ask again later, records no KSeF number and sends no KSeF email. |
| **Error** | Signing in, sending or KSeF's check failed. The reason is shown under the row. |
| **Corrected** | You marked it as replaced by a correction invoice. |

Every submission and every connection test is also written to **Utilities →
System Logs → Module Logs**, as module `KSeF`, with the result, the KSeF
number or the error.

### Retries and corrections

- There is **no automatic retry**. An invoice in **Error** (or stuck in
  **Pending**) stays there until you press **Resend** on its row, which queues
  it again. Fix the cause first: the error text says what KSeF refused.
- **Mark corrected** on a sent or accepted invoice only changes its status
  here. It does not send anything to KSeF. Issue the correction invoice
  yourself; once paid it is sent to KSeF like any other invoice, as a normal
  invoice rather than a correction.
- A [credit note](invoices.md#credit-notes) that a refund issues is **not
  sent to KSeF**, and does not appear under **Sent invoices**. KSeF takes a
  credit as a correcting invoice (*faktura korygująca*), a document PNLCS does
  not build. Issue the correction in KSeF yourself.

### Invoices KSeF holds for you

The **Sales invoices** and **Purchase invoices** tabs show what KSeF itself holds
for your NIP, not only what PNLCS sent:

- **Sales invoices**: invoices issued under your NIP, including ones issued
  outside PNLCS.
- **Purchase invoices**: invoices other companies issued to you. An invoice
  whose seller is your own NIP is never listed here.

Both tabs start with all months of the current year, grouped by the month of
issue. Each month shows the number of invoices and their net, VAT and gross
totals; the current month is open, and a click opens another. The totals add
up the amounts as they stand on the invoices, whatever their currency.

Each row shows the invoice number, issue date, the buyer (sales) or seller
(purchases), net, VAT and gross, the KSeF number and when it was imported.
Click the number for the invoice's details, its lines and its XML, with
**Download XML**. These are a read-only copy: no invoice, client or payment is
created in PNLCS. Only invoices of the environment in use are listed.

The import runs every four hours while the addon is active
(`pnlcs:ksef-import-invoices`, listed as **KSeF invoice import** on the
automation status page), and **Import from KSeF** at the top of the screen
starts one within a minute; both need the
[scheduler](../reference/scheduled-commands.md). The first import of an
environment reads the current year by issue date. Later imports continue from
the last one, by the date KSeF stored the invoice. An invoice already imported
is updated rather than added twice.

KSeF limits how many requests it answers, so the import leaves about five
seconds between them, and each new invoice takes one. A first import of a few
hundred invoices can run for half an hour. While it runs, the screen shows how
many invoices were fetched, created and updated; reload the page to see it
move on. When KSeF asks for a longer pause, the import stops, **Import from
KSeF** says in how many minutes to try again, and the import goes on by itself
after that.

### Known limits

!!! warning "Check this before going live"
    **Sent** never moves on to **Accepted**: PNLCS does not ask KSeF again
    later. Such an invoice has no KSeF number in PNLCS, no KSeF block on its
    PDF, and the customer gets no KSeF email, so no email with the invoice
    at all. Check it in KSeF itself.

!!! warning "A first import that stops half-way"
    Sales invoices are imported before purchase invoices. If the very first
    import of an environment stops with an error or at KSeF's request limit,
    the next one continues from the newest invoice it already has, and
    invoices stored in KSeF before that date are not fetched. Compare the
    **Purchase invoices** tab with KSeF after the first import.

The customer email, the KSeF number on the PDF and its verification QR code
(built for the environment you chose) come only once KSeF has accepted the
invoice.

### Switching it off

**Deactivate** on the Add-ons page. Paid invoices are no longer queued, the
import stops, **Billing → KSeF** disappears, the KSeF block leaves the PDFs,
and the normal "invoice created" email comes back. Submissions and imported
invoices already recorded stay.

## Company Lookup (PL)

### What it does

On the admin client form (**Clients → Add New Client**, or editing a
client), a **Fetch data** button appears next to **Tax ID / VAT Number**.
Type a Polish NIP and press it. PNLCS asks the Polish public registers and
fills in:

- **Company** (the registered name)
- **Tax ID / VAT Number**
- street and number, postcode, city and voivodeship (state)

Only empty fields are filled. Where a field already holds something
different, the button lists it under "Some fields differ from the register:"
with **Overwrite all**. Next to the button it also shows the REGON, legal
form, VAT status and business status; hover the ⓘ for bank accounts and PKD
codes.

The NIP is checked (10 digits and the check digit) before any register is
asked; a wrong one shows "Invalid NIP."

The button is not on the sign-up form or at checkout: customers fill in
their details themselves.

### The registers

| Register | What it gives | Key |
|---|---|---|
| **GUS** (REGON, BIR service) | Name, REGON, address, legal form, PKD | **GUS BIR API key**, issued by GUS |
| **MF** (VAT white list) | VAT status, bank accounts | None |
| **CEIDG** (sole traders) | Business status and activity dates; name and address when GUS has none | **CEIDG API key** |
| **OpenBRIS** | Company data, used when the others have none | **OpenBRIS API key** |

A register without a key is skipped. With no key at all, only the MF white
list answers. A register that fails is left out of that lookup and noted in
the application log; the others are still used.

### Settings

**Setup → Add-ons → Company Lookup (PL) → Open**

The top of the page lists the four registers, whether each has a key, its
address, and a **Test** button that tries a connection.

| Setting | Default |
|---|---|
| **GUS BIR API key** | empty |
| **GUS endpoint** | `https://wyszukiwarkaregon.stat.gov.pl/wsBIR/UslugaBIRzewnPubl.svc` |
| **CEIDG API key** | empty |
| **CEIDG endpoint** | `https://dane.biznes.gov.pl/api/ceidg/v3` |
| **OpenBRIS API key** | empty |
| **OpenBRIS endpoint** | `https://api.openbris.eu` |
| **MF endpoint** | `https://wl-api.mf.gov.pl/api` |
| **Cache TTL (seconds)** | `86400` (one day); `0` turns the cache off |
| **Connect timeout (seconds)** | `5` |
| **Request timeout (seconds)** | `10` |

Keys left empty on a later save are kept. Leave the endpoints as they are
unless a register moves.

A found company is cached for the **Cache TTL**, so asking for the same NIP
again within a day does not reach the registers. Lookups and failing
registers are written to the application log, not to Module Logs.

!!! note "The lookup address is public"
    The browser asks PNLCS, and PNLCS asks the registers, so your keys never
    reach the browser. While the addon is active, that address answers
    anyone, signed in or not, up to 30 requests a minute. While it is
    switched off, it answers nothing and asks no register.
