---
sources:
  - app/Http/Controllers/Admin/ConfigController.php
  - resources/views/admin/config/currencies.blade.php
  - app/Models/Currency.php
  - app/Console/Commands/CurrencyUpdateCommand.php
  - app/Services/TcmbRateService.php
  - app/Support/CustomerCurrency.php
  - app/Support/CountryCurrency.php
  - app/Support/GeoLocale.php
  - app/Http/Middleware/SetDisplayCurrency.php
  - app/Models/Invoice.php
  - app/Models/Product.php
  - app/Support/formatting.php
  - app/Http/Controllers/Client/FundsController.php
  - resources/views/admin/settings/general.blade.php
  - resources/views/pdf/invoice.blade.php
  - routes/console.php
  - app/Services/InvoiceService.php
---

# Currencies and Exchange Rates

PNLCS keeps its books in one currency, the **default currency**. Every price,
invoice amount, credit balance, refund and report is in it. Other currencies
are for showing prices to customers and for the currency an invoice is
billed in; their amounts are always converted from the default currency at a
rate.

Currencies are under **Setup → Currencies**. A new installation has four:
USD (the default), EUR, GBP and TRY, with placeholder rates that the first
rate update replaces.

## Add a currency

**Setup → Currencies → + Add Currency**:

| Field | What it is |
|---|---|
| **Code** | Three letters, for example `PLN`. Must be unique |
| **Exchange Rate** | How many units of this currency one unit of the default currency buys. With USD as the default, EUR is about `0.92` |
| **Prefix (symbol)** | Printed before the amount, for example `€` |
| **Suffix** | Printed after the amount, for example ` EUR` |
| **Number format** | `1,234.56`, `1.234,56`, `1 234,56`, `1234.56`, or *The way the page's language writes numbers* |

Amounts always have two decimals. With *The way the page's language writes
numbers*, the decimal mark and the thousands separator follow the language
the page is shown in: `1.234,56` on an Italian or German page, `1,234.56` on
an English one, `1 234,56` on a French or Polish one. Digits stay Western and
the prefix and suffix stay as you set them. This needs PHP's `intl`
extension; without it the currency is written as `1,234.56`. Existing
currencies keep their format until you change it. **Edit** changes the same fields. A
currency can be deleted only if it is not the default and no customer is
billed in it: the **Customers** column counts them, and you move those
customers to another currency on their profiles first.

## The default currency

**Make default** on a currency's row makes it the books currency. Every
other currency's rate is restated against the new default (divided by its
old rate), and the stored TCMB bulletin details are cleared until the next
rate update takes the bulletin again. Prices are not converted. Pressing
**Update rates now** afterwards replaces the restated rates with fresh ones.

!!! warning "Choose the default currency before you sell"
    Each invoice remembers the currency its amounts were in, so old invoices
    still read correctly after a change. But the shop then sells at the
    prices entered for the new default currency (below), and credit
    balances, which hold a bare number, are read in the new currency.

## Prices in other currencies

A product's **Pricing** box holds one set of prices, in the **default
currency**. The shop, the cart and the invoices all use it. Prices saved for
another currency by an older version are kept but not shown: they are used
only if that currency becomes the default, or if the default currency has no
prices at all.

A price shown in another currency is always the default-currency price
multiplied by that currency's rate, rounded to two decimals. Domain prices
and invoice items have no currency of their own and are converted the same
way.

## Rate updates

With **Update exchange rates every day** ticked (card **Customer currency and
exchange rates** on **Setup → Currencies**; on by default), rates are fetched
once a day, half an hour before the
[daily billing run](../concepts/billing-lifecycle.md#what-runs-when) (05:30 by
default), against the default currency.
**Update rates now** fetches them at once, whether the daily update is on or
not.

- Rates come from open.er-api.com; if that fails, from frankfurter.app
  (European Central Bank reference rates). Neither needs a key.
- Each rate is stored with five decimals. A currency neither source quotes
  keeps the rate it had.
- The default currency's rate is set back to 1.
- If both sources fail, every rate is kept as it was and the run reports an
  error.

A rate you type by hand is overwritten by the next update. To keep your own
rates, untick **Update exchange rates every day**.

The command is `pnlcs:currency-update` ([Scheduled Commands](../reference/scheduled-commands.md)).

### Official lira rate (TCMB)

For a shop whose default currency is USD and that has TRY, the lira rate can
come from the Central Bank of the Republic of Turkey instead, so customers can
check it. Under **Setup → General Settings → Invoicing → Billing currency**:

- **Official rate source**: *None (commercial rate)* (the default) or
  *TCMB (Central Bank of Turkey)*.
- **Official rate kind**: *forex selling rate* (the default) or *forex buying
  rate*. It applies to TCMB only.

Each update then takes the USD rate from the latest TCMB bulletin (the bank
publishes on business days, so on a weekend it is Friday's) and remembers its
date and bulletin number for the invoice note. If TCMB cannot be reached, the
commercial rate stays for that day. Other base currencies are not affected.

### Official Polish rates (NBP)

For a shop whose default currency is PLN, choose *NBP (National Bank of
Poland)* as the **Official rate source**. Each update then takes the mid rate
of every currency in NBP's table A from the bank, and the commercial sources
only fill in the currencies NBP does not publish. When customers are billed in
one of the table A currencies, the update remembers the table's date and
number for the invoice note.

If NBP cannot be reached, or the default currency is not PLN, the commercial
rates stay.

Other official sources (a central bank's own feed, for example) can be added
next to TCMB and NBP as **Official rate providers (JSON)** on the same card;
see [Official Exchange Rates](official-exchange-rates.md).

## Which currency an invoice is billed in

Amounts on an invoice are always in the default currency. An invoice can also
carry a **billing currency**: the currency the customer pays in, with the rate
fixed on the day the invoice was created. Reprinting it later shows the same
figure. The one exception is an unpaid **Add Funds** invoice with nothing paid
on it: it takes the day's rate again when the customer opens it or starts a
payment, so old balance cannot be bought at an old rate.

A [credit note](invoices.md#credit-notes) carries the billing currency and
the rate of the invoice it credits, not the day's rate.

PNLCS picks the billing currency in this order:

1. **The customer's own currency**, when **Let customers choose their
   currency** is on and their account has a currency other than the default.
2. **Bill customers in** (**Setup → General Settings → Invoicing → Billing
   currency**),
   when it is set to a currency other than the default. The default choice is
   *Shop currency only*.
3. Otherwise none: the invoice is in the default currency only.

How a card payment is charged depends on the gateway: in the default currency,
unless its **Charge in the invoice's billing currency** option is on
([Payment Gateways](payment-gateways.md#stripe)).

## Letting customers choose

**Let customers choose their currency** (**Setup → Currencies**, off by
default) needs at least two currencies.

- A visitor picks a currency in the top bar and sees every price converted at
  the current rate. The cart and checkout say which rate is used and that the
  invoice will be in that currency.
- With **Start visitors in the currency of their country** also ticked (same
  card, off by default), a visitor who has not picked a currency sees prices
  in the currency of the country they come from, when it is one of your
  currencies; otherwise in the default currency. The country is read from the
  header your CDN or proxy sets (Cloudflare's `CF-IPCountry`, for example),
  else from the region the browser states (`pl-PL`). It is only a first
  guess: a currency picked in the top bar always wins.
- The account they open keeps the currency they were shown. After that, a signed-in customer
  cannot change it: staff do, under **Clients → the client → Edit →
  Currency**.
- The admin area always shows the default currency.

## On the invoice PDF

Lines and totals are printed in the default currency. An invoice with a
billing currency adds an **Amount due (TRY)** line (with that invoice's
currency code) and a note under the totals:

- with a commercial rate: *Billed in TRY, converted from USD at a rate of
  41.8500.*
- with the TCMB rate: *Converted at the forex selling rate published by TCMB
  on 21.10.2026: 1 USD = 41.8500 TRY (bulletin 2026/201)*
- with the NBP rate, the same note names NBP, the *reference rate*, the
  table's date and its number.

The rate is printed with four decimals.

## Rounding

- A converted amount is the amount times the rate, rounded to two decimals.
  On an invoice, only the total is converted, so line amounts in the billing
  currency are never added up and cannot drift from it.
- **Add Funds** asks for the amount in the billing currency. It is divided by
  the rate and rounded to two decimals; that figure goes on the invoice and,
  once paid, on the credit balance. The quick amounts (10 to 500 in the
  default currency) are converted and rounded to round figures, and so are
  the limits: 5 to 10,000 in the default currency.
