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
---

# Module migration

This page is about moving existing modules, mainly the built-in ones, from
their own settings forms (the "legacy path") to the
[module platform](modules-platform.md). Built-in or discovered, legacy or
platform: all four combinations work side by side. Moving a module changes
only how its settings are declared and stored, never what the module does.

## Status

`php artisan module:migration-status` shows where each module stands; the same
report is on **Setup → Module platform** in the admin area. In PNLCS 1.35.0
no built-in module used the platform; since then three have moved, each in a
change of its own:

| Modules | Now | What is on the platform |
|---|---|---|
| proxmox | platform | its server settings (node, pool, VM id range, backup storage, capacity alert, cloud-init vendor file, IPv4 pool, TLS check) as `server` fields with a cross-field check in `validateConfig()`, and its product card as a `ModuleProductPanelInterface` card |
| panelica | platform | its server TLS switch as a `server` field, and its product card as a `ModuleProductPanelInterface` card |
| hestiacp | platform | nothing beyond the standard server fields: it declares an empty schema and `kind` `none` credentials, so the usual credential checks apply |
| cpanel, plesk, directadmin, aapanel, vultr, custom, panelicalicense | legacy | nothing needed: they use only the standard server fields |
| gateways, registrars, SSL modules | legacy | their own scopes, which PNLCS does not read yet |

The settings kept their names and storage: Proxmox server settings are still
in `servers.settings`, and the Proxmox and Panelica product cards still save
their values as top-level keys of `config_options`, so existing servers and
products need no migration.

Several built-in modules list fields in `getConfigFields()` that the server
form never shows; they read the standard `username`, `password` and
`access_hash` columns of the server. Such a module needs no platform schema
until it gains a setting that is not one of those standard fields. Declaring
one anyway would duplicate the credentials, so it is deliberately not done.

## Waves

The order the PNLCS maintainers plan to move modules in. A new third-party
module can use the platform from the start.

| Wave | Modules | Change |
|---|---|---|
| W1 | custom, aapanel, plesk, directadmin, hestiacp, cpanel, vultr | standard fields; no schema needed unless a module-specific setting appears (hestiacp moved anyway, with an empty schema) |
| W2 | proxmox | server settings and product card (done) |
| W3 | panelica | server TLS switch and product card (done) |
| W4 | gateways | `gateway` scope, with every payment case working as before ahead of the switch |
| W5 | registrars, SSL modules | `registrar` / `ssl` scope |
| W6 | addons, widgets, reports | addon settings and capabilities |

## Mechanism

The steps planned for each module are
`legacy → shadow → dual → new → legacy removed`:

- **shadow**: both forms are drawn and compared while the legacy one is used.
- **dual**: values are written to both places.
- **new**: the platform's form and storage are used.
- **legacy removed**: after two minor releases in which old values are still
  read as a fallback.

These are steps a maintainer takes by hand, one change at a time; PNLCS has no
setting for them. What the code does provide:

- For product settings, the fallback to old top-level values in
  `config_options` (see [Scopes](modules-platform.md#scopes)).
- `php artisan module:migrate-config <name>` (a dry run) and `--apply`, which
  copies those old product values into `config_options['modules'][<name>]` and
  leaves the old keys in place.

A module is not switched to the platform without a test showing that both paths
give the same fields, the same validation, the same stored values and the same
calls to the remote system.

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
