---
sources:
  - modules/Servers/Panelica/PanelicaModule.php
  - modules/Servers/AbstractServerModule.php
  - app/Services/ProvisioningService.php
  - app/Services/DomainHosting.php
  - app/Services/UpgradeService.php
  - app/Services/HostedDomainCheck.php
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Http/Controllers/Admin/ProductController.php
  - app/Http/Controllers/Admin/ClientController.php
  - app/Http/Controllers/Client/ServiceController.php
  - resources/views/admin/config/servers.blade.php
  - resources/views/admin/products/edit.blade.php
  - modules/Servers/Panelica/resources/views/product-panel.blade.php
  - resources/views/admin/clients/show.blade.php
  - lang/en/panelica.php
  - app/Services/ServerAccountSync.php
  - app/Services/Module/ModuleUsage.php
  - resources/views/client/services/show.blade.php
  - app/Services/Addons/AddonExecutionService.php
  - app/Services/AddonService.php
  - config/addons.php
  - resources/views/admin/config/addons.blade.php
  - app/Http/Controllers/Admin/ServerSyncController.php
  - resources/views/admin/config/server-sync.blade.php
---

# Panelica hosting accounts

The `panelica` server module creates **customer accounts on a Panelica server**: one panel user per service, with the
service's domain added as its first website and, if the product sells one, an app installed on it. Customers then
manage their mailboxes, files, databases, FTP accounts, subdomains, cron jobs, DNS, backups and apps from their
PNLCS service page, or sign in to the panel with one click.

## Requirements

- **A Panelica server PNLCS can reach** on the panel's HTTPS port (8443 unless you changed it). All calls go to
  `https://<server>:<port>/api/external`.
- **An API key and its secret**, created in the panel under **Settings → API Keys**. The secret (`sk_live_...`)
  is shown only once there.
- **Create the key on a root or admin account, with full access (`*:*`).** The module works on every customer
  account on the server, and the [Live Servers](../guides/live-servers.md) sign-in fails with "The API key needs
  full access (`*:*`) and must belong to a root or admin account" otherwise. A key with fewer scopes works only for
  what its scopes cover: apps need the `docker:*` scopes, and the mail certificate request needs the SSL scope.
- **At least one plan** on the panel, unless every product uses [managed mode](#managed-mode).

The panel's certificate is **not verified** unless you tick **Check the panel's TLS certificate (only if it has a
trusted one)** on the server, so a self-signed certificate works by default. Requests are signed with
HMAC-SHA256 over the method, path, a timestamp and the body, using the secret, and carry the key in `X-API-Key`.

The module never installs Panelica, opens firewall ports or creates API keys.

## Configure PNLCS

1. In **Setup → Servers**, add a server of type **Panelica** (see [Connect a Server](../guides/connect-a-server.md)):
    - **Hostname**: the panel's host name, the name its certificate is for. The customer's webmail, phpMyAdmin
      and sign-in links are built from it.
    - **IP Address** (optional): when the host name does not resolve, or resolves to a different address, API
      calls go to this address instead. An IPv6 address works too; PNLCS puts it in brackets in the URL.
    - **Port**: the panel port, 8443 by default.
    - **API Key**: the `pk_live_...` key. **API Secret**: the `sk_live_...` secret. Both are stored encrypted.
      Username is not used.
    - **Check the panel's TLS certificate (only if it has a trusted one)**: off by default. Tick it only when the
      panel has a certificate PNLCS trusts for the name it calls; otherwise every call to the panel fails.
    - **Nameservers**: the servers customers' domains should use. [Set up on my hosting](#set-up-on-my-hosting)
      points domains at them.
2. Press **Test**. It passes when the port answers within five seconds and the panel's server status
   (`/v1/server/status`) answers `online` to a signed request.
3. Create the product, below.

An active server cannot be saved without the API Secret: "A PANELICA server signs in with its API Secret. Fill in
the API Secret field - the password is not used for this module."

### What Test reports

| Message | Meaning |
|---|---|
| `Connection to <host>:<port> successful (… ms). Module: panelica` | The port is open, the key and secret were accepted and the panel is online |
| `Connection to <host>:<port> failed: …` | Nothing answered on that port within five seconds: wrong host or port, or a firewall |
| `Reached <host>, but PANELICA refused the credentials. Check the API key.` | The port answered, but the signed request failed or the panel did not report `online` |

## The product

On **Setup → Products/Services**, set **Server Module** to **Panelica**. Two parts of the form matter.

**Plan on the server** lists the panel's plans (read live from the first active Panelica server). This is the plan
a new account is created on. Left on **Use the server default**, no plan is sent and the panel applies its own
default, unless managed mode is on.

The **Panelica Resources** card holds the rest. It is shown for a Panelica
product and for one with no module or the Custom module, never for another panel's module or an
SSL certificate, and the shop lists these limits only for those products:

| Setting | Effect |
|---|---|
| **Managed mode** | PNLCS builds a panel plan from the limits in this card. See [Managed mode](#managed-mode) |
| **Or use an existing panel plan ID** | Used when **Plan on the server** is left on **Use the server default**, for new accounts and for [package changes](#package-changes) |
| **App Hosting** | Install this app when the account is created and serve it on the customer's domain |
| **Customer picks the app** | The order form shows the app catalogue; the chosen app is installed |
| **Container plan** | Sells container resources only: no domain is asked for or created |
| Resource limits | CPU, RAM, inodes, IOPS, disk I/O, disk, bandwidth, processes, websites, subdomains, mailboxes, databases, FTP, cron jobs, containers, network, PHP memory, execution time and upload size, SSH access, quota mode, ModSecurity, backups. Used only in managed mode |

The apps options are described in [Sell Docker Apps](../guides/sell-docker-apps.md). A product that sells apps cannot
be saved with **Max Containers** at 0.

### Managed mode

With **Managed mode** ticked, each account creation first prepares a panel plan named `pnlcs-p<product id>`:

- If no plan of that name exists, it is created with the card's limits.
- If it exists, it is updated to the card's current limits.

The basic limits (disk, bandwidth, counts, SSH, backups) and the advanced ones (CPU, memory, processes, I/O,
network, containers, inodes, IOPS, quota mode, SSH level, ModSecurity, PHP limits) are both sent. Disk I/O in MB/s
is sent as bytes per second for reads and for writes; network in Mbit/s is sent as bytes per second. PHP's post size
follows the upload size. Cron jobs are switched off on the plan when **Max Cron** is 0.

If any of these calls is refused, the account is not created: "Managed plan could not be prepared on the panel; the
account was not created." The panel's answer is written to the log.

### Package changes

A package change (an upgrade, a downgrade, or staff choosing another product) moves the account to the new
product's plan, chosen as for a new account: **Plan on the server**, else **Or use an existing panel plan ID**. When
the new product is in managed mode, its `pnlcs-p<product id>` plan is created or updated from its limits first, and
the account is moved onto it. A product with no plan refuses package changes with "New product does not have a
Panelica plan configured."

**What the account has is checked first.** The panel applies a plan's limits only when something is created, so a
move onto a smaller plan would leave the account over it. When a customer asks for an upgrade or downgrade (on the
client area's **Upgrade / Downgrade** page or through the API), PNLCS compares what the account has with the new
package's limits: apps (stopped ones count too), domains, email accounts, FTP accounts, subdomains per domain, and
disk space. Only limits smaller than the account's current plan are checked. A package that cannot hold the account
is shown greyed out under "Before you can move to this package:" with what to remove, for example "Apps: you have 3
and this package allows 2. Remove 1 first.", and a request for it is refused. Memory use above the package's limit is
only a warning; that package stays selectable. Anything the panel does not answer is not checked, and databases are
not counted. Staff changing a service's product on its page are not checked.

### Reseller accounts

To sell Panelica reseller accounts, set the product's **Type** to **Reseller Hosting** and give it a plan: **Plan on
the server**, **Or use an existing panel plan ID**, or managed mode. The panel gives a reseller its limits from its
plan, so choose a plan meant for resellers.

An order for that product then opens a **reseller** account on the panel (role `RESELLER`) on that plan, instead of
an ordinary customer account. Everything else is as for a customer account: the order still needs a domain, which is
added to the reseller's account as its first website, and the username, password and later actions follow the rules
below.

A reseller product with no plan is refused before anything is created: "A reseller product needs a Panelica plan:
the panel gives a reseller its limits from its plan. Choose one in the product module settings." This is not
retried: give the product a plan, then press **Create Account** on the service.

## Creating an account

1. **Checks before anything is created.** The service needs a client and a domain (a container plan needs no
   domain). The domain must look like `name.extension`, and must not already exist on the server. A product that
   installs an app in managed mode with Max Containers at 0 is refused.
2. **Username.** The first label of the domain (for a container plan, the client's first and last name, or their
   email), lowercased, with everything but letters and digits removed, cut to 16 characters, followed by three
   random digits: `example.com` becomes for example `example482`.
3. **Password.** The service's password if it has one, otherwise 16 random hexadecimal characters. It is saved on
   the service, so it reaches the welcome email.
4. **The account** is created with the client's email and full name, on the product's **Plan on the server**, or
   on the managed plan in managed mode. For a **Reseller Hosting** product it is a reseller account; see
   [Reseller accounts](#reseller-accounts). The panel allows one account per email address: when it
   answers `emailAlreadyExists`, PNLCS tries once more with a tagged address, `name+pnlcs<service id>@domain`,
   which reaches the same inbox.
5. **The domain** is added to the account with PHP 8.3 and the `nginx_only` web server. If the panel refuses it,
   the account is deleted again.
6. **The app**, if the product installs one or the customer chose one. If it cannot be installed, the account is
   deleted again.

While ordering, the cart already asks the panel whether the domain is on it (the servers of the product's server
group, else the first active Panelica server). If it is, the customer sees ":domain is already set up on our
servers, so it cannot be ordered again. If it is yours, please contact us." A panel that does not answer does not
stop the order; setup still checks.

The service stores the panel user id, the domain id and, for an app, its container id. Every later action on the
service uses the stored user id.

There is no recovery for a create whose answer was lost. If the account was made but PNLCS did not hear back, the
next attempt stops at the domain check ("already exists on this server"); remove the account in the panel, or link
the service to it (below).

## Supported operations

- **Create**, as above.
- **Suspend** and **unsuspend** the panel account. The suspension reason is passed to the panel.
- **Terminate**: deletes the panel account. **This removes the customer's account from the server.** Take a backup
  first if you may need the data.
- **Closing a service whose account is still on the panel.** Deleting a service, or marking it Terminated or
  Cancelled with the status buttons, first asks the panel whether the account is still there. If it is, or PNLCS
  cannot tell, staff choose between "Terminate on the server and delete" (or mark) and "Delete in PNLCS only, keep the
  account on the server". If the panel refuses the termination, nothing is deleted or changed.
- **Change password** of the panel account. The new password is saved on the service.
- **Change package**: see [Package changes](#package-changes).
- **Usage**, every hour, for each active service: disk used and disk quota, this month's bandwidth, counts of
  domains, mailboxes, FTP accounts and databases, and, on panels that report it, the account's own CPU and memory
  use. A service without a stored panel user id, or one the panel gives no figures for, is counted as an error.
  Staff see the figures in the **Resource Usage** card on the service's page. The customer's page of an active
  service shows the same ones, read from the panel when it is opened.
- **Login to Control Panel**: the customer's button asks the panel for a single-use sign-in link for their account.
  It is refused for a cancelled, terminated or fraud service and for a service with no server.
- **Live Servers**: staff sign in to the panel as the owner of the API key. See [Live Servers](../guides/live-servers.md).
- **Link to an existing account**: see [Migrating existing accounts](#migrating-existing-accounts).
- **Set up on my hosting**: see below.
- **Dedicated IPv4 add-on**: assigns one extra IPv4 address to the account when a product add-on is paid. See
  [Dedicated IPv4 add-on](#dedicated-ipv4-add-on).

### Sign-in links

The panel is asked for a link to its host-name address. A panel that lists several addresses has the one whose host
is the server's **Hostname** chosen, then any host-name address. An older panel that returns a single link built on
an IP address has that address replaced with the server's hostname and port when the IP is private, or when it is
public and the hostname resolves to it, so the browser reaches a name the certificate covers.

### Set up on my hosting

A customer with an active Panelica service can put a domain they hold in PNLCS on that account, from the domain's
page (see [Sell Domains](../guides/sell-domains.md#set-up-on-my-hosting)). The domain is added to the account with the
PHP version and web server of the account's first domain; a domain already on the account counts as done. The
domain's nameservers are then set to the server's **Nameservers**.

## Dedicated IPv4 add-on

The module can carry out one kind of [product addon](../guides/promotions-and-addons.md#carried-out-by-the-server-module)
by itself: one extra, dedicated IPv4 address on the customer's panel account. Nothing else is applied by the module.

**What you set up:**

1. Add the IPv4 addresses you want to sell to the Panelica panel. PNLCS never creates or deletes an address; it only
   assigns free ones.
2. Turn add-on fulfilment on: the PNLCS server's environment needs `ADDONS_FULFILLMENT_ENABLED=true`. Without it the
   addon is only billed.
3. On **Setup → Product Addons**, add an addon for your Panelica products and fill in **Technical fulfilment**:

    | Field | Value |
    |---|---|
    | **Expected module** | `panelica` (or empty) |
    | **Operation** | *Increment* |
    | **Parameter** | `dedicated_ipv4` |
    | **Value** | `1` |
    | **Unit** | empty (it is not read) |
    | **Apply automatically after payment** | ticked |

   Any other operation, parameter or value ends the attempt as *Unsupported* or *Failed* without calling the panel.
   With **Expected module** set to `panelica`, the addon is not run on a service of another module. One addon is one
   address; a customer who needs two buys it twice.

**What happens when it is paid.** When the addon's invoice is paid (or its order accepted) on an active service, an
attempt is queued and run by the queue worker, or else by the scheduled run every five minutes. The service must be linked to a panel account (a stored panel user
id). The module:

1. Reads the account's current addresses from the panel.
2. Takes the first address from the panel's list of available addresses (`GET /v1/ip-addresses/available`) that is
   IPv4, not the server's primary address, not assigned to any account, and not already held by another addon on
   that server in PNLCS. The chosen address is saved on the service before the panel is asked, so a retry uses the
   same address instead of taking a second one.
3. Adds it to the account (`PATCH /v1/accounts/{id}` with the account's addresses plus the new one), then reads the
   account again and succeeds only when the panel shows the address on it. The execution's message names the
   address: "Dedicated IPv4 address 203.0.113.10 added."

Only one IPv4 change runs per server at a time. If the panel has no free IPv4 address ("No dedicated IPv4 address is
available on the panel."), cannot be reached, or does not confirm the change, the attempt is retried, up to five
attempts in all with growing waits (about 5, 10, 20 and 40 minutes), and then shows as *Failed*. Add an address to the
panel and press **Retry** on the execution. An address chosen by an attempt that then failed stays held for that
addon until the addon is retried or cancelled.

**When the addon is cancelled.** Cancelling an addon queues its removal when its address was assigned, and also when
an attempt to apply it was made but did not complete (it failed, or was waiting to retry). The module removes only the
address it recorded for that addon from the account; the address stays on the panel, unassigned, and is not deleted.
An address that a failed attempt had already chosen is let go the same way.

When the apply never completed and no address was recorded for it (the panel had none free, for example), nothing
was assigned: the removal completes with "No address was assigned for this add-on, so there is nothing to remove."

It stops for **Manual review** instead when the apply completed but no address is recorded for the addon, when the
address is the account's primary address, when the panel shows it on another account, or when another addon in PNLCS
still holds it. An address already gone from the account counts as removed. Nothing is removed when the service is
already terminated or cancelled; terminating the service deletes the whole panel account.

Suspending the addon or the service leaves the address on the account.

## The customer's tools

A service linked to a panel account shows these on its page: mailboxes, files, databases (with a phpMyAdmin link),
FTP accounts, subdomains, cron jobs, DNS, backups, apps, and lists of the account's Laravel, Node.js and Python
apps. A container plan shows apps only.

Every one of them is limited to the account's own resources. The API key can see every account on the server, so
PNLCS checks each mailbox, database, record, file path, backup and container against the account's own domains or
user id before acting, and refuses with "That … does not belong to this service".

What they cannot do from PNLCS:

- **Restore a backup.** Customers can list, take and delete backups; restoring stays in the panel.
- **Create or deploy Laravel, Node.js or Python apps.** These are listed only; the panel does the rest.
- **Change the zone's own records.** SOA and NS records, and A records for `@` and `www`, are shown read-only.
  New records can be A, AAAA, CNAME, MX, TXT, SRV or CAA.

Limits are taken from the account's panel plan when PNLCS can read it, and left to the panel when it cannot.

When a domain gets its first mailbox, PNLCS asks the panel for the domain's mail certificate if it has none or the
last attempt failed. Mail settings and the DNS records a customer may need are described under the Panelica tab of
[Connect a Server](../guides/connect-a-server.md#credentials-by-type).

## Migrating existing accounts

To bill an account that already exists on the panel, open the client, use **Add Service**, choose the Panelica
server, leave **Create the account on the server now** unticked, and pick the account under **Link to an existing
account**. The list shows the panel's customer accounts (role USER) and reseller accounts (role RESELLER, marked
*reseller*), sorted by username; the panel's administrators are not listed. PNLCS stores the panel user
id and copies the username; from then on suspend, unsuspend, terminate, password and package changes and the
customer's tools act on that account.

A linked service has no stored domain id, so the mail certificate status and the mail DNS help are not shown for
it.

To bring many accounts in at once, use **Sync accounts** on the server's row in **Setup → Servers**. It lists the same
accounts next to the service that bills each one; tick the ones not linked yet, check the client, product, cycle,
amount and next due date, and press **Import selected** (up to 100 at a time). Each becomes a service linked as above;
nothing changes on the panel. The panel gives no plan or creation date, so the product is filled in only when there
is a single Panelica product, and the next due date only from an uploaded price list. Accounts are listed by
username: a price list row matches an account when its `domain` column holds that username, and the imported service
takes the username as its domain. Reseller accounts are marked **Reseller** on the page and are imported with no
domain. Importing needs the permissions to edit clients and to manage services.

An account you already bill can be linked to its service instead of being imported: tick its row and choose the
service in place of **Create a new service**. The service keeps its client, price, dates and domain. Offered are the
active or suspended Panelica services, not linked yet and not on another server, of the client whose email or billing
email is the account's; if one is missing, correct the client's email first.

## Error messages

| Message | Cause |
|---|---|
| `No Panelica server configured.` | No active Panelica server, or none below its **Max Accounts** (in the product's server group, when it has one) |
| `Service is missing client or domain.` | An order without a domain on a product that is not a container plan |
| `"<domain>" is not a valid domain name. It needs a name and an extension, like example.com.` | The domain has no dot or invalid characters |
| `The domain "<domain>" already exists on this server. Use a different domain, or remove it from the panel first.` | The domain is on the panel already |
| `Managed plan could not be prepared on the panel; the account was not created.` | The panel refused to create or update the `pnlcs-p<id>` plan |
| `A reseller product needs a Panelica plan: …` | A **Reseller Hosting** product with no plan; see [Reseller accounts](#reseller-accounts). Not retried |
| `Account creation failed: <panel message>` | The panel refused the account |
| `Domain creation failed (account rolled back): <panel message>` | The panel refused the domain; the account was deleted |
| `App installation failed (account rolled back): <reason>` | The app could not be installed; the account was deleted |
| `Panelica user ID not found in service notes.` | The service is not linked to a panel account. Not retried |
| `Suspend failed: the account does not exist on the Panelica server (user <id>).` | The panel reports the account missing, and a lookup confirms it. Not retried; the same wording is used for unsuspend and terminate |
| `New product does not have a Panelica plan configured.` | See [Package changes](#package-changes) |
| `Managed plan of the new product could not be prepared on the panel.` | A package change onto a managed product; the panel refused its plan |
| `This package cannot hold what your account has now. …` | A customer asked for a package the account does not fit; see [Package changes](#package-changes) |

Failed creates, suspends, unsuspends and terminates go to the module queue and are retried; see
[Scheduled Commands](../reference/scheduled-commands.md).

The module waits 10 seconds for the panel to accept a connection and 30 seconds for most answers. On a customer's
own page it waits 5 seconds for the connection and at most 8 seconds for each answer, with 20 seconds for all of the
page's calls to the panel together. Installing an app waits up to five minutes.
