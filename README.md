# Paul Feng

**The online store of a phone and audio accessories brand in Nigeria, where shoppers can try products on with their phone camera.**

Live at **[paulfeng.com](https://paulfeng.com)** · Built and maintained by [Chenzo David](https://chenzodavid.com)

Paul Feng sells its own power banks, chargers, cables, headsets and earbuds directly to customers. The store covers the full journey: finding a product, trying it on, paying by card, bank transfer or USSD, and following the delivery.

**Built on a Laravel e-commerce base**, with a custom storefront, checkout, payment layer, camera try-on, email system and back office tools.

> The source code is private. This repository is a showcase of the work: what it does, how it is organised and the problems it solves. It contains no source code. All people, addresses and orders in the screenshots are made up.

---

## Screenshots

| Home | Product |
|---|---|
| ![Home page with a sliding banner and categories](screenshots/home-desktop.png) | ![Product page with colours, price and try-on button](screenshots/product-desktop.png) |

| Cart | Checkout |
|---|---|
| ![Cart with VAT and delivery shown separately](screenshots/cart-desktop.png) | ![Checkout on one page](screenshots/checkout-desktop.png) |

| Customer account | Camera try-on |
|---|---|
| ![Customer account with order progress and wallet](screenshots/account-desktop.png) | ![Try-on start page for the earbuds](screenshots/try-on-desktop.png) |

**On a phone**

| Home | Products | Product |
|---|---|---|
| ![Home on a phone](screenshots/home-phone.png) | ![Product list on a phone](screenshots/products-phone.png) | ![Product on a phone](screenshots/product-phone.png) |

| Try-on | Checkout | Order email |
|---|---|---|
| ![Headset try-on on a phone](screenshots/try-on-phone.png) | ![Checkout on a phone](screenshots/checkout-phone.png) | ![Order email on a phone](screenshots/email-order-phone.png) |

---

## What I built

**Storefront**

- A custom design for every customer page, made for phones first.
- Product search, category filters, colour choices, wishlist and reviews.
- Camera try-on for a headset and a pair of clip-on earbuds.

**Cart, checkout and payments**

- One-page checkout with home delivery or free pickup.
- VAT shown on its own line, so the total is never a surprise.
- One payment layer that supports Paystack, Flutterwave, Monnify, Korapay and Stripe. The owner can switch provider without a code change.
- A customer wallet, and a safe "pay again" for unfinished orders.

**Accounts**

- Email and Google sign-in, order tracking, messages and support tickets.
- A partner programme for people who refer customers.

**Email**

- One design for all emails: order, account, support, newsletter and cart reminders.
- A newsletter that sends in the background at a steady pace, with bounce handling and one-click unsubscribe.

**Back office**

- A short product form that prepares the search title, description and link from the product details.
- An editable home banner, email previews and a log of problems that visitors run into.

---

## Architecture

The system is one Laravel application with clear parts inside it. That keeps it simple to run and to maintain for a small team, and each outside service sits behind its own layer so it can be replaced.

```mermaid
flowchart TB
    C[Customer browser]
    T[Camera try-on<br/>runs only on the device]
    O[Shop team]

    subgraph APP[Laravel application]
        S[Storefront<br/>pages, search, account]
        K[Cart and checkout<br/>price, VAT, delivery]
        P[Payment layer<br/>one interface, five providers]
        B[Back office<br/>products, orders, content]
        M[Email layer<br/>one design for all]
        J[Background jobs<br/>payment checks, reminders, newsletter]
    end

    D[(Database)]
    X[Payment providers]
    E[Email delivery]

    C --> S
    C --- T
    S --> K --> P
    O --> B
    P <--> X
    J --> P
    J --> M --> E
    K --> M
    S --> D
    K --> D
    B --> D
```

| Part | Responsibility | Why it is separate |
|---|---|---|
| Storefront | What customers see | The design can change without touching orders or money |
| Cart and checkout | Works out the price, VAT and delivery | Every page and every email shows the same total |
| Payment layer | Starts and confirms payments | A new provider is one small addition, not a new checkout |
| Email layer | Builds every message from one design | A design change is made once |
| Background jobs | Slow or repeated work | Customers never wait for it |
| Camera try-on | Finds the face and draws the product | Pictures never leave the customer's device |

### How a payment is confirmed

The browser is never trusted to say that an order is paid. The store always asks the payment provider.

```mermaid
sequenceDiagram
    actor C as Customer
    participant S as Store
    participant P as Payment provider

    C->>S: Place order
    S->>P: Start payment
    P-->>C: Payment page
    C->>P: Pay
    alt Customer comes back
        C->>S: Return to the store
    else Customer closes the page
        S->>S: Background job picks it up
    end
    S->>P: Was this order paid?
    P-->>S: Confirmed result
    S->>S: Mark as paid, once only
    S-->>C: Order email
```

---

## Problems solved

### 1. Trying on a product with only a phone camera
- **Problem:** Shoppers could not tell how a headset or an ear clip would look on them.
- **Solution:** The page finds the face in the camera picture, works out where the head and ears are, and draws a 3D model in place as the person moves. Everything runs in the browser, so there is no app to install and no picture is sent to a server.
- **Hard part:** Ready-made ear detection was tested and was not accurate enough, so the ear position is worked out from the face. The customer can also drag the product into place.

### 2. Customers who pay and close the page
- **Problem:** A bank transfer or USSD payment often ends outside the store. If the customer never returns, a simple shop leaves the order unpaid although the money has arrived.
- **Solution:** Every payment that is started is followed up with the provider in the background until the result is known.
- **Result:** An order can be confirmed whether the customer comes back or not, and an earlier payment is checked before anyone is asked to pay again.

### 3. Changing payment provider without rebuilding the checkout
- **Problem:** Providers differ in how they start, confirm and report a payment.
- **Solution:** One shared interface hides those differences. The checkout works with "a payment", not with a particular company.
- **Result:** Five providers share the same order, email and confirmation steps, and each one is covered by automated checks.

### 4. Slow pages
- **Problem:** Pages took two to four seconds, because the same settings were loaded again and again while one page was being built.
- **Solution:** I measured each part of the page, then kept the settings in memory for the length of a request.
- **Result:** The home page's server time went from about 2.3 seconds to 0.75 seconds.

### 5. Emails that look the same everywhere
- **Problem:** Emails came from many different templates and looked different from one another.
- **Solution:** One shared layout made for the limits of email apps, with previews that use sample customers.
- **Result:** Every message carries the same brand, on a computer and on a phone.

---

## Technology

| Area | Used |
|---|---|
| Server | PHP, Laravel, MySQL |
| Front end | Blade, JavaScript, CSS |
| Try-on | Three.js, MediaPipe |
| Payments | Paystack, Flutterwave, Monnify, Korapay, Stripe |

---

## Privacy and security

Security details of the live store are deliberately left out of this repository. To report a concern, please use the contact page on [paulfeng.com](https://paulfeng.com).

---

© [Chenzo David](https://chenzodavid.com) and Paul Feng. All rights reserved. The text and screenshots are shown for portfolio purposes only. No licence to reuse the design, text or images is granted. See [LICENSE](LICENSE).
