---
layout: default
title: Merchant App Guide
nav_order: 9
description: "A tour of the ShipBlu merchant app: every page, what it is for, with screenshots"
permalink: /merchant-app
last_modified_date: 2026-12-14
---

# Merchant App Guide
{: .fs-9 .no_toc }

Everything you can do in the ShipBlu merchant app, page by page.
{: .fs-6 .fw-300 }

Sign in at [{{ site.production_app_url }}]({{ site.production_app_url }}), or at
[{{ site.sandbox_app_url }}]({{ site.sandbox_app_url }}) for a sandbox account. The app is available in
English and Arabic: use the **العربية** / **English** switch at the top right.

<details open markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

## Finding your way around

The left sidebar has two groups:

| Sidebar | Page | What it is for |
|:--------|:-----|:---------------|
| Main | [Dashboard](#dashboard) | Today's numbers and anything that needs your attention |
| | [Action Center](#action-center) | Shipments waiting on a decision from you |
| | [Analytics](#analytics) | Delivery performance over a date range |
| | [Supplies Shop](#supplies-shop) | Order flyers, boxes and seals |
| | [ShipBlu Extras](#shipblu-extras) | Extra services from ShipBlu and our partners |
| | [Orders](#orders) | Every order: create, find, print labels and cancel |
| | [Inventory](#inventory) | Your stock at the ShipBlu warehouse (fulfillment customers) |
| **My account** | [Finances](#finances) | Your cash on delivery balance, payouts and transactions |
| | [Price Check](#price-check) | What a shipment costs before you create it |
| Bottom | [Settings](#settings) | Profile, business, preferences, users, integrations and payouts |

{: .note }
> Some features are labelled **Coming soon** in the app. They are visible but can't be used yet.

## Dashboard

The first page you see after signing in. It shows:

- **Alerts** at the top, for example how many orders need action, with a button to the Action Center
- **Delivered yesterday**, **Out for delivery**, **Delivered today** and **Collections today**
- **Daily pickups** for the last 7 days
- Your **pricing** for the month, **customer reviews** from [myBlu](myblu), your **delivery success rate**
  and your **top zones**
- **Operational updates** from ShipBlu

**Upload orders** and **Create order** are always at the top right.

![The Dashboard](/assets/img/merchant-app/dashboard.png)

## Orders

Every order you have, delivery, return, exchange and cash collection, in one list.

- Tabs: **All**, **At the warehouse**, **With the courier** and **Completed**
- Search by order, and filter by **Type**, **Fulfillment**, **Delivery** status, **Attempts**,
  **Exceptions**, **Label**, **Blu Insights** and **Created** date. Use **Bulk search** to paste many
  tracking numbers at once.
- **Create order** creates one order. **Upload orders** creates many at once: click **Download template**,
  fill in one row per order, then upload the file (XLSX or XLS). Uploaded orders are saved as drafts.

![The Orders list](/assets/img/merchant-app/orders.png)

### Create an order

Click **Create order**, then:

1. Pick the **Service**: **Delivery**, **Return** or **Cash collection**.
2. Optionally add your own **Reference number**, for example your store's order number.
3. Fill in the **Customer**: mobile number, full name, delivery address and **Zone**. Delivery notes are
   shown to the courier.
4. Fill in the **Pickup and return** section. If ShipBlu stores your stock, add the **Products** and
   quantities, and the warehouse picks them and chooses the package.
5. Set the **Options**: allow the customer to open the package, and fragile.
6. Set the **Payment**: **Collect cash on delivery** with the amount, or **Paid online**. Add a
   **Declared value** if you want [Blu Shield](#shipblu-extras) compensation based on it.
7. Check the **Estimated charges** on the right, then click **Create order** (or **Create and add another**).

![The Create order page](/assets/img/merchant-app/create-order.png)

{: .tip }
> To create exchange orders, use the [API](tutorial#exchanges). **Price Check** can price an exchange.

### Order details

Click an order to open it. You can see the customer, shipment details, shipment protection, the
products, the shipping fees and the order's tracking timeline.

- **Print AWB** prints the shipping label.
- **Cancel order** cancels it. You can only cancel an order before ShipBlu picks it up.
- The **pencil** icons edit the customer, shipment details and shipment protection.

![An order's details page, with Print AWB and Cancel order at the top right](/assets/img/merchant-app/order-details.png)

## Action Center

Shipments where a decision from you changes what happens next. The **?** icon at the top right opens
the Help Center with the full rules.

- **Needs action**: the customer refused the shipment, disputed the COD amount, or the courier ran out
  of delivery attempts. Each row waits until you pick an action. The filters are:
  - **Address unclear**: includes shipments whose address matched no delivery zone. They can't go out
    until you update the address.
  - **COD dispute**: the customer disputed the cash on delivery amount.
  - **On hold**: shipments and returns ShipBlu is holding, and fulfillment orders waiting for stock. The
    reason is shown under the status. There is no action to take on these.
- **Follow up**: a delivery was attempted but the customer could not be reached. ShipBlu tries again
  automatically; these rows are here so you can help the next attempt succeed.
- Search by tracking number, reference or customer, and **Export** the list.

{: .warning }
> A shipment in **Needs action** that isn't updated within 24 hours is returned to you automatically.
> A shipment that fails three delivery attempts is flagged for return automatically, whatever the reason.

![The Action Center](/assets/img/merchant-app/action-center.png)

## Analytics

Your delivery performance for any date range. Figures are updated hourly, and **Export CSV** downloads them.

- Shipments picked up, delivery success rate, first-attempt delivery rate, average days to deliver and cash collected
- Delivered, returned, in progress and refused
- Charts for order outcomes, delivery attempts, unsuccessful delivery reasons and flyer sizes
- Shipments, success rate and refused orders **by zone**

![Analytics](/assets/img/merchant-app/analytics.png)

## Supplies Shop

Order ShipBlu flyers, boxes, fragile stickers and security seals. They arrive with your next scheduled
pickup. **Recent orders** shows your past supply orders and lets you pay for unpaid ones.

![The Supplies Shop](/assets/img/merchant-app/supplies-shop.png)

## ShipBlu Extras

Extra services from ShipBlu and our partners, for example **Try & Buy**, **Shatara** (collect shipping
fees on refused orders), **Blu Capital**, **Blu Shield** (protection against loss or damage),
**Fulfillment**, **ReplAi** and **Branded Packaging**. Services you already use are marked **Active**.
Click **View details** or **Manage service** on any card.

![ShipBlu Extras](/assets/img/merchant-app/shipblu-extras.png)

## Inventory

For merchants whose stock is stored at a ShipBlu warehouse.

- **Stock**: how many units of each product are in stock, incoming and reserved
- **WROs** (warehouse receiving orders): stock you send to the warehouse. Click **Create WRO** to send more.
- **WRO Exceptions**: problems found when your stock arrived
- **Recalls**: stock you take back. Click **Request recall** to start one.

![Inventory](/assets/img/merchant-app/inventory.png)

## Finances

Your money with ShipBlu, in three tabs: **COD Account**, **ShipBlu Wallet** and **Cash cycle**.

- Your **account balance** today, and your **next payout**: the amount, the date and the payout account
- **Billing days, transfer cycle and fees** opens the rules in a new tab
- **Request Instant Payout** gets your collections before the scheduled payout. Requests are accepted
  before noon.
- **User Permissions** and **My Payout Accounts** have **Manage** links
- The transaction list can be filtered by date and type, and exported

![Finances](/assets/img/merchant-app/finances.png)

## Price Check

See what a shipment costs before you create it. The page opens from **Price Check** in the sidebar and is titled **Pricing**. Pick the **Service** (Delivery, Return, Exchange or Cash
collection), where it is **picked up from** and **delivered to**, and up to 4 **packages**.
**What you pay** shows the base rate, the destination surcharge, additional packages and the total. It
also shows what you pay if the shipment is returned to you (RTO).

![Price Check](/assets/img/merchant-app/price-check.png)

To get prices from your own system, use the [price quote API](tutorial#get-a-price-quote).

## Settings

Click **Settings** at the bottom of the sidebar. It has seven tabs:

| Tab | What you find there |
|:----|:--------------------|
| **Profile** | Your name, mobile number and email, and **Change password**. To change your sign-in email, contact support. |
| **Business** | Your ShipBlu account ID and type, company details, store details and linked sub-accounts. To change company or store details, contact support. |
| **Preferences** | **Pickups**: automatic pickup requests, and your pickup days (set by ShipBlu; contact support to change them). **Shipping labels**: label format (**Standard** or **Thermal**) and batch print order. **Emails**: RTO and statement emails (*Coming soon*). |
| **Users** | Add users to your account and choose what each one can do. |
| **Integrations** | **Store connections** (Shopify, WooCommerce, Zammit, Magento), your **API key** and your **Webhook endpoints**. See [Quick Start](quick-start) and [Webhooks](webhooks). |
| **Product catalog** | Your products, with SKU, weight and size. **Add product** or **Upload products**. Products with stock can't be archived. |
| **Payout accounts** | Where ShipBlu sends your cash on delivery. **Add payout account**, and pick your default. Payout accounts can't be changed between 6 am and 6 pm. |

![Settings → Preferences](/assets/img/merchant-app/settings-preferences.png)

### User permission levels

On the **Users** tab, each user gets one level per area of the app:

![How permission levels work](/assets/img/merchant-app/users-permission-levels.png)

| Level | What the user can do |
|:------|:---------------------|
| **All** | Every action in the area |
| **View only** | Open and read records, without changing anything |
| **Create** | Add new records, but not edit or cancel existing ones |
| **Update** | Edit existing records, but not create or cancel them |
| **Cancel** | Cancel existing records only |
| **No access** | Can't open the area |

Access to invoices and payout details is granted separately from these levels.

### Delete merchant account

[Delete your Blu Business account](/merchant-app/delete-account) to see the steps in the app or request deletion without the app.
