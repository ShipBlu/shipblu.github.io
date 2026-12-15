---
layout: default
title: Create Your Account
nav_order: 2
description: "Step-by-step guide to signing up for a ShipBlu merchant account"
permalink: /create-account
last_modified_date: 2026-12-14
---

# Create Your Account
{: .fs-9 .no_toc }

To use ShipBlu or its API, you need a merchant account. Sign-up has two short steps,
followed by phone verification. It takes about two minutes.
{: .fs-6 .fw-300 }

[Open the sign-up page]({{ site.signup_url }}){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }

<details open markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

## Before you start

Have these ready:

- Your **store or brand name**, as you want it printed on shipping labels
- Your **pickup address**: street and building, flat number and zone
- A rough estimate of your **monthly shipments**
- An **email address** and an **Egyptian mobile number**. We send a verification code to this number.

{: .note }
> The sign-up page is available in English and Arabic. Swap `/en/` for `/ar/` in the
> address to use Arabic.

## Step 1 of 2: Business

The first step asks about your business.

![Step 1 of the sign-up page: store name, website, address, zone, monthly volume and industry](/assets/img/merchant-app/signup-business.png)

| Field | Required | Notes |
|:------|:--------:|:------|
| **Store or brand name** | Yes | Shown on the shipping label. Up to 20 characters: letters, numbers, `.` `_` and `-`. |
| **Website or social media link** | No | For example `https://shop.example.com` or your Instagram page. It is only checked if you fill it in. |
| **Street and building** | Yes | Your pickup address. |
| **Flat no.** | Yes | |
| **Zone** | Yes | Pick the governorate, then the city, then the zone. |
| **Monthly volume** | Yes | The number of shipments you expect to send each month, as a whole number. |
| **Business industry** | Yes | Choose the closest match, for example *Electronics* or *Apparel, fashion and clothes*. Pick *Mixed* if you sell many kinds of products. |

Click **Next**. The page remembers what you typed, so you can go back to this step with
**Previous** without losing anything.

## Step 2 of 2: Account

The second step creates the user you sign in with.

| Field | Required | Notes |
|:------|:--------:|:------|
| **First name** / **Last name** | Yes | Letters only. |
| **Email** | Yes | You sign in with this email. |
| **Phone number** | Yes | An Egyptian mobile number, 11 digits starting with `010`, `011`, `012` or `015`. |
| **Password** | Yes | See the password rules below. |
| **Confirm password** | Yes | Must match the password. |

Your password must contain:

- At least one capital letter
- At least one small letter
- At least one number
- At least one special character, like `! @ # $ %`
- At least 8 characters

If the page shows a "not a robot" check, tick it. Then click **Start shipping**.

## Verify your phone number

After you click **Start shipping**, we send a code by SMS to the phone number you entered,
and an **OTP verification** window opens.

1. Enter the code from the SMS.
2. Click **Verify**.

The code is valid for **3 minutes**. If it does not arrive, wait for it to expire, then
click **Resend code**.

{: .note }
> In the **sandbox** (staging) environment the code is not checked. Any code is
> accepted, so you can create test accounts freely. See [API Basics](api-basics#environments).

## Sign in and accept the terms

Once your phone is verified you see *"Your account has been created. Sign in to start shipping."*
The page then takes you to the ShipBlu sign-in page.

1. **Sign in** with the email and password you just chose.
2. The first time you sign in, ShipBlu asks you to review the **Terms and conditions**.
   Tick *"I have read and agree to the terms and conditions"* and click **Accept and continue**.
3. You land on your **Dashboard**. Your account is ready.

## What we set up for you

When you sign up, ShipBlu automatically:

- Activates your merchant account
- Creates your **default pickup point** and **default return point** from the address you entered in step 1
- Assigns your starting price plan. You can see your prices in the merchant app under **Price Check**.

You can change your pickup and return addresses later in the merchant app.

## Before your first shipment

You can create orders straight away. A few things are good to know:

- **Location review.** If ShipBlu doesn't have a pickup agent covering your pickup zone yet,
  your account stays under review until one is assigned. Until then you may be asked to drop
  your orders off at a ShipBlu warehouse, and cancelling an order fails with
  *"Your zone is currently uncovered. Please, contact support!"*. Contact support to get your
  zone covered.
- **Complete your profile.** The dashboard shows a checklist: business details, tax
  profile, payout method (where you receive your cash on delivery) and your first order.
  Finish it to get paid without delays.
- **Generate an API key** if you plan to connect a store or use the API. The next page shows you how.

[Next: Quick Start](quick-start){: .btn .btn-primary }

## Troubleshooting

| Problem | What to do |
|:--------|:-----------|
| A message says the phone number or email already exists | You already have an account. Use **Sign in** at the bottom of the sign-up page instead, or use a different number or email. |
| The code did not arrive | Check the number you typed. Wait 3 minutes for the old code to expire, then click **Resend code**. |
| "OTP is incorrect" | The code is wrong or more than 3 minutes old. Check the code and try again. If 3 minutes have passed since it was sent, click **Resend code**. |
| Your account is inactive | Create an order. Your first new order reactivates the account automatically. |
| Every change fails with *"You do not have permission to perform this action."* | Your account is on hold, so it is read-only. Contact your account manager or [tech@shipblu.com](mailto:tech@shipblu.com). |
