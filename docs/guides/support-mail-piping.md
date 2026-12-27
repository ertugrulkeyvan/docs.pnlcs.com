---
sources:
  - app/Services/TicketMailImportService.php
  - app/Services/TicketReplyTrimmer.php
  - app/Support/TicketMailReferences.php
  - app/Listeners/SetTicketMailMessageId.php
  - app/Models/TicketDepartment.php
  - app/Services/Mail/ImapMailboxClient.php
  - app/Console/Commands/MailImportCommand.php
  - resources/views/admin/config/ticket-departments.blade.php
  - app/Services/TicketEscalationService.php
  - resources/views/admin/config/ticket-escalation.blade.php
  - routes/console.php
---

# Support Mail Piping

Let customers open and reply to tickets **by email** — they email your support
address and it becomes a ticket automatically, and their email replies land on
the right ticket.

## How it works

PNLCS checks each department's mailbox on a schedule (every 5 minutes), up to
25 new messages per mailbox per run. For each message:

- A message whose subject names an existing ticket is added to that ticket as
  a reply. The match is lenient: `[Ticket #123456]`, `Ticket #123456`,
  `Ticket ID: 123456` and `Ticket 123456` all work. Another word for "Ticket",
  as in a translated template, works only in the full form, with brackets and
  `#`: `[Zgłoszenie #123456]`.
- A message whose subject has no ticket number is added to the ticket whose
  email it answers, if that ticket is not **Closed**. If it is, the message
  opens a new ticket.
- In both cases the reply is accepted only from the ticket's client, the
  address the ticket was opened from, or a contact on the same account. From
  anyone else, or for a ticket number that does not exist, the message is
  treated as a new ticket.
- Anything else opens a **new ticket**, with medium priority.

Outgoing ticket emails already carry the `[Ticket #TID]` marker, so customer
replies thread correctly. The second rule reads the ticket number from the
Message-ID of the answered email. A mail service that puts its own Message-ID on
outgoing mail leaves only the subject to go by, so keep the marker when you
change a ticket email template: write it as `[Ticket #{ticket_id}]`. A subject
the import would not recognise is saved, with a warning.

**Attachments**: up to 5 per message, each at most 5 MB, of these types only:
`jpg`, `jpeg`, `png`, `gif`, `pdf`, `txt`, `log`, `zip`. Others are dropped;
the message itself is still imported.

## Set it up

**Setup → Ticket Departments → (edit a department) → Mail Import**

Fill in the mailbox this department should read:

| Field | Example |
|-------|---------|
| Protocol | IMAP (recommended) or POP3 |
| Mail Server Host | your mail provider's IMAP or POP3 server |
| Port | `993` (IMAP over SSL) / `995` (POP3 over SSL); left empty, these are used |
| Encryption | SSL, STARTTLS, or No |
| Username | the support mailbox, for example `support@example.com` |
| Password | the mailbox password; left empty on a later save, the stored one is kept |
| Folder | `INBOX` (IMAP only; POP3 always reads the inbox) |

Options:

- **Delete messages from the mailbox after import**. Without it, IMAP messages
  are marked as read and left in place. With POP3 messages are always deleted,
  because POP3 cannot mark them as read.
- **Accept mail from unknown senders** — create tickets from people who don't
  yet have a client account (useful for presales). Off by default.
- **Keep only the new text of an emailed reply** — leave out the earlier
  conversation that a mail program puts under a reply
  ([below](#replies-by-email)). On by default.

Tick **Enable mail import (email piping)** and save. The **Ticket Departments**
list then shows, per department, whether import is on and when it last ran.

## Replies by email

While a department reads its mailbox, the ticket emails it sends to customers
start with the line *Please write your reply above this line.* A reply is cut
at that line. Where the line is missing (a rewritten email template, a mail
program that drops it) the reply is cut at the usual start of a quote: the
quoted block of an HTML mail, "Original Message", the From / Sent block Outlook
adds, or the lines starting with `>` at the end of the mail. To store replies
whole, untick **Keep only the new text of an emailed reply** on the department.

Signatures and company footers are not a quote and stay. A new ticket opened
by email is stored as it arrives; only replies are cut. A reply is also kept
whole when the cut would leave nothing, as when the answer is written under the
quote.

Nothing is lost when a cut is wrong: under the reply on the ticket page,
**Show original email** opens the mail as it arrived.

## Send from the department's address

Ticket emails are sent from the shop's own sender. To send a department's ticket
emails from the address its customers write to, tick **Send this department's
ticket email from this address** when you edit the department. It is off until
you do. It covers every email about the department's tickets, the ones to your
staff included.

Check first that your mail server may send for that address: its domain needs
SPF and DKIM records that cover the server, and the SMTP account has to accept
the address as a sender. Otherwise the emails are refused or land in spam.
Bounces go to the department's address.

A **From email** entered on an [email template](configure-email.md#email-templates)
replaces both.

## Safety built in

- **Auto-replies and bounces** (out-of-office, mailer-daemon, postmaster,
  no-reply) are ignored, so you never get a ticket loop.
- Mail from the department's own address is skipped.
- New tickets from email go through the **Ticket Spam Filter**, like the
  ticket form.
- A message that fails to process is left in the mailbox and retried next run.
- The mail server's certificate is not verified.

## Requirements

- A dedicated support mailbox you can connect to over IMAP/POP3.
- PHP's `imap` extension. The Docker image has it; on your own server install
  `php8.4-imap` (Ubuntu, ondrej PPA) or `php-imap` (AlmaLinux/Rocky, Remi).
  Debian 13 does not package it. Without it the import logs
  `the PHP imap extension is not installed` and does nothing; the rest of
  PNLCS does not need it.

## Escalation rules

Tickets nobody has answered can be escalated automatically. Open **Setup →
Ticket Escalation Rules** and press **Add Rule**:

- **Time Threshold (minutes)**: how long since the last reply.
- **Applies To**: departments, statuses and priorities. An empty list matches
  any value; with no status picked, only Open and Customer-Reply tickets
  match.
- What to do: **Assign To** a staff member, **New Priority**, **Move to
  Department**, and an **Auto-Reply Message** that is emailed to the customer.

Rules run every 15 minutes. Each escalation adds a note to the ticket, and a
ticket is escalated only once until it gets a new reply. **Send notification
on escalation** raises the `ticket.escalated` event, which goes wherever your
[notification rules](notifications.md) send it.

## Tickets without an account, and deleting tickets

Tickets do not only come from signed-in customers. The public **Contact Us**
form opens a ticket for anybody who fills it in, and mail import does the same
for unknown senders when you allow them. These tickets have no client account
behind them, so they are also where spam collects.

- **Support → Support Tickets → Only tickets without an account** lists just
  those.
- Tick tickets in the list (or the box in the header for the whole page) and
  press **Delete selected**. A single ticket has a **Delete** button on its
  page.
- Deleting removes the ticket with its replies, notes and attachments. It
  cannot be undone, and it needs the **manage tickets** permission.

To keep spam out in the first place, switch on reCAPTCHA for the contact form
and the ticket form (**Setup → General Settings → Security → Google reCAPTCHA
protection**) and fill in the **Ticket Spam Filter** (**Setup → Ticket Spam
Filter**). The contact form can also refuse a message that is
[sent back too fast](support.md#contact-form-spam-screening).
