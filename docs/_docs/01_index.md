---
layout: default
title: Home
nav_order: 1
description: "Connect your online store to ShipBlu last-mile delivery: store plugins, REST API and webhooks."
permalink: /
last_modified_date: 2026-12-14
---

# Integrate Your Store with ShipBlu
{: .fs-9 }

Create delivery, return, exchange and cash collection orders from your store,
print shipping labels and get status updates without leaving your own system.
{: .fs-6 .fw-300 }

[Create your account]({{ site.signup_url }}){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[Get started with the API](quick-start){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## How it works

1. **Create a ShipBlu merchant account.** Sign-up takes about two minutes. See [Create Your Account](create-account).
2. **Generate your API key** in the merchant app, under **Settings → Integrations**. See [Quick Start](quick-start).
3. **Connect your store**, either with one of the ready-made plugins below or by calling the REST API yourself.
4. **Track every shipment** in the merchant app, through the API or with [webhooks](webhooks) that send you each status change as it happens.

## Choose your integration

All integrations use the same API key. You can find it in the merchant app under
**Settings → Integrations → API key**.

| Platform | How to connect | Guide |
|:---------|:---------------|:------|
| **Shopify** | Install the ShipBlu app from the Shopify App Store, then link it with your API key. | [Install on Shopify](https://apps.shopify.com/shipblu) |
| **WooCommerce** | Install the ShipBlu plugin, then paste your API key. | [WooCommerce set-up guide](https://support.shipblu.com/en/support/solutions/articles/154000222386-woocommerce) |
| **Zammit** | Enable ShipBlu in Zammit under **Shipping**. | [Zammit set-up guide](https://support.shipblu.com/en/support/solutions/articles/154000223217) |
| **Magento** | Install the ShipBlu extension, then paste your API key. | [Magento set-up guide](https://support.shipblu.com/en/support/solutions/articles/154000223977) |
| **Custom store** | Call the ShipBlu REST API from your own code. | [Quick Start](quick-start) |

You can also find the **Connect** buttons and guides inside the merchant app, on the
**Store connections** card under **Settings → Integrations**.

![The Store connections card with Shopify, WooCommerce, Zammit and Magento](/assets/img/merchant-app/settings-integrations.png)

## Custom eCommerce store

The ShipBlu REST API is for merchants who have a ShipBlu account and want to
connect their own custom-built store to our delivery service. With the API you can:

- Look up the governorates, cities and zones we cover ([Tutorial](tutorial#geographic-availability))
- Get a price quote before you ship ([Tutorial](tutorial#get-a-price-quote))
- Create, update, cancel and track delivery, return, exchange and cash collection orders ([Tutorial](tutorial))
- Request pickups and print shipping labels in PDF or HTML ([Tutorial](tutorial#print-shipping-labels))
- Receive status updates on your own HTTPS endpoint ([Webhooks](webhooks))

[Get started now](quick-start){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }

---

## Documentation map

| Page | What you will find |
|:-----|:-------------------|
| [Create Your Account](create-account) | Every sign-up step, the fields we ask for and what happens after you sign up |
| [Quick Start](quick-start) | Generate your API key and make your first request in five minutes |
| [API Basics](api-basics) | Environments, authentication, pagination, errors, idempotency and language |
| [Tutorial](tutorial) | The full order flow, step by step, with request and response examples |
| [Order Statuses](statuses) | Every status an order can have and what it means |
| [Webhooks](webhooks) | Receive status updates on your server instead of polling |
| [API Reference](api-reference) | The interactive Swagger reference and the Postman collection |
| [Merchant App Guide](merchant-app) | A tour of the merchant app: every page, what it is for, with screenshots |

---

## Getting Help

Our team is always here to help.

- Technical and API questions: [tech@shipblu.com](mailto:tech@shipblu.com)
- Account, billing and operations: [ShipBlu Support Center]({{ site.support_url }})
- Found a mistake in these docs? [Open an issue on GitHub](https://github.com/ShipBlu/shipblu.github.io/issues/new/choose)
