---
sources:
  - routes/admin.php
  - routes/client.php
  - app/Http/Controllers/Admin/TicketController.php
  - app/Http/Controllers/Client/TicketController.php
  - app/Http/Controllers/Client/ContactController.php
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Http/Controllers/Admin/PredefinedReplyController.php
  - app/Services/TicketService.php
  - app/Services/TicketSpamService.php
  - app/Console/Commands/TicketAutoCloseCommand.php
  - app/Listeners/SendNotificationListener.php
  - app/Models/Ticket.php
  - app/Models/Download.php
  - database/seeders/DatabaseSeeder.php
  - resources/views/admin/config/ticket-departments.blade.php
  - resources/views/admin/config/ticket-statuses.blade.php
  - resources/views/admin/config/predefined-replies.blade.php
  - resources/views/admin/config/ticket-spam.blade.php
  - resources/views/admin/config/announcements.blade.php
  - resources/views/admin/config/downloads.blade.php
  - resources/views/admin/config/download-edit.blade.php
  - resources/views/admin/config/knowledge-base.blade.php
  - resources/views/admin/config/network-issues.blade.php
  - resources/views/admin/tickets/show.blade.php
  - resources/views/client/tickets/show.blade.php
  - app/Http/Controllers/Client/KbController.php
  - app/Http/Controllers/Client/AnnouncementController.php
  - app/Http/Controllers/Client/DownloadController.php
  - app/Http/Controllers/Client/NetworkStatusController.php
  - resources/views/client/network-status/index.blade.php
  - app/Support/ContentTranslations.php
  - app/Services/TicketMessageEditor.php
  - app/Services/TicketMergeService.php
  - app/Services/ClosedTicketPruner.php
  - app/Http/Controllers/Admin/LogRetentionController.php
  - resources/views/admin/settings/log-retention.blade.php
  - resources/views/admin/tickets/message-edit.blade.php
  - app/Http/Controllers/Client/EmailVerificationController.php
  - app/Http/Middleware/BlockTorExits.php
  - app/Support/ListSorting.php
  - app/Support/SafeMarkdown.php
  - app/Models/Announcement.php
  - app/Models/TicketDepartment.php
  - app/Mail/TicketReplyMail.php
  - app/Services/FormSpamGuard.php
  - resources/views/admin/tickets/index.blade.php
  - resources/views/admin/config/admins.blade.php
---

# Support Desk

PNLCS has a ticket desk for customer questions, and four kinds of pages
customers can read for themselves: announcements, downloads, a knowledge base
and a network status page. This page covers all of them.

To let customers open and answer tickets by email, see
[Support Mail Piping](support-mail-piping.md).

## Before the first ticket

1. **Setup → Ticket Departments**: check the departments and their addresses
   ([below](#departments)).
2. **Setup → General Settings → Company → Company Email**: the address that gets an
   email for every new ticket and every customer reply
   ([Staff alerts](#staff-alerts)).
3. **Setup → Ticket Statuses**: decide whether answered tickets should close
   by themselves ([Statuses](#statuses-and-auto-close)).
4. **Setup → Ticket Spam Filter**, and reCAPTCHA under **Setup → General
   Settings → Security → Google reCAPTCHA protection**, if the contact form is public.
5. Make sure [email sending](configure-email.md) works: customers get their
   ticket replies by email.

## Departments

**Setup → Ticket Departments**

A ticket always belongs to one department. **Add Department** asks for:

| Field | What it does |
|---|---|
| **Department Name** | Shown to customers on the ticket form and the contact form. |
| **Email Address** | The address customers write to. [Mail import](support-mail-piping.md) skips mail sent *from* it, and ticket emails can be [sent from it](support-mail-piping.md#send-from-the-departments-address) once you switch that on. No alert goes to it; to email staff about new tickets in a department, see [Staff alerts](#staff-alerts). |
| **Description** | For your own reference. |
| **Hidden from client ticket form** | Customers cannot pick the department, on the ticket form or the contact form. Staff can still move tickets into it. |

**Edit** opens the same fields plus **Send this department's ticket email from
this address** and the mailbox settings for
[mail import](support-mail-piping.md#set-it-up). **Delete** removes a
department. One that still holds tickets, closed ones included, cannot be
deleted: move them to another department first.

When more than one language is active, both forms also take the department's
name in each other language ([Translations](#translations)).

!!! warning "Check the departments a fresh install made"
    The installer creates four departments: **General**, **Technical
    Support**, **Billing** and **Sales**, without an address. Older installs
    got placeholder addresses on `pnlcs.com` (`support@`, `tech@`,
    `billing@`, `sales@`); change those to your own, or clear them. Delete
    the departments you do not need.

The **Tickets** column shows how many tickets each department holds.

## Statuses and auto-close

**Setup → Ticket Statuses**

A fresh install has six statuses: **Open**, **Answered**, **Customer-Reply**,
**On Hold**, **In Progress** and **Closed**. PNLCS sets three of them by
itself:

| Event | Status the ticket gets |
|---|---|
| A ticket is opened by the customer, the contact form or email | **Open** |
| A ticket is opened by staff (**Support → Open Ticket**) | **Answered**, because the next move is the customer's |
| Staff reply | **Answered** |
| The customer replies (also by email) | **Customer-Reply**, even on a closed ticket |
| Staff, the customer or auto-close close it | **Closed** |

The others (**On Hold**, **In Progress** and any you add) are only set by hand,
from the ticket page. Keep the names **Open**, **Answered**,
**Customer-Reply** and **Closed**: the code and the admin sidebar's ticket
filters (**Open**, **Awaiting Reply**, **Closed**) look for exactly these.

**Add Status** / **Edit**:

| Field | What it does |
|---|---|
| **Status Name** | The name staff pick from on the ticket page. |
| **Color (hex)** | The colour shown next to it on this page. |
| **Sort Order** | The order in the status list on the ticket page. |
| **Show to clients** | Tickets in this status count as open in the "open tickets" figure on the customer's home page. |
| **Close automatically when inactive** | Tickets in this status are closed by auto-close (below). |

### Close inactive tickets

At the top of the page, **Close inactive tickets after (hours)** (0 to 8760)
turns auto-close on. `0`, the default, turns it off.

Once an hour PNLCS closes every ticket that is in a status marked **Close
automatically when inactive** and has had no reply for that many hours. It is
closed exactly as if staff had closed it. No status is marked on a fresh
install: tick **Answered** if tickets you replied to and the customer never
came back to should close by themselves.

### Edited and removed messages

**Show customers when staff edited or removed a message**, on the same page,
is on by default. On, a message staff edited says "Edited" in the client
area, and a reply staff removed leaves the line "This message was removed."
Off, customers see neither: an edited message looks like any other and a
removed reply is not shown. Staff always see both marks. See
[Editing or removing a message](#editing-or-removing-a-message).

## Ticket escalation

Tickets nobody has answered for a while can be reassigned, moved, raised in
priority or given an automatic reply. This is set up under **Setup → Ticket
Escalation Rules**; see
[Escalation rules](support-mail-piping.md#escalation-rules).

## Predefined replies

**Setup → Predefined Replies**

Saved answers staff can drop into a reply.

1. Under **Categories**, type a name in **New category** and press **Add**.
2. Under **Add a reply**, pick the category, give the reply a **Reply name**,
   write the **Reply text** and **Save**.

Each saved reply opens below for editing or **Delete**. Deleting a category
deletes its replies too.

On a ticket, **Insert a predefined reply…** above the reply box lists every
category that has replies. The chosen text is placed in the reply box, where
you can still change it before **Send reply**.

## Spam filter

**Setup → Ticket Spam Filter**

Checked when a new ticket comes in through the client area ticket form, the
**Contact Us** form or [mail import](support-mail-piping.md). Tickets opened
by staff or through the API, and replies to an existing ticket, are not
checked.

| Setting | How it matches |
|---|---|
| **Banned Email Patterns** | One per line. A ticket is refused when the sender's address *contains* the text, ignoring case: `@tempmail.com` blocks the whole domain, `noreply@` every such sender. |
| **Banned Keywords** | One per line. Refused when the subject or message contains the text, ignoring case. |
| **Max Tickets Per Hour (per email)** | Refused when that address has already opened this many tickets in the past hour. The default is `5`; `0` turns the limit off. |

**Save Spam Filter Settings** replaces both lists with what is in the boxes.
**Stored Spam Filters** below lists every pattern, with **Add Filter** for a
single one and **Delete** for each.

A refused ticket is not saved anywhere. On the client area form the customer
is told the message was flagged as spam.

## Working a ticket

**Support → Support Tickets** lists tickets, last reply first. Click the
**Department**, **Subject**, **Priority**, **Status** or **Last Reply**
heading to sort by that column, and again to turn the order round; the choice
is kept for the list until you sign out. The sidebar
filters by **Open**, **Awaiting Reply** (Customer-Reply) and **Closed**, and
by department and priority. **Only tickets without an account** and deleting
tickets are covered in
[Support Mail Piping](support-mail-piping.md#tickets-without-an-account-and-deleting-tickets).

- **Assigned to me** shows only the tickets assigned to you.
- **Auto-refresh**, at the top, reloads the list every minute, every 5 or
  every 15 minutes. It is off until you choose, and remembered in that browser.
- **Close selected (no email)** closes the tickets you ticked. Nobody is
  emailed. It needs **manage tickets**.

**Support → Open Ticket** opens a ticket for a customer: their client ID or
email address (staff with **list clients** also get suggestions by name), the
department, subject, message, priority and, optionally,
one of their services. The customer gets it by email.

On a ticket page:

- **Add reply** sends your answer to the customer by email and sets the
  ticket to **Answered**. In the client area the customer sees your first
  name beside the reply, never your sign-in username.
- **Add internal note**: only staff see notes; they are never emailed. A note
  can be deleted only by the person who wrote it.
- The options bar changes **Status**, **Priority** (Low, Medium, High),
  **Department** and **Assigned to**. Choosing **Closed** closes the ticket.
- With more than one reply, **Show newest first** above the replies turns
  their order round for that view. To always start with the newest, set
  **Ticket replies** to **Newest first** under **My Account**; each member of
  staff chooses for themselves, and **Oldest first** is the default. The
  opening message stays at the top either way.
- **Customer rating** shows the score once the customer has rated a closed
  ticket.

Staff permissions: **list tickets** for the list, **view tickets** to open
one, **reply tickets** to reply, write notes and open tickets, **manage
tickets** for the options bar, splitting, merging and deleting, and **edit
ticket messages** to edit or remove a single message. The setup pages above
need **manage ticket config**. See [Staff & Roles](staff-and-roles.md).

**Attachments.** The ticket page lists the files on the ticket and on each
reply, with a download link for each; a message imported from email can have
several. Staff with **view tickets** can download them. **Add reply** and
**Open Ticket** take one optional file, with the same limits as the client
area ([below](#what-the-customer-sees)). The customer downloads it from the
ticket in the client area. The file of a reply can also go
[with the email](configure-email.md#ticket-emails), once you switch that on.

### Editing or removing a message

Staff with the **edit ticket messages** permission see **Edit or remove**
under the opening message and under each reply. Only a full administrator has
the permission until you add it to a role.

- **Save** replaces the text. The text it replaced is kept: the message then
  reads *Edited*, with the time and the member of staff, and **Earlier
  versions** shows staff what it said before. Customers never see the earlier
  versions.
- **Remove this reply** takes the reply's text, its earlier versions and its
  files off the ticket page, and leaves a line where it was: *Message
  removed*, with the time and the member of staff. It cannot be undone. Use
  it, not an edit, for something that must not stay, such as a password a
  customer pasted, and have the password changed as well: the emails already
  sent and your database backups can still hold it. The opening message can
  be edited but not removed.

Both are written to the **Activity Log**. Neither sends an email or changes
the ticket's status. Whether the customer sees the marks is a setting; see
[Edited and removed messages](#edited-and-removed-messages).

### Splitting and merging

With **manage tickets**, the ticket page has a card under the replies:

- **Split into a new ticket**: tick the box beside each reply to move, give
  the new ticket a **Subject**, department and priority, and press **Split
  selected**. The replies move with their dates and files; the earliest
  becomes the new ticket's first message. The new ticket belongs to the same
  customer and is **Answered** when the last moved message is from staff,
  **Customer-Reply** otherwise. Tick **Tell the customer** to email them the
  new ticket; without it nothing is sent.
- **Merge into another ticket**: enter the **Ticket number** of another
  ticket of the same customer and press **Merge**. This ticket's opening
  message, replies and notes move to the other ticket, which keeps its
  status, department and assignee, and the thread reads in the order it was
  written. This ticket is closed. A ticket of another customer is refused;
  for tickets without an account, both must come from the same email
  address.

Each ticket gets an internal note saying what was split or merged, and the
**Activity Log** records it.

### Removing old closed tickets

Closed tickets are kept for ever unless you set a retention. **Utilities →
System Logs → Log retention** has a **Closed tickets** card (needs **manage
settings**):

| Field | What it does |
|---|---|
| **What to remove** | **Nothing, keep them** (the default), **Only the attachments** (the files go, the conversation stays) or **The whole ticket** (with its replies, notes and files). |
| **Days after closing** | `365` by default, at most 3650; `0` keeps everything. Counted from the last change to the ticket: closing it is a change, and so is a reply. |

After saving, the card says what a run would remove now, for example how many
tickets and attached files, before anything is removed. The rule is applied
every night with the log retention; **Prune now** applies it at once.
`php artisan pnlcs:prune-logs --dry-run` prints the same figures without
removing anything. What is removed cannot be brought back.

### Staff alerts

PNLCS emails the **Company Email** address (**Setup → General Settings →
Company**) for:

- every new ticket that did not come from staff (client area, contact form,
  email, or the API without a staff user), and
- every customer reply.

A member of staff can also get these emails for the departments they handle.
On **Setup → Admin Accounts**, tick their **Support departments** and then
**Email new tickets in these departments**, **Email client replies in these
departments** or both. Client replies are off until you tick them, and nobody
is in a department until you put them there. The Company Email address is never
mailed twice for the same ticket. Being assigned a ticket sends nothing by
itself. For alerts in
Slack, Telegram or another system, add rules for `ticket.opened` and
`ticket.replied` under [Notification channels](notifications.md).

## What the customer sees

In the client area, under **Support**:

- **Open Ticket**: department (hidden ones are left out), subject, priority
  (low, medium or high; medium by default), the service it is about, the
  message and one attachment. While **Email Verification** is on, a login
  that has not confirmed its email address is sent to the confirmation page
  instead of the form; the same goes for **Contact Us** when signed in.
- **My Tickets**: their tickets, and on each one the replies, **Post a Reply**
  with one attachment, and **Close ticket**. A closed ticket has no reply
  form; it offers a new ticket instead. With more than one reply, **Show
  newest first** turns their order round, and the browser remembers the choice.
- Once a ticket is closed, a one-time rating from 1 to 5 with an optional
  comment.

Attachments: one file per message, up to 10 MB, of type `jpg`, `png`, `gif`,
`pdf`, `doc`, `docx`, `txt` or `zip`. In the client area only the customer
who owns the ticket can download them; staff download them from the admin
ticket page. Attachments that arrive by email follow the
[mail import limits](support-mail-piping.md#how-it-works).

**Contact Us** at `/client/contact` is open to anyone, signed in or not. It
opens a ticket with medium priority in the department the visitor chose. The
email confirming a ticket without an account gives the ticket number and the
department, but does not repeat the visitor's subject or message.

If **reCAPTCHA** is on for tickets (**Setup → General Settings → Security →
Google reCAPTCHA protection**), the ticket form asks for it too.

With **Setup → General Settings → Security → Tor network** switched on (off
by default), the ticket form and the contact form refuse a request that
comes from the Tor network, and the form says so. Replies to an existing
ticket are not affected. See
[Client Logins & Permissions](client-logins-and-permissions.md#sign-in-settings).

### Contact form spam screening

The contact form always carries a hidden field that people never see and
scripts fill in; a message that arrives with it filled is dropped. A second
check is off by default: under **Setup → General Settings → Security → Contact
form spam screening**, set **Minimum seconds between opening the contact form
and sending it** (up to 60), and a message sent back faster is dropped too.

The sender of a dropped message is told it was received, and nothing is stored,
so keep the number low: a few seconds. If your theme has its own contact page,
it must include `client.partials.form-spam-guard` in the form first. Without
it, every message from that page is dropped while the check is on.

## Announcements

**Support → Announcements**

**New Announcement**: **Title**, **Category** (free text; categories already
used are suggested), **Content** and **Publish immediately**. Untick it to
keep a draft. **Edit** has a **Published** switch.

Customers read them at `/client/announcements`, signed in or not: newest
first, 15 a page, with a filter for each category in use. The latest 20 are
also an RSS feed at `/client/announcements.rss`.

**Content** is written in Markdown: bold, italic, lists and links, with a
toolbar above the box. Line breaks are kept, so an announcement written as
plain text reads as before. HTML is not run: a tag is shown as typed, and
links that are not ordinary web or mail addresses (`javascript:`, `data:`,
`vbscript:`, `file:`) are dropped. The list excerpt and the RSS feed carry
the text without the markup.

## Downloads

**Support → Downloads**

Files for customers: software, documentation, contracts.

1. **Add Category**: every download sits in one.
2. **Add Download**:

    | Field | What it does |
    |---|---|
    | **Name** | The title customers see. |
    | **Category** | Which category it is listed under. |
    | **Description** | Optional text below the name. |
    | **Upload a file** | The file is kept private on the server and only handed out through PNLCS, to customers allowed to have it. |
    | **Or a link to the file** | An address the customer is sent to instead. Anyone who has the link can open it. |
    | **Only for owners of** | Pick one or more products. Only customers with an **active** service of one of them see and can download it. Left empty, every signed-in customer can. |
    | **Published** | Untick to hide it while you prepare it. |

    A new download needs a file or a link.

Each category lists its downloads with the file name, a download count and
**Edit** / **Delete**. **Delete Category** deletes the category with all its
downloads and their uploaded files.

Customers must sign in. The list is at `/client/downloads`; the default
client area menu has no link to it, so put the address in your menu, an
announcement or your welcome email. A download a customer is not allowed to
have returns "not found". Each download is counted and recorded in the
**Activity Log**.

## Knowledge base

**Support → Knowledge Base**

1. **+ Category**: a **Category Name** and an optional **Description**.
   Categories can be renamed under **Categories** → **Edit**; there is no way
   to delete one from this page.
2. **+ New Article**: **Title**, **Category**, **Content** and **Publish
   immediately**. Every article needs a category, so create one first.

The article list shows each article's views and whether it is **Published**
or a **Draft**.

The knowledge base is public, at `/client/knowledgebase`: no sign-in is
needed. Visitors see published articles grouped by category, with a search
over titles and text. Drafts return "not found" even with a direct link.
Article text is plain text: line breaks are kept, HTML is shown as typed.
Markdown is not used here.

To hide the whole knowledge base, untick **Show the knowledge base to
customers** under **Setup → General Settings → Company → Legal identity**.
Its menu links disappear and its addresses return "not found".

## Translations

When more than one language is active, the announcement, article, category
and ticket department forms have a **Translations** section, one fold per
active language other than the default. Fill in the title (or the category
or department name) and the text for that language. Readers using that
language see the translation; leave the title empty and they see the default
text. A translated department name is shown on the ticket form, the contact
form, the customer's ticket pages and the email that confirms a new ticket.
See [Languages](languages.md).

## Network status

**Support → Network Issues**

Tell customers about outages and planned maintenance. **Report Issue** asks
for:

| Field | Options |
|---|---|
| **Title** | Short name of the problem. |
| **Type** | General, Network, Server, Datacenter |
| **Status** | Open, Scheduled, Investigating, Resolved |
| **Description** | What is happening and what customers should expect. |

**Edit** also has **End Date (if resolved)**. When the problem is over, set
**Status** to **Resolved** and fill in the end date.

Customers see it at `/client/network-status` (**Support → Network Status** in
the client area), signed in or not. Issues that are not resolved are listed
first; the last 10 resolved ones are shown with their end date. With nothing
open, the page says all systems are operational.

**Affected** is optional free text (your server names are suggested);
customers see it as "Affecting: …". Every issue created from this form shows
priority **Medium**: the form has no priority or start date field.

The pages in this section need the **manage announcements** permission
(announcements) or **manage kb** (downloads, knowledge base and network
issues).
