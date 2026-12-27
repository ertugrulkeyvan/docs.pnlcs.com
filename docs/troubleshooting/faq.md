---
sources:
  - app/Models/Product.php
  - resources/views/admin/products/create.blade.php
  - resources/views/admin/products/edit.blade.php
  - app/Http/Controllers/Client/CartController.php
  - app/Services/CartService.php
  - resources/views/admin/clients/show.blade.php
  - app/Http/Controllers/Admin/ClientController.php
  - app/Http/Controllers/Admin/ServerSyncController.php
  - app/Services/ServerAccountSync.php
  - resources/views/admin/config/server-sync.blade.php
  - lang/en/whmcs_import.php
  - app/Console/Commands/DbBackupCommand.php
  - app/Console/Commands/CurrencyUpdateCommand.php
  - routes/console.php
  - app/Support/BillingSchedule.php
  - app/Services/ServicePayMethod.php
  - app/Console/Commands/IncludedDomainsCommand.php
---

# FAQ

## How do I offer a free (zero-cost) plan?

Create the product and set **Payment Type → Free** (the dropdown offers
Recurring / One Time / Free) and leave the prices as they are: it is then
sold monthly at no charge and never invoiced again. The store shows it as
**Free**, the customer has no billing cycle to choose and, when the whole cart
is free, no payment method to pick, and the order's invoice is settled as soon
as it is placed. To
offer particular cycles instead, enter `0` for those and leave `-1` on the
rest. A free product is one per customer. With **Auto Setup** set to *Only when an admin
accepts the order* it waits for you to accept the order; with the other two settings it is set up
straight away.

## Can I give a free domain with hosting?

Yes. On the hosting product's edit page, in the **Domain** card, tick **Free
domain with this product**, list the extensions under **Free for these
extensions** (e.g. `.com, .net`) and, if you like, tick the billing cycles
under **On these billing cycles** (none ticked means every cycle). **Offer a
domain on the order form** must be on too. When a customer registers or
transfers a domain of a listed extension with the product, the first year of
the domain costs nothing; it renews at its normal price. Tick **Renewals free
too, while the service stays on one of these cycles** to renew it free as
well: a daily task then renews the domain at the registrar 14 days before it
is due, and the domain gets its list price back from the next renewal once
the service ends or moves to another cycle. With no extension listed, no
domain is free.

## How do I bring an existing customer/account into PNLCS?

Open the client → **Services** tab → **Add Service**. Leave the options empty
for a billing-only record; on a Panelica, Plesk or Proxmox server, use **Link to an
existing account** to attach the account, subscription or virtual server that already runs
there (PNLCS then bills *and* manages it; Panelica reseller accounts are
marked *reseller* in that list); or tick **Create the account on the
server now** to provision a brand-new one.

To bring in many accounts at once, use **Sync accounts** next to a Panelica or
Plesk server under **Setup → Servers**. It lists every account on the server
next to the service that bills it; tick the ones not linked yet, check the
client, product, cycle, amount and next due date, and press **Import
selected** (up to 100 at a time). Each becomes a service linked to its
account. If a row offers a service you already bill, choose that service
instead of **Create a new service**: the account is linked to it, and the
service keeps its client, price and dates. Nothing changes on the server.

## How does PNLCS know which server account belongs to which service?

It stores the panel's internal **account ID** on the service (in `module_data`)
and every action — suspend, terminate, password — uses that ID. It does *not*
rely on usernames matching, so names can differ freely.

## How do I update to the latest version?

From the admin area: **Setup → Updates**. Docker:
`docker exec pnlcs /usr/local/bin/update.sh`. From the command line and the
other cases: see [Updating](../install/updating.md). Your data is left
untouched either way.

## Can PNLCS import my WHMCS data?

Yes: **Utilities → Import WHMCS** connects to your WHMCS database, read-only,
and imports its tables into PNLCS with a field mapping you check first.
The API also speaks WHMCS's action names, so migration scripts carry over; see
[Migrate from WHMCS](../guides/migrate-from-whmcs.md).

## Where are my backups?

`storage/app/backups/db/`, one gzip file a day, the last 7 kept. See
[Backups](../install/backups.md).

## Can customers pay automatically?

Yes, with Stripe, iyzico or PayPal: the customer stores a card at the gateway
and renewals are charged to it once **Automatic Payment** is switched on
(**Setup → General Settings → Invoicing**). A customer with more than one
stored card can pick, on a service's page (**Paid with**), the card that pays
that service's renewals; staff can set it on the service in the admin area.
See [Payment Gateways](../guides/payment-gateways.md#stored-cards-and-automatic-payment).

## Can I sell in several currencies?

Yes: add currencies under **Setup → Currencies**. Exchange rates update every
day, half an hour before the
[daily billing run](../reference/scheduled-commands.md#billing) (05:30 UTC by default), while **Update exchange rates every day** is ticked on the
same page (it is by default).

## Can an AI assistant work with PNLCS?

Yes, through the [MCP server](../mcp/index.md).

