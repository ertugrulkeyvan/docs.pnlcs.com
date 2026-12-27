---
sources:
  - app/Services/Module/ModulePlatformReport.php
  - app/Console/Commands/ModuleMigrationStatusCommand.php
  - app/Console/Commands/ModuleConfigMigrateCommand.php
  - app/Services/Module/ModuleConfigService.php
  - app/Http/Controllers/Admin/ModuleController.php
  - resources/views/admin/config/module-platform.blade.php
  - app/Http/Controllers/Admin/ConfigController.php
  - resources/views/admin/config/servers.blade.php
  - resources/views/admin/products/edit.blade.php
  - modules/Servers/
  - modules/Servers/Proxmox/ProxmoxModule.php
  - modules/Servers/Panelica/PanelicaModule.php
  - modules/Servers/HestiaCP/HestiaCPModule.php
  - modules/Servers/AbstractServerModule.php
  - modules/Registrars/
  - modules/Ssl/GoGetSSL/GoGetSslModule.php
  - modules/Gateways/Stripe/StripeModule.php
  - app/Contracts/ModuleManifestInterface.php
  - app/Services/Module/ModuleManifestResolver.php
  - app/Services/Module/ModuleUsage.php
  - app/Console/Commands/UsagePollingCommand.php
---

# Module migration

This page is about moving existing modules, mainly the built-in ones, from
their own settings forms (the "legacy path") to the
[module platform](modules-platform.md). Built-in or discovered, legacy or
platform: all four combinations work side by side. Moving a module changes
only how its settings are declared and stored, never what the module does.

## Status

`php artisan module:migration-status` shows where each module stands; the same
report is on **Setup → Module platform** in the admin area. Where the built-in
modules stand:

| Modules | Now | What is on the platform |
|---|---|---|
| proxmox | platform | its server settings (node, pool, VM id range, backup storage, capacity alert, cloud-init vendor file, IPv4 pool, TLS check) as `server` fields with a cross-field check in `validateConfig()`, and its product card as a `ModuleProductPanelInterface` card |
| panelica | platform | its server TLS switch as a `server` field, and its product card as a `ModuleProductPanelInterface` card |
| cpanel, plesk, directadmin, hestiacp, aapanel | platform | one `server` field, **Check the panel's TLS certificate**, off by default. The credentials stay in the standard server fields (`kind` `none`), so the usual credential checks apply |
| vultr, custom, panelicalicense | legacy | no settings: they use only the standard server fields, or none |
| all registrars | platform | their settings in the `registrar` scope; `manual` has none, so its schema is empty |
| gogetssl | platform | its settings in the `ssl` scope |
| stripe | platform | its settings in the `gateway` scope |
| the other gateways | legacy | they describe their form with `getConfigFields()` |

The settings kept their names and storage: Proxmox server settings are still
in `servers.settings`, and the Proxmox and Panelica product cards still save
their values as top-level keys of `config_options`. Registrar, SSL and Stripe
settings stay in their own tables under the same names. Nothing already saved
needs a migration.

Several built-in server modules list fields in `getConfigFields()` that the server
form never shows; they read the standard `username`, `password` and
`access_hash` columns of the server. Such a module needs no platform schema
until it gains a setting that is not one of those standard fields. Declaring
one anyway would duplicate the credentials, so it is deliberately not done.

### On the module manifest

*Platform* and *legacy* above are only about **settings**. A module can also
declare its server form, its option sources and its usage figures on the
[module manifest](modules-platform.md#the-module-manifest), and a module listed
as *legacy* may well do so (Vultr does). The report shows this in a column of its
own, **Manifest declares**. Where the built-in server modules stand:

| Modules | Server-form profile | Usage |
|---|---|---|
| hestiacp, cpanel, plesk, directadmin, panelica, proxmox, aapanel, vultr | on the manifest | on the manifest (`UsageProvider`), read by the hourly poll in place of `usageUpdate()` ([what each reports](modules-platform.md#usage-metrics)) |
| custom | none: the generic server form | none |
| panelicalicense | none: it has no server record | none |

The server form's own table of types now holds only the generic entry and
CyberPanel, a type from older installations that has no module. cPanel also
gives the port customers sign in on there (`clientPanelPort`, 2083).

The older `ModuleServerFormInterface`, `ModuleOptionSourceInterface` and
`ModuleUsageInterface` are deprecated and to be removed in PNLCS 2.0. Of the
built-in modules only the HRD and OVH registrars still use one of them: they name
the method that fills their contact field select through
`ModuleOptionSourceInterface`, and the report shows it as *Option lists*.

## Waves

The order the PNLCS maintainers plan to move modules in. A new third-party
module can use the platform from the start.

| Wave | Modules | Change |
|---|---|---|
| W1 | custom, aapanel, plesk, directadmin, hestiacp, cpanel, vultr | standard fields; no schema needed unless a module-specific setting appears. All but custom and vultr moved for the certificate check |
| W2 | proxmox | server settings and product card (done) |
| W3 | panelica | server TLS switch and product card (done) |
| W4 | gateways | `gateway` scope, with every payment case working as before ahead of the switch (done for stripe) |
| W5 | registrars, SSL modules | `registrar` / `ssl` scope (done) |
| W6 | addons, widgets, reports | addon settings and capabilities |
| W7 | built-in server modules | the module manifest, one capability at a time: server-form profile (done for all eight that have a server form of their own), usage (done for the same eight), option sources |

## Mechanism

- A module declares its fields in `configSchema()`; from then on PNLCS draws
  and stores them.
- For product settings, PNLCS keeps reading an old top-level value of the
  same name in `config_options` (see [Scopes](modules-platform.md#scopes)).
  The fallback has no end date.
- `php artisan module:migrate-config <name>` (a dry run) and `--apply`, which
  copies those old product values into `config_options['modules'][<name>]` and
  leaves the old keys in place.
- There is no mode that runs the old and the new form side by side; the test
  below stands in for it.

A module is not switched to the platform without a test showing that both paths
give the same fields, the same validation, the same stored values and the same
calls to the remote system.

## Moving a capability to the manifest

The manifest needs no migration steps and no stored data changes. For each
capability:

1. Implement `ModuleManifestInterface` and return the member from
   `manifest()`: a `ServerFormProfile`, the list of option sources, or a
   `UsageProvider`.
2. Remove the older interface for that capability in the same change, or keep
   it: while both are there the manifest's member is the one used.
3. For usage, move the reading out of `usageUpdate()` into `snapshot()`. Once
   the manifest names a provider, the hourly poll no longer calls
   `usageUpdate()` for that module, so name the `legacy_used` /
   `legacy_limit` columns on the metrics to keep `disk_usage`, `disk_limit`,
   `bw_usage` and `bw_limit` filled.
4. Check with `php artisan module:check` and a test that compares the old and
   the new answer (`tests/Feature/ModuleManifestTest.php` and the
   `*UsageProviderTest.php` tests of the built-ins show how).

## Adding a module-specific setting to a built-in

For PNLCS contributors:

1. Implement `ModuleConfigProviderInterface` on the module and add the field
   to `configSchema('server')` or `configSchema('product')`.
2. If a Blade block in the core draws that setting today, remove it in the
   same change; the platform now draws the declared field.
3. When a rule spans several fields (a maximum above a minimum, say),
   implement `ModuleValidationInterface` and check it in `validateConfig()`.
4. Check with `php artisan module:check`, the module's own tests and the core
   test suite.
