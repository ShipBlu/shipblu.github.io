---
layout: default
title: Order Statuses
nav_order: 6
description: "Every ShipBlu order status, what it means and which ones are final"
permalink: /statuses
last_modified_date: 2026-12-14
---

# Order Statuses
{: .fs-9 .no_toc }

What each status means, in the order a shipment usually goes through them.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

## How statuses work

- The API sends statuses as **lowercase values with underscores**, for example `out_for_delivery`.
  Compare them exactly as written in the **Value** column below.
- An order's current status is in its `status` field. Its full history is in `tracking_events`
  (on `GET delivery-orders/<id>/`) or from `GET tracking/?order=<id>`.
- Some values are **events only**: they appear in the history (and some in [webhooks](webhooks#events)),
  but never become the order's `status`. They are marked *event only* below.
- A **final** status means the order's journey is over. It can no longer be updated or cancelled.
- In the merchant app the same statuses are shown in sentence case, for example *Out for delivery*.

## Delivery orders

### Before pickup

| Value | Shown in the app as | Meaning |
|:------|:--------------------|:--------|
| `created` | Created | You created the order. ShipBlu won't collect it until you request pickup. |
| `pickup_requested` | Pickup requested | You asked ShipBlu to pick the order up. See [Request pickup](tutorial#request-pickup). |
| `out_for_pickup` | Out for pickup | A ShipBlu agent is on the way to your pickup point. |
| `pickup_rescheduled` | Pickup rescheduled | The pickup was moved to another day. |
| `cancelled` | Cancelled | **Final.** You cancelled the order before it was picked up. |

### In the ShipBlu network

| Value | Shown in the app as | Meaning |
|:------|:--------------------|:--------|
| `picked_up` | Picked up | The agent collected the package from you. From now on the order can't be cancelled. |
| `in_transit` | In transit | The package is at a ShipBlu warehouse. |
| `en_route` | En route | The package is moving between ShipBlu warehouses. |
| `out_for_delivery` | Out for delivery | An agent is delivering the package to the customer today. |
| `delivery_attempted` | Delivery attempted | The agent couldn't deliver the package. The reason is in the event's `comment` (and in the webhook `message`). Another attempt is usually made. |
| `reattempt_delivery` | Reattempt delivery | *Event only.* Another delivery attempt was scheduled. |
| `delivered` | Delivered | **Final.** The customer received the package and paid the cash on delivery, if any. |

### Returning to you

When a delivery can't be completed (for example the customer refused it, or after the last failed attempt),
the package comes back to your return point.

| Value | Shown in the app as | Meaning |
|:------|:--------------------|:--------|
| `return_to_origin` | Return to origin | *Event only.* The order is being sent back to you. The order's `rto_requested` field becomes `true`. Common reasons: the customer refused the delivery, the packaging doesn't follow ShipBlu guidelines, or the address is out of zone. |
| `out_for_return` | Out for return | An agent is bringing the package back to you today. |
| `return_attempted` | Return attempted | The agent couldn't hand the package back to you. |
| `return_postponed` | Return postponed | You asked for the return to be moved to another day. |
| `return_refused` | Return refused | You refused to receive the returned package. |
| `returned` | Returned | **Final.** The package was returned to you. |
| `returned_to_origin` | Returned to origin | **Final.** Older orders may show this instead of `returned`. |

## Return orders

A return order collects a package from your customer and brings it to you.

| Value | Shown in the app as | Meaning |
|:------|:--------------------|:--------|
| `created` | Created | You created the return. |
| `return_requested` | Return requested | You asked ShipBlu to collect the package from the customer. |
| `out_for_pickup` | Out for pickup | An agent is on the way to the customer. |
| `pickup_rescheduled` | Pickup rescheduled | The collection was moved to another day. |
| `picked_up` | Picked up | The agent collected the package from the customer. |
| `in_transit` / `en_route` | In transit / En route | The package is in the ShipBlu network. |
| `out_for_return` | Out for return | An agent is bringing the package to you today. |
| `return_attempted` | Return attempted | A collection or hand-over attempt didn't succeed. |
| `return_postponed` | Return postponed | The return was moved to another day. |
| `return_refused` | Return refused | You refused to receive the package. |
| `returned` | Returned | **Final.** The package was returned to you. |
| `cancelled` | Cancelled | **Final.** You cancelled the return before it was collected. |

## Exceptions

These can happen to any order.

| Value | Shown in the app as | Meaning |
|:------|:--------------------|:--------|
| `on_hold` | On hold | *Event only.* The order was paused, for example while ShipBlu checks something with you or the customer. The order's `on_hold` field shows when. |
| `release_hold` | Release hold | *Event only.* The hold was lifted and the order continues. |
| `ops_delay` | Ops delay | The order is delayed for operational reasons. |
| `cod_change` | COD change | *Event only.* The cash on delivery amount was changed. |
| `cod_deposited` | COD deposited | *Event only.* The cash collected for this order was deposited to you. |
| `in_processing` | In processing | For marketplace orders: the package is being processed at a ShipBlu fulfillment center. |
| `damaged` | Damaged | **Final.** The package was damaged. Contact support about compensation. |
| `lost` | Lost | **Final.** The package was lost. Contact support about compensation. |
| `forfeited` | Forfeited | **Final.** The order was closed without being delivered or returned. Contact support for details. |

## Final statuses

An order in one of these statuses can't be updated or cancelled:

`delivered` · `returned` · `returned_to_origin` · `cancelled` · `damaged` · `lost` · `forfeited`

## Cash collection statuses

[Cash collection](tutorial#cash-collections) requests have their own statuses:

| Value | Meaning |
|:------|:--------|
| `created` | You created the request. |
| `collection_requested` | You asked ShipBlu to collect the cash. |
| `out_for_collection` | An agent is on the way to the customer. |
| `collection_attempted` | The agent couldn't collect the cash. Another attempt is usually made. |
| `customer_responded` | The customer replied about the collection. |
| `collected` | **Final.** The agent collected the cash. |
| `cash_deposited` | *Event only.* Recorded after `collected` when the cash is deposited to you. The request stays `collected`. |
| `failed` | **Final.** The collection couldn't be completed. |
| `cancelled` | **Final.** You cancelled the request, or it was cancelled after three failed attempts. |

## Which statuses can I change myself?

With your API key you can move an order to:

| From | To | How |
|:-----|:---|:----|
| `created` | `pickup_requested` | [Request pickup](tutorial#request-pickup) (automatic if automatic processing is on for your account) |
| `created` (return order) | `return_requested` | `POST tracking/` (automatic if automatic processing is on for your account) |
| Any status before `picked_up` | `cancelled` | [Cancel an order](tutorial#cancel-an-order) |

Every other status is set by ShipBlu as the package moves.

## Coming from the old docs?

Earlier versions of this page listed statuses in capitals (`OUT_FOR_DELIVERY`). Those were names, not
values: the API has always sent lowercase values (`out_for_delivery`). The statuses added to this page
since then are `out_for_pickup`, `returned_to_origin`, `reattempt_delivery`, `on_hold`, `release_hold`,
`ops_delay`, `cod_change`, `cod_deposited`, `in_processing`, `damaged`, `lost` and `forfeited`.
