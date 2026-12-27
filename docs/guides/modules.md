---
sources:
  - app/Http/Controllers/Admin/ModuleController.php
  - app/Services/Module/ModuleSwitchboard.php
  - app/Services/Module/ModuleRegistry.php
  - app/Services/AddonManager.php
  - app/Services/ReportManager.php
  - app/Services/AdminMenuRegistry.php
  - resources/views/admin/config/modules.blade.php
  - resources/views/admin/config/ssl-modules.blade.php
  - resources/views/admin/config/addon-modules.blade.php
  - resources/views/admin/config/gateways.blade.php
  - resources/views/admin/config/registrars.blade.php
  - app/Http/Controllers/Admin/ConfigController.php
  - resources/views/admin/layouts/app.blade.php
  - modules/
  - app/Services/Module/ModulePlatformReport.php
  - resources/views/admin/config/module-platform.blade.php
---

# Modules

PNLCS talks to the outside world through **modules**: server modules create
hosting accounts, payment gateways take money, registrars register domains, SSL
modules order certificates, addons add features, and report modules add
reports. They live in the `modules/` folder.

## Switching modules on and off

Each module type is switched on and off on its own page, under **Setup**:

| Type | Where | Switched off means |
|---|---|---|
| Server | **Setup → Server modules**: **Switch on** / **Switch off** on each module's card | No longer offered when adding a server or a product |
| Payment gateway | **Setup → Payment Gateways**: **Enable this gateway** | No longer offered at checkout |
| Registrar | **Setup → Domain Registrars**: **Enable registrar** | No longer used by the domain search |
| SSL | **Setup → SSL Modules**: **Switch on** / **Switch off** on each module's card | No longer offered for new certificate products |
| Addon | **Setup → Add-ons**: **Activate** / **Deactivate** | Deactivated |

Switching a module off stops it being **offered for new use**; whatever
already uses it keeps working. Each switch needs the permission of its page:
`manage_settings` for **Server modules**, `manage_gateways` for **Payment
Gateways**, `manage_registrars` for **Domain Registrars**, `manage_servers` for
**SSL Modules** and `manage_products` for **Add-ons** (see
[Staff permissions](../reference/staff-permissions.md)).

Each of these pages lists what is switched on first, under **Active**, and the
rest below it under **Inactive**.

**Setup → Server modules** shows each server module with:

- **Source**: *Built-in* (ships with PNLCS) or *Third-party* (added by you).
- **In use**: how many servers and products use it.
- **Switch on / Switch off**.
- **Configure**: opens **Setup → Servers**.

A **server** or **SSL** module that a server or product still uses cannot be
switched off: its **Switch off** button is greyed out and says how many
records use it. Move them to another module first.

## Add-ons

Addons are managed on the **Add-ons** page (**Setup → Add-ons** or the
settings sidebar): activate or deactivate each one, and **Open** an active one
for its own settings or page.

An active addon that adds admin pages puts its links in the top-bar menu
where they belong: KSeF and Bank payments, for example, appear under
**Billing**. Links an addon does not place go into an **Add-ons** menu in the
top bar, which ends with **Manage add-ons**. That menu is not shown while no
active addon has a link for it. An addon with several pages can also show a
section of its own at the top of the left sidebar while one of its pages is open.

## Where the settings are

Credentials and options stay on each type's own page:

| Type | Settings |
|---|---|
| Payment gateways | **Setup → Payment Gateways** ([guide](payment-gateways.md)) |
| Servers | **Setup → Servers**, per server ([guide](connect-a-server.md)) |
| Registrars | **Setup → Domain Registrars** ([guide](sell-domains.md)). The [**Default registrar**](sell-domains.md#the-default-registrar), used for a domain extension that names no registrar of its own, is under **Setup → General Settings → Domains** |
| SSL | **Setup → SSL Modules** |
| Addons | **Setup → Add-ons** |

## The built-in modules

| Type | Modules |
|---|---|
| Servers | Panelica, Panelica Licenses (sells Panelica panel licenses, [guide](sell-panelica-licenses.md)), cPanel/WHM, Plesk, DirectAdmin, HestiaCP, aaPanel ([guide](../modules/aapanel.md)), Proxmox VE, Vultr, Custom |
| Payment gateways | Stripe, PayPal, Authorize.Net, Mollie, Razorpay, Tpay, iyzico, Bank Transfer |
| Registrars | Namecheap, ResellerClub, OpenProvider, Enom, HRD, DomainNameAPI, OVH, Manual |
| SSL | GoGetSSL |
| Addons | Company Lookup (PL): fills in a Polish company's details from its NIP; KSeF (e-Invoices): sends paid invoices to Poland's national e-invoicing system; Project Management: projects, tasks and time for client services; Staff Board: an internal message board for staff; Product Feed: publishes the shop's products, options and addons as public JSON for your website ([guide](product-feed.md)); Bank payments: matches bank transfers to invoices from e-mail notifications and CSV, MT940 and CAMT.053 statements |
| Reports | 27 reports on the **Reports** page: income, invoices, clients, services, domains, SSL, tickets, affiliates, promotions and tax |

## Adding a module

Drop the module's folder into `modules/` with its `pnlcs.json` manifest; it
appears on its type's page on the next page load. A server module is marked
*Third-party* on **Setup → Server modules**, under the name its manifest gives. Nothing
in PNLCS itself is edited, so updates leave it in place.

To write one: [Writing a module](../developer/modules.md).

**Setup → Module platform** lists the server, gateway, registrar and SSL
modules and says, for each, whether it declares its settings on the module
platform (*Platform*) or still uses its own form (*Legacy*), with the number
of declared fields, what its module manifest declares and its capabilities. It is for module developers; nothing
can be changed there. See [Module settings platform](../developer/modules-platform.md).
