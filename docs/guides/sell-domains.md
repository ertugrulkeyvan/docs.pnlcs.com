---
sources:
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Http/Controllers/Admin/DomainController.php
  - app/Http/Controllers/Client/DomainController.php
  - app/Http/Controllers/Client/DomainMoveController.php
  - app/Http/Controllers/Admin/WhoisController.php
  - app/Models/DomainPricing.php
  - app/Models/Product.php
  - app/Services/CartService.php
  - app/Services/OrderService.php
  - app/Services/DomainAvailability.php
  - app/Services/Module/ModuleSwitchboard.php
  - app/Services/RdapAvailability.php
  - app/Services/WhoisLookup.php
  - app/Services/DomainRegistrarActions.php
  - app/Services/DomainRestoreService.php
  - app/Services/DomainSyncChanges.php
  - app/Support/RegistrantContact.php
  - app/Http/Controllers/Client/CartController.php
  - app/Services/DomainMove.php
  - app/Services/DomainHosting.php
  - app/Console/Commands/DomainSyncCommand.php
  - app/Console/Commands/IncludedDomainsCommand.php
  - app/Console/Commands/DomainRenewalReminderCommand.php
  - app/Models/Domain.php
  - resources/views/admin/domains/show.blade.php
  - resources/views/admin/products/edit.blade.php
  - app/Services/RdapRegistrationDate.php
  - app/Support/ScheduledWindows.php
  - config/services.php
  - resources/views/client/domain-search.blade.php
  - resources/views/admin/settings/general.blade.php
  - resources/views/admin/config/domain-pricing.blade.php
  - resources/views/admin/config/registrars.blade.php
  - resources/views/client/domains/show.blade.php
  - modules/Registrars/
---

# Sell Domains

PNLCS sells domain registrations, transfers and renewals alongside hosting.
Selling domains is optional: if you only sell hosting, skip this page.

## 1. Set the prices

**Setup → Domain Pricing**

Add each extension you sell (`.com`, `.net`, `.org`...) with **Add TLD**, or
let the HRD or OVHcloud module add them for you
([below](#prices-from-the-registrar)). Customers can only order extensions
that are listed and enabled here.

| Field | What it does |
|---|---|
| **Register**, **Transfer**, **Renew** price | The price for one year |
| **Restore fee** | Charged on top of a year's renewal to bring a domain back from redemption ([below](#restore-from-redemption)). 0: restore is not offered |
| **WHOIS privacy price (per year)** | Empty: privacy is not offered at order. 0: offered free. An amount: sold at that price per year, on the order and on renewals |
| **Category** | Generic, Local extensions, Country or New TLDs: the filter tabs on the public domain search and pricing pages |
| **Popular** | Also listed under the *popular* filter |
| **Transfer needs an EPP/auth code** | Ticked by default. Untick it for an extension whose registry moves a name without a code (a `.uk` transfer, for example, is approved with the gaining registrar's tag instead): its transfers are then ordered and sent to the registrar without one |
| **Grace Period (days)** | Days after expiry before the domain goes into redemption; the domain search shows it as extra time to renew at the normal price. 5 by default |
| **Redemption Period (days, after grace)** | Days the domain stays in redemption after the grace period. 30 by default |
| **Min Years**, **Max Years** | How many years a customer may order at once (1 and 10 when left empty) |
| **Auto Registrar** | The registrar module that registers this extension, picked from the registrars you have switched on. **Manual**: the [default registrar](#the-default-registrar) registers it, or, with none set, you register orders for it by hand |
| **Margin (%)** | This extension's own margin for the [price sync](#prices-from-the-registrar). Empty: the registrar's margin applies. 0 is a margin of its own: the purchase price without a markup |
| **Sync prices from the registrar** | Ticked by default. Untick it to keep your own prices for this extension; the registrar still registers its domains |
| **Sort Order**, **Enabled** | Order in the lists; whether it is sold |

Prices are in your default currency, and the form's headings say which that
is. The public domain pages show them in the same currency, or in the one the
visitor picked ([Currencies](currencies.md#letting-customers-choose)).

### The price list

The list shows 50 extensions a page. **Search extensions...** filters it by
extension, and a click on a column heading (Extension, the prices, Grace,
Registrar, Status) sorts by it; click again to reverse.

- **Export CSV** downloads the list, with the current search and sort, as a
  CSV file. Its columns: `extension`, `register_price`, `transfer_price`,
  `renew_price`, `restore_price`, `privacy_price`, `grace_period`,
  `redemption_grace_period`, `min_years`, `max_years`, `category`,
  `auto_registrar`, `enabled`, `is_popular`, `sort_order`, `margin_percent`,
  `sync_prices`.
- **Import CSV** reads a file in the same layout, first row a header. Each row
  adds the extension or updates it if it is already listed; an empty cell
  leaves that field as it is. A row with a price that is not a number is
  skipped and counted.
- **Delete**: tick extensions and press **Delete** at the top of the page.
  The box in the header ticks the whole page; with it ticked, **Delete**
  removes every extension that matches the search, on all pages, after a
  confirmation that gives the number.

### Prices from the registrar

The **HRD** and **OVHcloud** modules can fill the list in for you, from their
cards on **Setup → Domain Registrars**:

- **Add TLDs** adds every extension the registrar offers, with that
  registrar as **Auto Registrar**, a category, the registry's grace and
  redemption periods and, for HRD, the allowed years. Extensions already in
  the list are left alone. New ones arrive **disabled** and at price 0:
  sync the prices, check them, then enable the ones you sell.
- **Sync prices** fetches the registrar's purchase prices. Set a **Margin
  (%)** in the registrar's settings first; an extension can have its own.

How a sync works:

- only the extensions whose **Auto Registrar** is that module are touched;
- an extension with **Sync prices from the registrar** unticked keeps the
  prices you set;
- each purchase price is converted into your shop currency, gets the margin
  (the extension's own **Margin (%)**, or else the registrar's) and is rounded
  to the cent;
- a price the registrar does not publish stays as you set it; it does not
  become zero;
- an extension the registrar does not price at all is counted as *skipped*
  and left alone;
- the time of the last sync is shown beside the button.

!!! warning "The sync needs an exchange rate"
    HRD quotes in złoty, and OVH in the currency of your OVH account. If that
    is not your shop currency, PNLCS converts with the rate under **Setup →
    Currencies**, or else a market rate. With no rate at all, the sync refuses
    and says so rather than writing wrong numbers.

Nothing is automatic: a sync happens when you press the button, so you can
check what it did (**Utilities → System Logs → Module Logs** records every
change) before customers see the new prices.

## 2. Choose a registrar

**Setup → Domain Registrars**

A registrar module registers, transfers and renews names at the registry.
Open it, enter the credentials from your registrar account, and switch it on.
While **Enable registrar** is ticked, the settings are saved only when the
fields the module needs are filled in. A registrar can always be switched off,
complete or not.

| Registrar | What it asks for |
|---|---|
| **Namecheap** | API username, API key, the whitelisted IP of your server, sandbox mode |
| **ResellerClub** | Reseller ID, API key, test mode |
| **OpenProvider** | Username, password, sandbox mode |
| **Enom** | Username (UID), password, test mode |
| **HRD** (Poland) | Login, API hash, API password, default nameserver group, margin, CSA field |
| **OVHcloud** | Application key, application secret, consumer key, API region (EU / CA / US), subsidiary (`PL` by default; needed for the price sync), margin, OVH contact field |
| **DomainNameAPI** (Turkey) | Reseller ID, live and test API keys, test mode, default nameservers |
| **Manual** | Nothing: you register names yourself at any registrar and record them in PNLCS |

**Manual** is a good start, or the answer when your registrar has no module
yet: billing works exactly the same, and the registration step is yours.
Manual is on unless you switch it off; every other registrar is off until you
switch it on.

Every registrar module registers, transfers, renews, changes nameservers and
gives the EPP code. HRD, OVHcloud and OpenProvider also have a **Test**
button on their card that checks the connection.

- **Registrar lock**: every registrar except **HRD** and **Manual**, which
  have no lock to change; their domains show no Lock/Unlock button.
- **WHOIS privacy**: **DomainNameAPI**, **HRD** and **OVHcloud**.
- The **WHOIS contact**, **own nameservers (glue)**, **restore from
  redemption** and checking many names in one call: only **DomainNameAPI** so
  far.

For other registrars those buttons are not shown.

### The default registrar

**Setup → General Settings → Domains → Default registrar** picks the
registrar for an extension whose **Auto Registrar** is **Manual**, and for a
name whose extension is not in the price list. New domains of those
extensions are registered there, and the domain search asks it about them.
It offers only the registrars that are switched on; one you chose and later
switched off stays selected, marked *Inactive*, until you pick another.
**None** (the default) leaves those domains for you to register by hand, and
the search checks them over RDAP and WHOIS. Changing it needs the *manage
settings* permission.

### HRD: PESEL and CSA

HRD registers a domain to a registrant account (its **CSA**, a user id). An
individual client is registered as a private person with their **PESEL**,
taken from the client's **National ID** field; a company client uses its NIP,
the client's tax ID. For the CSA, create a client
[custom field](custom-fields.md) and choose it in **CSA field**. Left on
*Auto*, PNLCS uses a custom field named `csa` (or `hrd_user_id`). The first
domain creates the HRD account and stores its CSA in that field, so the
client's next domains reuse it. A PESEL custom field chosen in an older
release is still read while **National ID** is empty.

### OVHcloud: the owner contact

OVHcloud registers each domain under an OVH contact made for the client, from
their name, email, phone and address, so the address must be complete. The
contact's id is stored in the client custom field chosen in **OVH contact
field** (on *Auto*, one named `csa` or `ovh_contact_id`), and the client's
next domains reuse it.

!!! warning "Registrant details must be complete"
    The registrant is the client: first and last name, email, phone,
    address, city and country. If any of these is empty on the client's
    profile, Enom, Namecheap, OpenProvider and ResellerClub refuse the
    registration before anything is sent, and the message names what is
    missing. Complete the profile and use **Retry registration** on the
    domain. ResellerClub also refuses a registration with no nameservers.

!!! warning "A paid domain is never marked registered without a registrar"
    If a domain's registrar is not installed (removed since, or the name is
    misspelt) or is switched off under **Setup → Domain Registrars**, a paid
    order leaves the domain **pending** and you get a notification, rather
    than showing it active while nothing was registered. Nothing is sent to
    the switched-off registrar. Switch it back on, or pick another registrar
    on the domain, then use **Retry registration**. A paid transfer to such a
    registrar is held the same way: it stays **pending**, nothing is sent,
    and the notification says the transfer has not been started. Once the
    registrar can be used, **Retry transfer** on the domain sends it with the
    EPP code from the order. A transfer the registrar refused also stays
    pending and has the same button; a failed retry shows the registrar's
    answer. A transfer the registrar accepted is no longer pending and is not
    offered a retry. If the domain has no EPP code for an extension that
    needs one, the retry sends nothing and says so: it marks the domain active,
    and the transfer is yours to start by hand at the registrar. A transfer that names no registrar at
    all is shown as active and is also yours to start by hand.

## 3. How customers buy

- The **domain search** on the public site (`/client/domain-search`) checks
  availability and puts a name in the cart. How a name is checked is
  described [below](#how-availability-is-checked).
- During hosting checkout, customers can register or transfer a domain in the
  same order. A domain registered with hosting gets the nameservers of the
  hosting's server (**Setup → Servers**), or else the default nameservers in
  **Setup → General Settings → Domains → Domains**.
- A hosting order for a domain that is already set up on your servers is
  refused while ordering: the customer is told it cannot be ordered again and
  to contact you. Only Panelica servers are asked.
- A transfer asks for the EPP (auth) code from the current registrar, unless
  the extension has **Transfer needs an EPP/auth code** unticked. An
  extension that is not in the price list always asks for it.
- A paid transfer shows as **pending** while the registrar reports it as
  pending (DomainNameAPI, Enom, HRD, Namecheap and ResellerClub do), and the
  nightly sync moves it on once the transfer completes.
- The years they can choose follow **Min Years** and **Max Years**, and WHOIS
  privacy is offered in the cart when the extension has a privacy price.

### How availability is checked

The domain search and the API give the same answer, asked in this order:

1. **The registrar.** The extension's **Auto Registrar** is asked. For an
   extension on **Manual** (or with none), and for one not in the price list,
   no registrar is asked and the search goes straight to RDAP, unless a
   [default registrar](#the-default-registrar) is set; then that one is
   asked. A registrar that is switched off (**Enable registrar** unticked
   under **Setup → Domain Registrars**) is not asked at all; the search goes
   straight to RDAP. A registrar that refuses or fails counts as no answer. A
   registrar that can check many names in one call (DomainNameAPI) gets the
   searched name and its suggested endings together.
2. **RDAP**, when the registrar gave no answer. The registry's RDAP server is
   taken from IANA's list (`https://data.iana.org/rdap/dns.json`, kept for a
   day), and the registry is asked directly. "No such domain" means free; a
   domain record means taken.
3. **Port-43 WHOIS**, when RDAP gave no answer (the extension has no RDAP
   server, or it did not answer within five seconds). PNLCS knows the WHOIS
   servers of about 40 extensions, such as `whois.verisign-grs.com` for
   `.com` and `.net` and `whois.dns.pl` for `.pl`. A reply that uses a
   registry's "free" wording means free; a reply that is the name's
   registration record means taken.

Anything else (no answer, a timeout, a rate-limit notice, a reply PNLCS does
not recognise, an extension with no RDAP and no known WHOIS server) shows the
name as **Not checked** ("We could not check this name just now"), with no
price and no add-to-cart button. It is never
shown as taken or free on a guess.

For this to work, the server PNLCS runs on needs outbound access to:

- HTTPS (port 443) to `data.iana.org` and to the registries' RDAP servers,
  which IANA's list names (for example `rdap.verisign.com` for `.com`);
- TCP port 43 to the registries' WHOIS servers;
- HTTPS to `rdap.org`, which the domain sync uses to look up missing
  registration dates ([below](#renewals-and-syncing)).

A firewall that blocks these leaves the registrar as the only source: names
the registrar does not answer for show **Not checked**.

### A free domain with a product

On a hosting product (**Setup → Products/Services**, the domain section), tick
**Free domain with this product**, list the extensions in **Free for these
extensions**, and tick the billing cycles under **On these billing cycles**
(none ticked means every cycle). The first year of a domain registered or
transferred with that product is then free; it renews at the normal price.

Tick **Renewals free too, while the service stays on one of these cycles**
(off by default) and the domain keeps renewing at no charge while the service
it was ordered with is active or suspended on one of the ticked cycles. Such a
domain gets no renewal invoice, so a daily task (`pnlcs:included-domains`)
renews it at the registrar 14 days before it is due. Once the service ends,
moves to another cycle, or the product stops giving the domain, the same task
puts the extension's renewal price back on the domain (with its WHOIS privacy
price, if it has paid privacy), up to about three months before the next
renewal, and it is invoiced like any other domain from then on.

### Free subdomains

A hosting order can also take a name under one of your own domains, such as
`yourname.example-sites.com`, instead of a domain of its own. This suits trial
plans and customers who have not chosen a domain yet.

- **Offer it:** in **Setup → General Settings → Domains → Domains**, list the domains under
  **Free subdomain domains**, one per line. The order form then shows **Free
  subdomain from us**: the customer types the first part and picks the domain.
- **Point the domains at your server:** a wildcard DNS record
  (`*.example-sites.com`) pointing at the hosting server is the usual way.
- **Names nobody may take:** **Names nobody may take** lists the first parts
  kept back (`www`, `mail`, `admin`, your own hosts). Left empty, a built-in
  list is used.
- **Rules:**
  - only one label is accepted (`yourname`, not `a.yourname`);
  - a name another live service already has is refused, and is checked again
    when the order is placed;
  - the same rules apply when a customer types such a name as their own domain.

## What customers can do with their domains

In the client area, on each domain's page:

- see registration and expiry dates;
- **change the nameservers** (sent to the registrar);
- turn **auto-renew** on or off;
- turn the **registrar lock** on or off (where the registrar has one), and
  get the **EPP code** to move the domain away (both ask the customer to
  confirm it is them first);
- **Renew now**: raises the renewal invoice straight away. On **My Domains**,
  **Renew selected** puts several domains (up to 100) on one invoice; a domain
  already on an unpaid invoice is left there;
- **Restore** a domain in redemption ([below](#restore-from-redemption));
- turn **ID Protection** (WHOIS privacy) on or off. Where the extension has a
  privacy price, a domain bought without privacy cannot switch it on here
  (they are asked to contact support); switching paid privacy off takes its
  price off the renewal;
- edit the **WHOIS contact** the registry holds;
- add, change and delete **own nameservers (glue)**, such as
  `ns1.their-domain.com`, with an IPv4 and an optional IPv6 address;
- **Give to another account**: offer the domain to another customer account by
  its email address. That account has 7 days to accept or decline; nothing
  moves until it accepts, and nothing changes at the registry. A domain on an
  unpaid invoice cannot be offered;
- **set the domain up on their hosting** (below).

Privacy, contacts and glue need an active domain and a registrar that offers
them (see [Choose a registrar](#2-choose-a-registrar)). For HRD and OVHcloud
the nightly sync also reads the privacy state back from the registrar.

There is no DNS record editor for a registered domain: customers change its
nameservers here, and the records are edited wherever those nameservers are
hosted. A hosting service on a Panelica server has its own DNS page in the
client area. The **DNS Management** line on the staff domain page is a flag,
set by the WHMCS import or the API. All it does is show **Manage DNS Records**
on the customer's domain page, and only while the domain is
[set up on their hosting](#set-up-on-my-hosting): the button opens that
service's DNS page.

### Restore from redemption

A domain past its grace period goes into **redemption**. When its extension has
a **Restore fee**, the customer sees **Restore**: the invoice carries a year's
renewal plus the restore fee. Once it is paid, a registrar that can restore
(DomainNameAPI) does it and PNLCS reads the new dates back; with any other
registrar, or if the registrar refuses, PNLCS adds a to-do for you to restore
it by hand.

### What staff can do

**Clients → All domains**, on a domain: the same actions, plus **Sync** (read the
domain back from the registrar), **Renew** (at the registrar, now),
**Retry registration** for a paid domain that did not register (**Retry
transfer** for a paid transfer that is still pending), changing the
registrar (only registrars that are switched on are offered; a registrar that
has since been switched off stays selected, marked inactive), and **Move to another client** (by client ID or email; it moves at
once, with its renewals, and is refused while the domain is on an unpaid
invoice). The **Billing** card lets you correct the **First Payment** and the
**Recurring Amount**. **Delete** removes the domain from PNLCS only: it stays
registered at the registrar, and its invoices are kept. **Notes** holds a note
about the domain (up to 20,000 characters) that only staff see: write it and
press **Save note**.
**Utilities → WHOIS Lookup** looks up any domain. It asks the same WHOIS
servers as the domain search and, for a registry that has none, RDAP.

### Set up on my hosting

A customer with an active hosting account can add a domain to it and point the
domain there in one step: **Set Up on My Hosting**, on the domain's page. With
several hosting accounts they choose which one.

PNLCS adds the domain to the account first, and only then changes its
nameservers to the ones entered on the account's **server** (**Setup →
Servers**), or else to the registrar's default nameservers. Pressing it again
changes nothing already done. It works for hosting on Panelica servers.

## Renewals and syncing

- Like services, domains renew on a cycle: PNLCS raises the renewal invoice
  ahead of expiry and renews at the registrar once it is paid. Reminder
  emails go out 90, 15 and 1 day before the expiry date and 1, 15 and 45 days
  after it. They are on by default; untick **Email customers before their
  domains expire, and in the grace period** (**Setup → General Settings →
  Domains → Domain renewal reminders**) to stop them. Renewal invoices still
  go out.
- Every night PNLCS asks the registrar for each domain's expiry, status and
  nameservers, and updates its records. The sync runs in batches, every 15
  minutes between 03:00 and 06:00. Each batch takes the domains not checked
  in the last 23 hours, those checked longest ago first, up to **Domains per
  sync run** (**Setup → General Settings → Domains → Domains**, default 100),
  and waits **Delay between domains (ms)** (default 500) after each registrar
  call. Domains the night's batches do not reach come first the next night.
  Only domains of registrars that can sync are asked; **Manual** domains are
  not.
- Every attempt is recorded: the staff domain page shows **Last sync** with
  its time and whether it worked. A registrar whose required settings are
  empty is not called; its domains are marked as failed and the log names
  the missing settings. A domain shown as active that the registrar does not
  know raises a notification, at most once a week.
- When the registrar reports a different expiry date, the next due date moves
  with it only if it was the same as the old expiry date (as an order sets
  it). A due date set apart from the expiry stays where it is. The **Sync**
  button on a domain follows the same rule.
- A domain with no registration date (an imported one, for example) gets it
  from the registrar, or else from RDAP, the registries' public lookup. The
  nightly sync and the **Sync** button both do this, and a date already
  stored is never changed. **Max RDAP lookups per sync run** (**Setup →
  General Settings → Domains → Domains**, default 100; 0 turns RDAP off)
  caps how many each batch looks up, among the domains in that batch.
- A domain past its expiry date moves to **grace** for the extension's grace
  period, then to **redemption** for the extension's redemption period, then
  to **expired**, unless the registrar reports its own status. Every batch
  does this for all lapsed domains, Manual ones included, whether or not the
  batch reached them.
- **Registrar balance watch** (**Setup → General Settings → Domains → Registrar balance
  watch**) warns
  you when your prepaid balance at DomainNameAPI, HRD or OVHcloud falls to a
  floor you set.
