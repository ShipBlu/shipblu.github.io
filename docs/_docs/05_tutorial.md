---
layout: default
title: Tutorial
nav_order: 5
description: "Step-by-step tutorial: coverage, quotes, orders, pickups, labels, tracking, returns, exchanges and cash collections"
permalink: /tutorial
last_modified_date: 2026-12-14
---

# ShipBlu API Tutorial
{: .fs-9 .no_toc }

Follow a merchant from the first coverage check to a delivered order.
{: .fs-6 .fw-300 }

This tutorial follows a merchant connecting their online store to ShipBlu, one step at a time.
All examples use the production base URL `{{ site.production_api_url }}`. While you are testing,
use the sandbox URL `{{ site.sandbox_api_url }}` instead (see [Environments](api-basics#environments)).

Every request needs your API key in the header: `Authorization: Api-Key <YOUR-API-KEY>`.

<details open markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

## The order lifecycle at a glance

```
 Create order ──► Request pickup ──► Picked up ──► In transit ──► Out for delivery ──► Delivered
   (created)    (pickup_requested)  (picked_up)   (in_transit)  (out_for_delivery)   (delivered)
                                                                        │
                                                                        ▼
                                                     Delivery attempted ──► Return to origin ──► Returned to origin
```

1. You **create** the order and print its **shipping label**.
2. You **request pickup**. A ShipBlu agent collects the package from your pickup point.
3. ShipBlu delivers it and collects the cash on delivery (COD), if any.
4. You follow every step through the API or [webhooks](webhooks).

The full list of statuses is on the [Order Statuses](statuses) page.

---

## Geographic Availability

The first question is *"Where does ShipBlu deliver?"* Every customer address needs a **zone ID**.
Zones sit inside cities, and cities sit inside governorates:

**Governorate** → **City** → **Zone**

These endpoints are not paginated. Their results change rarely, so cache them on your side,
for example once a day.

### List governorates

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' {{ site.production_api_url }}/governorates/
```

```json
[
    {
        "id": 1,
        "name": "القاهرة - Cairo",
        "code": "EGC"
    },
    {
        "id": 2,
        "name": "الاسكندرية - Alexandria",
        "code": "EGALX"
    },
    :
    <response trimmed for clarity>
]
```

### List the cities of a governorate

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' {{ site.production_api_url }}/governorates/<governorate-id>/cities/
```

```json
[
    {
        "id": 1,
        "name": "القاهرة الجديدة - New Cairo",
        "governorate": {
            "id": 1,
            "name": "القاهرة - Cairo",
            "code": "EGC"
        }
    },
    :
    <response trimmed for clarity>
]
```

### List the zones of a city

We divide each city into zones, so we can deliver within the customer's preferred delivery window.
Only zones we currently cover are returned.

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' {{ site.production_api_url }}/cities/<city-id>/zones/
```

```json
[
    {
        "id": 1,
        "name": "التجمع الثالث - 3rd Settlement",
        "city": {
            "id": 1,
            "name": "القاهرة الجديدة - New Cairo",
            "governorate": { "id": 1, "name": "القاهرة - Cairo", "code": "EGC" }
        }
    },
    :
    <response trimmed for clarity>
]
```

{: .tip }
> Show your customers three drop-down lists at checkout (governorate, city, zone) built from
> these endpoints. Save the selected **zone `id`**; it is what you send when you create the order.

---

## Package Sizes

Each package in an order has a `package_size` ID. These four sizes can be used for orders:

| `package_size` | Name | Dimensions |
|:--------------:|:-----|:-----------|
| `1` | Small flyer | 25 × 35 cm |
| `2` | Medium flyer | 40 × 35 cm |
| `3` | Large flyer | 45 × 50 cm |
| `4` | Extra large flyer | 50 × 60 cm |

An order can have **up to 4 packages**. Packages after the fourth are ignored without an error.

You can also get the list from the API with `GET package-sizes/`. `?type=flyer` returns the flyers,
which can also include an *Oversize* flyer that isn't accepted on orders. Boxes, wraps and other sizes
are packaging supplies you can buy from the ShipBlu Supplies Shop. Only sizes `1` to `4` are accepted
as order package sizes.

---

## Get a Price Quote

Before you create an order, you can ask how much it will cost. This is useful for showing shipping
fees at checkout.

```shell
curl -X POST {{ site.production_api_url }}/pricing/orders/delivery/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{
        "to_governorate": 1,
        "packages": [1, 2],
        "cash_amount": 450
     }'
```

| Field | Required | Description |
|:------|:--------:|:------------|
| `to_governorate` | Yes | Destination governorate ID. |
| `packages` | Yes | A list of package size IDs (1 to 4), one per package. |
| `cash_amount` | Yes | The COD amount you will collect. Send `0` for prepaid orders. |
| `declared_value` | No | The value of the goods, used to calculate insurance. |
| `is_customer_allowed_to_open_packages` | No | `true` if the customer may open the package before paying. |
| `discount_code` | No | A ShipBlu discount code. |

```json
{
    "subtotal": 60.0,
    "insurance_fees": 0.0,
    "vat": 8.4,
    "postal_tax": 0.0,
    "total": 68.4
}
```

The same endpoint works for other order types: replace `delivery` with `return`, `exchange` or
`cash-collection`. A return quote takes the same body as a delivery quote. The others take different bodies:

- **Cash collection**: `{"to_governorate": <id>, "amount": <amount>}`
- **Exchange**: `{"order": <delivery order id>, "old_packages": [...], "new_packages": [...], "cash_amount": <amount>, "refund_amount": <amount>}`.
  The destination is read from the delivery order.

---

## Create a Delivery Order

```shell
curl -X POST {{ site.production_api_url }}/delivery-orders/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -H 'Idempotency-Key: <a-new-uuid>' \
     -d '<request-body>'
```

### Minimum request body

```json
{
    "customer": {
        "full_name": "Mona Ahmed",
        "phone": "01012345678",
        "address": {
            "line_1": "12 El Tahrir St.",
            "line_2": "Building 4, Floor 2, Flat 7",
            "zone": 1
        }
    },
    "packages": [
        { "package_size": 1 }
    ]
}
```

### Full request body

```json
{
    "customer": {
        "full_name": "Mona Ahmed",
        "email": "mona@example.com",
        "phone": "01012345678",
        "secondary_phone": "01198765432",
        "address": {
            "line_1": "12 El Tahrir St.",
            "line_2": "Building 4, Floor 2, Flat 7",
            "line_3": "Next to the pharmacy",
            "zone": 1,
            "zip_code": "11511",
            "google_maps_link": "https://maps.app.goo.gl/..."
        }
    },
    "packages": [
        { "package_size": 1, "description": "2 T-shirts", "fragile": false },
        { "package_size": 2, "description": "Perfume", "fragile": true }
    ],
    "cash_amount": 450,
    "declared_value": 400,
    "merchant_order_reference": "ORDER-1001",
    "order_notes": "Please call before delivery",
    "is_customer_allowed_to_open_packages": true,
    "preferred_date": "2026-12-20",
    "pickup_point": 55,
    "return_point": 56
}
```

### Customer fields

| Field | Required | Description |
|:------|:--------:|:------------|
| `customer.full_name` | Yes | The customer's name. You can send `first_name` and `last_name` instead. |
| `customer.phone` | Yes | An Egyptian mobile number, for example `01012345678`. `+20` / `0020` prefixes are accepted. |
| `customer.email` | No | The customer's email. |
| `customer.secondary_phone` | No | A second number. Must start with `0`. |
| `customer.address.line_1` | Yes | Street and building number. |
| `customer.address.line_2` | Yes | Building, floor, flat or other details. **Cannot be empty.** |
| `customer.address.line_3` | No | Landmark or extra directions. |
| `customer.address.zone` | Yes | The zone ID from [Geographic Availability](#geographic-availability). |
| `customer.address.zip_code` | No | 5-digit postal code. |
| `customer.address.google_maps_link` | No | A Google Maps link to the exact location. `latitude` and `longitude` are also accepted. |

### Package fields

| Field | Required | Description |
|:------|:--------:|:------------|
| `packages` | Yes | A list of 1 to 4 packages. Packages after the fourth are ignored. |
| `packages[].package_size` | Yes | `1` to `4`. See [Package Sizes](#package-sizes). |
| `packages[].description` | No | What is inside. It appears on the shipping label. |
| `packages[].fragile` | No | `true` to mark the package as fragile. Default `false`. |

### Order fields

| Field | Required | Description |
|:------|:--------:|:------------|
| `cash_amount` | No | The amount (EGP) to collect from the customer on delivery. `0` or omitted for prepaid orders. |
| `declared_value` | No | The value of the goods (EGP), used for insurance. |
| `merchant_order_reference` | No | **Your** order number. Strongly recommended: you can search by it and it is sent in webhooks. Commas, quotes, tabs and new lines are replaced by spaces. |
| `order_notes` | No | Notes for the delivery agent. |
| `is_customer_allowed_to_open_packages` | No | `true` lets the customer open the package before paying. Default `false`. |
| `preferred_date` | No | Preferred delivery date, `YYYY-MM-DD`. |
| `pickup_point` | No | The ID of one of your pickup points. Defaults to your default pickup point. See [Pickup and Return Points](#pickup-and-return-points). |
| `return_point` | No | Where to send the package back if delivery fails. Defaults to your default return point. |
| `is_counter_dropoff` | No | `true` if you will drop the package off at a ShipBlu warehouse instead of having it picked up. |
| `discount_code` | No | A ShipBlu discount code, up to 20 characters. |

{: .note }
> The **service level** (for example *Standard* or *Express*) is not something you send. ShipBlu sets it
> from your plan, the destination zone and the package sizes, and returns it in the response.

### Response

`201 Created` with the full order. The fields you will use most:

```json
{
    "id": 123456,
    "tracking_number": "1123456789012",
    "status": "created",
    "merchant_order_reference": "ORDER-1001",
    "cash_amount": 450.0,
    "service_level": 1,
    "estimated_date": null,
    "created": "2026-12-13T10:15:30.123456+02:00",
    :
    <response trimmed for clarity>
}
```

- Save the **`id`**: you need it to update, cancel or track the order.
- Save the **`tracking_number`**: it is printed on the label and used for shipping labels, tracking and
  pickup requests.
- `estimated_date` is empty until ShipBlu picks the order up.

### Avoid duplicate orders

If your request times out, you can't know whether the order was created. Send an
`Idempotency-Key` header with a new UUID for every order and reuse it when you retry.
ShipBlu then returns the existing order with `200 OK` instead of creating a second one. If the first
request is still being processed, you get `429`; wait a moment and retry with the same key.
See [Idempotency](api-basics#idempotency-safe-retries).

---

## List and Find Orders

### List

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     '{{ site.production_api_url }}/delivery-orders/?limit=25'
```

```json
{
    "next": "{{ site.production_api_url }}/delivery-orders/?cursor=cD0xMjM0&limit=25",
    "previous": null,
    "results": [
        {
            "id": 123456,
            "tracking_number": "1123456789012",
            "status": "out_for_delivery",
            "merchant_order_reference": "ORDER-1001",
            "cash_amount": 450.0,
            "customer": { ... },
            "packages": [ ... ],
            "created": "2026-12-13T10:15:30.123456+02:00",
            "pickup_date": "2026-12-14T09:02:11.000000+02:00",
            "estimated_date": "2026-12-16",
            "delivered_date": null,
            "delivery_attempts": 0,
            "on_hold": null
        },
        :
        <response trimmed for clarity>
    ]
}
```

Order lists use **cursor pagination**: follow the `next` URL to get the next page. There is no
`count` or `offset`. See [Pagination](api-basics#pagination).

### Filters

Add any of these query parameters to narrow the list:

| Parameter | Example | Description |
|:----------|:--------|:------------|
| `tracking_number` | `?tracking_number=1123456789012` | One or more tracking numbers, separated by spaces (up to 25). Partial numbers also match. |
| `merchant_order_reference` | `?merchant_order_reference=ORDER-1001` | One or more of your references, separated by commas or spaces (up to 25). Partial values also match. |
| `status` | `?status=delivered,returned` | One or more statuses, separated by commas. |
| `status_except` | `?status_except=cancelled` | Exclude one status. |
| `created_after` / `created_before` | `?created_after=2026-12-01&created_before=2026-12-13` | Creation date range, `YYYY-MM-DD`. |
| `pickup_date_after` / `pickup_date_before` | `?pickup_date_after=2026-12-01` | Pickup date range. |
| `delivered_date_after` / `delivered_date_before` | `?delivered_date_after=2026-12-01` | Delivery date range. |
| `phone` | `?phone=01012345678` | The customer's phone in local format (`01…`). Partial values match. Separate several with spaces (up to 25). |
| `on_hold` | `?on_hold=true` | Only orders that are (or are not) on hold. |
| `is_label_printed` | `?is_label_printed=false` | Only orders whose label has (or has not) been printed. |
| `search` | `?search=Mona` | Search by customer name, phone, tracking number or reference. Partial, case-sensitive match; separate several terms with spaces. |
| `limit` | `?limit=100` | Page size. Default 25. |

{: .tip }
> `tracking_number` and `merchant_order_reference` match partially, so `?tracking_number=11234` returns every
> order whose tracking number contains `11234`. Check the exact value in the results.

### Retrieve one order

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' {{ site.production_api_url }}/delivery-orders/<order-id>/
```

The detail response includes the list fields (except `metadata`), plus the price breakdown
(`order_price`) and the order's `tracking_events` (its status history).

---

## Request Pickup

A new order stays in `created` until you ask ShipBlu to collect it. Request pickup when the package
is packed and labelled.

```shell
curl -X POST -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     '{{ site.production_api_url }}/delivery-orders/request-pickup/?tracking_numbers=1123456789012,1123456789013'
```

- Send one or more tracking numbers, separated by commas. No request body is needed.
- The orders move to `pickup_requested`, and the response (`201 Created`) lists the status changes made.
- Orders in a zone we don't cover are skipped.

{: .warning }
> If you leave out `tracking_numbers`, pickup is requested for **every** order of yours that is still in
> `created`. Always send the tracking numbers you mean.

{: .note }
> Your account manager can turn on **automatic processing** for your account. Every new order is then
> moved to `pickup_requested` about 30 seconds after you create it, and you don't need this call.

---

## Update an Order

```shell
curl -X PATCH {{ site.production_api_url }}/delivery-orders/<order-id>/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{
        "cash_amount": 500,
        "order_notes": "Customer asked for delivery after 5 pm"
     }'
```

Send only the fields you want to change. You can update:

`customer` (including the address and zone), `cash_amount`, `declared_value`, `merchant_order_reference`,
`order_notes`, `is_customer_allowed_to_open_packages`, `is_counter_dropoff`, `preferred_date`,
`pickup_point`, `return_point` and `discount_code`.

Rules:

- Orders can be updated until they reach a final status: `delivered`, `returned`, `returned_to_origin`,
  `forfeited`, `lost`, `damaged` or `cancelled`.
- **Packages can't be changed** with this endpoint. To change them, cancel the order and create a new one.
- Once the order has been picked up, `cash_amount` can't be set below the order's shipping price
  (`Order COD cannot be updated.`).
- Changing the zone can change the service level and the price.

---

## Cancel an Order

Cancel an order by adding a `cancelled` tracking event. The body is a **list**, so you can
cancel several orders at once. Use the order **`id`**, not the tracking number.

```shell
curl -X POST {{ site.production_api_url }}/tracking/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '[
        { "order": 123456, "status": "cancelled" }
     ]'
```

- You can cancel an order until ShipBlu picks it up, for example while it is `created`,
  `pickup_requested`, `out_for_pickup`, `pickup_rescheduled` or `return_requested`.
- Once ShipBlu has picked the order up, it can't be cancelled (`Cannot cancel in-network order!`).
  To stop the delivery, contact support.
- When you send more than one order, they are processed in the background. Add `?per_shipment=true`
  to process up to 100 orders immediately and get a result for each one.

The same endpoint also accepts `"status": "pickup_requested"` to request pickup by order ID.

---

## Print Shipping Labels

Every package needs a ShipBlu shipping label. Get labels for one or more orders by tracking number:

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     '{{ site.production_api_url }}/orders/shipping-label/?tracking_numbers=1123456789012,1123456789013&type=pdf' \
     --output labels.pdf
```

| Parameter | Values | Description |
|:----------|:-------|:------------|
| `tracking_numbers` | `A,B,C` | **Required.** Comma-separated tracking numbers. Delivery, return and exchange orders can be mixed. |
| `type` | `pdf` (default) or `html` | The label format. |
| `one_per_page` | `true` | Standard PDF only: one label per A4 page instead of two. |
| `thermal` | `true` / `false` | `true` returns labels sized for thermal label printers. The default is your **Label format** preference. |
| `minimized` | `true` | HTML only: returns compact label parts to merge into your own label. Any value turns it on (even `false`), so leave the parameter out to get the full label. |
| `sort_by_reference` | `true` / `false` | Sort the labels by your `merchant_order_reference`: all-numeric references first, highest number first, then the others in reverse alphabetical order. The default is your **Batch print order** preference. |

{: .note }
> Your default label format (**Standard** or **Thermal**) and batch print order are set in the merchant app
> under **Settings → Preferences → Shipping labels**. To print one order's label from the merchant app,
> open the order and click **Print AWB**.

![Settings → Preferences: Pickups and Shipping labels (Label format and Batch print order)](/assets/img/merchant-app/settings-preferences.png)

If an order has several packages, you get one label per package.

### PDF labels

`type=pdf` returns one PDF file with the labels of all the orders you asked for. Standard labels come
two per A4 page; add `one_per_page=true` for one per page.

### HTML labels

`type=html` returns a single `<div>` element you can inject into your own HTML page.

This is helpful if your system also prints a pick-and-pack slip: inject ShipBlu's label between your
own documents and print everything in one go.

### Minimized HTML labels

`type=html&minimized=true` returns JSON with a `packages` list. Each item is a small `<div>` with the
operational parts of a ShipBlu label. Use this to merge ShipBlu's details into a label you design yourself.

```json
{
    "packages": [
        "<div> ... </div>",
        "<div> ... </div>"
    ]
}
```

### Errors

| Error | Cause |
|:------|:------|
| `Cannot generate a shipping label for unzoned orders.` | One of the orders has no valid zone. Update its address first. |
| `Tracking numbers not found` | One or more tracking numbers don't exist or don't belong to your account. |

You can also print the label of a single order with `GET delivery-orders/<order-id>/shipping-label/`
or `GET returns/<order-id>/shipping-label/` (same `type` and `minimized` options).

---

## Track an Order

### Push: webhooks (recommended)

Register a webhook and ShipBlu sends each status change to your server as it happens.
See [Webhooks](webhooks).

### Pull: by tracking number

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     '{{ site.production_api_url }}/delivery-orders/?tracking_number=1123456789012'
```

The filter matches tracking numbers that contain the value, so check `tracking_number` in the results.
The `status` field is the order's current status. The order detail (`GET delivery-orders/<order-id>/`)
includes the full status history in `tracking_events`.

### Status history only

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     '{{ site.production_api_url }}/tracking/?order=<order-id>'
```

This returns the order's tracking events (paginated with `limit` and `offset`), each with a `status`,
the time it was `created` and a `comment` (for example the reason for a failed delivery attempt).

Useful fields on an order while it is on its way:

| Field | Description |
|:------|:------------|
| `status` | Current status. See [Order Statuses](statuses). |
| `estimated_date` | The date we expect to deliver. |
| `pickup_date` | When ShipBlu picked the order up. |
| `delivered_date` | When the order was delivered. |
| `delivery_attempts` | How many times delivery has been attempted. |
| `rto_requested` | `true` once the order is being returned to you. Only on the order detail (`GET delivery-orders/<order-id>/`). |
| `on_hold` | The time the order was put on hold, or `null`. |

---

## Returns

A **return** order collects a package from your customer and brings it back to you.
It works like a delivery order, with its own endpoint:

```shell
curl -X POST {{ site.production_api_url }}/returns/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{
        "customer": {
            "full_name": "Mona Ahmed",
            "phone": "01012345678",
            "address": {
                "line_1": "12 El Tahrir St.",
                "line_2": "Building 4, Floor 2, Flat 7",
                "zone": 1
            }
        },
        "packages": [
            { "package_size": 1, "description": "Wrong size T-shirt" }
        ],
        "order_notes": "Customer is returning a T-shirt",
        "cash_amount": 0,
        "merchant_order_reference": "RETURN-1001"
     }'
```

- The body is the same as a [delivery order](#create-a-delivery-order), with two differences:
  - **`order_notes` is required.** Describe what is being returned.
  - **`cash_amount` is the amount to refund** to the customer when the package is collected.
- Return tracking numbers start with `2` or `32`.
- If automatic processing is on for your account, ShipBlu requests the collection for you right after
  you create the return. Otherwise request it by moving the order to `return_requested` through
  `POST tracking/` (`[{"order": <id>, "status": "return_requested"}]`).
- List, retrieve and update with `GET returns/`, `GET returns/<order-id>/` and `PATCH returns/<order-id>/`.
  After pickup, the `cash_amount` can't be changed.

---

## Exchanges

An **exchange** delivers a new package to the customer and collects the old one in the same visit.
It creates two linked orders: a delivery leg and a return leg.

### Create a standalone exchange (v2, recommended)

You don't need an existing order. Note the **`/api/v2/`** path:

```shell
curl -X POST https://api.shipblu.com/api/v2/exchanges/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{
        "customer": {
            "full_name": "Mona Ahmed",
            "phone": "01012345678",
            "address": {
                "line_1": "12 El Tahrir St.",
                "line_2": "Building 4, Floor 2, Flat 7",
                "zone": 1
            }
        },
        "packages": [
            { "package_size": 1, "description": "T-shirt, size L" }
        ],
        "cash_amount": 50,
        "merchant_order_reference": "EXCH-1001"
     }'
```

| Field | Required | Description |
|:------|:--------:|:------------|
| `customer` | Yes | Same as a delivery order. |
| `packages` | Yes | The new package(s) you are sending. |
| `cash_amount` | No | Amount to collect from the customer (for example a price difference). |
| `refund_amount` | No | Amount to refund the customer, paid on the return leg. |
| `merchant_order_reference` | No | Your reference. Both legs are stored with the same reference. |
| `order_notes`, `declared_value`, `is_customer_allowed_to_open_packages`, `is_counter_dropoff` | No | Same as a delivery order. |

The response includes both legs: `delivery_order` (tracking number starting with `31`) and
`return_order` (starting with `32`). Track and label each leg like a normal order. Request pickup for
the delivery leg only: ShipBlu requests the return leg automatically.

### Exchange an existing delivery order (v1)

```shell
curl -X POST {{ site.production_api_url }}/exchanges/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{
        "order": 123456,
        "old_packages": [ { "package_size": 1 } ],
        "new_packages": [ { "package_size": 1, "description": "T-shirt, size L" } ],
        "cash_amount": 0,
        "refund_amount": 0
     }'
```

`order` is the ID of the original delivery order. List and retrieve exchanges with `GET exchanges/` and
`GET exchanges/<id>/`.

---

## Cash Collections

A **cash collection** sends an agent to collect money from a customer, with no package.

```shell
curl -X POST {{ site.production_api_url }}/cash-collections/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{
        "customer": {
            "full_name": "Mona Ahmed",
            "phone": "01012345678",
            "address": {
                "line_1": "12 El Tahrir St.",
                "line_2": "Building 4, Floor 2, Flat 7",
                "zone": 1
            }
        },
        "amount": 1500,
        "preferred_date": "2026-12-20"
     }'
```

- `amount` is the amount to collect, in EGP. Always send it: if you leave it out, the request is created with 0.
- Cash collection tracking numbers start with `4`.
- If automatic processing is on for your account, ShipBlu requests the collection for you. Otherwise
  request it with `POST tracking/cash-collections/`:
  `[{"cash_collection_request": <id>, "status": "collection_requested"}]`.
- Cancel the same way, with `"status": "cancelled"`.
- List and retrieve with `GET cash-collections/` and `GET cash-collections/<id>/`.

Cash collection statuses are listed on the [Order Statuses](statuses#cash-collection-statuses) page.

---

## Pickup and Return Points

Your **pickup points** are where ShipBlu collects your packages. Your **return points** are where
failed deliveries and returns are brought back. Sign-up creates a default of each from your address.

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' {{ site.production_api_url }}/pickup-points/
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' {{ site.production_api_url }}/return-points/
```

```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 55,
            "is_default": true,
            "address": {
                "line_1": "5 Mostafa El Nahas St.",
                "line_2": "Floor 3",
                "zone": 12
            }
        }
    ]
}
```

Send the `id` as `pickup_point` or `return_point` when you create an order to use something other than
the default. You can add and edit addresses in the merchant app.

---

## What's Next?

Bravo! You made it to the end.

- Get status updates pushed to you: [Webhooks](webhooks)
- Learn every status: [Order Statuses](statuses)
- Explore every endpoint and field: [API Reference](api-reference)
