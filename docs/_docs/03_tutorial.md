---
layout: default
title: Tutorial
nav_order: 3
description: "Tutorial on Using Our API"
permalink: /tutorial
---

<style>
.point{
    color: #0f81a2
}
.list{
    color: #000
}
</style>

# ShipBlu API Tutorial

In this tutorial we will tell a story of a merchant who wants to integrate their online e-commerce store to our delivery service.

## Geographic Availability

The first question is "Where does ShipBlu operate?" To answer this question, you can explore what governorates we cover:

```Shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' -X GET https://api.shipblu.com/api/v1/governorates/
```

The response gives you back a list of governorates that are covered by ShipBlu Service.

```JSON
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
    ,
    {
        "id": 3,
        "name": "الساحل الشمالي - North Coast",
        "code": "EGSHL"
    },
    :
    :
    <response trimmed for clarity>
]
```

In each governorate, you can list the cities under it using:

```Shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' -X GET https://api.shipblu.com/api/v1/governorates/<governorate-id>/cities/
```

The response gives you back a list of cities that are served in that governorate. For example, querying for Cairo will give you:

```JSON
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
    {
        "id": 2,
        "name": "وسط البلد - Downtown Cairo",
        "governorate": {
            "id": 1,
            "name": "القاهرة - Cairo",
            "code": "EGC"
        }
    },
    {
        "id": 3,
        "name": "اكتوبر - October",
        "governorate": {
            "name": "الجيزة - Giza",
            "code": "EGGZ"
        }
    }
    :
    :
    <response trimmed for clarity>
]
```

We divide each city to zones to ensure delivering packages within the customer's preferred delivery window.
In order to get the zones of a city, call:

```Shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' -X GET https://api.shipblu.com/api/v1/cities/<city-id>/zones/
```

The response gives you back the list of zones covered in that city.

```JSON
[
    {
        "id": 1,
        "name": "التجمع الثالث - 3rd Settlement",
    },
    {
        "id": 2,
        "name": "التجمع الخامس - 5th Settlement",
    }
    :
    :
    <response trimmed for clarity>
]
```

## Service Levels

At ShipBlu, we strive to meet our service level agreements.
We take it seriously to plan a package delivery on the exact day we promise to delivery the package on.

In order to get the service levels for a governorate, you can use:

```Shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' -X GET https://api.shipblu.com/api/v1/service-availability/?governorate_id=<Governorate-ID>&subscription_id=<Subscription-ID>
```

where `subscription_id` is retrieved from the merchant info. The response object looks like:

```JSON
[
    {
        "governorate": {
            "id": 1,
            "name": "القاهرة - Cairo"
        },
        "service_level": {
            "id": 3,
            "name": "2 Days",
            "short_code": "2D",
            "description": "2 Business Days"
        },
        "package_size": {
            "id": 1,
            "name": "Small Flyer (20x25cm)",
            "short_code": "S-FLY",
            "description": "Small Flyer (20x25cm)"
        }
    },
    :
    :
    <response trimmed for clarity>
]
```

This represents a list of service availability where each object contains a `governorate`, a `service_level` and a `package_size`.
For example, a governorate that has 2 service levels (e.g. Overnight and 2 Days) and 2 package sizes (e.g. Small Flyer and Large Flyer) will return a list of 4 objects.

> **Why are they separate?**
  In some governorates, we are able to deliver mailers in a given service level, but large boxes take more time.
  That's why we cannot return this as a flat list of available service levels and package sizes.
  If you want to flatten the result, use a functional programming transformation, such as `unique`, to get unique service levels and/or package sizes.

## Orders

At this point, you are all set up to start creating orders on our system.
ShipBlu offers delivery, return, exchange and cash collection services.

### Delivery Orders

#### List

```Shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' -X GET https://api.shipblu.com/api/v1/delivery-orders/?limit=10
```

Response

```JSON
{
    "count": Number,
    "next": "https://api.shipblu.com/api/v1/delivery-orders/?limit=10&offset=10",
    "previous": null,
    "results": [
        {
            "id": Number,
            :
            :
        },
        :
        <response trimmed for clarity>
    ]
}
```

#### Create

```JSON
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' -H "Content-Type: application/json" -X POST -d '<request-body>' https://api.shipblu.com/api/v1/delivery-orders/
```

where `<request-body>` is:

```JSON
{
    "customer": {
        "full_name": String,
        "email": String,
        "phone": String,
        "address":{
            "line_1": String,
            "line_2": String,
            "zone": Integer
        }
    },
    "packages": [
        {
            "package_size": Integer
        }
    ]
}
```
The package_size is an integer value representing different sizes of flyers, categorized as follows:

[1] Small Flyer (20x25cm): Packages assigned the value 1 correspond to the Small Flyer size, measuring 20x25 centimeters.

[2] Medium Flyer (40x40cm): Packages designated with the value 2 indicate the Medium Flyer size, measuring 40x40 centimeters.

[3] Large Flyer (45x50cm): Packages denoted by the value 3 signify the Large Flyer size, measuring 45x50 centimeters.

[4] Extra Large Flyer (50x60cm): Packages represented by the value 4 denote the Extra Large Flyer size, measuring 50x60 centimeters.
These are the minimum number of parameters that you need to send.
Refer to the [API Reference](api-reference) for a full documentation on the other parameters you can set.

#### Update

```Shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' -H 'Content-Type: application/json' -d '<request-body>' -X PATCH https://api.shipblu.com/api/v1/delivery-orders/
```

where `<request-body>` is the same as the used in the `POST` request.

## Print Shipping Labels

Our APIs support retrieving the shipping label in two formats: `pdf` and `html`

```Shell
curl -H 'Authorization: Api-Key <YOUR-API-KEY>' -H 'Content-Type: application/json' -X GET 'https://api.staging.shipblu.com/api/v1/orders/shipping-label/?tracking_numbers=12345,12345,12345&type=pdf'
```

### PDF Labels

When you send `?format=pdf` as a query parameter, the response is a single PDF
file that contains all the shipping labels for all orders.

Note that if one order has multiple packages, you get multiple shipping labels.

### HTML Labels

When you send `?format=html` as a query parameter, the response is a single `<div>`
element that you can inject inside your HTML code of a page.

This is helpful in cases where your system generates a pick-and-pack label in addition to
the shipping label.
You can have all of them printed sequentially in a single page by injecting our label
in between the labels you generate from your end.

### Minimized HTML Labels

You may use this option when merging your own shipping label with ours.

When you send `?format=html&minimized=true` as a query parameters, the response is a
json that contains “packages” as a list where each item is a minimized `<div></div>`
for the the operational parameters of the shipping labels.

### Other Orders

Returns, exchanges and cash collection orders follow the same scheme.
Please, refer to the complete API reference for detailed signatures.

## What's Next?

Bravoo! You made it to this point.

You can explore the full API functionality in the [API Reference](api-reference).
