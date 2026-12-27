---
sources:
  - app/Providers/ModuleServiceProvider.php
  - app/Services/Module/ModuleRegistry.php
  - app/Contracts/ServerModuleInterface.php
  - app/Services/ProvisioningService.php
  - app/Jobs/ProvisionOrderedService.php
  - resources/views/admin/orders/show.blade.php
  - app/Services/Module/ModuleUsage.php
  - app/Console/Commands/ModuleQueueProcessCommand.php
  - app/Http/Controllers/Admin/LiveServerController.php
  - app/Services/DomainHosting.php
  - app/Services/ServerAccountSync.php
  - modules/Servers/
  - resources/views/admin/config/servers.blade.php
  - resources/views/admin/config/modules.blade.php
  - app/Services/Module/ModuleSwitchboard.php
  - app/Support/Module/ModuleResult.php
  - app/Services/Module/ModuleConfigService.php
  - app/Services/UpgradeService.php
---

# Servers & Modules

Provisioning — automatically creating a hosting account when an order is paid —
is one of the most valuable things PNLCS does. This page explains how it works.

## Server

A **server** in PNLCS is a record describing a machine where customer accounts
live: its hostname, port, and API credentials. You add servers under
**Setup → Servers**.

Some types have settings of their own on the server form. A **Proxmox VE**
server, for example, has its **Node** (empty = the least busy node), a
**Resource pool**, and an optional **First VM id** / **Last VM id** range that
keeps customer machines apart from your own. See
[Connect a Server](../guides/connect-a-server.md#credentials-by-type).

Accounts that already run on a Panelica or Plesk server can be brought into
billing without creating anything: **Sync accounts** on the server list imports
them as services linked to their accounts, or links them to services you
already bill. See
[Connect a Server](../guides/connect-a-server.md#bring-in-accounts-already-on-the-server).

## Module

A **module** is the code that knows how to talk to a particular control panel or
provider's API. PNLCS ships with these server modules:

| Module | What it provisions |
|--------|--------------------|
| **Panelica** | Accounts on a Panelica hosting panel, or reseller accounts for a **Reseller Hosting** product ([guide](../modules/panelica.md#reseller-accounts)) |
| **Panelica Licenses** | Panelica licenses, sold with a Panelica partner account ([guide](../guides/sell-panelica-licenses.md)) |
| **cPanel/WHM** | WHM/cPanel accounts |
| **Plesk** | Plesk subscriptions, or reseller accounts ([guide](../guides/plesk-existing-accounts.md#reseller-accounts)) |
| **DirectAdmin** | DirectAdmin users |
| **HestiaCP** | HestiaCP users |
| **aaPanel** | Sub aaPanel accounts (needs aaPanel Pro) |
| **Proxmox VE** | Proxmox VMs / LXC containers (VPS) |
| **Vultr** | Vultr cloud instances (VPS) |
| **Custom** | No automation — you create accounts by hand |

When you add a server you pick its **Server Type** (which module handles it).
A **product** then picks a **Server Module**, not a single server, and
optionally a **Server group**. When the account is created, PNLCS chooses a
server of that type: from the product's group if it has one, otherwise the
first active server with that module that has not reached its **Max
Accounts**. The service then stays on that server.

**Setup → Server modules** lists every installed server module, those switched
on first, whether it is *Built-in* or *Third-party*, how many servers and products use it, and a
**Switch off** button: a module that is switched off is no longer offered for
new servers or products, and what already uses it keeps working. A module in
use cannot be switched off. Payment gateways, registrars, SSL modules and
addons are switched on and off on their own pages. See
[Modules](../guides/modules.md).

A third-party module is a folder under `modules/` with a `pnlcs.json`
manifest; PNLCS finds it by itself, and a built-in module of the same name
always wins. See [Writing a module](../developer/modules.md). A module can
also declare its own server and product settings, which PNLCS then draws on the
server and product forms; the built-in Proxmox VE and Panelica modules draw
their server settings and product cards this way, and cPanel, Plesk,
DirectAdmin, HestiaCP and aaPanel their
[certificate check](../guides/connect-a-server.md#check-the-panels-certificate).
**Setup → Module platform** shows which modules do.
See [Module settings platform](../developer/modules-platform.md).

## Server groups

If you have several servers of the same type, put them in a **server group**.
A product can point at the group, and PNLCS picks a server from it, either
filling one server at a time (**Sequential**) or giving each new account to
the server with the fewest (**Round Robin**), and skipping servers that have
reached their **Max Accounts**. When no server in the group has room,
provisioning fails and is reported rather than using a server outside the
group.

## What the module does

For each service, the module can:

- **Create** the account (when the order is accepted, or at once if the
  product's **Auto Setup** says so)
- **Suspend** it (non-payment)
- **Unsuspend** it (payment received)
- **Terminate** it (cancellation)
- **Change password** and **change package** (upgrades/downgrades)
- **Report usage** (disk / bandwidth) back, checked every hour, for overage
  billing. Customers see it on the page of an active service, read from the
  server when they open it. Every module that reports usage is shown there:
  Panelica, cPanel, Plesk, DirectAdmin, HestiaCP, aaPanel, Proxmox VE and
  Vultr (only the plan's disk size)

## Upgrades and downgrades

A customer moves a service to another package from its **Upgrade /
Downgrade** page. The product decides which packages are offered
(**Upgrade packages**), or keeps its customers where they are
(**Customers can move to another package** unticked). With the Panelica module, a package that gives less than the
account's plan does now can be chosen only when what the account has fits it:
apps, domains, email and FTP accounts, subdomains per domain and disk space,
counted the way Panelica counts them when something is created. A package that
does not fit is listed with what to remove first, and the move is refused,
through the API's `upgradeproduct` as well. When the account uses more memory
than a package allows, the customer is warned that their apps may be slowed
down or stopped there.

Panelica applies a plan's limits to what is created, not to what exists: a
smaller plan removes nothing, and the account's apps share the smaller plan's
CPU and memory. Staff can still change a service's product on its admin page.

**Configurable options follow the move.** An option the new package sells, or
sells under the same name (plans that price their options by plan each have
their own "Remote copy"), is carried over at the new package's price; a choice
the service already has, unchanged, keeps the price it pays now, and a choice
the new package has no match for is left out. When the new package has options
of its own, the page shows them under it, with the service's present choices
selected, and the customer decides which to keep. The price of the change and
the new recurring amount count the options chosen. The selection is kept on
the upgrade and applied before the module is told, so what the server provides
follows what the service sells.

**A downgrade the server refuses changes nothing.** A move that costs nothing
happens at once; when the service is on a server and its module refuses the
package change (what the account holds does not fit the smaller package), the
service keeps its product, price and options, and the customer is told why. A
paid upgrade is applied as before, even if the module call fails, since the
customer has paid.

## Reliable provisioning

The setup of an accepted order is a background job, whether the order was
accepted by a payment, by staff or through the API. With
`QUEUE_CONNECTION=database` (the scheduler runs the jobs) accepting an order
does not wait for the server; with `QUEUE_CONNECTION=sync` the setup still
runs before the page answers, and can time out when a server is slow to build
an account. Until the account exists the service is **Pending**, and for the
first 15 minutes the order's page says that the setup is running and reloads
itself. If a service is still Pending after that, open it to see the error.

PNLCS only marks a service **Active** *after* the module confirms the account
was created. If the module call fails (server down, bad credentials, quota
full), the service stays pending, you get an alert, and the action is
queued and **retried automatically** up to 5 times, with growing gaps
(about 5, 5, 10, 20 and 40 minutes); after the last attempt it stops and you
are alerted again. An error that can never come right (for example, no server
module configured) is not retried at all, and the alert says so. A module can
also say itself whether a failure is worth retrying, and after how long.
Nothing silently shows "active" without a real account behind it.
The service's admin page shows the server's answer and the next automatic
try under **Setup has not finished:**; the customer is told only that setup is
not finished yet and that there is no need to order again.

While ordering, a domain already set up on the server the order would go to is
refused (checked with Panelica; a server that cannot be asked does not stop
the order).

You can see what is waiting and retry; see
[Provisioning did not happen](../troubleshooting/common-issues.md#provisioning-did-not-happen).

## Panelica extras

Three features work with Panelica servers only, because they use parts of its
API the other panels do not offer:

- **Live Servers**, on the admin dashboard, signs you in to any of your
  Panelica servers' control panels with one click. See
  [Live Servers](../guides/live-servers.md).
- **Set Up on My Hosting**, on a domain's page in the client area, adds the
  domain to the customer's Panelica hosting account and points its nameservers
  there. See [Sell Domains](../guides/sell-domains.md#set-up-on-my-hosting).
- **Dedicated IPv4 add-on**: a product add-on that, once paid, adds a free
  IPv4 address from the server to the customer's account, and takes it back
  when the add-on is cancelled. It needs add-on fulfilment switched on
  (`ADDONS_FULFILLMENT_ENABLED`). See
  [Panelica → Dedicated IPv4 add-on](../modules/panelica.md#dedicated-ipv4-add-on).

## Adding a server

Step-by-step: [Connect a Server](../guides/connect-a-server.md).

!!! tip "Which panel should I use?"
    PNLCS works with all the panels above. If you're still choosing,
    [Panelica](https://panelica.com) is a modern cPanel/Plesk alternative with
    built-in isolation (no CloudLinux) and universal migration.
