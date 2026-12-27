---
sources:
  - app/Models/Promotion.php
  - app/Http/Controllers/Admin/ConfigController.php
  - app/Http/Middleware/PromoLink.php
  - app/Services/CartService.php
  - app/Services/OrderService.php
  - app/Services/InvoiceGenerationService.php
  - resources/views/admin/config/promotions.blade.php
  - app/Models/ProductAddon.php
  - app/Services/AddonService.php
  - resources/views/admin/config/addons.blade.php
  - app/Models/ServiceAddon.php
  - app/Http/Controllers/Admin/ServiceController.php
  - app/Http/Controllers/Client/ServiceController.php
  - resources/views/admin/services/show.blade.php
  - app/Services/Addons/AddonExecutionService.php
  - modules/Servers/Panelica/PanelicaModule.php
  - config/addons.php
  - app/Services/ConfigOptionService.php
  - app/Models/Product.php
  - app/Models/Service.php
  - resources/views/admin/config/config-options.blade.php
  - app/Models/ProductBundle.php
  - resources/views/admin/config/bundles.blade.php
---

# Promotions, Addons and Bundles

This page covers the ways to change what a customer pays on top of a
product's own price: **promo codes** take money off, **product addons** and
**configurable options** add extras. **Product bundles** have a screen too,
but see [their section](#product-bundles) before you rely on them.

To give a free domain with a hosting plan, you don't need a promo code. Set
it on the product: see
[A free domain with a product](sell-domains.md#a-free-domain-with-a-product)
and the [FAQ](../troubleshooting/faq.md#can-i-give-a-free-domain-with-hosting).

## Promo codes

**Setup → Promotions** (needs the **manage promotions** permission)

The list shows each code with its type, value, **Uses** (used / maximum),
**Expires** date and status. A code is *Active* while it has uses left and
has not passed its expiry date. Otherwise it shows *Inactive*.

### Create a code

Press **Add Promo Code** and fill in:

| Field | What it does |
|---|---|
| **Promo Code** | The code customers type, for example `SUMMER20`. It must be unique. Use only letters, digits, `-` and `_`, at most 50 characters: the cart takes at most 50, and promo links accept nothing else. |
| **Discount Type** | **Percentage (%)** or **Fixed Amount**. |
| **Discount Value** | The percentage, or the amount in your default currency. |
| **Applies to products** | Leave empty to allow the code on any product. When you pick products, the code works only if one of them is in the basket, and the discount is taken off **those lines only**, not off the whole order. |
| **Requires all of** | Leave empty for none. When you pick products, the code only works when **every** one of them is in the basket: a discount for a set, such as hosting + SSL. |
| **Once per customer** | A customer who already has an order with this code cannot use it again. |
| **New customers only** | Only for customers who have never ordered. |
| **Existing customers only** | Only for customers who have ordered before. |
| **Max Uses** | How many times the code can be claimed in total. `0` = unlimited. The limit is checked again at the moment the discount is written on the invoice, so it holds when several customers order at the same time: an order that comes after the last use gets no discount. |
| **Start Date** | Optional. The code does not work before this day. |
| **Expiry Date** | Optional. The code still works on its expiry date and stops the day after. |
| **Applies to renewals as well** | See [First payment or renewals too](#first-payment-or-renewals-too). |
| **Billing cycles discounted** | With renewals ticked: on how many invoices per service the code is taken off, the order's own invoice included. `0` = no limit. |
| **Products discounted per order** | How many products of one order the code discounts. `0` = unlimited. When more products qualify, the highest-priced ones are discounted. With a limit the code discounts products only, not domains, and it can't also apply to renewals. |
| **Billing periods** | Tick periods (Monthly, Annually and so on) to limit the code to them. A product ordered on another period is charged in full, and a code whose basket has no line on a ticked period is refused. None ticked: every period. |

### Edit a code

**Edit** opens a shorter form: **Code**, **Type**, **Value**, **Max Uses**,
**Start Date**, **Expires**, **Applies to renewals as well**, **Billing
cycles discounted**, **Products discounted per order** and **Billing
periods**. The product lists and the customer rules can't be changed after
creation. To change them, delete the code and create it again.

The edit form lists three more types:

- *free setup* waives the setup fee of the products the code covers, in the
  cart and on the invoice. The **Value** is not used. An order whose
  products have no setup fee gets no discount.
- *price override* and *override recurring*: PNLCS doesn't calculate a
  discount for them, so don't use them.

### First payment or renewals too

By default a code discounts **only the invoice of the order** it was used
on.

With **Applies to renewals as well** ticked, PNLCS takes the same discount
off every renewal invoice of the services bought with that order, for as
long as the code exists, or until **Billing cycles discounted** is reached.
Renewals don't count as uses, and the code's expiry date and **Max Uses**
don't stop them: they only limit new orders. If the code is limited to
certain products or billing periods, renewals of other products or periods
are not discounted. Deleting the code ends the renewal discount.

### How customers use a code

- **In the cart.** The cart page has a **Promo Code** box with an **Apply**
  button. A code that doesn't exist shows *Invalid promo code.*, and one whose
  rules aren't met shows *This promo code cannot be used on this order.*
- **In a link.** Add `?promo=CODE` to any page of your site, for example
  `https://example.com/?promo=SUMMER20`. `?promocode=CODE` (the WHMCS link
  format) works too. PNLCS remembers the code for that visit and applies it
  as soon as the cart holds something the code is valid for. A code the
  customer typed is never replaced by one from a link.
- **Staff orders.** **Add New → New Order** has a **Promo Code** field.
- **API.** The `promocode` field of the order call (see the
  [API reference](../api/orders.md)).

A visitor who isn't signed in can apply a code in the cart. The rules that
depend on the customer (new or existing customer, once per customer) are
checked again when the order is placed, against the real account.

### How the discount is calculated

In the cart and on the invoice, things happen in this order:

1. The lines (products, their options and addons, domains).
2. The customer's **client group** discount, if they are in a group with one.
3. The promo code. A percentage is taken off what's left, or only off the
   covered lines if the code is limited to certain products, billing periods
   or a number of products per order. A fixed amount never takes more than
   those lines are worth. A *free setup* code takes off the setup fees of
   those lines and nothing else.
4. Tax, on what is left of the taxable part. With
   [prices that include tax](tax-rules.md), the code comes off the price the
   customer was shown.

On the invoice the code appears as its own line, **Promo code CODE**, with a
negative amount: one line per VAT rate of the lines it covers. The invoice notes also record `Promo applied: CODE`, and
the code is saved on the order (**Promo Code** on the order page).

### Promotions report

**Reports → Promotions Usage** lists every code with its uses, limit,
status (*Active*, *Expired* or *Maxed*), whether it recurs, and its dates.
See [Reports](reports.md).

## Product addons

An addon is an extra sold with a hosting package, such as a dedicated IP,
extra backup space or a licence. It has its own price per billing cycle and
is billed on the cycle of the service it belongs to. A customer can buy it
with the package or later, and cancel it on its own while the package keeps
running.

**Setup → Product Addons** (needs **manage products**). In the Setup sidebar
it is under *Other*.

Press **Add Addon**:

| Field | What it does |
|---|---|
| **Name** | What the customer sees, for example *Extra IP Address*. |
| **Description** | Optional, shown under the name. |
| **Applicable Products** | Which products offer it. Leave empty for all products. |
| **Sort Order** | Position in the list. |
| **Pricing** | A price per cycle: Monthly, Quarterly, Semi-Annually, Annually, Biennially, Triennially. Prices are in your default currency. |
| **Technical fulfilment** | Optional, and used only when add-on fulfilment is switched on: see [Carried out by the server module](#carried-out-by-the-server-module). Leave **Operation** at *None* for an addon that is only billed. |
| **Hidden** | Not offered to customers. Services that already have it keep it. |
| **Apply Tax** | Whether the addon is taxed (ticked by default). |

The edit form adds **Retired**: like hidden, for an addon you no longer sell.
A hidden or retired addon cannot be added to a service, by the customer or
by staff.

!!! note "Zero is free, -1 is not offered"
    A cycle at `0` sells the addon **for free** on that cycle. Enter `-1` to
    not offer the addon on that cycle.

### How addons are sold and billed

- **When ordering.** The product's order page lists its addons, each with a
  checkbox and its price for the chosen cycle. A chosen addon is added to
  the order invoice and starts as *Pending*. It becomes active when the
  order is accepted.
- **Later.** On an active service's page, the customer sees **Available
  Addons**. **Order** creates an order for the addon and its invoice at once,
  and takes the customer to the invoice. Staff do the same from the
  **Product Addons** card on the service's page in the admin area: pick the
  addon and press **Order**. The customer can pay the invoice, or you can
  accept the order by hand. The addon is *Pending* until then, and
  *Active* once its invoice is paid or its order accepted. Addons can only
  be added to an **active** service whose next due date is still ahead. The
  invoice's due date follows the client's payment terms
  ([Invoices](invoices.md#due-dates-and-payment-terms)).
- **The first invoice covers what is left of the paid period.** The addon
  takes the service's next due date as its own. Its first invoice charges
  the addon's price × the days from today to that date ÷ the length of the
  cycle (a monthly cycle counts 30 days, an annual one 365).
  A service paid two years ahead therefore buys two years of the addon. On
  the first day of a service period the full price is charged. The line
  says what it covers, for example *first period: 12 of 30 days*, and the
  list of addons shows the first payment and the full price before you
  order. From the service's due date on, the addon renews at its full price.
- **Renewals.** An addon is renewed on its own due date, on the same
  renewal invoice as the customer's other items. Staff can also bill it by
  hand, on its own or with other items
  ([Invoices](invoices.md#bill-a-clients-services-add-ons-and-domains)). It renews only while it is
  active and its service is not pending, terminated or cancelled, has
  auto-renew on, and has no cancellation request waiting. Changing the
  service's next due date by hand (on its page or through
  `updateclientproduct`) moves the due date of every addon that has not
  ended along with it.
- **Cancelling.** The customer presses **Cancel** next to the addon on the
  service page. Billing stops and the service is not touched. When the
  service itself ends, its addons end with it: *Terminated* when the service
  was terminated or marked fraud, *Cancelled* when it was cancelled.

### Managing an addon on a service

The **Product Addons** card on the service's admin page lists each addon
with its amount, cycle, next due date and status, and the buttons below. When
the service has active addons on its own billing cycle, its page shows **Total
with addons** under the amount, and so does the client's **Services** tab. The
customer sees it on their service page as **Total with add-ons**. An addon on
another cycle is not counted.

| Button | Shown for | What it does |
|---|---|---|
| **Edit** | anything not ended | Change the price and the notes. Once the addon has a first invoice, its cycle and next due date follow the service and cannot be set apart. For an unpaid addon, a new price also rewrites its line on the open invoice; one whose invoice is partly paid or awaiting approval cannot be changed. |
| **Suspend** | Active | Stops billing; the addon and its due date are kept. |
| **Resume** | Suspended | Billing starts again from the kept due date. |
| **Cancel** | Active, Pending | Stops billing for good. |
| **Delete** | no line on a paid, cancelled or refunded invoice | Removes the addon. Its lines on unpaid invoices are removed too, and an invoice left with no lines is cancelled. An addon with a paid line cannot be deleted: cancel it. Nor can one the server module applied, until its removal is done ([below](#carried-out-by-the-server-module)). |

An addon left as a *Draft* by an earlier version also shows **Accept**, which
raises its invoice; accepting its order does the same.

### Carried out by the server module

By default an addon is only billed: whatever it stands for (more disk, an
extra IP) you set up by hand. PNLCS 1.34.0 can instead ask the server module
of the service to apply it, but this is **off**: it runs only when the
server's environment sets `ADDONS_FULFILLMENT_ENABLED=true`, and only for a
server module that supports addons. Of the modules shipped with PNLCS, only
**Panelica** does, for one addon: a dedicated IPv4 address (below). Module
authors find the contract in
[Add-on executor](../developer/addon-executor.md).

With it on, the **Technical fulfilment** fields of an addon say what to do:
**Expected module**, an **Operation** (*Increment*, *Decrement*, *Set*,
*Attach* or *Detach*), a **Parameter**, a **Value** and a **Unit**, extra
**Options (JSON)** (no passwords or tokens), and **Apply automatically after
payment**. Only an addon with that box ticked is applied, and only once: when
its invoice is paid, the service is activated, or staff accept the order, on
an active service. A renewal never applies it again. When **Expected module**
is filled in and the service runs on another module, the addon is not sent
there: the attempt ends as unsupported, with a message naming both modules.
Leave it empty to send the addon to whatever module runs the service.

Cancelling an addon that was applied queues its removal, also when the
cancellation comes while the addon is still being applied, or after an
attempt that failed part-way. While fulfilment is switched off, the removal
is recorded and waits until it is on again. An addon that was applied, or
whose apply is still under way, cannot be deleted until it is cancelled and
its removal has finished (*Cancel and complete technical removal before
deleting this fulfilled add-on.*). A problem queueing the work never stops
a payment or an order from being accepted.

**Panelica dedicated IPv4.** Set **Expected module** to `panelica`,
**Operation** to *Increment*, **Parameter** to `dedicated_ipv4`, **Value** to
`1`, leave **Unit** empty, and tick **Apply automatically after payment**.
When it is applied, PNLCS takes a free IPv4 address from the Panelica server
(not the primary one, not one already assigned) and assigns it to the
service's account; a retry reuses the same address. Removal takes off only
the address the addon assigned, never the primary address or one assigned to
another account (those are left for you), and does not delete the address
from the server. When the apply failed before any address was assigned (no
free address, say), cancelling the addon closes the removal with nothing to
do. More in [Panelica → Dedicated IPv4 add-on](../modules/panelica.md#dedicated-ipv4-add-on).

**Executions** on the **Product Addons** page lists every attempt, filterable
by status and module, with a detail page and **Retry**. The service's
**Product Addons** card shows each addon's fulfilment status, when it was
fulfilled, and the last error. The queue is worked every five minutes
(`pnlcs:addon-executions:process`).

## Configurable options

Configurable options are choices made while ordering a product that change
its price, for example memory size or number of IPs. Unlike an addon, an
option belongs to the service itself.

**Setup → Configurable Options**, or press **Change prices and choices** on a
Proxmox product (needs **manage products**).

1. **Add Group**: a group, for example *RAM Options*, with an optional
   description.
2. **Applies to products**: tick the products that offer the group.
3. **Add Option** in the group: a name and a **Type**: Dropdown, Radio,
   Checkbox, Quantity or Text.
4. **Sub**: add the choices of an option (for example `1 GB`, `2 GB`), each
   with a price per billing cycle.

The customer sees the groups on the product's order page, and the total
updates as they choose. The chosen options are saved on the service.
Modules that read options, such as Proxmox, use them when they create the
service. For how Proxmox names its options, see
[Create the product](proxmox/create-the-product.md).

### Products priced by their options

A product can have no price of its own and cost what the chosen options add up
to, such as a VPS sold by its CPU, memory and disk. Tick **Priced by its
configurable options** under the prices on the product's form, and enter `0`
for each billing cycle you sell. Set the others to `-1`: with the box ticked, a
cycle at `0` is on sale.

- A customer who chooses no paid option cannot order: *Choose at least one of
  the options: this product is priced by them.*
- The store shows the price as *from* the cheapest order possible.
- The price may also be above 0; the options are added to it, as on any
  product.
- Staff placing an order (**Add New → New Order**) have no options to choose.
  For a product at 0 they enter the price themselves; without one the order is
  refused. Over the API, send `priceoverride`: a product at 0 without it is
  left out of the order.
- The box has no effect on a product whose payment type is *Free*.

## Product bundles

**Setup → Product Bundles** stores a named set of at least two products
with a **Discount Type** (percentage or fixed amount), a **Discount Value**
and an **Active** switch.

!!! warning "Bundles don't do anything yet"
    Nothing in the cart or the invoices reads bundles yet: a
    customer who orders the products of a bundle pays full price. For a
    discount on a set of products, use a promo code with **Requires all of**.
