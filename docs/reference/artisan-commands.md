---
sources:
  - app/Console/Commands/
  - modules/Servers/PanelicaLicense/Console/SyncLicensesCommand.php
  - routes/console.php
  - app/Services/DomainSyncChanges.php
  - modules/Ksef/Console/ImportKsefInvoicesCommand.php
  - modules/Addons/BankPayments/Console/
  - app/Services/Module/ModuleChecker.php
  - app/Services/Module/ModulePlatformReport.php
  - app/Services/UnsuspendOnPaymentService.php
  - app/Services/InvoiceGenerationService.php
  - app/Services/ClosedTicketPruner.php
  - app/Services/TorExitList.php
  - app/Services/Module/ModuleUsage.php
  - app/Services/MailboxUsageWarningService.php
  - app/Services/ServiceExpiryNoticeService.php
---

# Artisan Commands

Every `pnlcs:*` command, with its options. Most of them run by themselves
from the scheduler; when, and what the schedule passes, is on
[Scheduled commands](scheduled-commands.md). The rest are run by hand or by
the updater.

Run them from the PNLCS directory as the web server user:

```bash
cd /var/www/pnlcs
sudo -u www-data php artisan pnlcs:domain-sync --dry-run    # AlmaLinux/Rocky: -u apache
php artisan list pnlcs                                      # the commands this copy has
php artisan help pnlcs:update                               # one command's options
```

With Docker, run them inside the container:
`docker exec -w /var/www/pnlcs pnlcs php artisan …` (`pnlcs` is the
container name used in [Install with Docker](../install/docker.md)).

`--dry-run`, where a command has it, lists what would happen and changes
nothing.

## Billing

| Command | What it does | Options |
|---|---|---|
| `pnlcs:generate-invoices` | Raises invoices for services, addons and domains due within the next billing period. Does nothing while another invoice run is under way | none |
| `pnlcs:renewal-notice` | Emails each customer what the next billing day will invoice. Acts only on the **Renewal notice day**, once a month, and needs a consolidated billing day | `--dry-run` lists what would be sent, on any day; `--force` sends even when today is not the notice day or the notice already went out this month |
| `pnlcs:mark-overdue` | Marks unpaid invoices past their due date as overdue | none |
| `pnlcs:auto-charge` | Charges stored cards for invoices that are due | `--limit=` how many cards one run may charge (default 1000); `--dry-run`; `--rescue` only finishes charges a killed run left halfway, and collects no new invoices |
| `pnlcs:apply-late-fees` | Adds late fees to overdue invoices | none |
| `pnlcs:payment-reminders` | Reminds customers of invoices coming due, from the **First payment reminder** stage on, and of invoices already past due; never on the day an invoice was created | none |
| `pnlcs:unsuspend-on-payment` | Unsuspends services once their overdue invoices are paid. A paid invoice also does this at once; this run is the fallback | none |
| `pnlcs:cc-expiry-alerts` | Tells customers their stored card is about to expire | none |
| `pnlcs:detach-payment-methods` | Asks the gateway to forget cards customers removed | none |
| `pnlcs:currency-update` | Updates exchange rates against the default currency | `--force` runs even while the daily rate update is switched off |
| `pnlcs:tax-rates-update` | Updates the standard VAT rate of the EU countries in the tax rules; the shop's own country is reported, never changed. Does nothing while the update is switched off on **Setup → Tax Rules**, the default | `--force` runs even while it is switched off; `--dry-run` shows the differences and writes nothing |

## Services

| Command | What it does | Options |
|---|---|---|
| `pnlcs:process-cancellations` | Carries out cancellations due at the end of the billing period | none |
| `pnlcs:auto-suspend` | Suspends services with overdue invoices, after the general or the product's own days; skips products set to never suspend (`-1`) | `--dry-run` |
| `pnlcs:auto-terminate` | Terminates services that have stayed suspended over an unpaid invoice. For a product with notice days it first emails the customer the date the service ends | `--dry-run` |
| `pnlcs:module-queue` | Retries server actions that failed (create, suspend, unsuspend, terminate, renew). Two runs at once never retry the same entry | `--id=` retries one queue entry now |
| `pnlcs:usage-polling` | Reads disk and bandwidth use from the servers into the active services; a module that declares its own usage metrics is asked for them service by service | none |
| `pnlcs:mailbox-usage` | Warns customers whose mailboxes are nearly full, on the servers whose module reports mailboxes ([Mailbox usage warning](../guides/mailbox-usage-warning.md)). Does nothing while the warning is off, the default | `--dry-run` reads the servers and lists what would be sent |
| `pnlcs:service-expiry-notices` | Tells customers ahead of time that a service ends without renewing ([Service expiry notice](../guides/service-expiry-notice.md)). Does nothing while no days are set, the default | `--dry-run` |
| `pnlcs:proxmox-tasks` | Moves on Proxmox reinstalls, restores and rollbacks that are under way | none |
| `pnlcs:proxmox-capacity` | Warns staff when a Proxmox node has given out more of its memory or disk than the server's capacity alert line | none |
| `pnlcs:panelica-licenses` | Finds servers installed with a Panelica license link, buys their licenses and reads bought ones back | `--service=` checks one service now |
| `pnlcs:addon-executions:process` | Carries out the product add-on fulfilment steps that are waiting or due for a retry ([Add-on executor](../developer/addon-executor.md)). Does nothing while `ADDONS_FULFILLMENT_ENABLED` is off, the default | `--limit=` how many one run handles (default 25); `--id=` one execution |

## Domains and SSL

| Command | What it does | Options |
|---|---|---|
| `pnlcs:domain-sync` | Reads expiry, status and nameservers from the registrars, and fills a missing registration date. Each run checks one batch (**Domains per sync run**, default 100), the longest unchecked first, and a domain at most once a day. A due date that was the same as the old expiry date moves with a corrected expiry; one set apart from it stays | `--domain=` one domain name; `--dry-run` reports what would change |
| `pnlcs:domain-renewal-reminders` | Warns customers before their domains expire, and again during the grace period. Does nothing while the reminders are switched off on **Setup → General Settings → Domains** | `--dry-run` lists what would be sent |
| `pnlcs:included-domains` | Renews at the registrar the domains a product renews free, 14 days before they are due, and gives a domain its list price back once its service no longer qualifies | `--dry-run` |
| `pnlcs:registrar-balance` | Warns when the registrar balance falls to the floor you set | `--force` sends the warning even if one went out today |
| `pnlcs:ssl-expiry-check` | Emails about certificates about to expire | none |
| `pnlcs:ssl-status-poll` | Asks the certificate authorities about pending SSL orders | none |

## Support and upkeep

| Command | What it does | Options |
|---|---|---|
| `pnlcs:mail-import` | Turns mail in the support mailboxes (IMAP or POP3) into tickets | `--department=` one department, by ID |
| `pnlcs:ticket-escalation` | Applies the ticket escalation rules | none |
| `pnlcs:ticket-auto-close` | Closes tickets left inactive in a status that closes automatically | `--dry-run` |
| `pnlcs:prune-logs` | Deletes old rows from the log and history tables, by the retention settings, and old closed tickets or their attachments when that retention is set | `--dry-run`; `--table=` one table only (`tickets` for the closed tickets) |
| `pnlcs:tor-exit-list` | Downloads the Tor Project's list of exit addresses, used while **Setup → General Settings → Security** refuses sign-ups from the Tor network or scores orders from it. A failed download keeps the previous list | none |
| `pnlcs:send-client-invites` | Mails the first login invitation to active client accounts that have no login, such as accounts brought in from another system. Without `--send` it only lists them. An account with an invitation still open is skipped | `--admin=` username of the staff member the invitations come from (required); `--client=` only this client ID (repeatable); `--resend` also accounts whose invitation is still open (the old link stops working); `--send` sends the mail |
| `pnlcs:db-backup` | Dumps the database to a gzip file and removes the oldest ([Backups](../install/backups.md)) | `--dir=` target folder (default `storage/app/backups/db`); `--retention=` how many to keep (default: the backup retention setting, else 7); `--php` dumps over PHP's own connection even when `mysqldump` is installed |

## Repairs after an upgrade

Not scheduled. Each is run once by hand, `--dry-run` first; see
[Scheduled commands](scheduled-commands.md#one-off-repairs-after-an-upgrade).

| Command | What it does | Options |
|---|---|---|
| `pnlcs:translate-invoice-cycles` | Rewrites the English billing cycle in older invoice lines ("Hosting (monthly)") in the invoice's language, on unpaid, overdue and draft invoices | `--dry-run` |
| `pnlcs:translate-domain-lines` | The same for older English domain lines ("Domain Registration: …") | `--dry-run`; `--include-paid` also changes paid invoices |
| `pnlcs:sync-addon-due-dates` | Sets the due date of every addon that is not cancelled or terminated to its service's due date | `--dry-run` |

## Updates

How updating works, and what it keeps, is on [Updating](../install/updating.md).

| Command | What it does | Options |
|---|---|---|
| `pnlcs:update [version]` | Updates PNLCS to a published release, keeping every change made to this copy. Without a version: the newest on the channel | `--channel=` `stable` or `beta` (default: the one chosen on **Setup → Updates**); `--check` downloads, verifies and compares, and changes nothing; `--resolve=` a conflict decision, `path=new` or `path=mine` (repeat it for several); `--allow-major` allows a new major version; `--ignore-requires=` a module or theme to update past although it says it does not support the new version (repeatable); `--yes` does not ask for confirmation; `--from-request` runs what was asked for on **Setup → Updates** (the scheduler's every-minute run) |
| `pnlcs:update-check` | Checks whether a newer release is published on the chosen channel. Installs nothing | none |
| `pnlcs:update-rollback` | Rolls back an update that did not finish: puts the files and the database back. Safe to run more than once | `--abandoned` acts only when the update's process is gone, and also lifts maintenance left on by a finished update (the scheduler's every-minute run) |
| `pnlcs:update-health` | Checks that the installation works: the database answers, no migration is left, and the home page, client login and admin login render. Run by the updater after an update; a failure rolls the update back | none |
| `pnlcs:addons-upgrade` | Runs the upgrade step of active addons whose files carry a newer version. A step of updating by hand, after `php artisan migrate --force`; exits with an error when one fails, and that addon is tried again next time | none |

## Translations and development

| Command | What it does | Options |
|---|---|---|
| `pnlcs:lang-write <locale>` | Writes a language's translations from the database (the editor, **Translate with AI**) into its `lang/<locale>/` files ([Translations](../developer/translations.md#from-an-install-into-the-files)) | `--group=` one file only (`admin`, `client`, `auth`, …); `--clear` removes the database rows once they are in the files; `--dry-run` |
| `pnlcs:api-docs` | Writes the API reference pages under `docs/api/` from the route table | `--check` fails when the pages on disk differ from what it would write |
| `pnlcs:i18n-convert` | Developer tool: rewrites hard-coded English in views, layouts, controllers and email templates into translation calls, after seeding the translations. It edits PNLCS's own files; do not run it on an installation | `--seed-only`, `--blades-only`, `--controllers-only`, `--layouts-only`, `--emails-only`, `--dry-run` |

## From modules

These come with a module and are there only while it is installed.

| Command | What it does | Options |
|---|---|---|
| `pnlcs:ksef-import-invoices` | Imports the sales and purchase invoices KSeF holds ([KSeF](../guides/ksef-and-company-lookup.md)). Does nothing while the KSeF add-on is off, another import is running, or KSeF's request limit has not run out yet | none |
| `pnlcs:bank-payments:sync` | Reads the active bank mailboxes, reads the transfers and matches them to open invoices. Outside the bank's booking window it skips a mailbox, except in test mode. Only while the Bank payments add-on is active | `--mailbox=` one mailbox, by ID or name; `--days=` how far back the first read goes; `--limit=` most messages read in one run; `--force` reads now, outside the booking window |
| `pnlcs:bank-payments:rematch` | Works out the invoice candidates again for transfers still waiting. Only while the Bank payments add-on is active | `--transaction=` one transaction, by ID; `--limit=` most transactions (default 200) |

## Not under `pnlcs:`

`docker-apps:import-logos` fetches the images of the Docker app catalogue
(`--overwrite` replaces stored ones; `--no-icon-set` tries only the links the
panel gives). See [Sell Docker apps](../guides/sell-docker-apps.md#logos).

Three commands for module developers, none of them scheduled (see
[Module settings platform](../developer/modules-platform.md#commands)):

| Command | What it does | Options |
|---|---|---|
| `module:check` | Checks the installed modules' manifests, classes and declared settings, and lists what is wrong; exits with an error when something is | `--type=` one module type; `--name=` one module |
| `module:migration-status` | Lists each server, gateway, registrar and SSL module, built-in or added, and whether it declares its settings on the module platform, and what else its manifest declares. The same list is on **Setup → Module platform** | `--type=` one module type |
| `module:migrate-config <module>` | Lists the products of that server module whose settings are still stored the old way; with `--apply`, copies them to where the platform keeps them | `--apply` writes (without it nothing changes); `--scope=` only `product` is supported |
