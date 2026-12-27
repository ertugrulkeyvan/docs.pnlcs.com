---
sources:
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Models/TaxRule.php
  - app/Services/InvoiceService.php
  - app/Http/Controllers/Admin/InvoiceController.php
  - app/Http/Controllers/Admin/ProductController.php
  - resources/views/admin/config/tax.blade.php
  - app/Support/TaxNotice.php
  - resources/views/admin/products/invoice-items.blade.php
  - resources/views/admin/invoices/create.blade.php
  - app/Console/Commands/TaxRatesUpdateCommand.php
  - app/Services/EuVatRates.php
  - routes/console.php
---

# Tax Rules

If you charge VAT, GST or sales tax, set the rates under **Setup → Tax
Rules** (the page is headed **Tax Configuration**).

## Charge tax, and prices that include it

Three switches and a text box sit at the top of the page. **Save Changes**
under them saves all four.

- **Charge tax** (on by default). Off: no tax is added to any order, invoice
  or quote, whatever the rules say. The rules are kept, so you can switch it
  back on later.
- **Prices include tax** (off by default). Off: tax is added on top of your
  prices. On: the price a customer sees is what they pay, and the invoice
  shows the tax contained in it (price × rate / (100 + rate)). Cart, invoice
  and quote all follow it.
- **Keep the EU countries' VAT rates up to date** (off by default). See
  [EU VAT rates kept up to date](#eu-vat-rates-kept-up-to-date).

An invoice keeps the way it was taxed when it was issued: changing a switch
later does not change invoices you already have.

### A notice on documents without tax

**Notice on documents without tax** is a line of up to 500 characters, for
example the wording your law asks for under a small-business exemption
(`Umsatzsteuerfrei gemäß § 19 UStG.`). It is shown on every invoice that
carries no tax (the client area page and the PDF), and in the cart and at
checkout when no tax is added. Documents with tax never show it. Leave it
empty to show nothing.

The notice is read when the invoice is shown, so an untaxed invoice issued
earlier shows the text you have now.

## Add rates

Rates are grouped by **country** and, optionally, **state**. For each group you
add one or more named rates (for example "VAT 20%") and mark one as the group's
**Default**.

1. **Setup → Tax Rules → Add Tax Rule**
2. Enter the **Country** as its two-letter code (for example `PL`), and the
   **State** if the rate is regional. Leave the state blank for the whole
   country.
3. Add each rate: a **Tax Name** and a **Rate (%)**. **Add another rate** adds
   a row; tick **Default** on the one customers are charged. With none ticked,
   the first row is the default.
4. **Save Changes**.

Every group needs a country. An install upgraded from an older release may
also show one group listed as **All countries**: that is the global default.
It can be deleted, but not edited without giving it a country.

## EU VAT rates kept up to date

With **Keep the EU countries' VAT rates up to date** ticked (top of the
page, off by default), PNLCS checks the standard VAT rate of the 27 EU
member states once a day, 40 minutes before the
[daily billing run](../concepts/billing-lifecycle.md#what-runs-when) (05:20 by
default).
The rates come from the European Commission's tax database (TEDB). If it
does not answer, a public list (`ibericode/vat-rates`) is used instead; if
neither answers, the rules are left as they are.

- A changed rate is written on the **default** rate of that country's group
  (the one with no state). A rate named after its percentage, such as
  `VAT 19%`, is renamed with it; any other name is kept.
- An EU country with no group gets one, with a default rate named after the
  percentage, for example `VAT 21%`.
- **Your own country is never changed.** When its published rate differs
  from your rule, staff are told, once for each published value, and you
  change the rule by hand if that is right.
- Only a published rate between 15% and 30% is accepted.
- Reduced rates, groups with a state, and countries outside the EU are not
  touched.
- Each change is emailed to your company email address. Documents already
  issued keep the rate they were issued at.

Under the switch the page shows the last check and the source it used.

To see what a run would change without writing anything, run it by hand:

```
php artisan pnlcs:tax-rates-update --dry-run
```

The dry run works whether the switch is on or off. `--force` runs the update
once while the switch is off. See
[Scheduled Commands](../reference/scheduled-commands.md#running-a-command-by-hand).

## Which rate a customer pays

PNLCS looks at the customer's country and state, and uses the default rate of
the first of these groups that exists:

1. the group for that **country and state**;
2. the group for the **country** (state blank);
3. the **All countries** group, if your install has one. Only its default
   rate counts.

No match, no tax. The tax is shown on the invoice as its own line: added on
top of the price, or, with **Prices include tax**, the part of the price it
accounts for.

## Invoices you build by hand

On a new invoice (**Add New → New Invoice**), each line has its own tax rule.
PNLCS offers the rates of the customer's group with the default first; a line
at 0% or with no rate is untaxed. The rates of your
catalogue items (below) are offered as well, so picking
an item puts its own rate on the line, even for a customer in another country.
Editing a line later also offers the
customer's tax rules, not a free percentage.

The items under **Setup → Invoice items** (goods and services you bill on
invoices; see [the catalogue](invoices.md#the-catalogue)) carry their own
price, unit and tax: pick one of
your rates by name, or 0%. The list offers the rates of your company's own
country. The rate is copied onto the item when you save it, so a later change
to the tax rule does not change the item until you save it again.

## Customers who pay no tax

A customer marked **Tax Exempt** gets no tax, whatever the rules say: not on
the invoices PNLCS raises (orders and renewals), and not on an invoice you
build or edit by hand, where a line's rate above 0% is set to 0%. Tick **Tax
Exempt** on the client's form (**Clients → the client → Edit Client**).

## Good to know

- Prices are entered **before tax** unless you switch on **Prices include
  tax** (above).
- Every hosting product is taxable; there is no per-product switch on the
  product screen.

!!! warning "Tax is your responsibility"
    PNLCS applies the rates you configure; it is not tax advice. EU VAT, B2B
    reverse charge and US sales-tax nexus depend on the jurisdiction. Confirm
    your obligations with an accountant.
