---
sources:
  - app/Support/ClientPermissions.php
  - app/Http/Controllers/Client/AccountUserController.php
  - app/Http/Controllers/Client/AccountController.php
  - app/Services/ClientInviteService.php
  - app/Http/Controllers/Client/ServiceController.php
  - app/Services/ClientLoginEmail.php
  - app/Services/LoginRecorder.php
  - app/Services/SensitiveActionConfirmation.php
  - app/Http/Controllers/Client/EmailVerificationController.php
  - resources/views/client/account/users.blade.php
  - resources/views/client/account/security.blade.php
  - app/Services/Sms/WhatsappPhoneVerifier.php
  - app/Http/Controllers/WhatsappWebhookController.php
  - resources/views/admin/settings/general.blade.php
  - app/Http/Controllers/Client/InviteController.php
  - app/Console/Commands/SendClientInvitesCommand.php
  - app/Http/Controllers/Admin/ClientController.php
  - app/Http/Controllers/Admin/ClientContactController.php
  - app/Support/ContactForm.php
  - app/Http/Controllers/Admin/ClientMergeController.php
  - app/Services/ClientMergeService.php
  - resources/views/admin/clients/show.blade.php
  - resources/views/admin/clients/merge.blade.php
  - app/Services/PasswordResetSender.php
  - app/Listeners/SendNotificationListener.php
  - app/Http/Middleware/BlockTorExits.php
  - app/Services/TorExitList.php
  - app/Console/Commands/PruneLogsCommand.php
  - routes/client.php
---

# Client Logins & Permissions

A **client** is an account: the company or person you bill. A **login** is a
person who signs in to the client area. They are separate on purpose:

- one account can have **several logins**: an owner, an accountant, a
  developer;
- one login can open **several accounts**, and switches between them from the
  client area menu.

## The owner

The login that opened the account (by registering, or created with the
account) is its **owner**. The owner can do everything, always.

An account with no login at all (one brought in from another system) has no
owner yet; see
[First logins for accounts without one](#first-logins-for-accounts-without-one).

## Changing the email address

A customer changes the address they sign in with on **My Profile**, confirmed
with their current password; the account's address changes with it.

When you change an account's email address on its edit page (or with the
API's [updateclient](../api/clients.md#updateclient)), the login that signed in
with the old address moves to the new one, so the customer signs in with the
address you entered. Either way:

- the new address is asked to confirm itself, as at sign-up;
- the old address is told that the sign-in address changed;
- a login on another address (an invited accountant, a login imported from
  WHMCS with its own address) keeps it;
- an address another login already signs in with is refused, and nothing is
  changed.

## Other logins and what they may do

Each other login on an account has a set of **permissions**. A login without a
permission cannot open that part of the client area; the page answers with a
message telling them to ask the account owner.

| Permission | Opens |
|---|---|
| `profile` | The account's profile and billing details |
| `contacts` | Contacts |
| `products` | Services: the list and their pages |
| `manageproducts` | Changing services: upgrades, cancellations, hosting management |
| `productsso` | Signing in to a service's control panel |
| `domains` | Domains: the list and their pages |
| `managedomains` | Changing domains: nameservers, lock, auto-renew, EPP code |
| `invoices` | Invoices, payment methods and account credit, and choosing which stored card pays a service |
| `quotes` | Quotes |
| `tickets` | Support tickets |
| `affiliates` | The affiliate programme |
| `emails` | Email history |
| `orders` | Checking out new orders |

Logins created before permissions existed keep full access.

The permissions hold everywhere that part of the account is reached, not only
on its page: the client-area dashboard counts and lists only the accounts whose
services, domains, invoices and tickets this login may see, the account balance
appears with the invoices, and the gateway endpoints an invoice page calls to
take a payment ask for `invoices` as well — so a login invited for tickets
cannot pay with the account's stored card from somewhere else. The same goes
for a service page: a login with `manageproducts` but not `invoices` does not
see the choice of which stored card pays the service.

A login that is not the account holder saves its **own** name and address on
**My Profile**; the account keeps its name and the address its invoices go to.

## Inviting someone to an account

The owner manages the other logins on the client area's **Users** page (in
the account menu; only the owner sees it):

- **Invite a user**: an email address and the permissions to give. The
  invitation is an email with a link, valid for **7 days**. The person opens
  it, creates a login (or signs in with the one they have) and joins the
  account with those permissions.
- **Open invitations** lists the ones not yet accepted; **Cancel** withdraws
  one.
- **Logins on this account**: change a login's permissions and save, or
  **Remove** its access. The owner's own login cannot be changed or removed.

In the admin area, the **Users** tab on a client's page lists the logins on
the account: name, email, what each may do (**Owner**, **All permissions**,
the permissions by name, or **No permissions**) and the last sign-in. The
list is for reading only: what a login may do is the account owner's
decision, so staff cannot change it there. Integrations, and staff who need
to change it, use the API:
[createclientinvite](../api/clients.md#createclientinvite),
[getuserpermissions](../api/clients.md#getuserpermissions),
[updateuserpermissions](../api/clients.md#updateuserpermissions) and, to take
a login off an account, [deleteuserclient](../api/clients.md#deleteuserclient).

## First logins for accounts without one

Accounts brought in from another system often have no login: the customer has
never signed in to PNLCS. Two ways to give them one, both making the usual
invitation (valid for 7 days, replaced by a newer one for the same address):

- **One at a time, by hand.** On the client's page, under **Quick Actions**,
  enter an address and press **Invite link** (needs the `edit_clients`
  permission). The link is shown once and nothing is mailed: you send it to the
  customer yourself, for example before PNLCS sends any mail. An address that
  already has a login on the account is refused.
- **All at once, by email.** `php artisan pnlcs:send-client-invites
  --admin=<username>` mails the **Account Invitation** email template to every
  active account without a login, at its email or, when that is a placeholder
  (`.invalid`, `.test`, `.example`, `.localhost`), its billing email. It is a dry run that
  only lists what it would do until you add `--send`. Accounts whose invitation
  is still open are skipped unless `--resend`; `--client=<id>` (repeatable)
  limits the run. The template can be reworded, or switched off, under the
  email templates.

The first of these invitations accepted makes that login the account's
**owner**. Later invitations to the same account make ordinary logins, as
before.

## Contacts are not logins

**Contacts** are people you may email about the account, for example a
billing contact. They do not sign in.

The customer manages them on the **Contacts** page of the client area. Staff
manage them on the **Contacts** tab of the client's page in the admin area:
**Add Contact**, **Edit** and delete, with the same fields and rules as the
client area (first name, last name and email are required; company and phone
are optional) and the kinds of email the contact receives. Seeing the tab
needs **view clients**; changing a contact needs **edit clients**. Each
change is written to the client's activity log.

## Merging two accounts

When one customer has two accounts, staff can empty one into the other. It
is off by default: tick **Allow merging client accounts** under **Setup →
General Settings → Invoicing → Invoices**. The client's page then shows
**Merge into another client** to staff with the **delete clients**
permission.

1. Open the account that should go away and press **Merge into another
   client**.
2. Enter the client ID or email of the **account to keep** and press **Show
   what moves**. The page lists a count for each kind of record: services,
   addons, domains, SSL certificates, orders, invoices, quotes, transactions,
   credit entries, billable items, tickets, contacts, notes, files, sent
   emails, projects, logins, and the custom field values the kept account
   has none of.
3. Type the ID of the account being emptied and press **Merge**.

What to know before you do:

- It cannot be undone. Everything moves in one step, or nothing does.
- **Stored cards do not move.** A card stays with the account it was saved
  on, and services and invoices that were set to pay with one no longer
  point at it. The customer adds the card again on the kept account.
- The emptied account is **closed**, not deleted, and keeps its activity
  log. Its credit balance is added to the kept account.
- Its logins join the kept account with the permissions they had. The kept
  account's owner stays the owner; the emptied account's owner becomes a
  login with every permission.
- Two accounts in different currencies cannot be merged, and neither can a
  deleted account.
- Both accounts' activity logs record the merge. Addons and modules can
  react through the `AfterClientMerge` hook
  ([Hooks](../developer/hooks.md)).

## Signing a customer in for them

- From the admin area, staff who may edit clients can press **Login as
  Client** on the client's page to open the client area as the customer, and
  see what they see.
- Integrations can create a **one-time sign-in link** with
  [createssotoken](../api/clients.md#createssotoken): valid for 60 seconds and
  one use, to the client area page you choose.

## Protecting logins

Each login has a **Security** page in the client area:

- **Two-factor authentication**: turn it on with an authenticator app.
  PNLCS then shows backup codes once; each signs the login in one time if the
  app is lost.
- **Sign-in history**: the last 20 sign-ins and wrong passwords for this
  login. Sign-in records hold the IP address and browser, and are deleted
  after 365 days by the nightly log retention. Change the number of days
  under **Utilities → System Logs → Log retention** (**Sign-ins (IP and
  browser)**); `0` keeps them for ever.
- **Active sessions**, with a button to sign out each other session. The list
  needs the database session driver; with another driver it is not shown.
- **Phone Verification**, when you have switched on Twilio SMS codes or
  WhatsApp verification (see below): the client confirms their phone number
  with a code. With SMS, PNLCS sends the code and the client types it in. With
  WhatsApp, it works the other way round: the page shows a six-digit code and
  an **Open WhatsApp** button, the client sends the prepared message to your
  WhatsApp number from the phone on their profile, and the page notices by
  itself when it arrives. A code is valid for 15 minutes. A message from a
  different number does not verify the phone; the page says so. The SMS
  button is only shown when SMS verification is set up.
- **Your data** (the account owner only): download a copy of everything kept
  about the account, as JSON.

Changing the phone number on an account, by the client or by staff, clears
its verified mark, so the new number has to be verified again. Writing the
same number another way (with or without the leading zero) is not a change.

A sign-in from a browser the login has not used before can be emailed to the
login's address with the **New Device Sign-in** email template. The template
is installed switched off; open it under **Setup → Email Templates** and untick
**Disabled**. The
very first sign-in PNLCS records for a login sends nothing.

## Sign-in settings

These are under **Setup → General Settings**, on the **Notifications** tab
(SMS and WhatsApp Verification) and the **Security** tab (the others):

- **Email Verification**: *New customers must confirm their email address* is
  on by default. They can sign in and look around either way, but an
  unconfirmed address is stopped at the checkout and cannot open a ticket,
  from the ticket form or from the contact form while signed in. Existing
  accounts are not affected. The confirmation email carries a **Confirmation
  code**, valid for 15 minutes (five wrong tries end it), and a link valid
  for 24 hours. The link only confirms the address; the customer still signs
  in as usual.

    Until a sign-up has confirmed its address, that address gets the
    confirmation email and nothing else. The welcome email waits and is sent
    once the address is confirmed, by the code, the link, a password-reset
    link, or signing in with Google or GitHub. The forgot-password form sends
    at most one email a day to such an address, the confirmation email
    counted. Accounts created by staff in the admin area or through the API,
    and logins that existed before PNLCS 1.37.0, are not held back this way.
- **Tor network**: *Refuse sign-ups, password resets, contact messages and
  new tickets from the Tor network*. Off by default. On, the sign-up form,
  the forgot-password form, the contact form, the new-ticket form and the
  checkout of a visitor who is not signed in refuse a request from a Tor exit
  address, and the form comes back saying so. Signing in, browsing and paying
  stay open. The list of exit addresses comes from the Tor Project (IPv4
  only); it is downloaded when you save with the switch on and every hour
  after that, and the card shows how many addresses it holds and when it was
  downloaded. With no list nobody is refused. The same card has a separate
  setting that gives an order placed from Tor a fraud score
  ([Fraud Screening](fraud-screening.md#orders-from-the-tor-network)); the
  list is downloaded while either is on.
- **Social Login**: let customers sign in with Google or GitHub. Each needs
  an OAuth client ID and secret; the section shows the redirect address to
  register with the provider.
- **SMS Verification**: lets clients verify their phone number with a Twilio
  SMS code. Off by default.
- **WhatsApp Verification**: lets clients verify their phone number by
  sending a code to your WhatsApp number. Off by default. It needs a WhatsApp
  Business Platform number and a Meta app: fill in the **WhatsApp business
  number**, the **Meta app secret** and a **Webhook verify token** of your
  choice, then in the Meta app enter the **Webhook callback URL** shown on the
  card (`/webhooks/whatsapp` on your panel) with the same verify token, and
  subscribe to the `messages` field of the WhatsApp Business Account. PNLCS
  never sends a WhatsApp message, so no message template is needed. It stays
  hidden from clients until the switch is on and all three fields are filled
  in. While the switch is on and one of them is empty, the card says so:
  *Switched on, but clients are not offered it until the business number,
  the app secret and the verify token are all filled in.*
- **Customer account protection**: ask for a six-digit code sent by email
  before the client area shows a domain's transfer code, changes its lock or
  offers the domain to another account. Off by default. The code is valid for
  10 minutes; one confirmation lasts 15 minutes.
