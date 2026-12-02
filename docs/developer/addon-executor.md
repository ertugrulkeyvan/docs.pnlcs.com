---
sources:
  - app/Services/Addons/AddonExecutionService.php
  - app/Contracts/ServiceAddonModuleInterface.php
  - app/Support/Addons/
  - app/Enums/AddonExecutionStatus.php
  - app/Enums/AddonExecutionAction.php
  - app/Enums/AddonOperation.php
  - app/Jobs/ExecuteServiceAddonJob.php
  - app/Console/Commands/ProcessAddonExecutionsCommand.php
  - app/Exceptions/AddonModuleUnavailableException.php
  - app/Listeners/FulfillAddonsOnPaymentListener.php
  - app/Listeners/FulfillAddonsOnServiceActivatedListener.php
  - app/Services/AddonService.php
  - app/Services/OrderService.php
  - app/Http/Controllers/Admin/AddonExecutionController.php
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Models/ProductAddon.php
  - app/Models/ServiceAddon.php
  - app/Models/ServiceAddonExecution.php
  - app/Models/ServiceAddonExecutionAttempt.php
  - config/addons.php
  - modules/Servers/AddonTest/AddonTestModule.php
  - modules/Servers/Panelica/PanelicaModule.php
  - lang/en/addons.php
  - resources/views/admin/config/addons.blade.php
  - resources/views/admin/config/addon-executions.blade.php
  - resources/views/admin/config/addon-execution.blade.php
  - resources/views/admin/services/show.blade.php
  - routes/console.php
---

# Add-on executor

The add-on executor is the technical fulfilment layer for **product add-ons**
(`ProductAddon` / `ServiceAddon`): it asks the service's server module to
apply what an add-on sells (more disk, an extra IP) and to take it away again
when the add-on is cancelled. It is separate from `AddonManager` and
`modules/Addons`, which manage panel extensions such as BankPayments or KSeF.

The executor is wired into the add-on lifecycle (payment, service activation,
cancellation) and has its own admin screen. One built-in server module
implements the add-on contract: **Panelica**, for one add-on, a dedicated IPv4
address (see [Panelica dedicated IPv4](#panelica-dedicated-ipv4)). On a
service run by any other module, an add-on with a technical configuration ends
as **Unsupported** and stays a billing-only add-on. The test module also
implements the contract, but it is never registered in production.

## Feature flags

`config/addons.php`, set from `.env`:

```php
'fulfillment' => [
    'enabled' => env('ADDONS_FULFILLMENT_ENABLED', false),
    'processing_timeout_minutes' => (int) env('ADDONS_FULFILLMENT_PROCESSING_TIMEOUT', 15),
    'test_module_enabled' => env('ADDONS_TEST_MODULE_ENABLED', false),
],
```

Both switches default to **off**. With `enabled` off nothing is applied or
run: the listeners return at once, `enqueueApply()` and `enqueueAutomatic()`
return `null`, `execute()` and `retry()` return `false`, no job is dispatched,
and the scheduled command only prints that fulfilment is disabled. Product
add-on sales, invoices, renewals and billing statuses work the same either
way. Rows that were pending or waiting for a retry are left as they are and
resume when the switch is turned back on.

Cancelling an add-on that was already applied still records a pending
`remove` while the switch is off, so the clean-up is not lost; it runs once
the switch is on again.

The test module is registered only when `APP_ENV` is `local` or `testing`
**and** `ADDONS_TEST_MODULE_ENABLED=true`. It has no `pnlcs.json`, and every
add-on method checks the guard again.

## Configuring an add-on

On **Setup → Product Addons**, the add and edit forms have a **Technical
fulfilment** section:

| Field | Stored as | Meaning |
|---|---|---|
| Expected module | `fulfillment_module` | The module the add-on is meant for, for example `panelica`. On a service run by another module the execution ends as **Unsupported** (see [What the executor checks first](#what-the-executor-checks-first)). Empty runs the add-on on whatever module runs the service |
| Operation | `operation` | `increment`, `decrement`, `set`, `attach` or `detach`. **None** makes the add-on billing-only and clears the other fields |
| Parameter | `parameter` | What the module changes, for example `storage_quota`. Required with an operation |
| Value | `value` | Required and numeric for `increment`, `decrement` and `set` |
| Unit | `unit` | For example `GB` |
| Options (JSON) | `options` | A JSON object of extra module parameters. Secrets are refused (see [Secrets](#secrets)) |
| Apply automatically after payment | `auto_fulfill` | Off by default. Only add-ons with this on are queued automatically |

The page header also has an **Executions** button (see
[Admin screens](#admin-screens)).

## Data model

### `product_addons`

`fulfillment_module`, `operation`, `parameter`, `value`, `unit`, `options`
(JSON), `auto_fulfill` (default `false`).

`ProductAddon::hasFulfillmentConfig()` is true when both `operation` and
`parameter` are set. `ProductAddon::fulfillmentConfig()` returns the snapshot
(`module`, `operation`, `parameter`, `value`, `unit`, `options`,
`auto_fulfill`) copied to a purchased add-on.

### `service_addons`

`fulfillment_config` (JSON snapshot), `fulfillment_status` (default
`not_configured`), `fulfilled_at`, `fulfillment_error`.

`AddonService::attachToService()` (an add-on ordered with the service) and
`draftForService()` (an add-on added to a running service) copy the snapshot
when the add-on instance is created. Later edits to the product add-on do not
change instances already sold, and instances created before the executor
existed are not backfilled. A configuration that contains a secret key is not
copied: the instance gets no snapshot and a warning is logged.

The existing `status` remains the billing status. It is never used as proof
that the technical operation succeeded. After a completed removal,
`fulfillment_status` becomes `cancelled`.

### `service_addon_executions`

One row per idempotent instruction. Important fields:

- `action`: `apply` / `remove`,
- `status`: `pending`, `processing`, `completed`, `failed`, `retry`,
  `cancelled`, `manual_required`, `unsupported`,
- `idempotency_key` (unique),
- `claim_token`: protects writes from a worker whose lease was reclaimed,
- `service_addon_id`, `service_id`, `client_id`, `source_invoice_id`,
- snapshot fields (`module`, `operation`, `parameter`, `value`, `unit`),
- `request_payload`, `response_payload`, `result_message`,
- `attempts`, `max_attempts` (5), `available_at`, `started_at`, `finished_at`.

### `service_addon_execution_attempts`

One row per attempt, with `attempt_no`, status, request, response, error and
start/finish timestamps. Earlier attempts are never overwritten.

## When work is queued

All automatic paths go through `enqueueAutomatic()`, which queues an `apply`
only when every one of these holds:

- fulfilment is enabled,
- the add-on is active (billing status) and has a snapshot with
  `auto_fulfill` on,
- no `apply` for it has completed yet,
- its service is Active,
- the invoice passed in is Paid.

It is called from three places. In each, an error while queueing is logged as
a warning and does not stop the payment, the activation or the order
acceptance:

- `FulfillAddonsOnPaymentListener`, on `InvoicePaid`, for every `Addon` line
  of the paid invoice. It runs after the order and renewal listeners.
- `FulfillAddonsOnServiceActivatedListener`, on `ServiceActivated`, for the
  service's active add-ons, with the invoice of the add-on's order. This covers
  a service that was still pending when the add-on was paid.
- `OrderService::activateOrderAddons()`, after an order's add-ons are made
  active (for example when staff accept an order that was already paid).

Because a completed `apply` stops `enqueueAutomatic()`, renewal payments
extend the billing period without calling `applyAddon()` again.

`suspend()` and `resume()` on an add-on are billing-only. They never call the
module.

`AddonService::cancel()` cancels billing first, whatever happens next. Then,
if the service is not Terminated, Cancelled or Fraud, it queues one idempotent
`remove` when the latest `apply` has completed, or has failed or is waiting
for a retry after at least one attempt (the module may have changed something
before it failed). A failure to queue is logged as a warning and does not undo
the cancellation. A service that has ended is not cleaned up add-on by add-on.

An add-on cancelled while its `apply` is still running is not missed: when the
`apply` completes, the executor sees the add-on is cancelled, terminated or
fraud and queues the `remove` itself. If the worker died, the stale-processing
reclaim (see [Claims, leases and stale processing](#claims-leases-and-stale-processing))
does the same.

`AddonService::delete()` refuses to delete an add-on whose `apply` is
processing, waiting for a retry, failed, completed or needs manual review,
until its `fulfillment_status` is `cancelled` (cancel it and let the removal
finish first). Staff see *Cancel and complete technical removal before
deleting this fulfilled add-on.* The add-on row is the only link the executor
has for a later `removeAddon()`.

There is no button that applies an add-on whose `auto_fulfill` is off; that
takes code (`enqueueApply()`).

## Module contract

Implement `App\Contracts\ServiceAddonModuleInterface` in addition to the
module's `ServerModuleInterface`. `ServerModuleInterface` itself is
unchanged, so modules without add-on support keep working.

```php
use App\Contracts\ServiceAddonModuleInterface;
use App\Models\Service;
use App\Support\Addons\AddonInstruction;

class MyModule implements ServerModuleInterface, ServiceAddonModuleInterface
{
    public function addonCapabilities(): array
    {
        return [
            'operations' => ['increment', 'set'],
            'parameters' => [
                'storage_quota' => ['unit' => 'GB', 'min' => 0],
            ],
        ];
    }

    public function validateAddon(Service $service, AddonInstruction $instruction): array
    {
        return ['success' => true, 'message' => 'OK', 'data' => []];
    }

    public function applyAddon(Service $service, AddonInstruction $instruction): array
    {
        // Use $instruction->executionId for external idempotency keys.
        return ['success' => true, 'message' => 'Applied', 'data' => []];
    }

    public function removeAddon(Service $service, AddonInstruction $instruction): array
    {
        return ['success' => true, 'message' => 'Removed', 'data' => []];
    }

    public function getAddonStatus(Service $service, AddonInstruction $instruction): array
    {
        return ['success' => true, 'message' => 'OK', 'data' => []];
    }
}
```

`AddonInstruction` contains the execution id, service add-on id, operation,
parameter, value, unit, options and configuration hash. A remove instruction
also carries `appliedExecutionId`, the id of the `apply` it undoes.

### What the executor checks first

Before it calls the module, the executor checks, in order:

1. The add-on and service still exist and belong together and to the same
   client (otherwise **Failed**).
2. For `apply`: the service is Active and the add-on active (otherwise
   **Failed**). For `remove`: a Terminated or Fraud service ends the execution
   as **Cancelled**.
3. The service's module implements the contract (otherwise **Unsupported**).
4. When the snapshot names a module (**Expected module**), it is the
   service's module: the server's type, or the product's server module when
   the service has no server. Otherwise **Unsupported**, with *The add-on is
   set up for the … module, but this service runs on …*. An empty Expected
   module skips this check.
5. The snapshot holds no secret keys.
6. The operation is one of `addonCapabilities()['operations']` and the
   parameter a key of `['parameters']` (otherwise **Unsupported**); the unit
   matches the parameter's `unit`, and for numeric operations the value is a
   number within `min` and `max` (otherwise **Failed**).
7. `validateAddon()` succeeds (otherwise **Failed**, without a retry).

### What a result means

| Module answer | Execution status |
|---|---|
| `success: true` | `completed` |
| `success: false` with `data.manual_required: true` | `manual_required` (no retry) |
| `success: false` with `data.retryable: false` | `failed` |
| `success: false` otherwise | `retry`, until the fifth attempt, then `failed` |
| an exception | logged, then `retry` or `failed` as above |
| `AddonModuleUnavailableException` | `unsupported` (no retry) |

### Secrets

Secrets must not be stored in `ProductAddon.options` or `ServiceAddon`
snapshots. The add-on form refuses options that contain them, and the
executor rejects a snapshot that contains them, including nested JSON. Keys
are compared case-insensitively, ignoring punctuation:

`password`, `token`, `secret`, `api_key`, `authorization`, `access_key`,
`private_key`, `credentials`, `client_secret`.

Request payloads, response payloads, result messages and exception logs are
sanitized before storage or logging: values under those keys become
`[redacted]`, as do `key=value` / `key: value` pairs and `Bearer` tokens in
text. Raw exception traces are never stored.

## Idempotency

Keys:

```text
apply:{service_addon_id}:{sha256(canonical snapshot)}
remove:{service_addon_id}:{applied_execution_id}
```

The canonical snapshot is `module`, `operation`, `parameter`, `value`, `unit`
and `options`, with keys sorted. `idempotency_key` is unique. A retry reuses
the same execution. A completed execution cannot be executed again.

Execution claims are atomic:

```text
pending/retry -> processing
```

Only one worker can claim a row. Module calls are not wrapped in a database
transaction; only the claim and result writes are.

### Claims, leases and stale processing

The claim also writes a random `claim_token`. Every result write must match
that token and `status = processing`; a worker whose lease was taken over
cannot change the execution, and its attempt is recorded as cancelled.

A `processing` execution older than
`ADDONS_FULFILLMENT_PROCESSING_TIMEOUT` minutes (default 15) is reclaimed by
the scheduled command:

```text
processing -> retry
```

The reclaim clears the token, sets `available_at` to now, marks the abandoned
attempt as cancelled, and keeps the same execution and idempotency key. The
module is called again with the same `executionId`, so it must return the
previous result instead of applying a second effect.

### Enqueue behaviour

`enqueueApply()` reuses the existing execution for the same idempotency key:

| Existing status | Behaviour |
|---|---|
| `completed` | returned, no dispatch |
| `processing` | returned, no dispatch |
| `pending` | returned, dispatched |
| `retry` | dispatched only when `available_at` is due |
| `failed` | returned, no automatic revival; use `retry()` |
| `cancelled` / `unsupported` / `manual_required` | returned, no dispatch |

### Retry

Retry is managed by `status` and `available_at` in the database and by
`pnlcs:addon-executions:process`, not by Laravel queue retries. The job's
`tries` (3) and `backoff` (60 s, 300 s) only cover transport failures; module
failures use the stored execution status. The wait between attempts doubles:
5, 10, 20 and 40 minutes, and the fifth failed attempt is final.

`retry()` (the **Retry** buttons) refuses a `completed`, `processing` or
`cancelled` execution. Any other execution is set back to `retry` and run at
once, keeping its attempt count.

## Queue and schedule

`ExecuteServiceAddonJob` is dispatched after the transaction that created the
execution commits, so it runs on the queue worker. The scheduler also runs

```bash
php artisan pnlcs:addon-executions:process
```

every five minutes (without overlapping). It first reclaims stale
`processing` rows, then runs due `pending` and `retry` executions, oldest
first. `--limit` (default 25) caps the batch and `--id` runs a single
execution.

## Admin screens

- **Setup → Product Addons → Executions**
  (`/admin/config/addons/executions`, permission `manage_products`) lists
  executions, 25 per page, filtered by status, module and a search over the
  add-on name, the service domain and the client's name, company and email.
  Each row opens the execution: snapshot, idempotency key, request, response,
  error and the attempt history. **Retry** is offered for Failed, Retry and
  Manual review executions.
- On the staff service page, the add-ons table shows the billing status and,
  separately, **Fulfilment**, **Fulfilled at** and **Last error**. Staff with
  `manage_products` also get **Fulfilment history** (the latest execution)
  and, when it failed, waits for a retry or needs manual review, **Retry
  fulfilment**.

## Test module

`modules/Servers/AddonTest/AddonTestModule.php` (module name `addon_test`) is
intentionally not discoverable by manifest. It simulates effects in
`service.module_data['addon_test']` and supports, through the add-on's
`options`:

- `simulate=fail_once`: one transient failure, then success,
- `simulate=fail_attempts`: a configurable number of transient failures,
- `simulate=fail_permanent`: a failure that is not retried,
- `simulate=manual_required`: a manual-review result,
- `simulate=refuse_remove`: a removal refusal that needs manual review,
- `simulate=throw_exception`: the sanitized exception and log path,
- `simulate=secret_response`: redaction of response payloads,
- normal `increment`, `set`, `decrement`, `attach`, `detach`.

It never calls a remote server. Outside its guard it throws
`AddonModuleUnavailableException`, which the executor records as
`unsupported` rather than retrying.

## Panelica dedicated IPv4

The Panelica module fulfils one add-on: a single extra dedicated IPv4 address
on the service's Panelica account. Set the product add-on up as:

| Field | Value |
|---|---|
| Expected module | `panelica` |
| Operation | `increment` |
| Parameter | `dedicated_ipv4` |
| Value | `1` |
| Unit | empty |
| Apply automatically after payment | on |

Any other operation, parameter or value is refused. The service needs a
server and its Panelica user id; without them validation fails.

On apply the module reads `GET /v1/ip-addresses/available` and takes the first
address that is IPv4, not the primary address, not assigned to an account and
not already reserved by another add-on on the same server. It records the
address under `service.module_data['dedicated_ipv4']['executions']` before it
writes to the panel, so a retry reuses the same address instead of taking
another. It then adds the address to the account with
`PATCH /v1/accounts/{id}` (`ip_address_ids`: the account's addresses plus the
new one) and reads the account back to confirm it. When no address is free,
the execution waits for a retry. Applies and removals on one server run one at
a time; one that cannot get its turn within 10 seconds waits for a retry.

On removal the module takes back only the address recorded for the applied
add-on. It leaves the primary address, an address now assigned to another
account, an address another add-on still records, and an add-on with no
recorded address for manual review. One case is not sent to manual review: when
the apply this removal undoes never completed (it failed, or was still waiting
for a retry, for example because no address was free) and no address is
recorded, nothing was assigned, so the removal completes with *No address was
assigned for this add-on, so there is nothing to remove.* It never deletes the IP address from the
panel. An answer from the panel without the expected address list is treated
as a failure, not as an empty list.

## Example executor use

```php
$executor = app(\App\Services\Addons\AddonExecutionService::class);

$execution = $executor->enqueueApply($serviceAddon, 'manual');
$executor->execute($execution);

// Later, after a completed apply:
$removal = $executor->enqueueRemoval($serviceAddon, 'cancelled');
$executor->execute($removal);
```

`enqueueApply()` returns `null` when fulfilment is disabled or the add-on has
no snapshot. `enqueueRemoval()` returns `null` when the add-on has no completed
apply (or none is passed in) or no configuration; it still records the removal
while fulfilment is disabled, without running it.

## Not included yet

- `applyAddon()` / `removeAddon()` in the other server modules (Proxmox,
  cPanel and the others), and Panelica add-ons other than a dedicated IPv4
  address,
- expiry scheduling for fixed-term add-ons.
