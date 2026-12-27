---
sources:
  - app/Services/ServiceExpiryNoticeService.php
  - app/Console/Commands/ServiceExpiryNoticesCommand.php
  - app/Mail/ServiceExpiryNoticeMail.php
  - app/Contracts/ServiceExpiryProvider.php
  - app/Models/ServiceExpiryNotice.php
  - app/Http/Controllers/Admin/SettingController.php
  - app/Services/EmailTemplateService.php
  - resources/views/admin/settings/general.blade.php
  - routes/console.php
---

# Service Expiry Notice

A service that renews is announced by its invoice. One that does not renew
has no invoice, so the customer may only find out when the site, the mailbox
or the backup no longer answers. With this notice on, PNLCS emails the customer
some days before a service ends without renewing.

It is off by default. Turn it on under **Setup → General Settings →
Automation → Tell customers a service is ending, days before**, with the days
separated by commas: `15, 7, 1` sends one email fifteen days before the end,
one a week before and one the day before. Each number can be from 1 to 365.
Leave the field empty to switch the notice off.

When you switch it on, services already inside the longest period get their
first email at the next run. After saving, `--dry-run`
([below](#when-it-is-sent)) lists them before that run.

## Which services are told

Active services that end on a known day and are not renewed:

| Case | The day it ends | What the email says |
|---|---|---|
| Automatic renewal is switched off, on a recurring product | The next due date | It is not invoiced again; switch renewal back on from the service page to keep it |
| The customer asked to cancel at the end of the billing period | The next due date | They asked for it; contact us if they changed their mind |
| The server module reports an end date of its own, for example a trial | The date the module gives | It was set up for a fixed time; contact us to keep it |

A service that renews automatically is never told: its renewal invoice says
what is needed. For a free or one-time product, automatic renewal does not
count, since its due date is not an end: its customer is told only after asking
to cancel, or when the module reports an end date. Suspended, cancelled and
terminated services are not told, and neither is one the customer asked to
cancel immediately. Domains are not part of this notice.

## When it is sent

`pnlcs:service-expiry-notices` runs once a day, at 08:45. This time does not
move with the daily billing run.

- Each notice is sent **once** for an end date. If the end date moves, for
  example renewal is switched back on and off again a year later, the new
  date is told again.
- It goes to the email address of the client's account.
- If the scheduler missed some days, only the notice nearest to the end is
  sent, not one email for each day missed.
- A service that starts ending with less time left than the first notice
  gets its first email at the next run: renewal switched off ten days before
  the due date, with `15, 7, 1`, is told at the next run, then a week before
  and the day before.
- Nothing is sent on the last day itself.
- Once renewal is switched back on, the remaining notices are not sent.

To see what a run would send without sending or storing anything:

```bash
php artisan pnlcs:service-expiry-notices --dry-run
```

## The email

The text is the **Service Expiry Notice** email template (**Setup → Email
Templates**), so you can reword it or switch it off. Its merge fields are
`{client_name}`, `{product_name}`, `{service_domain}`, `{service_end_date}`,
`{days_remaining}`, `{expiry_reason}` (why the service ends and what to do to
keep it, in the customer's language) and `{CompanyName}`.

## Modules with an end date of their own

A server module joins by implementing `App\Contracts\ServiceExpiryProvider`:
one method, `serviceExpiresOn(Service)`, returning the last day of the
service, or `null` when it has none. A date from the module comes before the
billing dates. None of the server modules shipped with PNLCS reports one.
