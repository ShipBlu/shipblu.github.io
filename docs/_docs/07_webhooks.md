---
layout: default
title: Webhooks
nav_order: 7
description: "Receive ShipBlu order status updates on your own HTTPS endpoint"
permalink: /webhooks
last_modified_date: 2026-12-14
---

# Webhooks
{: .fs-9 .no_toc }

Get ShipBlu status updates as they happen, instead of polling the API.
{: .fs-6 .fw-300 }

When an order you are subscribed to changes status, ShipBlu sends a `POST` request with a JSON body
to a URL on your server. You can set up webhooks in the merchant app or through the API.

<details open markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

## Set up a webhook in the merchant app

1. Sign in to the merchant app and open **Settings → Integrations**.
2. On the **Webhook endpoints** card, click **Add webhook**.
3. Fill in the form:
   - **Endpoint**: your HTTPS URL, for example `https://store.example.com/shipblu/webhook`.
     It must start with `https://`.
   - **Subscribed to**: open **Choose events** and tick the shipment events you want. Use
     **Select all** to get every event.
   - **Headers** (optional): a JSON object with headers ShipBlu should send with every request,
     for example `{"Authorization": "Bearer my-secret-token"}`. Use this to check that a request
     really comes from ShipBlu (see [Security](#security)).
4. Click **Add webhook**.

![The Add webhook form: Endpoint, Subscribed to and optional Headers](/assets/img/merchant-app/add-webhook.png)

Your endpoints are listed on the **Webhook endpoints** card, with the events each one is subscribed to,
its **Status**, its **Last delivery** and when it was **Created**. On each row:

- The **lightning** icon sends a test event to the endpoint.
- The **bin** icon deletes the endpoint.
- The **⋯** menu has **View delivery log** and **Edit endpoint**.

The **Status** column shows whether the endpoint is *Active*, *Failing* or has had *No deliveries yet*.
When endpoints are failing, a banner at the top of the Integrations tab tells you how many, with a
link to the delivery log.

![The Webhook endpoints card, listing each endpoint with its events, status and row actions](/assets/img/merchant-app/api-key-and-webhooks.png)

{: .note }
> The **Send test event** button inside the Add webhook form is marked *Coming soon*. Save the endpoint
> first, then use the lightning icon on its row.

## Events

You can subscribe to any of these statuses. See [Order Statuses](statuses) for what each one means.

| Event | Sent when |
|:------|:----------|
| `out_for_pickup` | An agent is on the way to collect the order. |
| `picked_up` | The order was picked up. |
| `in_transit` | The order arrived at a ShipBlu warehouse. |
| `en_route` | The order is moving between warehouses. |
| `out_for_delivery` | The order is out for delivery today. |
| `delivery_attempted` | A delivery attempt failed. The reason is in `message`. |
| `delivered` | The order was delivered. |
| `return_to_origin` | The order is being returned to you. |
| `out_for_return` | The order is on its way back to you today. |
| `return_attempted` | A return attempt failed. |
| `return_postponed` | The return was postponed. |
| `returned` | The order was returned to you. |
| `cancelled` | The order was cancelled. |
| `cod_change` | The cash on delivery amount changed. |
| `forfeited` | The order was closed without being delivered or returned. |
| `in_processing` | Marketplace orders only: the package is being processed at the fulfillment center. |

{: .note }
> Only the events above are sent. Other statuses, including `created`, `pickup_requested`,
> `pickup_rescheduled`, `return_requested`, `return_refused`, `on_hold`, `damaged` and `lost`, are not
> sent as webhooks. Check them with the API.

## Payload

ShipBlu sends a `POST` request with `Content-Type: application/json`, plus any headers you configured:

```json
{
    "timestamp": "2026-12-14 13:45:10.512371+00:00",
    "tracking_number": "1123456789012",
    "merchant_order_reference": "ORDER-1001",
    "status": "delivery_attempted",
    "customer": {
        "full_name": "Mona Ahmed",
        "phone": "01012345678"
    },
    "message": "Customer did not answer the phone"
}
```

| Field | Description |
|:------|:------------|
| `timestamp` | When the status change happened. |
| `tracking_number` | The ShipBlu tracking number of the order. |
| `merchant_order_reference` | Your own reference, as you sent it when creating the order (`null` if you didn't). |
| `status` | The new status. One of the [events](#events) above. |
| `customer.full_name` / `customer.phone` | The order's customer. |
| `message` | The reason for a failed attempt on `delivery_attempted`. An empty string for other events. |

## Responding to a webhook

- Reply with any **`2xx`** status code within **10 seconds**. A short JSON body such as
  `{"received": true}` is best.
- Do your heavy work (updating your database, emailing the customer, ...) **after** replying,
  for example in a background job.
- Webhooks are sent about 10 seconds after the status change and may arrive **out of order** or, rarely,
  **more than once**. Use `tracking_number` + `status` + `timestamp` to ignore duplicates, and don't move
  an order backwards to an older status.

{: .warning }
> **Failed deliveries are not redelivered.** If ShipBlu can't connect to your endpoint, it retries up to
> 3 times right away. Timeouts and error responses are not retried, and a failed event is never sent
> again. Check the **delivery log**
> regularly, and run a daily sync with `GET delivery-orders/?status=...` as a safety net.

## Security

ShipBlu does not sign webhook requests. To make sure a request comes from ShipBlu:

1. Always use an **HTTPS** endpoint.
2. Add a **secret header** when you create the webhook, for example
   `{"X-ShipBlu-Token": "<a-long-random-value>"}`.
3. Reject any request without that exact header value.
4. For sensitive actions, confirm the status with the API (`GET delivery-orders/?tracking_number=...`)
   before acting on it.

## Testing your endpoint

In the merchant app, choose **Send test event** on the webhook's row. Enter a **Merchant order reference**
and pick a **Status** your webhook is subscribed to.

Through the API:

```shell
curl -X POST {{ site.production_api_url }}/webhooks/<webhook-id>/test/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{ "merchant_order_reference": "ORDER-1001", "status": "delivered" }'
```

The test request sent to your endpoint has a short body with only `merchant_order_reference` and `status`.
The API answers with your endpoint's response:

```json
{
    "data": { "received": true },
    "status_code": 200
}
```

If your endpoint is unreachable or doesn't reply with JSON, `data` is
`"Failed to deliver event. Check the endpoint!"`.

## Manage webhooks with the API

All webhook endpoints use your API key.

| Method | Path | Description |
|:-------|:-----|:------------|
| `GET` | `webhooks/` | List your webhooks (paginated with `limit` / `offset`). |
| `POST` | `webhooks/` | Create a webhook. |
| `GET` | `webhooks/<id>/` | Get one webhook. |
| `PATCH` | `webhooks/<id>/` | Change the endpoint, events or headers. |
| `DELETE` | `webhooks/<id>/` | Delete a webhook. |
| `POST` | `webhooks/<id>/test/` | Send a test event. |
| `GET` | `webhooks/<id>/events/` | The delivery log of this webhook. |

### Create a webhook

```shell
curl -X POST {{ site.production_api_url }}/webhooks/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{
        "endpoint": "https://store.example.com/shipblu/webhook",
        "subscribed_to": ["picked_up", "out_for_delivery", "delivery_attempted", "delivered", "returned", "cancelled"],
        "headers": "{\"X-ShipBlu-Token\": \"a-long-random-value\"}"
     }'
```

| Field | Required | Description |
|:------|:--------:|:------------|
| `endpoint` | Yes | Your HTTPS URL. The API also accepts `http://`, but don't use it in production. |
| `subscribed_to` | No, but needed | A list of [events](#events). If you leave it out, the webhook gets no events. |
| `headers` | No | Extra headers to send, as a **JSON object encoded as a string** (note the escaped quotes above). Sending a plain object fails with `Headers must be a json.` |

Response `201 Created`:

```json
{
    "id": 42,
    "endpoint": "https://store.example.com/shipblu/webhook",
    "subscribed_to": ["picked_up", "out_for_delivery", "delivery_attempted", "delivered", "returned", "cancelled"],
    "headers": { "X-ShipBlu-Token": "a-long-random-value" },
    "merchant": 1234,
    "created": "2026-12-13T10:15:30.123456+02:00",
    "modified": "2026-12-13T10:15:30.123456+02:00"
}
```

### Delivery log

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     '{{ site.production_api_url }}/webhooks/<webhook-id>/events/'
```

Each entry has the `payload` that was sent, your endpoint's `response`, and a `status`: `queued`,
`success` or `fail`.
