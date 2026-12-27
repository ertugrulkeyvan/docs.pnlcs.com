---
sources:
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Services/Module/ModuleRegistry.php
  - app/Services/Module/ModuleSwitchboard.php
  - resources/views/admin/config/modules.blade.php
  - resources/views/admin/config/servers.blade.php
  - resources/views/admin/config/server-groups.blade.php
  - resources/views/admin/config/server-sync.blade.php
  - app/Http/Controllers/Admin/ServerSyncController.php
  - app/Services/ServerAccountSync.php
  - app/Support/ServerAddress.php
  - app/Services/Module/ModuleConfigService.php
  - resources/views/admin/config/module-platform.blade.php
  - resources/views/admin/config/partials/module-fields.blade.php
  - modules/Servers/
---

# Connect a Server

Connecting a server lets PNLCS create, suspend and terminate hosting accounts
by itself when orders are paid and cancelled. Servers live under **Setup →
Servers**.

## Add a server

1. **Setup → Servers → Add Server**
2. Choose the **Server Type**, which is the module that talks to it:
   Panelica, cPanel/WHM, Plesk, DirectAdmin, aaPanel, HestiaCP, Proxmox VE,
   Vultr, or Custom for accounts you create by hand. Only modules that are
   installed and switched on are offered; switch them on or off under
   **Setup → Server modules** (a module that a server or product still uses
   cannot be switched off). A type that one of your servers already has
   stays in the list, so editing that server does not change its type. The
   form adjusts its fields and default port to the type.
3. Fill in the **Server Name**, **Hostname** and credentials (below). Type the
   host name only: a pasted `https://`, port or path is stripped when you save.
   An IPv6 address works here and in the **IP Address** field; PNLCS puts it
   in square brackets when it builds the panel's URL. A module that declares
   its own settings and credentials on the
   [module platform](../developer/modules-platform.md) adds them to the form,
   in a block under the module's name. Of the modules that ship with PNLCS,
   Panelica, cPanel, Plesk, DirectAdmin, HestiaCP and aaPanel (their
   [certificate check](#check-the-panels-certificate)) and Proxmox VE (node,
   pool and the other server settings) show their settings this way. **Setup →
   Module platform** lists which installed modules use the platform.
4. Optional: the server's **IP Address**. When you give one, PNLCS checks on
   save that the hostname resolves to it and warns you if it does not resolve
   or points somewhere else; calls then go to the IP address. A private IP
   address beside a hostname that resolves to a public one is taken as a
   server behind NAT, not a mistake: PNLCS calls the server at the IP
   address, and customers' links (webmail, phpMyAdmin, file manager) use the
   hostname, so the hostname has to reach the panel from outside.
5. **Max Accounts** (default 500, `0` = unlimited) caps how many active and
   suspended services PNLCS puts on a server when it picks one, with or
   without a [server group](#server-groups).
6. Optional: the server's **Nameservers**. Customers who
   [set a domain up on their hosting](sell-domains.md#set-up-on-my-hosting)
   are pointed at them.
7. Leave **Server Active** ticked for a server you sell on. An active server
   is refused unless its credentials are filled in; untick it to save a server
   you will finish later.
8. Save, then press **Test** next to the server in the list. With the
   **Port** left empty, the test tries the usual port of the server type; a Panelica
   server needs its port filled in.

A server that still has accounts on it (any service that is not terminated,
cancelled or fraud) cannot be deleted. Deleting a server also deletes the
credentials a platform module stored for it.

## Credentials by type

=== "Panelica"
    - **Port:** 8443 (the panel port). No username.
    - **API Key:** the `pk_live_...` key, and **API Secret:** the `sk_live_...`
      secret. Create them in the Panelica panel under **Settings → API Keys**;
      the secret is shown only once there.
    - **Check the panel's TLS certificate (only if it has a trusted one):**
      off by default, because a panel reached
      by IP address or carrying its own self-signed certificate would stop
      answering the moment it were on. Turn it on once the panel answers on a
      host name with a certificate a browser trusts: every call PNLCS makes to
      it then checks that certificate, as the Proxmox module's own setting
      does.
    - **Mail:** customers' mail apps are told the host name the panel gives
      the domain's mail certificate, or else `mail.<their domain>`. When a
      domain gets its first mailbox, PNLCS asks the panel for that domain's
      mail certificate if it has none. The key needs the SSL permission for
      that. A domain whose DNS is elsewhere needs its mail host name,
      `webmail.`, `autoconfig.` and `autodiscover.` pointed at the server
      before the certificate can be issued. When issuing failed, the
      customer's email page lists these records (CNAMEs to the server's
      hostname, or A records to its public address) with a button to request
      the certificate again; a mail host name outside the customer's domain is
      left to you.

=== "cPanel / WHM"
    - **Port:** 2087. **Username:** the WHM account, usually `root`.
    - **API Token:** create one under **WHM → Development → Manage API
      Tokens** and paste it into the **API Token** field. PNLCS signs in with
      it as `whm <username>:<token>`. The **Password** is not needed. An
      active server is refused without the token.

=== "Plesk"
    - **Port:** 8443. **Username:** the Plesk administrator, usually `admin`.
    - **API Key:** paste a Plesk API key (secret key) into the **API Key**
      field. An active server is refused without it; the **Admin Password**
      alone is not accepted.
    - With an **IP Address** recorded, PNLCS calls Plesk over that address's
      IP version (IPv4 or IPv6), even when the hostname also has a record of
      the other version, so an API key that Plesk ties to the calling address
      is not refused.
    - The product's package list offers the server's service plans and, after
      them, its reseller plans (a plan named Gold shows as **Reseller: Gold**). A
      product sold with one creates a Plesk reseller account. See
      [Plesk: Existing Accounts & Resellers](plesk-existing-accounts.md).

=== "DirectAdmin"
    - **Port:** 2222. **Username:** the admin account.
    - **Password / Login Key:** its password or a login key. A **Login Key**
      is used instead of the password when both are set.

=== "aaPanel"
    - **Port:** the panel's HTTPS port (the form suggests 8888; recent
      installs pick a random one). No username, password or nameservers.
    - **API Key:** the API secret key from **aaPanel → Settings → API**. Add
      the PNLCS server's IP address to the aaPanel API whitelist.
    - Needs aaPanel Pro with the Account (Sub aaPanel) service running. See
      [aaPanel hosting accounts](../modules/aapanel.md).

=== "HestiaCP"
    - **Port:** 8083. **Username:** the admin account (default `admin`).
    - **Access Key:** run `v-add-access-key 'admin' '*'` on the server and
      paste the two values it prints, the Access Key ID and the Secret Access
      Key, joined by a colon: `ID:Secret`.
    - **Admin Password:** only for servers that still use the older
      user-and-password login. It is not sent when an access key is set.

=== "Proxmox VE"
    - **Port:** 8006. No nameservers are needed.
    - **API token ID** (e.g. `pnlcs@pve!billing`) and **API token secret**,
      from *Datacenter → Permissions → API Tokens*. A pasted
      `PVEAPIToken=user@realm!name=secret` line works too. An active server is
      refused without the secret.
    - With privilege separation on, the token has only the permissions given
      to the token itself. **Test** reads them and prints the `pveum` commands
      that fix what is missing.
    - Node, resource pool, VM id range, IPv4 addresses, backup storage and
      cloud-init snippet are set on the same form. The **Images** button next
      to the server installs official cloud images and container templates on
      it, which the product form then offers. The **Capacity** button shows
      what each node has and what the guests on it have been given (see
      [Running VPS](proxmox/running-vps.md#capacity)). See
      [Sell VPS on Proxmox VE](sell-vps-on-proxmox.md).

=== "Vultr"
    - Your Vultr API key in **API Key**. The hostname is required by the
      form; enter `api.vultr.com` (port 443). The module always talks to
      Vultr's API, and **Test** only asks the API with your key, whatever
      host and port the record has.
      See [Vultr cloud servers](../modules/vultr.md).

### Check the panel's certificate

cPanel, Plesk, DirectAdmin, HestiaCP and aaPanel servers have the same box as
Panelica: **Check the panel's TLS certificate (only if it has a trusted
one)**. It is off by default, because these panels usually come with a
self-signed certificate. Once yours answers on its host name with a
certificate a browser trusts, tick it, so that nobody between the two machines
can read the API token and the passwords PNLCS sends.

The certificate must be valid for the address PNLCS calls. When the hostname
does not resolve to the recorded **IP Address** (a server behind NAT, for
example), that is the IP address, and a certificate for the host name is
refused; aaPanel is always called by its hostname. Press **Test** after ticking
the box: a certificate that is refused gives the same "refused the
credentials" message as a wrong key. For every panel but aaPanel, the
application log (`storage/logs/laravel-<date>.log`) has the real reason.

!!! tip "Always test the connection"
    Press **Test** before you assign products. Most provisioning
    problems are wrong credentials, or a firewall closing the panel's API port.

## Server groups

With several servers of one type, group them under **Setup → Server Groups →
Add Server Group**: a **Group Name**, the **Servers** in it, and a **Fill
Type**:

- **Sequential (fill one at a time)**: the oldest server that still has room
  under its Max Accounts.
- **Round Robin (distribute evenly)**: the server with the fewest active and
  suspended services.

Only active servers of the product's module count. When none of them has room,
provisioning fails and lands in the module queue instead of using a server
outside the group. A group that products still use cannot be deleted.

## Bring in accounts already on the server

Panelica and Plesk servers have a **Sync accounts** button in the server list.
It lists every account on the server next to the service that bills it, if
any. Accounts without one can be imported, up to 100 at a time: pick the
client, product, cycle, amount and next due date, and each becomes a service
linked to its account. Nothing changes on the server. Importing needs the
*edit clients* and *manage services* permissions.

When a row offers a service you already bill, choose it instead of **Create a
new service**: the account is linked to that service, which keeps its client,
price and dates, and is not billed twice. See
[Linking to a service you already bill](plesk-existing-accounts.md#linking-to-a-service-you-already-bill).

To link one account, add a service on the client's page and choose the account
under **Link to an existing account**. For Plesk, see
[Plesk: Existing Accounts & Resellers](plesk-existing-accounts.md).

## Link a product to the server

A server does nothing until a product uses it. On the product
(**Setup → Products/Services**), set its **Server Module**, optionally a
**Server group**, and choose when accounts are created (**Auto Setup**). A
product never names a single server: with *Any server of that type*, PNLCS
uses the oldest active server with that module that is still under its Max
Accounts. When all of them are full, provisioning fails and lands in the
module queue, as with a full group.
Each service then stays on the server it was created on. See
[Your First Sale](../getting-started/your-first-sale.md).

## Check it works

Place a test order, pay it, and confirm the account exists on the server and
the service is **Active** in PNLCS. If not, see
[Provisioning did not happen](../troubleshooting/common-issues.md#provisioning-did-not-happen).

## Ending a service

The status buttons in the **Service management** card at the top of a
service's page (**Active**, **Suspended**, **Terminated**, **Pending**,
**Cancelled**) change the record in PNLCS only.
The account on the server is suspended, unsuspended or terminated with
**Module Actions** below them.

Closing the record while its account is still on the server (marking it
**Terminated** or **Cancelled**, or deleting it) asks first what happens to
the account:

- **Terminate on the server** (the default) removes the account, its domain
  and its apps from the server, then closes the record. If the server refuses,
  nothing is changed and you are told why.
- **Keep the account on the server** closes the record only, for an account you
  are moving or will remove yourself. This is written to the activity log.

Left on the server, an account keeps running with nothing billing it, and its
domain cannot be ordered again. For Panelica servers PNLCS asks the panel
whether the account is still there; for other modules an active or suspended
service is taken to have its account. An active or suspended service that is
not linked to an account on the panel (imported, or added without **Link to an
existing account**) is asked about too: PNLCS cannot terminate it there, so
remove the account on the panel yourself, or keep it.

A domain that is already set up on the servers an order would go to is refused
while the customer orders, with a message asking them to contact you.

## One click into the panel

Panelica servers are listed on the admin dashboard under **Live Servers**, each
with a button that signs you into that panel. See
[Live Servers](live-servers.md).
