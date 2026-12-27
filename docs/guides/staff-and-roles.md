---
sources:
  - app/Constants/Permissions.php
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Models/AdminRole.php
  - app/Services/WidgetManager.php
  - app/Widgets/
  - app/Http/Controllers/Admin/AuthController.php
  - app/Services/TwoFactorService.php
  - resources/views/admin/config/admin-roles.blade.php
  - resources/views/admin/config/admins.blade.php
  - routes/admin.php
  - app/Models/AdminTrustedDevice.php
  - app/Models/AdminActivity.php
  - resources/views/admin/settings/my-account.blade.php
---

# Staff & Roles

Give your team access without handing everyone every key. Each member of staff
has an account, and each account has a **role**: a set of permissions chosen
from 47.

## Create a role

**Setup → Admin Roles**

1. Name the role (for example "Support Agent" or "Billing Manager") and
   describe it.
2. Tick the **permissions** it grants. They are grouped as Clients, Orders,
   Invoices, Products, Services, Domains, Tickets, Configuration (one for each
   setup area: staff, roles, servers, gateways, registrars, email templates
   and so on), Reports & System, and Quotes & Projects.
3. Or tick **Full administrator**: the role then has every permission,
   including ones added in later versions. **manage updates** (applying a
   PNLCS update) is the one to think twice about: it replaces the
   application's own code.

Two permissions that remove things for good are worth giving sparingly:
**edit ticket messages** lets someone change or remove a single message on a
ticket ([Support Desk](support.md#editing-or-removing-a-message)), and
**delete clients** also allows merging two client accounts once that is
switched on
([Client Logins & Permissions](client-logins-and-permissions.md#merging-two-accounts)).
A role that is not a full administrator has **edit ticket messages** only if
you tick it.

A role that still has staff on it cannot be deleted. You cannot edit your own
role so that it loses **manage roles**, which would leave nobody able to fix
roles from the admin area.

### You can only hand out what you have

Someone who is not a full administrator can only create or edit a role, or
give a role to an account, when every permission in it is one they hold
themselves, and never **Full administrator**. They also cannot edit or
delete an account (its password included) whose role they could not have
granted, or delete such a role. Otherwise
PNLCS answers "That role carries rights you do not hold yourself."

### The dashboard follows the role

Each dashboard widget needs a permission, and a member of staff only sees the
widgets their role allows: the billing figures need **view reports**, the
clients, orders, services, domains and tickets widgets need the matching
**list** permission, system health and automation need **view system**, and
the registrar balance needs **manage registrars**. The overview counts and
the to-do list are shown to everyone.

## Add a member of staff

**Setup → Admin Accounts**

1. Enter their first and last name, email and username, and choose a password
   (at least 6 characters).
2. Assign a **role**.
3. Optionally tick the **Support departments** they handle and **Email new
   tickets in these departments**: they then get an email for each new
   ticket a client opens in one of those departments. **Email client replies
   in these departments** does the same for replies, and is off until you tick
   it. The company email is told about every new ticket and reply as before.
   See [Staff alerts](support.md#staff-alerts).
4. Save, and give them the username and password yourself: PNLCS does not email
   them. They sign in at `https://example.com/admin/login` and can change the
   password under **My Account**.

## When someone leaves

Delete their account on **Setup → Admin Accounts**. They can no longer sign
in, and every API credential the account owned is deleted with it. You cannot
delete your own account.

## What staff set for themselves

- **My Account**: their name, email, password, language, and the order of
  **Ticket replies** ([Support Desk](support.md#working-a-ticket)).
- **Dark Mode**, under their name in the top bar, switches the admin area to
  its dark theme. It is off until they turn it on, whatever their computer
  prefers, and is remembered in that browser. Nobody else's screen changes.

## Example roles

| Role | Typical permissions |
|---|---|
| **Support Agent** | List and view clients, all ticket permissions, list services |
| **Billing Manager** | Invoices, orders, clients, reports; no servers, roles or settings |
| **Administrator** | Full administrator |

## Good practice

- Give each person the **least access** their job needs.
- Ask everyone to turn on **two-factor authentication** under **My Account**.
  PNLCS then shows 8 backup codes once; each works one time in place of the
  app's code, so they belong in a password manager. After five wrong codes
  the account has to wait 15 minutes before trying again.
- On the code screen, **Trust this device** lets a browser skip the code at
  later sign-ins for 1 to 365 days (30 by default). It is only remembered
  after the code is accepted, and only for that one account; the password is
  still asked for. **My Account → Trusted devices** lists the remembered
  browsers with the address they were last used from, when, and when the
  trust expires, and **Remove** ends it for one. Changing the password (on
  **My Account** or on **Setup → Admin Accounts**), setting up the second
  factor again or turning it off removes all of them. Only trust a browser
  you alone use.
- Review roles now and then, and delete accounts as soon as people leave.

Staff actions are recorded in the **Activity Log** (**Utilities → Activity
Log**): who did what, and when. **Utilities → System Logs** has, in its
sidebar, the **Gateway Logs**, **Module Logs** (the calls the SSL module and
KSeF make) and **Email Logs**. All of these need the **view activity log**
permission.

Each member of staff also sees their own **Account activity** on **My
Account**: sign-ins (and whether the code was typed or a trusted device was
used), sign-outs, password, profile and two-factor changes, and trusted
devices added or removed, with the IP address. It is kept for 31 days and
shows only that account's own entries.

## API access

Staff use the API through [API credentials](../api/index.md#authentication),
which act with the permissions of the account that owns them.
