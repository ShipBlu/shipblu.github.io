---
layout: default
title: API Basics
nav_order: 4
description: "Environments, authentication, pagination, errors, idempotency and language in the ShipBlu API"
permalink: /api-basics
last_modified_date: 2026-12-14
---

# API Basics
{: .fs-9 .no_toc }

The rules that apply to every request.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

## Environments

ShipBlu has two separate environments. Accounts, API keys and orders do not move between them.

| | Sandbox (staging) | Production |
|:--|:--|:--|
| **Use it for** | Building and testing your integration | Real orders that ShipBlu picks up and delivers |
| **Merchant app** | [{{ site.sandbox_app_url }}]({{ site.sandbox_app_url }}) | [{{ site.production_app_url }}]({{ site.production_app_url }}) |
| **Sign up** | [{{ site.signup_url }}]({{ site.signup_url }}) | [{{ site.production_signup_url }}]({{ site.production_signup_url }}) |
| **API base URL** | `{{ site.sandbox_api_url }}` | `{{ site.production_api_url }}` |
| **Swagger reference** | [{{ site.swagger_url }}]({{ site.swagger_url }}) | |
| **Phone verification at sign-up** | Any code is accepted | A real SMS code is required |

To get a sandbox account, [sign up]({{ site.signup_url }}) on the staging merchant app and generate
an API key there. Orders you create in the sandbox are never picked up or delivered.

{: .warning }
> Build and test against the sandbox first. In production, every order you create and request
> pickup for is a real shipment.

## Requests and responses

- All endpoints live under the base URL, for example `{{ site.production_api_url }}/delivery-orders/`.
- Send and receive **JSON**. Add `Content-Type: application/json` to every `POST`, `PATCH` and `PUT`.
- Paths end with a trailing slash (`/delivery-orders/`, `/delivery-orders/123/`).
- Use **HTTPS** only.
- Dates and times use ISO 8601, for example `2026-12-13T10:15:30.123456+02:00`.
- Money amounts are in **Egyptian pounds (EGP)**.
- Status values are lowercase with underscores, for example `out_for_delivery`. See [Order Statuses](statuses).

## Authentication

Send your API key in the `Authorization` header of every request, prefixed with `Api-Key` and a space:

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' {{ site.production_api_url }}/merchants/
```

| You get | Why |
|:--------|:----|
| `401 Unauthorized` | The header is malformed, for example `Api-Key` with no key after it. |
| `403 Forbidden` with `"You do not have permission to perform this action."` | The header is missing, the key is wrong or was regenerated, or your account cannot do this action. |
| `403 Forbidden` on any `POST`, `PATCH`, `PUT` or `DELETE` | Your account is **on hold** or **inactive**: it can read data but cannot make changes. An inactive account is reactivated by creating an order. For an on-hold account, contact ShipBlu support. |

Generate, regenerate or delete your key in the merchant app under **Settings → Integrations → API key**
([how](quick-start#step-1-generate-your-api-key)). Each account has exactly one key, and it has full
access to the account.

{: .note }
> If your account is inactive, creating a delivery order, return, cash collection or exchange
> (`exchanges/`) reactivates it automatically. Standalone exchanges (`/api/v2/exchanges/`) do not.

## Pagination

List endpoints return results one page at a time. There are two styles.

### Cursor pagination: order lists

Used by `delivery-orders/`, `returns/`, `exchanges/` and `cash-collections/`. The newest orders come first.

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     '{{ site.production_api_url }}/delivery-orders/?limit=50'
```

```json
{
    "next": "{{ site.production_api_url }}/delivery-orders/?cursor=cD0yMDI2LTEy&limit=50",
    "previous": null,
    "results": [ ... ]
}
```

- `limit` sets the page size. The default is 25.
- To get the next page, call the `next` URL exactly as returned. Don't build cursors yourself.
- `next` is `null` on the last page.
- There is **no `count`**, and `offset` is ignored. To get one order quickly, filter instead,
  for example by `tracking_number` or `merchant_order_reference`.

### Limit/offset pagination: everything else

Used by `merchants/`, `pickup-points/`, `return-points/`, `webhooks/` and `tracking/`.

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     '{{ site.production_api_url }}/tracking/?order=123&limit=25&offset=25'
```

```json
{
    "count": 60,
    "next": "...?limit=25&offset=50&order=123",
    "previous": "...?limit=25&order=123",
    "results": [ ... ]
}
```

### No pagination

Geography (`governorates/`, `governorates/<id>/cities/`, `cities/<id>/zones/`), `package-sizes/` and pricing quotes return a plain
JSON array or object.

## Errors

ShipBlu uses standard HTTP status codes.

| Code | Meaning |
|:-----|:--------|
| `200 OK` | The request succeeded. |
| `201 Created` | The order (or other object) was created. |
| `204 No Content` | The object was deleted. |
| `400 Bad Request` | Validation failed or the action isn't allowed. Read the body to find out why. |
| `401` / `403` | Authentication or permission problem. See [Authentication](#authentication). |
| `404 Not Found` | The object doesn't exist or isn't yours. (Updating another account's delivery order returns `403`.) |
| `429 Too Many Requests` | A request with the same `Idempotency-Key` is still being processed. See [Idempotency](#idempotency-safe-retries). |
| `5xx` | Something went wrong on our side. Retry later with the same `Idempotency-Key`. |

### Error body formats

**Field validation errors** name the field that failed, nested the same way as your request:

```json
{
    "customer": {
        "address": {
            "line_2": ["This field is required."]
        }
    }
}
```

**Business errors** usually come as a `message`:

```json
{ "message": "Service is not available for <plan> - <governorate>" }
```

Some endpoints use `detail` instead (shipping labels, status changes), and a few return a
list of messages or `non_field_errors`. Show the text to your team or log it. The text can change,
so don't build logic on its exact wording.

### Common errors

| Error | Cause and fix |
|:------|:--------------|
| `This field is required.` on `customer.address.line_2` | `line_2` is required and cannot be empty. Put the building, floor or flat there. |
| `No default pickup point found for this merchant` | Add a default pickup point in the merchant app, or send a `pickup_point` ID. |
| `Service is not available for ... - <governorate>` | Your plan does not cover that destination or package size. Check the zone and use package sizes 1 to 4. |
| `Cannot create order: Customer is blocked` | ShipBlu has blocked this customer's phone number. Contact support. |
| `Cannot cancel in-network order!` | The order has already been picked up. See [Cancel an order](tutorial#cancel-an-order). |
| `Your zone is currently uncovered. Please, contact support!` | Your account is still under location review. Pickups are enabled after it. |
| `Cannot generate a shipping label for unzoned orders.` | One of the orders has no valid zone. Update the customer's zone first. |
| `Tracking numbers not found` | One or more tracking numbers don't exist or aren't yours. |

## Idempotency (safe retries)

Network errors happen. To retry an order creation without risking a duplicate, send a unique
`Idempotency-Key` header (a UUID) with each **new** order:

```shell
curl -X POST {{ site.production_api_url }}/delivery-orders/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -H 'Idempotency-Key: 9b2f6c1e-4a7d-4f0e-9a51-2a3c7e8d1f40' \
     -d '<request-body>'
```

- If you retry with the **same key** within 24 hours, you get the order that was already created
  (`200 OK`) instead of a new one.
- If the first request is still being processed, you get `429`. Wait a second and retry. If you keep
  getting `429` for more than a minute, check with `?merchant_order_reference=` whether the order
  exists before retrying with a new key.
- The key must be a valid UUID, otherwise you get `400`.
- Generate a **new** key for every new order. Reuse a key only when retrying the same order.

Idempotency keys work on `POST delivery-orders/`. It is also good practice to always send your own
`merchant_order_reference`, so you can find an order later with `?merchant_order_reference=`.

## Language

Set `Accept-Language: ar` to get error messages in Arabic where a translation exists. Some messages
are only available in English.

```shell
curl -X POST {{ site.production_api_url }}/delivery-orders/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' -H 'Accept-Language: ar' \
     -H 'Content-Type: application/json' -d '{}'
```

Geography names are not affected by this header: each name already contains both languages,
for example `Cairo - القاهرة`.

## Rate limits

There are no published rate limits. Please be reasonable:

- Use [webhooks](webhooks) instead of polling for status changes.
- When you do poll, use filters (`status`, `created_after`, `tracking_number`) instead of
  downloading every order.
- Request pickup for many orders in one call (see [Request pickup](tutorial#request-pickup)).
