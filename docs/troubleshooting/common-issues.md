---
sources:
  - app/Support/MailTransport.php
  - app/Listeners/SuppressMailWhenDisabled.php
  - app/Listeners/ApplyEmailTemplate.php
  - app/Console/Commands/ModuleQueueProcessCommand.php
  - app/Services/ProvisioningService.php
  - modules/Servers/AbstractServerModule.php
  - resources/views/admin/settings/general.blade.php
  - resources/views/admin/services/show.blade.php
  - routes/console.php
  - app/Services/DomainAvailability.php
  - app/Services/RdapAvailability.php
  - app/Services/WhoisLookup.php
  - resources/views/client/domain-search.blade.php
  - config/addons.php
  - app/Services/Addons/AddonExecutionService.php
  - app/Services/OrderService.php
  - config/database.php
  - app/Models/Domain.php
  - resources/views/admin/domains/show.blade.php
  - app/Http/Middleware/BlockTorExits.php
  - install.sh
---

# Common Issues

## Installing and updating

### `500 — Composer detected issues in your platform: PHP >= 8.4.0`

The site's PHP-FPM is older than the PHP that ran `composer install`. Because
the dependencies are locked against PHP 8.4 the page dies before Laravel even
boots, so `storage/logs` stays empty. Point the site (or FPM pool) at **PHP
8.4 or newer** — on a control panel, change the domain's PHP version; on raw nginx, fix
the `fastcgi_pass` socket.

### `Application encryption key has not been specified` / `MissingAppKeyException`

You skipped the key step. Run `php artisan key:generate` (it writes `APP_KEY`
into `.env`), then reload.

### `SQLSTATE… Base table or view not found`

Migrations have not run, or `.env` points at the wrong database. Check the
`DB_*` values, make sure the database exists, then run
`php artisan migrate --force`.

### `Specified key was too long` (error 1071)

The migrations stop with this when the database server creates MyISAM tables
by default. Add this line to `.env`:

```ini
DB_ENGINE=InnoDB
```

It applies only to tables created from then on, so on a new installation empty
the database first. Then start the migrations again: on the install wizard's
database page, or with `php artisan config:clear` and
`php artisan migrate --force`.

### Composer stops with `… does not exist and could not be created` (writing to `vendor/`)

Something under `vendor/` is owned by another user (usually a past
`sudo composer`), so the site user cannot write there. Fix ownership and retry:
`chown -R <site-user>:<site-user> vendor && composer install --no-dev`.

### `fatal: detected dubious ownership in repository`

Git refuses a repo owned by a different user. Mark it safe:
`git config --global --add safe.directory /path/to/pnlcs`.

### Blank or unstyled page, or the old UI after an update

The compiled assets or cached views are stale. Run `npm run build`, then
`php artisan optimize` (or `php artisan view:clear`).

### `.env` is reachable in the browser

The web root points at the project folder instead of `public/`. Point the
document root at `pnlcs/public` — nothing above it should be web-served.

### Invoices/emails never send, but nothing errors

Four causes, in order of likelihood:
1. **Mail is not configured.** While **Mail Type** under **Setup → General
   Settings → Notifications → Mail Configuration** is *Server default (.env)*,
   `.env` decides, and `.env.example` ships `MAIL_MAILER=log`: nothing leaves the
   server. The card then says *Nothing is delivered - messages are written to
   the log file.*
2. **The cron line is missing.** With `QUEUE_CONNECTION=database`, queued mail
   is sent by the scheduler ([installation step 13](../install/native.md#13-schedule-the-cron-runner)), which starts a worker
   every minute. No cron, no worker: jobs stay in the `jobs` table. Check with
   `crontab -u www-data -l`.
3. **Mail is switched off**: **Enable Email Sending** on the same card is
   unticked. The log then says
   `Outgoing mail suppressed: mail is disabled in the panel settings.`
4. **The email's template is switched off** under **Setup → Email
   Templates**. The log says
   `Outgoing mail suppressed: the template is switched off.` Password resets,
   email-address verification and confirmation codes are sent anyway.

### The last step of the install wizard answers 500

`storage/logs/laravel-*.log` says `file_put_contents(/var/www/pnlcs/.env):
Failed to open stream: Permission denied`. The wizard writes `.env`, and the
file belongs to `root`. Give it to the web user and reload the page:
`sudo chown www-data:www-data .env && sudo chmod 640 .env` (AlmaLinux/Rocky:
`apache:apache`). Current versions of the wizard show this on the requirements
page (".env ✗ not writable") before you start.

### AlmaLinux / Rocky: every page is a 500, and `storage/logs` is empty

SELinux is blocking PHP-FPM. `sudo grep denied /var/log/audit/audit.log | tail`
shows `{ write } … name="logs"` (cannot write `storage/`) and
`{ name_connect } … dest=3306` (cannot reach the database). Run the commands
in [installation step 10](../install/native.md#10-selinux-almalinux-rocky-only).

### AlmaLinux / Rocky: `sudo: composer: command not found`

`sudo` there does not search `/usr/local/bin`. Call Composer by its full path:
`sudo -u apache /usr/local/bin/composer install --no-dev --optimize-autoloader`.

### `git pull` says `detected dubious ownership`, or `npm` fails with `EACCES`

Part of the tree belongs to `root` while the command runs as the web user
(usually an older install that ran `sudo git clone` / `sudo npm install` and
only handed `storage/` over). Give the whole directory to the web user once:
`sudo chown -R www-data:www-data /var/www/pnlcs`, then re-run.

### The server's IP address shows "Welcome to nginx!" instead of PNLCS

The distribution's default site is still enabled and answers every request
that does not match your `server_name`. Remove it:
`sudo rm /etc/nginx/sites-enabled/default && sudo systemctl reload nginx`.

### `apt` installs no PHP at all on Debian 13 (`Unable to locate package php8.4-imap`)

Debian 13 does not package the `imap` extension; one missing package makes
`apt` refuse the whole line. Install the list without `php8.4-imap` — see
[installation step 0](../install/native.md#0-prepare-the-server).

### Mailbox import does nothing, and the log says `the PHP imap extension is not installed`

Ticket import from a mailbox (**Setup → Ticket Departments**) needs PHP's
`imap` extension, which PHP 8.4 no longer bundles. Install `php8.4-imap`
(Ubuntu, ondrej PPA; with another PHP version, that version's number in the
name) or `php-imap` (AlmaLinux/Rocky, Remi) and reload PHP-FPM.
The rest of PNLCS does not need it.

### A page shows `Route [...] not defined` right after an update

PHP-FPM is still serving the previous code from its opcode cache. Reload it:
`sudo systemctl reload php8.4-fpm` (the service carries your PHP version's
number, `php8.5-fpm` with PHP 8.5; AlmaLinux/Rocky: `php-fpm`).

### The `/install` wizard is already locked, or you never got to choose a password

You ran `php artisan db:seed` by hand before opening the wizard; seeing an
administrator, it locks itself. Sign in as `admin` with the password
`db:seed` printed (or `PNLCS_ADMIN_PASSWORD`, if you set it) and change it
from your profile, or reinstall without seeding by hand.

## Running

### Emails are not being sent

Customers get no invoices, welcome emails or ticket replies.

1. **Is sending configured?** **Setup → General Settings → Notifications →
   Mail Configuration**. While **Mail Type** is *Server default (.env)*,
   `.env` decides, and a
   fresh `.env` writes mail to the log instead of sending it
   ([Configure Email](../guides/configure-email.md)).
2. **Is sending switched on?** With **Enable Email Sending** off, the log
   says `Outgoing mail suppressed: mail is disabled in the panel settings.`
   One kind of email missing? Its template may be switched off: the log says
   `Outgoing mail suppressed: the template is switched off.`
3. **Press Send Test Email** on the same screen and read the error it shows.
4. **Is the scheduler running?** With `QUEUE_CONNECTION=database` mail waits in
   the queue until the scheduler's worker sends it (below).
5. **Read the log**: `storage/logs/laravel-YYYY-MM-DD.log`.
6. **In the spam folder?** Set up SPF, DKIM and DMARC for the sending domain,
   or use a transactional mail service.

### Provisioning did not happen

An invoice is paid, but no hosting account was created: the service stays
*Pending*.

1. **Does the product have a server module, and is there a server for it?**
   A product with **Server Module** set to none never provisions. With no
   **Server group** on the product, the first active server of that module's
   type that is below its **Max Accounts** is used; with a group, only an
   active server in that group. When every server is full, or the group is
   empty, provisioning fails.
2. **What is its Auto Setup?** With *Only when an admin accepts the order*,
   you accept each order yourself (**Orders → Pending**). With *As soon as the
   first payment is received*, paying starts it.
3. **Does the server answer?** Press **Test** next to it on **Setup →
   Servers**. Wrong credentials or a firewall on the panel port are the usual
   causes.
4. **Did the server refuse?** The service's page shows why, under **Module
   Actions**, with the next automatic try. A failed action is queued and retried after 5,
   10, 20 and 40 minutes (or after the delay the module asks for), five
   attempts in all, and you are notified. A
   refusal that cannot change (the panel has no such account, no module is
   set) is not retried. The API lists what is waiting, with the last error:
   [getmodulequeue](../api/system.md#getmodulequeue). To retry one waiting
   entry at once, run `php artisan pnlcs:module-queue --id=<its id>`; or fix
   the cause and press **Create Account** on the service page. A common one
   is a domain already set up on the server, for example left by a service
   deleted while its account was kept: remove it on the panel, then press
   **Create Account**.
5. **Is the scheduler running?** Retries only happen when it runs. With
   `QUEUE_CONNECTION=database` the first try needs it too: accounts are created
   by a background job, also when staff accept the order by hand. The order's
   page then says it is *Setting up in the background* and reloads until the
   services are ready.

### Nothing happens by itself

Invoices are not raised, reminders do not go out, services are never suspended,
provisioning is not retried: the scheduler is not running.

1. The cron line must exist for the **web server user**:
   `sudo crontab -u www-data -l` (AlmaLinux/Rocky: `-u apache`).

    ```
    * * * * * cd /var/www/pnlcs && php artisan schedule:run >> /dev/null 2>&1
    ```

2. **Utilities → Automation Status** shows when each job last ran.
3. Run it by hand: `php artisan schedule:run`.
4. On Docker the scheduler runs inside the container: check the container is
   up.

### A customer paid by bank transfer but the invoice is unpaid

Bank transfers are confirmed by hand: approve the customer's payment
notification under **Billing → Payment Notifications**
([Bank Transfer](../guides/payment-gateways.md#bank-transfer)). If you use the
[Bank payments](../guides/payment-gateways.md#bank-payments-add-on) add-on (PLN only), look for the
transfer under **Billing → Bank payments**: in test mode it books nothing, and
in semi-automatic mode a match waits for you to approve it.

### A domain stayed pending after it was paid for

The registrar named on the domain is not installed (removed since, or the
name is misspelt) or is switched off under **Setup → Domain Registrars**, so
nothing was sent to the registry; you were notified. Install or switch on the
registrar, or set another registrar on the domain, then press **Retry
registration** on the domain's page in the admin area.

A paid transfer to such a registrar waits as pending the same way, and the
notification names it a transfer. So does a transfer the registrar refused.
For these the button is **Retry transfer**: it sends the transfer to the
registrar again and shows what the registrar answered when it is refused. A
transfer the registrar has accepted is under way and has no retry button.
When the extension needs an EPP code and the domain has none on file, nothing
is sent and the page says so: start that transfer by hand at the registrar.

### A product add-on was paid for, but nothing changed on the server

A product add-on is billing only unless all of these are true:

1. `ADDONS_FULFILLMENT_ENABLED=true` is set in `.env`. It is off by default, and
   while it is off nothing is carried out, whatever the add-on says under
   **Technical fulfilment**.
2. The add-on (**Setup → Product Addons**) has an **Operation** and
   **Apply automatically after payment** ticked.
3. The service is active and the add-on's invoice is paid.
4. The service's server module can carry out add-ons. Of the built-in
   modules only Panelica can, and only one add-on: a dedicated IPv4 address
   (**Expected module** `panelica`, **Operation** *Increment*, **Parameter**
   `dedicated_ipv4`, **Value** `1`). When the module cannot, the attempt is
   recorded as *Unsupported* and nothing is done.
5. The add-on's **Expected module**, if filled in, is the module the service
   runs on. An add-on set up for another module is recorded as *Unsupported*
   (`The add-on is set up for the … module, but this service runs on …`).

After changing `.env`, run `php artisan optimize` so the new value is read.

Cancelling a dedicated IPv4 add-on removes its address from the account. If
the add-on never got an address (it failed or is still being retried, for
example because no IPv4 address was free), the removal completes with nothing to do. It stops at
*Manual review* only when the add-on was applied but PNLCS has no record of
the address it got.

Each attempt is listed under **Setup → Product Addons → Executions**, with the
module's answer, and a failed one can be retried from there. The scheduler
processes the queue every five minutes (`pnlcs:addon-executions:process`).

### The domain search shows every name as "Not checked"

The search asks, in this order: the registrar set as **Auto Registrar** for the
extension (**Setup → Domain Pricing**), if that registrar is switched on (an
extension on **Manual**, or not in the price list, asks the **Default
registrar** set on **Setup → General Settings → Domains**, or no registrar when that is
**None**), then
the registry over RDAP, then the
registry's WHOIS server on port 43. A name that none of them answered for shows
*Not checked* (*We could not check this name just now*), never *Available*; the
API's [`domainwhois`](../api/domains.md#domainwhois) answers `503`.

When every name shows it, your server usually cannot reach the outside:

1. **Outbound HTTPS (port 443).** PNLCS downloads the list of RDAP servers from
   `https://data.iana.org/rdap/dns.json` (cached for a day) and then asks the
   registry's own RDAP server. The log says
   `RDAP bootstrap could not be downloaded` or `RDAP availability lookup failed`.
2. **Outbound TCP port 43**, for the extensions whose registry has no RDAP
   (for example `.at`, `.be`, `.it`, `.se`). A firewall that lets only web
   traffic out blocks it.
3. **The registrar.** If the extension has an Auto Registrar, check its
   credentials under **Setup → Domain Registrars**. A registrar call that
   fails with an exception is logged as
   `Registrar availability check failed; falling back to WHOIS`.

Test from the server: `curl -I https://data.iana.org/rdap/dns.json` and
`whois -h whois.nic.at example.at`. After a failed download PNLCS waits an
hour before asking IANA again, and a registry server that did not answer is
left alone for five minutes; run `php artisan cache:clear` once the
connection is fixed to try again at once.

A name shown as *Taken* was answered by the registrar, RDAP or a WHOIS record
of the registration. A WHOIS answer PNLCS does not recognise is *Not checked*,
not *Taken*.

### A customer on Tor cannot register, reset a password or open a ticket

The form comes back with *This form does not accept requests from the Tor
network. Please connect without Tor and try again.* **Refuse sign-ups,
password resets, contact messages and new tickets from the Tor network** is
ticked on **Setup → General Settings → Security** (it is off by default).
Signing in, browsing and paying are not refused.

### I forgot the admin password

There is no reset email for staff accounts. Set a new password from the
server, in the PNLCS directory:

```bash
php artisan tinker
>>> $a = App\Models\Admin::where('username', 'your-username')->first();
>>> $a->password = 'a-new-strong-password'; $a->save();
```

The password is hashed when it is saved.

### A page shows a 500 error

1. Read the newest file in `storage/logs/`.
2. Make sure the migrations ran: `php artisan migrate --force`.
3. Clear the caches: `php artisan optimize:clear`, then `php artisan optimize`.
4. Only if the log says nothing, set `APP_DEBUG=true` in `.env` for a moment to
   see the error, and set it back to `false` straight away.

## Still stuck?

- Search or ask on the [PNLCS community](https://community.pnlcs.com/c/help).
- Open a [GitHub issue](https://github.com/Panelica/pnlcs/issues) with the
  exact error from `storage/logs/` and the steps to reproduce it.
- See also the [FAQ](faq.md).
