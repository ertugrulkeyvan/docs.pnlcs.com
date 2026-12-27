---
sources:
  - resources/views/admin/settings/general.blade.php
  - app/Http/Controllers/Admin/SettingController.php
  - lang/en/admin.php
  - database/seeders/DatabaseSeeder.php
  - app/Support/AutoCharge.php
  - app/Support/MailTransport.php
  - app/Support/formatting.php
  - app/Support/FreeSubdomains.php
  - app/Support/Tracking.php
  - app/Http/Middleware/MaintenanceMode.php
  - app/Providers/AppServiceProvider.php
  - app/Services/InvoiceService.php
  - app/Services/OrderService.php
  - app/Http/Controllers/DomainSearchController.php
  - app/Console/Commands/SuspensionCommand.php
  - modules/Registrars/HRD/HrdRegistrar.php
  - app/Services/InvoiceGenerationService.php
  - app/Services/InvoicePdfService.php
  - app/Services/OfficialRateProviders.php
  - app/Services/DomainHosting.php
  - app/Support/DomainSuggestions.php
  - app/Http/Controllers/WelcomeController.php
  - resources/views/admin/config/tax.blade.php
  - app/Support/Timezones.php
  - app/Services/InvoiceLineDescription.php
  - app/Services/Sms/WhatsappPhoneVerifier.php
  - app/Console/Commands/DomainSyncCommand.php
  - app/Listeners/BrandEmailSubject.php
  - app/Hooks/proforma.php
  - app/Services/ServicePayMethod.php
  - app/Services/TorExitList.php
  - app/Services/FormSpamGuard.php
  - app/Support/BillingSchedule.php
  - app/Mail/TicketReplyMail.php
  - app/Console/Commands/PaymentReminderCommand.php
  - app/Http/Middleware/BlockTorExits.php
  - app/Support/BillingAddressRequirement.php
  - app/Services/ClientMergeService.php
  - app/Console/Commands/RenewalNoticeCommand.php
  - app/Console/Commands/DomainRenewalReminderCommand.php
  - app/Console/Commands/TaxRatesUpdateCommand.php
---

# General Settings, card by card

**Setup → General Settings** groups its cards under tabs: **Company**,
**Invoicing**, **Domains**, **Notifications**, **Security**, **Automation**
and **SEO & tracking**. One **Save Settings** button at the bottom saves every tab at
once. This page lists every card tab by tab, in the order the screen shows
them, with each field's label, its default and what it does.

How the page saves:

- Secret fields (SMTP password, API keys, tokens, client secrets) are never
  shown again. Left empty on a later save, the stored value is kept.
- Some values are checked when you save, and the page is refused with a
  message when one is wrong. A field the browser itself refuses (a number
  outside its limits, an empty start time) opens its tab. Checked are the
  email addresses, **Timezone** (must be a
  time zone PHP knows), **Send a copy of every email to** (email addresses
  separated by commas), **SMTP Port** (1 to 65535), the day counts (whole
  numbers, not negative), the late fee amount, **How many** (1 to 12), the
  three domain sync numbers, the warning floor, the official rate provider list
  and every field below that names its limits. Other fields are stored
  as typed; a wrong value (a malformed Tag Manager ID) is ignored where it is
  used.
- After saving you are back on the tab you saved from.
- "Default" below is what a fresh install has before anyone saves the page.

## Company

### Company Information

| Field | Default | What it does |
|---|---|---|
| **Company Name** | `PNLCS` | Your business name on invoices, emails, page titles and the client area |
| **Company Address** | empty | Printed on invoices and the legal and contact pages |
| **Postcode** | empty | Part of your address |
| **City** | empty | Part of your address on invoices and legal pages |
| **State / region** | empty | Part of your address |
| **Phone Number** | empty | Shown on invoices and the contact and legal pages |
| **Company Email** | empty | Your public contact address on the contact and legal pages; also where **Send Test Email** goes when **System Email Address** is empty |
| **Tax ID / VAT Number** | empty | Printed on invoices and the contact and legal pages |
| **Company website** | empty | Your company's own website, printed on invoices (`{company_domain}` in a custom template). Empty: the **Panel address** is printed |
| **Panel address** | empty | The address of this PNLCS, used for links in mail sent by scheduled tasks (invoices, reminders). Empty: the `APP_URL` the installer wrote is used. `https://` is assumed when no scheme is given |

### Localization

| Field | Default | What it does |
|---|---|---|
| **Default Language** | `en` | The language visitors get before they choose one. Lists the active languages; saving another one makes it the default, as **Setup → Languages** does ([Languages](../guides/languages.md)) |
| **Default Country** | none | Preselected country for new clients; also turns on the Turkish legal forms when set to Turkey |
| **Date Format** | `d/m/Y` | PHP date format used everywhere dates are shown |
| **Timezone** | `UTC` | The clock times are shown in. Pick it from the list, grouped by region (`Europe/Istanbul` under Europe). A stored value that is not in the list is shown first, marked "stored value". Times are stored in UTC either way |

### Terms and Privacy

| Field | Default | What it does |
|---|---|---|
| **Terms of Service address** | empty | Linked from the registration form; left empty, the form names it without a link |
| **Privacy Policy address** | empty | The same, for the privacy policy |
| **Publish the Turkish statutory forms** | off | Publishes the distance sales contract, preliminary information form and KVKK notice; always on when the country is Turkey |
| **Online withdrawal for consumers** | off | For 14 days from each order, a private customer sees a link in the client area to withdraw from the contract, in two steps. The customer is emailed the date and time at once; staff get a ticket and decide what to close and refund |

### Legal identity

| Field | Default | What it does |
|---|---|---|
| **Registered company name** | empty | The legal party when it differs from the brand; printed on invoices and legal documents. Every email subject starts with it ("Name — subject"), or with **Company Name** when it is empty; a [white-label](../guides/themes-and-branding.md#white-label) company name, when set, comes first |
| **Tax office** | empty | Printed on invoices and legal documents |
| **Trade registry no** | empty | Shown on the legal pages |
| **MERSIS no** | empty | Turkish central registry number; printed on invoices |
| **Abuse contact email** | empty | Named on the legal pages; **Company Email** when empty |
| **Data protection contact email** | empty | Named on the legal pages; **Company Email** when empty |
| **About us** | empty | Text of the public About page; paragraphs separated by a blank line |
| **Show the knowledge base to customers** | on | Off hides the knowledge base everywhere and its pages answer "not found" |

➡️ [About page and knowledge base](../guides/themes-and-branding.md#about-page-and-knowledge-base)

## Invoicing

### Automatic Payment

| Field | Default | What it does |
|---|---|---|
| **Pay invoices with the card the customer has stored** | off | Charges due invoices to the customer's stored card: the default card, or the card chosen for the service the invoice renews. A service on its own card is invoiced apart from the rest. While off, nothing is ever charged |
| **Charge this many days before the due date** | 3 | How early the first attempt is made |
| **Attempts per invoice** | 3 | Most attempts on one invoice |
| **Days between attempts** | 3 | At least 1 |

It collects every unpaid invoice that is due, including old ones, from the
first morning. Run `php artisan pnlcs:auto-charge --dry-run` first.
➡️ [Stored cards and automatic payment](../guides/payment-gateways.md#stored-cards-and-automatic-payment)

### Billing currency

| Field | Default | What it does |
|---|---|---|
| **Bill customers in** | Shop currency only | A second currency each invoice is also stated in, at a rate frozen when the invoice is raised |
| **Official rate source** | None (commercial rate) | **TCMB (Central Bank of Turkey)**, **NBP (National Bank of Poland)**, or one of the providers you add below, names the official rate on the invoice. NBP is used only when the shop currency is PLN |
| **Official rate kind** | forex selling rate | Or forex buying rate. TCMB only; NBP publishes one mid rate |
| **Payment reference prefix** | `INV` | Up to 8 characters; the code customers write on a bank transfer, such as `INV34` |
| **Bank transfer reference** | Short code (prefix + id) | What customers copy into the transfer description: the short code above, or **Invoice number**, the invoice's own number. Choose the invoice number only when your numbers are short, such as `F270001`. An invoice without a number yet keeps the short code |
| **Auto-approve orders from** | empty | Comma-separated test addresses whose orders are marked paid and provisioned without payment. Leave empty in production |
| **Official rate providers (JSON)** | empty | Your own official rate sources next to TCMB and NBP, as a JSON list. Checked on save; a list that cannot be read is refused. An entry is used only once it is chosen as the official rate source |
| **Official rate API key** | empty | Sent as a bearer token to providers marked `"auth": true`. Secret; kept when left empty |

➡️ [Currencies and exchange rates](../guides/currencies.md), [Official exchange rates](../guides/official-exchange-rates.md), and [Payment gateways](../guides/payment-gateways.md) for the per-gateway **Charge in the invoice's billing currency** option

### Late Fees

| Field | Default | What it does |
|---|---|---|
| **Charge** | Do not charge late fees | Or **A fixed amount**, or **A percentage of the invoice** |
| **Amount** | 0 | The fixed amount, or the percentage |
| **Days overdue before charging** | 3 | Added once per invoice by the daily run |

➡️ [Late fees](../concepts/billing-lifecycle.md#late-fees)

### Invoices

| Field | Default | What it does |
|---|---|---|
| **Default Payment Method for New Clients** | Bank Transfer | Preselected on the admin **Add New Client** form. Lists the usable gateways, Bank Transfer and Manual |
| **Default payment due (days)** | 14 | Days from the invoice date to its due date. A client can have payment terms of their own, which are used instead |
| **First payment reminder** | 7 days before due | The first reminder of an unpaid invoice: **7 days before due**, **3 days before due**, **1 day before due** or **Only after the due date**. The later ones follow as before: those that are left before the due date, then 1, 3, 7 and 30 days after it. None is sent on the day the invoice was created. With 7-day payment terms, choose 3 days |
| **Move the due date to the end of that month (e.g. 30 days end of month)** | off | The due date moves to the last day of the month it lands in: with 30 days, an invoice of 1 February is due on 31 March |
| **Raise renewal invoices (days before due)** | 14 | How many days before a service, addon or domain falls due its renewal invoice is raised, 0 to 365 |
| **Daily billing run starts at (UTC)** | `06:00` | When renewal invoices are raised every day. Overdue marks, card charges, suspension, late fees, termination and payment reminders follow over the next two hours, always at the same distance; the database backup, VAT rates, exchange rates and free domain renewals run shortly before. The time is UTC; when **Timezone** is another zone, the card also shows the start in it. A start from 22:30 to 23:14, or within the last two hours, is refused. A later time today runs the whole chain today, a time that has passed starts tomorrow ([Scheduled commands](scheduled-commands.md#billing)) |
| **Consolidated billing day** | Off: each renewal is invoiced on its own | A day of the month, 1 to 28. On that day each customer gets one invoice for everything renewing before the same day next month (plus the days above); in between, only renewals that would otherwise be invoiced late are raised. Renewal dates are not moved to the billing day; only the invoice comes earlier |
| **Billing day reaches ahead (months)** | Off: up to the next billing day plus the days above | 1 to 3 whole calendar months past the current one, for the run on the billing day. With billing day 1 and 1 month, the run on 1 February invoices everything due up to 31 March |
| **Renewal notice day** | Off: no renewal notice | A day of the month, 1 to 28. On that day each customer is emailed the list of what the next billing day will invoice, so they can cancel what they no longer want. Needs a consolidated billing day; sent once a month, three and a half hours after the daily billing run starts (09:30 by default) ([Scheduled commands](scheduled-commands.md)) |
| **Invoice each renewal separately, so a customer can renew one service and let another lapse** | off | One invoice per service (with its addons), per domain, and per addon whose service is not renewing at the same time, instead of one invoice for everything falling due in the same run |
| **Prepare renewal invoices as drafts, issued by staff** | off | The renewal run prepares drafts, with no number and not mailed. Staff check them under **Invoices → Drafts**, delete the wrong ones and issue the rest, which are numbered and mailed then. Fix the service of a deleted draft too, or the next run prepares it again |
| **VAT invoice numbering scheme** | `INV-{year}{month}-{num}` | Tokens `{year}` `{yy}` `{month}` `{day}` `{num}`; `{num}` is six digits (`{num:4}` pads it to four; any width from 1 to 9) and continues from the highest number already issued. The number can also come first: `{num:1}/{year}` gives `1/2026`. In such a scheme, and where `{num}` directly follows digits (`{year}{num}`), only numbers with the same date parts are counted, so it starts again at 1 each year, or each month with `{month}`. The card shows the last number and a preview |
| **First number** | empty (1) | The lowest `{num}` this series issues, for a series continued from another system; 0 to 999,999,999,999. Enter only the `{num}` part: with the scheme `1{num:9}` and the last number 1000000011, enter 12. Once the series has issued this number or a higher one, the field has no effect, so a yearly reset still starts at 1. The preview follows what you type |
| **Reset numbering each year** | off | `{num}` starts again from 1 each January |
| **Invoice line period description** | Billing cycle and date range | What a recurring line (service, addon, domain renewal) says about its period: **Billing cycle only**, **Date range only**, or both. Invoices already raised are not changed |
| **Billing address required** | On the client's own forms (registration, checkout, profile) | Who must give street, city and postcode. **Everywhere, the admin forms included**, the default above (staff may leave them empty and the client page shows what is missing), or **Nowhere**. Existing clients are asked the next time such a form is saved |
| **Allow merging client accounts** | off | Adds **Merge into another client** to the client page for staff who may delete clients. A merge moves everything to the kept account and cannot be undone |
| **Enable Proforma scheme** | off | New invoices are proformas; a paid proforma is replaced by a VAT invoice with its own number |
| **Proforma numbering scheme** | `PRO-{year}/{month}-{num}` | Shown when the proforma scheme is on; same tokens. The proforma series is counted on its own; the card shows the last proforma and a preview, next to the last VAT invoice above |
| **First proforma number** | empty (1) | Shown when the proforma scheme is on. The same as **First number**, for the proforma series |
| **Proforma for new orders only** | off | Shown when the proforma scheme is on. Orders and top-ups raise a proforma; renewals, plan changes and invoices written by staff are VAT invoices issued at once |
| **Hide paid proformas** | on | Paid proformas are left out of invoice lists, since their VAT invoice replaces them |
| **Send one combined email after a proforma is paid** | off | Shown when the proforma scheme is on. Off: the customer gets the payment confirmation for the proforma and the email for the new VAT invoice separately. On: one email confirms the payment and has the VAT invoice attached. A top-up (adding funds) has no VAT invoice and keeps the normal payment email |
| **Issue a credit note on refund** | off | A refund on a numbered VAT invoice issues a credit note in the invoice series, with the invoice's lines in the negative (in proportion for a partial refund), and emails it to the customer as a PDF |
| **Language templates** | none | Upload your own invoice design as an HTML file named `[LANGUAGE]_invoice_template_v[VERSION].html` (for example `PL_invoice_template_v1.32.html`; HTML or text, up to 2 MB). An invoice uses the template of its own language, the highest version when there are several, else the `EN` one, else the built-in design. The card lists the placeholders; `{?key}…{/key}` shows a block only when the value is set, `{!key}…{/key}` only when it is empty. Uploaded files can be downloaded and deleted from the card |

➡️ [Invoices](../guides/invoices.md)

## Domains

### Default registrar

| Field | Default | What it does |
|---|---|---|
| **Default registrar** | None | Used for an extension that names no registrar of its own: new domains are registered there, and availability is looked up there. Lists the registrars switched on under **Setup → Domain Registrars**; one you chose earlier stays listed, marked inactive, after it is switched off. **None**: you register such domains by hand, and availability is looked up over RDAP and WHOIS |

### Domain search suggestions

| Field | Default | What it does |
|---|---|---|
| **Suggested extensions, in order** | `.com .net .org .io .co .dev .app .online .site .xyz` | Extensions offered next to the name searched, when priced and enabled. The home page's domain prices show the first eight enabled ones in this order, filled up from the other enabled extensions when there are fewer |
| **How many** | 6 | 1 to 12 |

### Domain searches

| Field | Default | What it does |
|---|---|---|
| **Record domain searches** | on | Keeps the names visitors search on the storefront, the answer and the account (no IP address), for 90 days, under **Domains → Domain searches** |

### Domain renewal reminders

| Field | Default | What it does |
|---|---|---|
| **Email customers before their domains expire, and in the grace period** | on | Reminders at 90, 15 and 1 day before the expiry at the registrar and 1, 15 and 45 days after it, for every domain. Off: none are sent; renewal invoices still go out |

### Registrar balance watch

| Field | Default | What it does |
|---|---|---|
| **Registrar module** | `domainnameapi` | The registrar whose prepaid balance is checked, or **Off** |
| **Warning floor** | empty | Warn when the balance falls to this amount |
| **Currency** | empty | Three-letter code of the floor |
| **Alert email** | empty | Where the warning goes |

Checked at 08:00 and 20:00 ([Scheduled commands](scheduled-commands.md)).
➡️ [Sell domains](../guides/sell-domains.md)

### Domains

| Field | Default | What it does |
|---|---|---|
| **Default Nameservers** (NS1 to NS5) | empty | Nameservers for a domain registered without any of its own and without hosting ordered with it (that hosting's server nameservers come first). The HRD and OVH registrar modules also use them; without any, the registrar module's own settings apply |
| **Free subdomain domains** | empty | One domain per line; hosting orders can then take a name under them. Empty: not offered |
| **Names nobody may take** | built-in list | First labels refused for free subdomains, separated by commas or lines. Empty uses a built-in list of 47 (`www`, `mail`, `admin`, `api`, `billing` and others); the card shows it |
| **Max RDAP lookups per sync run** | 100 | How many domains without a registration date one sync run looks up in RDAP. 0 turns it off |
| **Domains per sync run** | 100 | How many domains one run of the domain sync checks, 1 to 1,000. The sync runs every 15 minutes between 03:00 and 06:00; the rest wait for the next run, and a domain is checked at most once a day |
| **Delay between domains (ms)** | 500 | Pause after each registrar call inside a run, 0 to 10,000 |

➡️ [Free subdomains](../guides/sell-domains.md#free-subdomains) · [Renewals and syncing](../guides/sell-domains.md#renewals-and-syncing)

## Notifications

### SMS Verification

| Field | Default | What it does |
|---|---|---|
| **Let clients verify their phone number with a Twilio SMS code** | off | Adds a **Verify Phone** button to the client's Security page |
| **Twilio account SID** | empty | From Twilio |
| **Twilio auth token** | empty | Secret; kept when left empty |
| **Twilio Verify service SID** | empty | The Verify service that sends the codes |

➡️ [Client logins and permissions](../guides/client-logins-and-permissions.md#sign-in-settings)

### WhatsApp Verification

| Field | Default | What it does |
|---|---|---|
| **Let clients verify their phone number by sending a code on WhatsApp** | off | The client sends a six-digit code from their own WhatsApp to your number; PNLCS never sends a message, so no template is needed. A code lasts 15 minutes. Works only when the three fields below are filled; while one is empty and the box is ticked, the card warns that clients are not offered it |
| **WhatsApp business number** | empty | Your WhatsApp Business Platform number, such as `+905321234567` |
| **Meta app secret** | empty | Checks the signature of every notification Meta sends. Secret; kept when left empty |
| **Webhook verify token** | empty | Any value; enter the same one in your Meta app |
| **Webhook callback URL** | | Read only. Enter it in your Meta app and subscribe to the `messages` field of the WhatsApp Business Account |

### Mail Configuration

| Field | Default | What it does |
|---|---|---|
| **Mail Type** | Server default (.env) | **Server default (.env)** uses the mailer set in `.env`; **PHP Mail** (the server's `sendmail`) or **SMTP** use the settings below. The card shows which mailer is sending now |
| **Enable outgoing emails** | on | Off stops every email PNLCS sends |
| **System Email Address** | empty | The sender address, unless an email template or a ticket department has a sender of its own |
| **Email From Name** | empty | The sender name |
| **Send a copy of every email to** | empty | Each email PNLCS sends is blind-copied to these addresses, separated by commas. Emails that carry a password, a sign-in link or a verification code are never copied. Shown for every mail type |
| **Send files from staff replies by email, up to (MB)** | 0 (off) | 0 to 10. The files a member of staff adds to a ticket reply are attached to the customer's email when all files of that reply together are not larger than this. When they are larger, none is attached and the email says that they can be downloaded from the ticket |
| **SMTP Host** | empty | Shown for SMTP |
| **SMTP Port** | 587 | |
| **SMTP Username** | empty | |
| **SMTP Password** | empty | Secret; kept when left empty |
| **SMTP Encryption** | TLS (STARTTLS) | Or SSL, or None |
| **Send Test Email** | | Sends a test to the System Email Address (or Company Email) with the saved settings; save first |

➡️ [Configure email](../guides/configure-email.md)

## Security

### Fraud Screening

| Field | Default | What it does |
|---|---|---|
| **Screen orders with MaxMind minFraud** | off | Adds a MaxMind score to each order |
| **MaxMind account ID** | empty | From your MaxMind account |
| **MaxMind license key** | empty | Secret; kept when left empty |
| **Screen orders with FraudLabs Pro** | off | Adds a FraudLabs Pro score to each order |
| **FraudLabs Pro API key** | empty | Secret; kept when left empty |

The worst score from the built-in rules and these providers counts; an order
scoring 60 or more is held under **Orders → Fraud**. A missing key or a provider
outage never blocks an order.
➡️ [Fraud screening](../guides/fraud-screening.md)

### Email Verification

| Field | Default | What it does |
|---|---|---|
| **New customers must confirm their email address** | on | An unconfirmed address can sign in but is stopped at checkout and before opening a ticket. Existing accounts are not affected |

### Social Login

| Field | Default | What it does |
|---|---|---|
| **Allow customers to sign in with Google** | off | Lets customers sign in with their Google account |
| **Google Client ID** / **Google Client Secret** | empty | From a Google Cloud OAuth client; the card shows the redirect address to register there |
| **Allow customers to sign in with GitHub** | off | Lets customers sign in with their GitHub account |
| **GitHub Client ID** / **GitHub Client Secret** | empty | From a GitHub OAuth App; the card shows the callback address to register there |

### Customer account protection

| Field | Default | What it does |
|---|---|---|
| **Ask for a code sent by email before showing a domain's transfer code or changing its lock** | off | The customer confirms with a six-digit emailed code; one confirmation lasts 15 minutes |

### Tor network

| Field | Default | What it does |
|---|---|---|
| **Refuse sign-ups, password resets, contact messages and new tickets from the Tor network** | off | Requests from a Tor exit address are refused on the registration form, the password reset request, the contact form, a new ticket and a checkout by a visitor who is not signed in. Signing in, browsing and paying stay open. The list of exits comes from the Tor Project (IPv4 addresses only); it is downloaded when you save with this switched on and then every hour. The card shows how many addresses the list holds and when it was downloaded |
| **Fraud score for an order from the Tor network** | 0 (off) | 0 to 100. An order placed from a Tor exit gets at least this score; it is not added to the points of the other rules. 60 or more holds the order under **Orders → Fraud**. It reads the same list, which is downloaded while either setting is on ([Orders from the Tor network](../guides/fraud-screening.md#orders-from-the-tor-network)) |

### Google reCAPTCHA protection

| Field | Default | What it does |
|---|---|---|
| **Require reCAPTCHA on the public contact form** | off | |
| **Require reCAPTCHA when a signed-in customer opens a support ticket** | off | |
| **Require reCAPTCHA when a visitor opens an account (register page and checkout)** | off | |
| **Require reCAPTCHA on the sign-in form** | off | |
| **Require reCAPTCHA when someone asks for a password reset link** | off | |
| **Site key** / **Secret key** | empty | Keys of a reCAPTCHA v2 "I'm not a robot" site; shared by all five switches |

### Contact form spam screening

| Field | Default | What it does |
|---|---|---|
| **Minimum seconds between opening the contact form and sending it** | 0 (off) | 0 to 60. A contact message sent back faster than this is dropped. Whatever the value, a message that fills the form's hidden field, as scripts do, is dropped too. The sender is told the message was received either way |

!!! warning "Themes with their own contact page"
    Before you set a minimum time, the theme's form must include
    `client.partials.form-spam-guard`. Without it every message from that page
    is dropped while the check is on.

➡️ [Security checklist](../install/security.md#customers-and-orders)

## Automation

### Automation

| Field | Default | What it does |
|---|---|---|
| **Suspend after (days overdue)** | 3 | Days an invoice may be overdue before the daily run suspends services |
| **Terminate after (days suspended)** | 30 | Days a service may stay suspended over an unpaid invoice before it is terminated |
| **Suspend only the services on the overdue invoice (off: every active service of the client)** | off | On: only the services billed on the overdue invoice are suspended. Off: one overdue invoice suspends every active service of the client |
| **Automatically terminate services suspended for non-payment** | off | Turns termination on. It deletes the account and its data on the server. A service staff suspended for another reason (abuse, a customer's request) is left alone |
| **Warn customers about full mailboxes at** | Off | 70, 75, 80, 85, 90 or 95%. A customer is emailed once when a mailbox reaches this share of its size limit, on servers whose module reports mailboxes ([Mailbox usage warning](../guides/mailbox-usage-warning.md)) |
| **Tell customers a service is ending, days before** | empty (off) | Whole days from 1 to 365, separated by commas: `15, 7, 1` sends three emails before the end of a service that does not renew ([Service expiry notice](../guides/service-expiry-notice.md)) |

A product can keep its own **Suspend after (days overdue)** and
**Terminate after (days suspended)** on its edit page; empty, these general
values apply. A product set to `-1` days is never suspended and its customers
get no suspension email. A product's own termination days apply even while the
switch above is off.

Preview what would be terminated with `php artisan pnlcs:auto-terminate --dry-run`.
➡️ [The billing lifecycle](../concepts/billing-lifecycle.md#overdue-suspend-terminate)

### System Settings

| Field | Default | What it does |
|---|---|---|
| **Maintenance Mode (client area offline)** | off | Visitors get a "maintenance" page (HTTP 503). The admin area, the API and signed-in staff are not affected |

## SEO & tracking

### Tracking and cookie consent

| Field | Default | What it does |
|---|---|---|
| **Google Tag Manager container** | empty | `GTM-` followed by 4 to 12 letters or digits; anything else is ignored |
| **Cookie information link** | empty | Linked from the consent bar |
| **Ask visitors before ads and analytics cookies (recommended)** | on | Runs Google consent mode with storage denied until the visitor accepts; the choice is kept 180 days |
| **Code for the head of every page** | empty | Added as written to client and public pages, never to the admin area, whatever the visitor chose |
| **Code for the end of every page** | empty | The same, before the end of the page |

### Search engines and sharing

| Field | Default | What it does |
|---|---|---|
| **Shop description** | empty | The description search engines and link previews show; up to 300 characters |
| **Image for shared links** | empty (your logo) | Address of the preview image; 1200×630 works everywhere |
| **X (Twitter) account** | empty | Your `@` handle for link previews |
| **Social media profiles** | empty | Full addresses for X, Facebook, Instagram, LinkedIn, YouTube, TikTok, Threads and Medium; themes show them |
| **robots.txt** | empty (everything may be indexed) | The text served at `/robots.txt`, with your sitemap address added at the end. Ignored while a real `robots.txt` file sits in the public web folder; the card warns when it does |

## Saved here from other screens

The AI translation key and model on **Setup → Languages** are stored with these
settings but are edited on that screen ([Translate with AI](../guides/languages.md#translate-with-ai)).
So are the **Charge tax**, **Prices include tax** and **Keep the EU
countries' VAT rates up to date** (off by default) switches and the
**Notice on documents without tax** on **Setup → Tax Rules**
([Tax rules](../guides/tax-rules.md)).
