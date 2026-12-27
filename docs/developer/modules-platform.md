---
sources:
  - app/Contracts/ModuleConfigProviderInterface.php
  - app/Contracts/ModuleValidationInterface.php
  - app/Contracts/ModuleCapabilitiesInterface.php
  - app/Contracts/ModuleAdminPanelInterface.php
  - app/Contracts/ModuleClientAreaInterface.php
  - app/Contracts/ModuleLifecycleInterface.php
  - app/Contracts/ModuleProductPanelInterface.php
  - app/Contracts/ModuleOptionSourceInterface.php
  - app/Contracts/ModuleServerFormInterface.php
  - app/Contracts/ModuleManifestInterface.php
  - app/Contracts/UsageProvider.php
  - app/Contracts/ModuleUsageInterface.php
  - app/Support/Module/
  - app/Services/Module/ModuleConfigService.php
  - app/Services/Module/ModuleOptionsResolver.php
  - app/Services/Module/ModuleManifestResolver.php
  - app/Services/Module/ModuleUsage.php
  - app/Services/Module/ModuleRegistry.php
  - app/Services/Module/ModuleChecker.php
  - app/Services/Module/ModulePlatformReport.php
  - app/Services/Module/ModuleScreens.php
  - app/Services/ProvisioningService.php
  - app/Models/ModuleCredential.php
  - app/Models/Server.php
  - app/Console/Commands/ModuleCheckCommand.php
  - app/Console/Commands/ModuleConfigMigrateCommand.php
  - app/Console/Commands/ModuleMigrationStatusCommand.php
  - app/Console/Commands/ModuleQueueProcessCommand.php
  - app/Console/Commands/UsagePollingCommand.php
  - app/Http/Controllers/Client/ServiceController.php
  - app/Mail/ServiceWelcomeMail.php
  - app/Support/ModuleSettings.php
  - resources/views/client/services/show.blade.php
  - resources/views/admin/services/show.blade.php
  - app/Models/ServiceUsageMetric.php
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Http/Controllers/Admin/ProductController.php
  - app/Http/Controllers/Admin/ModuleController.php
  - resources/views/admin/config/partials/module-fields.blade.php
  - resources/views/admin/config/partials/module-credential-fields.blade.php
  - resources/views/admin/config/servers.blade.php
  - resources/views/admin/config/module-platform.blade.php
  - resources/views/admin/config/gateways.blade.php
  - resources/views/admin/config/registrars.blade.php
  - resources/views/admin/config/ssl-modules.blade.php
  - resources/views/admin/products/edit.blade.php
  - resources/views/admin/products/create.blade.php
  - modules/Servers/Proxmox/ProxmoxModule.php
  - modules/Servers/Panelica/PanelicaModule.php
  - modules/Servers/HestiaCP/HestiaCPModule.php
  - modules/Servers/CPanel/CPanelModule.php
  - modules/Servers/Plesk/PleskModule.php
  - modules/Servers/DirectAdmin/DirectAdminModule.php
  - modules/Servers/AaPanel/AaPanelModule.php
  - modules/Servers/Vultr/VultrModule.php
  - modules/Servers/AbstractServerModule.php
  - modules/Registrars/
  - modules/Ssl/GoGetSSL/GoGetSslModule.php
  - modules/Gateways/Stripe/StripeModule.php
  - database/migrations/2026_12_01_000001_create_module_credentials_table.php
  - database/migrations/2026_12_01_000002_add_lease_to_module_queue_table.php
  - tests/Fixtures/AcmeCloud/AcmeCloudModule.php
  - tests/Feature/AcmeCloudContractTest.php
  - tests/Feature/ModuleManifestTest.php
---

# Module platform

PNLCS finds third-party modules by their manifest,
`modules/<Type>/<Name>/pnlcs.json` (see [Writing a module](modules.md)). On top
of that, a module can **declare** the settings and secrets it needs instead of
relying on forms built into the core: PNLCS then draws the fields, validates
what staff enter, stores it and keeps secrets encrypted. A module never edits
the core.

Everything on this page is optional. A module that implements none of these
interfaces keeps working exactly as before (the "legacy path").

**What works today.** The platform draws the **server** settings (on **Setup →
Servers**) and **product** settings (on the new product form and the product's
edit page) of server modules, and the settings of **gateway**, **registrar** and
**SSL** modules on their own pages. The other scopes and some interface methods
are already defined and checked by `module:check`, but nothing in PNLCS reads
them yet; each section below says which. Of the built-in modules, all
registrars, GoGetSSL, Stripe and seven server modules declare their settings
this way ([the list](modules-migration.md#status)).

A server module can also answer on one
[module manifest](#the-module-manifest) for four more things: which standard
fields the server form shows for its type, which of its methods may fill a
select, the usage figures it reports, and the port customers sign in on. The
eight built-in modules with a server form of their own describe that form and
report their usage there.

The fictional reference module is `tests/Fixtures/AcmeCloud/AcmeCloudModule.php`;
it implements the settings, capabilities, staff and customer section and
lifecycle interfaces and is used by the conformance test. The manifest is
exercised by `tests/Feature/ModuleManifestTest.php`.

## Principles

- **Declarative.** The module describes data; PNLCS draws the form, validates
  it, stores the values and encrypts the secrets.
- **No core edits per module.** Discovery, interfaces and the generic form
  partials only.
- **Backward compatible.** A module without the new interfaces keeps the
  form, settings and credential fields it had before.
- **Secrets apart.** Secrets are declared as credentials, stored encrypted and
  never filled back into a form.
- **Safe to retry.** A module can say whether a failure is worth retrying and
  when; the retry queue claims each row so two workers never run it twice.

## Contracts

All interfaces are in `app/Contracts/`.

| Interface | Methods | Used by PNLCS today |
|---|---|---|
| `ModuleConfigProviderInterface` | `configSchema(string $scope): array`, `credentialRequirement(): array` | Yes: the `server` and `product` scopes and the credentials for server modules, and the `gateway`, `registrar` and `ssl` scopes for those types |
| `ModuleValidationInterface` | `validateConfig(string $scope, array $values, array $existing = []): array` (field => message) | Yes: called after the schema rules on the server, product, gateway and registrar forms (not on the SSL one); the first message is shown |
| `ModuleCapabilitiesInterface` | `capabilities(): array` (a list of strings) | Only listed on **Setup → Module platform**; no feature is switched on by it yet |
| `ModuleAdminPanelInterface` | `adminAreaPanel(Service)`, `adminActions(?Service)`, `adminServiceFields(Service)`, `saveAdminServiceFields(Service, array)` | `adminAreaPanel` draws the section on the staff service page and `adminActions` gives its buttons (in place of `adminAreaPanel()` / `customFunctions()` found by name). `adminServiceFields` and `saveAdminServiceFields` are not called yet |
| `ModuleClientAreaInterface` | `clientAreaPanel(Service)` | Yes: the section on the customer's service page |
| `ModuleLifecycleInterface` | `install()`, `upgrade(string $fromVersion)`, `uninstall(bool $keepData)` | Not called yet |
| `ModuleProductPanelInterface` | `productPanel(Product)`, `productPanelAppliesTo(string $serverType)`, `validateProductPanel(array $input, ?Product)`, `saveProductPanel(Product, array $input)` | Yes, on the product's edit page |
| `ModuleManifestInterface` | `manifest(): ModuleManifest` | Yes: the server-form profile, the option sources, the usage provider and the customer panel port are read from it ([The module manifest](#the-module-manifest)). Its `settingsSchema` member is not read yet |
| `UsageProvider` | `metrics(): array`, `snapshot(Service): array` | Yes, when the manifest names it: the hourly usage poll and the customer's live-usage request ([Usage metrics](#usage-metrics)) |
| `ModuleOptionSourceInterface` | `optionSources(): array` (a list of method names) | Yes, but deprecated. For a module whose manifest lists no option sources: the only methods a field's `options_source` may name ([Dynamic options](#dynamic-options)) |
| `ModuleServerFormInterface` | `serverFormProfile(): array` | Yes, but deprecated. For a module whose manifest gives no server-form profile: which standard fields the server form shows for the module's type ([The standard server fields](#the-standard-server-fields)) |
| `ModuleUsageInterface` | `usageMetrics(): array`, `usageSnapshot(Service): array` | Yes, but deprecated: the older way to report usage, kept until PNLCS 2.0 and read as a `UsageProvider` ([Usage metrics](#usage-metrics)) |

Without `ModuleAdminPanelInterface` / `ModuleClientAreaInterface`, PNLCS still
looks for methods of the same names, as described in
[Writing a module → Optional capabilities](modules.md#optional-capabilities).
The API's `modulecustom` call still runs only methods listed by
`customFunctions()`, so a module that wants its staff buttons in the API too
keeps that method.

**A product card of your own.** A module whose product settings are more than
a list of fields (an image picker, plans read live from the panel) implements
`ModuleProductPanelInterface` instead of declaring `product` fields:

- `productPanel()` returns the card's HTML. Every such card is printed on the
  product's edit page, for every product, so the card must show and hide
  itself with the **Server module** select (its own script).
- `productPanelAppliesTo()` says for which server types the card's input is
  validated and saved; the value is the product's server module name, or `ssl`
  for an SSL product. A card can apply to more than its own module.
- On **Save**, PNLCS calls `validateProductPanel()` of each card that applies;
  any error stops the save and is shown on the form. Then it calls
  `saveProductPanel()` with the whole request input.
- Cards appear on the edit page only, not on the **new product** form, and are
  saved only when an existing product is saved.

The Proxmox VE and Panelica product cards are built this way, in their
modules. The Panelica card applies to Panelica products and also to products
with no module or the **Custom** module.

The interface for each module type stays the same: `ServerModuleInterface`,
`GatewayModuleInterface`, `RegistrarModuleInterface`, `SslModuleInterface`,
`AddonModuleInterface`.

## The module manifest

`ModuleManifestInterface` is one place for a module to say what it can do. (It
is a PHP interface, not the `pnlcs.json` file, which is the module's
[manifest file](#manifest).) Its
only method returns an `App\Support\Module\ModuleManifest`, a small value with
five optional members:

```php
use App\Contracts\ModuleManifestInterface;
use App\Support\Module\ModuleManifest;
use App\Support\Module\ServerFormProfile;

class AcmeCloudModule extends AbstractServerModule implements ModuleManifestInterface
{
    public function manifest(): ModuleManifest
    {
        return new ModuleManifest(
            serverForm: new ServerFormProfile(username: false, passwordLabel: 'API Key', port: 443),
            optionSources: ['listRegions'],
            usage: new AcmeCloudUsage,       // an App\Contracts\UsageProvider
            clientPanelPort: 8444,           // only when customers use another port
        );
    }
}
```

| Member | What it declares | Read by PNLCS today |
|---|---|---|
| `serverForm` | a `ServerFormProfile`: the standard fields of the server form ([The standard server fields](#the-standard-server-fields)) | yes |
| `optionSources` | the methods a field's `options_source` may name ([Dynamic options](#dynamic-options)) | yes |
| `usage` | a `UsageProvider` ([Usage metrics](#usage-metrics)) | yes |
| `clientPanelPort` | the port customers sign in to the panel on, for a panel that serves them on another port than the one the module talks to (cPanel: 2083 beside WHM's 2087) | yes: the panel link in the welcome email uses it. Left out, or outside 1 to 65535, the link has the server's own port |
| `settingsSchema` | a name for the module's settings schema (a class name or a key) | not yet: it is kept on the manifest and nothing uses it. Settings are still declared with `configSchema()` |

**The older interfaces keep working.** PNLCS reads these three capabilities
through `App\Services\Module\ModuleManifestResolver`, which builds one manifest
for a module whichever way it declares them:

- A member the manifest gives is used. For a member it leaves out, the older
  interface answers if the module implements it: `ModuleServerFormInterface`
  for the server form, `ModuleOptionSourceInterface` for the option sources,
  `ModuleUsageInterface` for usage (or the module itself, when it implements
  `UsageProvider` without naming itself on the manifest).
- So a module can move one capability at a time, and a module written for
  PNLCS 1.35 needs no change.
- A `manifest()` that throws, or returns something else, counts as no
  manifest: the older interfaces answer, and `module:check` reports it. An
  older declaration that throws counts as not declared. Neither breaks a form.

`ModuleServerFormInterface`, `ModuleOptionSourceInterface` and
`ModuleUsageInterface` are deprecated: they work in every 1.x version and are to
be removed in PNLCS 2.0. New code uses the manifest.

Declaring settings (`ModuleConfigProviderInterface`), capabilities, the staff
and customer sections and the product card are not part of the manifest; they
keep their own interfaces. **Setup → Module platform** and
`module:migration-status` show both: *Platform* or *Legacy* says only whether the
module implements `ModuleConfigProviderInterface`, and the **Manifest declares**
column lists what is on its manifest ([Commands](#commands)).

Why the manifest has this shape is recorded in
[ADR 0001](adr/0001-module-manifest.md).

## Scopes

`configSchema($scope)` is asked once per scope. Return the fields for the
scopes you use and an empty array for the others.

| Scope | Where the values live | Secret fields allowed | Read by PNLCS today |
|---|---|---|---|
| `server` | `servers.settings` (JSON) | no: declare them as credentials | yes (server modules) |
| `product` | `products.config_options['modules'][<module name>]` | no: declare them as credentials | yes (server modules) |
| `gateway` | `gateway_settings`, encrypted | yes | yes |
| `registrar` | `registrar_settings`, encrypted | yes | yes |
| `ssl` | `ssl_module_settings`, encrypted | yes | yes |
| `service` | — | no | not yet |
| `addon`, `global` | — | yes | not yet |

A secret field (type `password` or `secret`, or `'secret' => true`) in a scope
that does not allow it makes the whole schema invalid.

Product values are kept under the module's own name, so two modules cannot
overwrite each other's keys. When a namespaced value is missing, PNLCS falls
back to a top-level key of the same name in `config_options` (where values
written before the platform live), both on the form and in
`ModuleConfigService::productValues()`.
`php artisan module:migrate-config <name> --apply` copies those values into
the namespace.

**Reading the values in your module.** Server settings:
`$server->settings['endpoint']`. Product settings:
`app(\App\Services\Module\ModuleConfigService::class)->productValues($product, 'acmecloud')`,
which includes the fallback above.

**Where the fields appear.** Server fields: in a block titled with the
module's name on the **Add server** and edit forms under **Setup → Servers**,
shown when that **Server Type** is chosen. Product fields: in a card
titled with the module's name and *Module settings* on the product's edit
page, shown when that **Server module** is chosen (not for SSL products). The
**new product** form shows the same card for the chosen module, so a
`required` product field can be filled in when the product is created; the
cards of other modules are not sent.

### Gateway, registrar and SSL settings

A gateway, registrar or SSL module that returns fields for its own scope gets
them on its card under **Setup → Payment Gateways**, **Setup → Domain
Registrars** or **Setup → SSL Modules**. With no fields, or a schema that is not
valid, PNLCS draws `getConfigFields()` as before. Values are stored under the
field names either way, so moving a module changes nothing that was saved.

```php
public function configSchema(string $scope): array
{
    if ($scope !== 'registrar') {
        return [];
    }

    return [
        ['name' => 'api_key', 'label' => 'API Key', 'type' => 'password', 'required' => true],
        ['name' => 'sandbox', 'label' => 'Sandbox', 'type' => 'bool', 'default' => '0'],
    ];
}

public function credentialRequirement(): array
{
    return ['kind' => 'none', 'required' => false, 'fields' => []];
}
```

These three forms are simpler than the server and product ones:

- Declare secrets as `password` fields. They are never printed back, and a blank
  save keeps the stored value. `credentialRequirement()` is not used here.
- `text`, `password`, `textarea`, `select` and `bool` have an input of their own.
  The other types are drawn as a text box and still validated. `multiselect`
  does not work, and `read_only` and `placeholder` have no effect.
- `description` is shown for gateways and SSL modules, not for registrars. Labels
  are translated for registrars only; for the other two, pass the label through
  `__()` yourself.
- **Required fields.** A registrar is saved without them only while **Enable
  registrar** is not ticked. An SSL module is always refused without them. A
  gateway can be saved half-filled, but is not offered at checkout until they all
  have a value.
- Every value is stored as text; a `bool` is `1` or `0`.
- Keep `getConfigFields()` with the same names, `required` marks and `password`
  types: the API's module configuration calls, the domain sync and the registrar
  balance check still read it.

## Schema fields

```php
[
    'name' => 'limits.quota_bytes',   // letters, digits, _ . -, at most 64 characters
    'label' => 'acmecloud::fields.quota',  // a translation key or plain text
    'type' => 'bytes',
    'default' => null,
    'required' => true,
    'rules' => ['min:0'],             // extra Laravel validation rules
    'options' => ['eu' => 'Europe'],  // select / multiselect, at most 200
    'visible_if' => ['field' => 'mode', 'equals' => 'live'],  // or 'in' => [...]
    'description' => '...',           // shown under the field
    'placeholder' => '...',           // text fields only
    'order' => 10,
    'read_only' => false,
]
```

Types: `text`, `textarea`, `int`, `integer`, `bool`, `boolean`, `select`,
`multiselect`, `url`, `email`, `bytes`, `date`, `password`, `secret`. `int`,
`integer` and `bytes` must be whole numbers (`bytes` at least 0 on the form);
`url`, `email`, `date` and `select` are checked as such. A schema may declare
at most 64 fields, and names must be unique.

- **Labels and descriptions are translated.** PNLCS passes `label` and
  `description` through `__()` when it draws the field, so you can give a
  translation key (`'acmecloud::fields.quota'`) or plain text, which is shown
  unchanged. Option labels and the `placeholder` are printed as given.
- `group` is accepted but not used yet: fields are not grouped.
- `options_source` names a method of the module that returns the options; see
  [Dynamic options](#dynamic-options).
- `visible_if` decides whether a field is validated and stored, judged against
  the stored values and the fields before it; the form does not hide the
  field.
- `read_only` shows the field read-only (a disabled checkbox or select) and
  never takes its value from the form: whatever is posted for it is ignored
  and the stored value stays. On a new record nothing is stored for it.
- Fields are sorted by `order`, then by their place in the list.

On save PNLCS validates the form, keeps only the declared fields and converts
each value to its type (whole number, true/false, list). An unticked
checkbox is stored as `false`.

**Dotted names.** A name like `limits.quota_bytes` is read from either a flat
key or a nested array. Product values are stored nested
(`['limits' => ['quota_bytes' => …]]`); server settings are stored under the
flat key `limits.quota_bytes`.

**Required fields.** A required field the form did not send at all is
satisfied by a stored value; one the form sent empty is an attempt to clear it
and is refused. An optional field sent empty is stored as empty.

### Dynamic options

A `select` or `multiselect` field can take its options from the module, for
example plans or regions read live from the panel:

```php
class AcmeCloudModule extends AbstractServerModule implements
    ModuleConfigProviderInterface, ModuleManifestInterface
{
    public function manifest(): ModuleManifest
    {
        return new ModuleManifest(optionSources: ['listRegions']);
    }

    public function listRegions(): array
    {
        return ['eu' => 'Europe', 'us' => 'United States'];
    }
}

// in configSchema()
['name' => 'region', 'label' => 'Region', 'type' => 'select', 'options_source' => 'listRegions']
```

- The method must be listed in the manifest's `optionSources`, or by
  `optionSources()` of the deprecated `ModuleOptionSourceInterface` when the
  manifest lists none, and must be public, not static and take no required arguments. Otherwise PNLCS does not call it,
  logs a warning and keeps the field's static `options`.
- It returns `[value => label]`. Empty values and labels are dropped, and at
  most 200 options are kept. They are added to the field's static `options`.
- PNLCS calls it when it draws the form and again when it validates, so the
  value saved must be in the list. The answer is cached for 5 minutes for each
  module and scope; an empty answer, or an exception, is cached for 30
  seconds and the static options stay.
- The value already stored is always added to the list, so a value the panel
  no longer returns is not lost.
- A `select` whose list is empty (the panel cannot be reached and there are no
  static options) accepts any value instead of refusing every save.
- Artisan commands, `module:check` among them, never call it.

A schema that does not pass these checks is not used: PNLCS logs
`Module config schema is invalid` and the module stays on its legacy form.
Run `php artisan module:check` to see why.

## Credentials

Secrets are declared apart from ordinary settings:

```php
public function credentialRequirement(): array
{
    return [
        'kind' => 'api_key',            // api_key, bearer, token, username_password, none, custom
        'required' => true,
        'label' => 'AcmeCloud keys',    // heading over the stored fields
        'fields' => [
            ['key' => 'api_key', 'label' => 'API Key', 'column' => 'password'],
            ['key' => 'signing_secret', 'label' => 'Signing secret'],  // no column: kept in module_credentials
        ],
    ];
}
```

Each field either maps to a column of the server record (`username`,
`password` or `access_hash`) or, without `column`, is kept in the
`module_credentials` table. `password`, `access_hash` and `module_credentials`
values are stored encrypted; `username` is not, so do not map a secret to it.

- A field mapped to a column uses the server form's own input for that column
  (**Username**, **Password**/**API Key**, **Access Hash**); PNLCS adds no input
  for it.
- A field without a column gets a password input of its own on the server
  form. Left blank, it keeps the stored value; there is no way to clear it
  from the form.
- Every field is required unless it says `'required' => false` (or the whole
  declaration says `'required' => false`). Required fields are checked only
  while the server is **Active**.
- `kind` `none` means "no platform credentials": the module keeps the usual
  credential checks of the server form. Any other kind replaces them.
- Keys: letters, digits, `_ . -`, at most 32 characters.
- The heading `label` and the field labels are passed through `__()`, like
  schema labels.
- A `credentialRequirement()` that throws, or returns something invalid, is
  logged (`Module credential declaration is invalid`) and treated like `none`:
  the usual credential checks of the server form apply.

Read a stored field with
`app(\App\Support\Module\ModuleCredentialStore::class)->get('server', $server->id, 'acmecloud', 'signing_secret')`,
and a mapped one from the server record (`$server->password`).

When a server is deleted, its rows in `module_credentials` are deleted with
it.

PNLCS never writes a stored secret back into a form. It does not filter your
module's own log lines or messages, so keep secrets out of them.

### The standard server fields

The server form always has the standard **Username**, **Password**/**API
Key**, **Access Hash** and nameserver fields. A module says which of them its
type uses, and how they are labelled, with a `ServerFormProfile` on its
[manifest](#the-module-manifest):

```php
public function manifest(): ModuleManifest
{
    return new ModuleManifest(serverForm: new ServerFormProfile(
        username: false,              // hide the Username field
        accessHash: false,            // hide the Access Hash field
        nameservers: false,           // hide the nameserver fields
        passwordLabel: 'API Key',
        passwordPlaceholder: 'From AcmeCloud → API',
        hint: 'Create the key under <strong>API</strong>.',  // HTML, at the top of the Add server form
        port: 443,                    // filled in when the type is chosen
    ));
}
```

| `ServerFormProfile` | Key in `serverFormProfile()` | Meaning |
|---|---|---|
| `username` | `username` | show the **Username** field |
| `accessHash` | `access_hash` | show the **Access Hash** field |
| `nameservers` | `nameservers` | show the nameserver fields |
| `usernameLabel`, `usernamePlaceholder` | `username_label`, `username_placeholder` | label and placeholder of the Username field |
| `passwordLabel`, `passwordPlaceholder` | `password_label`, `password_placeholder` | label and placeholder of the Password field |
| `hashLabel`, `hashPlaceholder` | `hash_label`, `hash_placeholder` | label and placeholder of the Access Hash field |
| `hint` | `hint` | help text for the type, printed as HTML at the top of the **Add server** form |
| `port` | `port` | the port filled in when the type is chosen, as long as staff have not typed one |

A module that implements the deprecated `ModuleServerFormInterface` instead returns the same
profile as an array, with the keys of the second column; it is used when the
manifest gives no profile.

- **The profile is laid over the defaults.** Name only what your type
  changes; a key you leave out keeps the generic value: all three fields
  shown, **Password / API Token**, **Access Hash / API Key**, no hint, port
  8443. To hide a field, say `false`.
- The labels and the hint are printed as the module returns them; translate
  them in the module (`__('acmecloud::server.api_key')`) if you need to.
- `port` fills in the form, and the **Test** button uses it for a server saved
  without a port. A type that declares none is tested on port 22, unless it is
  one PNLCS knows.
- A profile that throws is ignored. The profile is read for switched-off
  modules too, so a server whose module was switched off still shows the
  right fields when it is edited.

Eight built-in server modules declare their profile this way: Panelica,
Proxmox VE, HestiaCP, cPanel/WHM, Plesk, DirectAdmin, aaPanel and Vultr. The
Custom module uses the generic form, and Panelica Licenses has no server
record.

## Usage metrics

A server module can declare the figures it reports for a service (disk,
bandwidth, mailboxes, anything it can count) instead of writing the disk and
bandwidth columns itself in `usageUpdate()`. It gives PNLCS a
`App\Contracts\UsageProvider` on its [manifest](#the-module-manifest); the
module class can be its own provider (`usage: $this`).

```php
public function metrics(): array      // the declaration: no network calls here
{
    return [
        ['key' => 'disk', 'label' => 'client.services.disk_usage', 'unit' => 'bytes',
         'icon' => 'fa-hard-drive', 'icon_client' => 'ri-hard-drive-2-line',
         'legacy_used' => 'disk_usage', 'legacy_limit' => 'disk_limit'],
        ['key' => 'mailboxes', 'label' => 'Mailboxes', 'unit' => 'count'],
    ];
}

public function snapshot(Service $service): array   // the reading: asks the server
{
    return [
        'disk' => ['used' => 5368709120, 'limit' => 10737418240],   // bytes
        'mailboxes' => ['used' => 12, 'limit' => null],             // null: no limit
    ];
}
```

**`metrics()`** says what is reported. PNLCS calls it while pages are drawn,
so it must not contact the server.

| Key | Meaning |
|---|---|
| `key` | required; letters, digits, `_ . -`, at most 64 characters. A repeated key is dropped |
| `label` | a translation key or plain text; the key is shown when there is none |
| `unit` | `bytes`, `count` or `percent`; anything else counts as `count`. A `bytes` metric is drawn as a bar, the others as plain numbers |
| `icon` | Font Awesome class for the staff page (`fa-hard-drive`); `fa-chart-bar` when left out |
| `icon_client` | Remix Icon class for the client area (`ri-hard-drive-2-line`). Without it, `icon` is used when it starts with `ri-`, otherwise `ri-bar-chart-line` |
| `order` | position; the place in the list when left out |
| `legacy_used`, `legacy_limit` | also write the value into this column of the service: one of `disk_usage`, `disk_limit`, `bw_usage`, `bw_limit`, nothing else. These are the columns the rest of PNLCS reads for disk and bandwidth |

At most 12 metrics are kept.

**`snapshot()`** reads the current values of one service and returns
`key => ['used' => …, 'limit' => …]`. Only two things call it: the hourly
usage poll and the customer's live-usage request.

- Values are kept as whole numbers: a fraction is rounded to the nearest one
  (99.6 becomes 100). A value that is not a number is stored
  as unknown and shown as a dash; a `limit` of `null` or 0 is shown as no
  limit.
- A metric the snapshot leaves out keeps its last stored value.
- An empty array (or an exception) means the service could not be read:
  nothing is written for it and the poll counts one error. Return it for an
  account the server does not list, rather than zeros.

**The hourly poll** (`php artisan pnlcs:usage-polling`) goes through every
active server. For a module with a usage provider it calls `snapshot()` for
each **Active** service on the server and does **not** call the module's
`usageUpdate()`; read the server once and keep the answer if your panel can
list all accounts in one call. The result is kept in the
`service_usage_metrics` table, one row per service and metric (the latest
reading, not a history). A `legacy_used` / `legacy_limit` column is written
at the same time, a `bytes` value converted to megabytes; an unknown value
leaves the column as it is.

**Where it is shown.**

- Staff: the **Resource Usage** card on the service's admin page shows the
  stored metrics, bars for `bytes` and numbers for the rest.
- Customers: the service page asks for a fresh reading
  (`/client/services/<id>/usage`), which answers with the declared metrics,
  and draws one tile for each, bars for `bytes` and numbers for the rest. The
  tiles appear on an **Active** service that has a server, for every module
  with a usage provider.

The answer also has the keys older pages read, filled from metrics of the same
name: `disk` and `bandwidth`, `ram` (`bytes`), `cpu` (`percent`), and `counts`
from `domains`, `emails`, `ftp` and `databases` (`count`).

`ModuleUsageInterface` (`usageMetrics()`, `usageSnapshot(Service)`) is the
earlier form of the same thing, with the same arrays. PNLCS wraps it in
`App\Support\Module\LegacyUsageProvider` and treats it like any provider. It
is deprecated and to be removed in PNLCS 2.0; new code uses the manifest.

Eight built-in modules report this way:

| Module | Reports | How it reads |
|---|---|---|
| cPanel/WHM | disk, bandwidth | the server's account lists, kept for a minute and shared by the poll and the service pages |
| HestiaCP, aaPanel | disk, bandwidth | one account list per server per poll |
| Plesk | disk, bandwidth, without limits | one request per service |
| DirectAdmin | disk, bandwidth | two requests per service |
| Panelica | disk, bandwidth (no limit), the number of domains, mailboxes, FTP accounts and databases, and CPU and RAM when the panel offers them | up to three requests per service |
| Proxmox VE | disk, bandwidth | one list of guests per server per poll, and the month's traffic per guest |
| Vultr | the disk size of the plan, without a usage figure | one list of instances per server per poll |

## Results and retries

A server module's `create`, `suspend`, `unsuspend`, `terminate` and `renew`
return an array. Besides `success` and `message`, it may say how a failure
should be retried:

```php
[
    'success' => false,
    'message' => 'Rate limited',
    'data' => [],
    'retryable' => true,      // true, false, or leave it out
    'retry_after' => 120,     // seconds until the next try
    'error_code' => 'RATE_LIMIT',
]
```

`retryable`, `retry_after` and `error_code` may also be put inside `data`.
`App\Support\Module\ModuleResult` builds such an array (`ModuleResult::failure(…)->toArray()`).

- `retryable: false`: the action is not retried. It is marked failed at once and
  staff get one alert saying it needs attention.
- `retryable: true`: retried, up to the queue entry's attempt limit (5).
- Left out: PNLCS decides from the message, as before (some errors, such as
  no server module configured, are never retried). An exception your module
  throws is always judged this way.
- `retry_after`: the next try is that many seconds away instead of the usual
  5, 10, 20, 40 minutes. A negative value is ignored, and more than a day
  (86,400 seconds) counts as a day.
- `error_code`: kept on the queue entry and put in the alert; cut to 64
  characters.
- `diagnostics` is accepted but not stored or shown anywhere yet.

The retry queue (`php artisan pnlcs:module-queue`, run every five minutes)
claims each row before it runs it, for 15 minutes, so two workers never run
the same action.

## Manifest

```json
{
    "name": "acmecloud",
    "type": "server",
    "class": "Modules\\Servers\\AcmeCloud\\AcmeCloudModule",
    "provider": "Modules\\Servers\\AcmeCloud\\AcmeCloudServiceProvider",
    "version": "1.0.0",
    "requires": {
        "pnlcs": ">=1.35 <2",
        "contracts": ["config@1", "panel@1", "retry@1"]
    }
}
```

The keys are those described in [Writing a module](modules.md), plus
`requires.contracts`: the platform contracts the module relies on, from
`config@1`, `panel@1`, `retry@1` and `lifecycle@1`. Only `module:check` reads
it (an unknown name is reported); a module is not refused when it loads.
`module:check` also reports a `version` that is not like `1.0` or `1.0.0`
(optionally with a suffix such as `-beta`).

A manifest without `class` is skipped by discovery. A built-in module of the
same name always wins over a discovered one.

## Commands

| Command | Purpose |
|---|---|
| `php artisan module:check` | Check every manifest that names a class, and every registered server, gateway, registrar and SSL module: the manifest, the class and its interface, the provider, `version`, `requires.contracts`, every scope's schema, the credentials, `capabilities()` and `manifest()` (it must not throw, must return a `ModuleManifest`, and each option source must be a public, non-static method with no required arguments). Lists the problems and exits with an error when there are any |
| `php artisan module:check --type=server --name=acmecloud` | The same, listing one module's problems |
| `php artisan module:migration-status` | One line per module: type, name, source (`core` or `manifest`), `platform` or `legacy`, the number of declared fields per scope, and what the manifest declares. `--type=server` limits it to one type |
| `php artisan module:migrate-config acmecloud` | Dry run: lists the products of that module whose old top-level values are not yet in the namespace |
| `php artisan module:migrate-config acmecloud --apply` | Copies them into `config_options['modules'][<name>]`; the old keys stay. Only the product scope is supported |
| `php artisan pnlcs:module-queue` | Runs the due retries (`--id=` runs one entry now) |

`module:check` creates an instance of each module class to ask it for its
declarations; it does not load the module's service provider.

The same report as `module:migration-status` is in the admin area under
**Setup → Module platform** (also in the settings sidebar; it needs the
`manage_settings` permission). It lists the server, gateway, registrar and SSL
modules by type, each with its source (*Built-in* or *Manifest*), its
configuration (*Platform*, *Legacy*, or *Error* when the class cannot be
created), the number of fields per scope, what its
[module manifest](#the-module-manifest) declares, its capabilities and a
*Product card* badge when it implements `ModuleProductPanelInterface`. Addons
are not listed.

The **Manifest declares** column shows *Server form*, *Option lists*, *Usage* and
*Settings* (a `settingsSchema`); the command prints them as `form`, `options`,
`usage` and `settings`. A capability declared through one of the deprecated
interfaces counts too. `clientPanelPort` is not shown.

## Migration of existing modules

A built-in or a discovered module can each be on the legacy path or on the
platform, and all four combinations work side by side. Moving a module only
changes how its settings are declared and stored, never what it does. How the
built-in modules are being moved: [Moving a module to the platform](modules-migration.md).

## Testing a module

- Unit tests for the schema and pure logic.
- Feature tests with `Http::fake` for every outcome of each operation.
- `module:check` passing for the module (the conformance test runs the same
  check).
- For a module that moves from the legacy path: the same scenario through the
  old and new paths, compared.
- For queue behaviour: two workers on one queue row.

The reference module and its conformance test:
`tests/Fixtures/AcmeCloud/AcmeCloudModule.php`,
`tests/Feature/AcmeCloudContractTest.php`.
