---
layout: default
title: Quick Start
nav_order: 3
description: "Generate your API key and make your first ShipBlu API request"
permalink: /quick-start
last_modified_date: 2026-12-14
---

# Quick Start
{: .fs-9 }

Go from a new account to your first API call in five minutes.
{: .fs-6 .fw-300 }

In this guide you will:

1. Generate your API key
2. Test your setup with one request
3. Create your first delivery order

Don't have an account yet? Start with [Create Your Account](create-account).

---

## Step 1: Generate your API key

Every API request is authenticated with your merchant **API key**. Each account has one key,
and the same key is used by your store plugin (Shopify, WooCommerce, ...) and by any direct API calls.

1. **Sign in to the merchant app.**
   Use the email and password you chose when you signed up.

2. **Open Settings.**
   Click **Settings** at the bottom of the left sidebar.

3. **Open the Integrations tab.**
   The tabs are *Profile, Business, Preferences, Users, **Integrations**, Product catalog* and *Payout accounts*.
   The tab has three cards: **Store connections**, **API key** and **Webhook endpoints**.

   ![The Integrations tab in Settings, with the Store connections card](/assets/img/merchant-app/settings-integrations.png)

4. **Generate the key.**
   On the **API key** card, click **Generate API key**. The message *"API key generated."* confirms it.
   If your account already has a key, the card shows it instead, and you can skip to the next step.

5. **Copy the key.**
   The key is shown masked. Click the **eye** icon next to it to see the full key, or **Copy** to copy it to your clipboard.

   ![The API key card: the masked key with the eye icon and Copy, then Regenerate and Delete key](/assets/img/merchant-app/api-key-and-webhooks.png)

{: .important }
> Treat your API key like a password. It gives full access to your merchant account,
> including creating and cancelling orders and managing webhooks. Keep it on your server only,
> never in a website's front-end code or a mobile app, and never share it by email or chat.

### Managing your key

You can come back to the **API key** card at any time:

| Action | What happens |
|:-------|:-------------|
| **Eye** icon / **Copy** | Shows or copies the current key. You can reveal it as often as you need. |
| **Regenerate** | Issues a new key. **The old key stops working immediately**, so update it everywhere you use it (store plugin, servers) or your store will stop creating shipments. |
| **Delete key** | Removes the key. Every integration using it stops working immediately. |

{: .note }
> Generating, regenerating or deleting an API key is not available while your account is on hold or inactive.

## Step 2: Test your setup

Open a terminal and run the request below. Replace `<YOUR-API-KEY>` with the key you copied.
It returns your merchant account details.

```shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     {{ site.production_api_url }}/merchants/
```

{: .note }
> Using a **sandbox** (staging) account? Send your requests to `{{ site.sandbox_api_url }}` instead.
> Keys from one environment do not work in the other. See [Environments](api-basics#environments).

Response `200 OK`:

```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1234,
            "name": "My Store",
            "display_name": "My Store",
            "status": "active",
            :
            <response trimmed for clarity>
        }
    ]
}
```

If you get `401` or `403` instead, check that:

- The header is exactly `Authorization: Api-Key <key>`, with a space after `Api-Key`
- You copied the whole key and it was not regenerated since
- You are calling the right environment (production or sandbox) for your account

## Step 3: Create your first order

Find a zone ID for your customer's area (see [Geographic Availability](tutorial#geographic-availability)),
then create a delivery order:

```shell
curl -X POST {{ site.production_api_url }}/delivery-orders/ \
     -H 'Authorization: Api-Key <YOUR-API-KEY>' \
     -H 'Content-Type: application/json' \
     -d '{
        "customer": {
            "full_name": "Mona Ahmed",
            "phone": "01012345678",
            "address": {
                "line_1": "12 El Tahrir St.",
                "line_2": "Building 4, Flat 7",
                "zone": 1
            }
        },
        "packages": [
            { "package_size": 1 }
        ],
        "cash_amount": 450,
        "merchant_order_reference": "ORDER-1001"
     }'
```

The response is `201 Created` with the new order. Its `tracking_number` is what you print on the
label and share with your customer.

**Congratulations!** You are all set to integrate your store with ShipBlu.

---

## What's next?

| I want to... | Go to |
|:-------------|:------|
| Understand pagination, errors and safe retries | [API Basics](api-basics) |
| Follow the full order flow: quote, create, pickup, label, track, cancel | [Tutorial](tutorial) |
| Know what each order status means | [Order Statuses](statuses) |
| Get status updates pushed to my server | [Webhooks](webhooks) |
| Try every endpoint in my browser | [API Reference](api-reference) |

## Postman collection

Prefer Postman? Download [the ShipBlu Postman collection](/assets/js/ShipBluAPI.json) and import it
(**File → Import**). Set the `apiKey` variable to `Api-Key <YOUR-API-KEY>`. The `baseUrl`
variable points to the sandbox by default; change it to `{{ site.production_api_url }}` for live orders,
and change `baseUrlV2` to `https://api.shipblu.com/api/v2` too.
