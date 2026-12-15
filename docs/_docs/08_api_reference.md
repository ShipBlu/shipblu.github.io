---
layout: default
title: API Reference
nav_order: 8
description: "Interactive Swagger reference, Postman collection and endpoint summary"
permalink: /api-reference
redirect_from:
  - /js-client
last_modified_date: 2026-12-14
---

# API Reference
{: .fs-9 }

Try every endpoint from your browser, or browse the summary below.
{: .fs-6 .fw-300 }

## Swagger (interactive)

The interactive reference lists every endpoint with its fields and lets you send real requests:

[Open Swagger]({{ site.swagger_url }}){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }

1. Open [{{ site.swagger_url }}]({{ site.swagger_url }}).
2. Click **Authorize**.
3. Enter `Api-Key <YOUR-API-KEY>`, with the word `Api-Key`, a space, then your key.
4. Open any endpoint, click **Try it out**, then **Execute**.

<div style="text-align:center"><img src="/assets/img/swagger.png" alt="ShipBlu Swagger interface" /></div>

{: .warning }
> Swagger sends its requests to the **sandbox** (staging) environment, so use a key from a sandbox account.
> Don't have one? [Create a sandbox account]({{ site.signup_url }}) and generate a key under
> **Settings → Integrations**. See [Environments](api-basics#environments).

## Postman collection

Download [ShipBluAPI.json](/assets/js/ShipBluAPI.json) and import it into Postman (**File → Import**).
Then open the collection's **Variables** tab and set:

| Variable | Value |
|:---------|:------|
| `baseUrl` | `{{ site.sandbox_api_url }}` (default) or `{{ site.production_api_url }}` |
| `baseUrlV2` | `https://api.staging.shipblu.com/api/v2` (default) or `https://api.shipblu.com/api/v2`. Used by the v2 exchange requests. |
| `apiKey` | `Api-Key <YOUR-API-KEY>` |

## Endpoint summary

Paths are relative to the base URL `{{ site.production_api_url }}`, unless they start with `/api/v2/`.

### Account

| Method | Path | Description |
|:-------|:-----|:------------|
| `GET` | `merchants/` | Your merchant account details. |
| `GET` | `pickup-points/` | Your pickup points. |
| `GET` | `return-points/` | Your return points. |

### Coverage and pricing

| Method | Path | Description |
|:-------|:-----|:------------|
| `GET` | `governorates/` | Governorates we cover. |
| `GET` | `governorates/<id>/cities/` | Cities in a governorate. |
| `GET` | `cities/<id>/zones/` | Covered zones in a city. |
| `GET` | `package-sizes/?type=flyer` | Package sizes. Only sizes 1 to 4 are accepted on orders; size 5 (Oversize) is listed but not accepted. |
| `POST` | `pricing/orders/<type>/` | Price quote. `<type>` is `delivery`, `return`, `exchange` or `cash-collection`. |

### Delivery orders

| Method | Path | Description |
|:-------|:-----|:------------|
| `GET` | `delivery-orders/` | List and filter orders (cursor pagination). |
| `POST` | `delivery-orders/` | Create an order. Supports `Idempotency-Key`. |
| `GET` | `delivery-orders/<id>/` | Get one order with its status history. |
| `PATCH` | `delivery-orders/<id>/` | Update an order. |
| `POST` | `delivery-orders/request-pickup/?tracking_numbers=A,B` | Request pickup. Without `tracking_numbers`, requests pickup for all your orders in `created` status. Orders not in `created`, or not in a covered zone, are skipped. |
| `GET` | `delivery-orders/<id>/shipping-label/` | Shipping label of one order. |

### Returns, exchanges and cash collections

| Method | Path | Description |
|:-------|:-----|:------------|
| `GET` / `POST` | `returns/` | List or create return orders. |
| `GET` / `PATCH` | `returns/<id>/` | Get or update a return. |
| `GET` | `returns/<id>/shipping-label/` | Shipping label of one return. |
| `POST` | `/api/v2/exchanges/` | Create a standalone exchange. |
| `GET` / `POST` | `exchanges/` | List exchanges, or exchange an existing delivery order. |
| `GET` | `exchanges/<id>/` | Get one exchange. |
| `GET` / `POST` | `cash-collections/` | List or create cash collections. |
| `GET` | `cash-collections/<id>/` | Get one cash collection. |

### Status changes, labels and tracking

| Method | Path | Description |
|:-------|:-----|:------------|
| `POST` | `tracking/` | Cancel orders or request pickup / return: `[{"order": <id>, "status": "..."}]`. |
| `GET` | `tracking/?order=<id>` | Status history of an order. |
| `POST` | `tracking/cash-collections/` | Request or cancel cash collections. |
| `GET` | `orders/shipping-label/?tracking_numbers=A,B&type=pdf` | Shipping labels for many orders. |

### Webhooks

| Method | Path | Description |
|:-------|:-----|:------------|
| `GET` / `POST` | `webhooks/` | List or create webhooks. |
| `GET` / `PATCH` / `DELETE` | `webhooks/<id>/` | Manage one webhook. |
| `POST` | `webhooks/<id>/test/` | Send a test event. |
| `GET` | `webhooks/<id>/events/` | Delivery log. |

See [Webhooks](webhooks) for details.

## Working on a new integration?

We would love to hear from you. Email [tech@shipblu.com](mailto:tech@shipblu.com) with your account name
and what you are building, and our engineering team will help you get it live.
