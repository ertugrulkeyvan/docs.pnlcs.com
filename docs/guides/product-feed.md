---
sources:
  - modules/Addons/ProductFeed/ProductFeedModule.php
  - modules/Addons/ProductFeed/routes.php
  - modules/Addons/ProductFeed/Http/Controllers/ProductFeedController.php
  - modules/Addons/ProductFeed/Services/ProductFeed.php
  - modules/Addons/ProductFeed/lang/en/addon.php
  - app/Providers/AddonServiceProvider.php
  - app/Services/ConfigOptionService.php
  - app/Services/AddonService.php
  - app/Models/Product.php
---

# Product Feed

The **Product Feed** addon publishes your store catalogue as JSON, so your website can show the same prices,
options and addons the order form charges, without copying them by hand.

## Turn it on

1. Go to **Setup → Add-ons**, press **Activate** next to **Product Feed**, then **Open**
   ([Modules](modules.md#add-ons)).
2. The page shows the feed address and the address of each published group.

The feed is at `https://<your PNLCS>/feed/products.json`. It needs no login: it shows only what anyone can already
see in the store. It exists only while the addon is active.

## What it contains

- `generated_at`: when the answer was built;
- `currency`: the code, prefix and suffix of your default currency;
- `groups`: the groups you publish, each with its name, slug, headline and tagline. A group with nothing to show
  is left out;
- in each group, its products that are neither hidden nor retired: name, slug, payment type, description (as
  written, in Markdown, and as HTML), whether tax applies, the order link, and the price and setup fee of each
  billing cycle the product is sold on;
- for each product, `priced_by_options`: `true` when the product is **Priced by its configurable options**, so that a
  price of 0 does not mean it is free;
- the product's configurable options and their values that are not hidden, priced on the product's cycles (a value
  not sold on a cycle has no price for it);
- the product addons offered with it that are neither hidden nor retired, priced the same way. An addon sold on none
  of the product's cycles is left out.

Prices are in the default currency ([Currencies](currencies.md)), as you entered them: before tax, or including it
when **Prices include tax** is on ([Tax Rules](tax-rules.md#charge-tax-and-prices-that-include-it)). Use `taxed` to
know whether tax applies to a product.

## Parameters

| Parameter | Example | Effect |
| --- | --- | --- |
| `group` | `?group=backup` | only that group (it must be one you publish) |
| `product` | `?product=backup-500` | only that product |
| `lang` | `?lang=it` | descriptions in that language, order links that open the store in it |

A product without a description in the language asked for shows its default text. `lang` is read in lower case
(`?lang=IT` is `it`). A language PNLCS does not have is ignored.

A parameter that is not valid (a `lang` that is not a language code such as `it` or `pt-br`, or a value over 255
characters) is answered with status 422 and a JSON body with `message` and `errors`, not with the feed.

## Settings

- **Groups to publish**: group slugs, separated by commas. Empty publishes every group the store lists. A hidden
  group can be published by naming it here, for a landing page that is not in the store menu.
- **Websites allowed to read it from the browser**: one address per line (`https://www.example.com`), or `*` for
  any. Needed only when JavaScript on another domain reads the feed. A site that reads it on its server, or when its
  pages are built, needs nothing here.
- **Cache (minutes)**: how long an answer is kept, 10 by default. A price change, or a change to **Groups to publish**,
  shows in the feed after this time. The answer also tells browsers and proxies to keep it that long. `0` turns the
  cache off.

The feed answers at most 60 requests a minute from the same address.

## Using it on a website

The simplest and most robust way is to read the feed when the site is built, and write the prices into the pages:
the site stays fast and keeps working if PNLCS is unreachable. Build again after a price change, or every night.

```sh
curl -s 'https://billing.example.com/feed/products.json?group=backup&lang=en' -o products.json
```
