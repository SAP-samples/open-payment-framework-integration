## Introduction ##
This Postman Collection aids in integrating [Przelewy24](https://developers.przelewy24.pl/) (P24) into the Open Payment Framework (OPF) using P24's hosted **Payment Page**: the shopper is redirected to P24, selects a payment method, and is returned to the merchant on completion.

The integration supports:

* Authorization of P24 payments using the OPF "Full Page" UX pattern
* Notification-driven transaction verification
* BLIK, Polish online bank transfers and card payments, selected on P24's page

Refunds are **not** part of this collection. P24 refunds are raised from the P24 merchant panel.


### In summary ###
In summary, to import the [Postman Collection](mapping_configuration.json), this page will guide you through the following steps:

a) Create your P24 sandbox account.

b) Create a P24 payment integration in OPF.

c) Get the credentials for your P24 integration.

d) Create and assign the two Alternative Payment Methods (APMs).

e) Prepare the [Postman Environment](environment_configuration.json) file so the collection can be imported with all your OPF Tenant and P24 sandbox values.


### Creating a P24 sandbox account ###

Register for a sandbox account at <https://sandbox.przelewy24.pl/panel/rejestracja>. The sandbox is a separate system from production — a production account does not give you sandbox access, and sandbox credentials are not interchangeable with live ones.

After registering, sign in to <https://sandbox.przelewy24.pl/panel> and confirm the account is active.

**Payment methods are enabled per account.** Call the method catalogue to see what your account actually offers:

```
GET https://sandbox.przelewy24.pl/api/v1/payment/methods/en?currency=PLN
Authorization: Basic base64(posId:apiKey)
```

The response lists each method with its `id`, `name`, `group` and `status`. Two points that commonly cause confusion:

* **Card payments are not enabled by default.** If the response contains no `Credit Card` group, cards will not appear on the payment page no matter how the integration is configured. Request card acceptance from P24 support; no OPF change is needed once they enable it.
* **The catalogue is currency-specific.** `currency=PLN` returns the full list; `currency=EUR` returns HTTP 404 with no methods. P24 is a Polish provider and this integration requires a **PLN** base store.

A simulated bank page is used for sandbox transfers, offering *Zapłać* (pay), *Oczekiwanie na wpłatę* (awaiting payment), *Błąd płatności* (payment error), *Brak wpłaty* (no payment) and *Nieprawidłowa kwota* (incorrect amount), so each transaction outcome can be exercised.


### Creating a P24 Payment Integration ###
Create a P24 payment integration in the OPF workbench. For reference, see [Creating Payment Integration](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/3580ff1b17144b8780c055bbb7c2bed3/20a64f954df1425391757759011e7e6b.html).


### Get the credentials for your P24 integration ###

In the P24 panel, open **My account → Settings → API data and configuration**. Four values are needed:

| P24 value | Used as |
|---|---|
| Merchant ID | `merchantId` variable, and part of the register signature |
| Shop (POS) ID | `posId` variable, and the Basic Auth **username** |
| API key (report key) | the Basic Auth **password** |
| CRC key | `crcKey` variable, used for all SHA-384 signatures |

For a single-shop account the Merchant ID and Shop ID are usually the same number.


### Payment methods ###

P24 does not take a list of method identifiers on the register call. Which methods appear on the payment page is controlled by the `channel` bitmask, and values are added together.

| Value | Methods |
|---|---|
| `1` | cards + Apple Pay + Google Pay |
| `2` | bank transfers |
| `4` | traditional transfer |
| `16` | all 24/7 methods — makes every method available |
| `32` | advance payment |
| `64` | pay-by-link methods only |
| `128` | installments |
| `256` | wallets |
| `4096` | cards |
| `8192` | BLIK |
| `16384` | all methods except BLIK |
| `131072` | Google Pay |
| `262144` | Apple Pay |

The collection ships `p24Channel` = **12290**, which is `2` (online transfers) + `4096` (cards) + `8192` (BLIK). Change it to `16` to offer every method the account has.

Note that `64` is documented as pay-by-link methods *only* — it is an exclusive filter, so do not add it to other bits.


### Creating the APMs ###

OPF resolves the payment method on a transaction through an Alternative Payment Method (APM) that is assigned to the payment integration. Without them the notification mapping has no valid value to map P24's numeric method id onto. Create two, then assign both to the integration.

**1. Create the APMs.** Both use a predefined category code from `GET /merchant/configuration/payment-methods`, so OPF stores the localized display name:

```
POST {{rootUrl}}/opf/merchant/apms
{"apmCode":"blik","apmCategoryCode":"blik","apmType":"REDIRECT",
 "capturePattern":"AUTO_CAPTURE","supportRefund":false,
 "supportRecurring":false,"enableOverCapture":false}

POST {{rootUrl}}/opf/merchant/apms
{"apmCode":"onlineBankingPl","apmCategoryCode":"onlinebanking_Pl","apmType":"REDIRECT",
 "capturePattern":"AUTO_CAPTURE","supportRefund":false,
 "supportRecurring":false,"enableOverCapture":false}
```

Each returns `201` with the new APM id in the `Location` header. They resolve to the display names **BLIK** and **Online banking Poland**.

`supportRefund` is `false` because refunds are raised in the P24 panel rather than through OPF.

**2. Assign both to the payment integration:**

```
PATCH {{rootUrl}}/opf/merchant/apms-accountgroups-batch
{"value":[{"groupId":<accountGroupId>,"apmId":<blikApmId>},
          {"groupId":<accountGroupId>,"apmId":<onlineBankingPlApmId>}]}
```

This returns `207`; check the `status` of each entry in the response body, not just the outer code. Both should be `201`.

**3. Confirm they are available to the mapping.** The two `apmCode` values must appear in the Payment Method smart field before the notification mapping is imported:

```
GET {{rootUrl}}/opf/merchant/accountgroups/<accountGroupId>/accounts/<accountId>/notification/smartfields/authorization_inbound_request
```

The `Payment Method` entry should list `blik` and `onlineBankingPl` alongside the built-in values. If the workbench still shows only the built-in values, reload the page — the list is fetched when the page loads.

The notification mapping maps P24's numeric `methodId` onto these two codes: `154` to `blik`, and the online-transfer method ids to `onlineBankingPl`. If P24 enables additional methods on your account, extend that value map.


### Preparing the Postman environment_configuration file ###

**1. Token**

Get your access token by [creating an external app](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/8ccca5bb539a49258e924b467ee4e1c2/d927d21974fe4b368e063f72733bf0fe.html) and [making authorized API calls](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/8ccca5bb539a49258e924b467ee4e1c2/40c792e66e2942209dc853a43533d78d.html).

Copy the value of the access_token field (it's a JWT) and set it as the ``token`` value in the environment file.

**IMPORTANT**: Ensure the value is prefixed with **Bearer**. e.g. ``Bearer {{token}}``.

**2. Root url**

The ``rootUrl`` is the **BASE URL** of your OPF tenant.

**3. Integration ID and Configuration ID**

The ``integrationId`` and ``configurationId`` values identify the payment integration and payment configuration, which can be found in the top left of your **Configuration Details** page in the OPF workbench.

* ``integrationId`` maps to ``accountGroupId`` in Postman
* ``configurationId`` maps to ``accountId`` in Postman

**4. P24 credentials**

| Environment key | Value |
|---|---|
| ``merchantId`` | P24 Merchant ID |
| ``posId`` | P24 Shop (POS) ID |
| ``crcKey`` | P24 CRC key |
| ``authentication_outbound_basic_auth_username_export_9001`` | P24 Shop (POS) ID |
| ``authentication_outbound_basic_auth_password_export_9001`` | P24 API key (report key) |

**5. P24 behaviour**

| Environment key | Default | Meaning |
|---|---|---|
| ``p24ApiHost`` | ``https://sandbox.przelewy24.pl`` | API host, including scheme |
| ``p24Channel`` | ``12290`` | methods offered on the payment page |
| ``p24Language`` | ``pl`` | language of the payment page |
| ``p24ShippingType`` | ``0`` | delivery type: 0 courier, 1 pickup point, 2 parcel locker, 3 in-store |
| ``p24SellerCategory`` | — | store category sent on each cart line |


### Order data sent on the register call ###

The authorization mapping sends the billing address, shipping address, payer IP and user agent, and an itemized cart. Three P24 constraints shape how the cart is built:

* `sellerId` and `sellerCategory` are **mandatory** on every cart line whenever `cart` is present.
* The cart must not exceed the order: P24 enforces `sum(price × quantity) <= amount`, where `price` is the unit price. Because an order-level discount is applied to the total but not to list prices, line prices are scaled by `amount / (amount + totalDiscount)` and rounded down.
* `description` must not contain markup. HTML tags are stripped from the product description before it is sent; length and non-ASCII characters are not a problem.


### Transaction verification ###

A P24 transaction is **only confirmed once it has been verified**. If a shopper pays but the merchant never calls `transaction/verify`, the amount is not transferred to the merchant and is not included in settlements — it remains at the customer's disposal as an advance payment.

P24's notification is the documented trigger for that call, so this collection drives verification from the notification rather than from the browser redirect. The notification's preprocessing method calls `transaction/verify` and then re-reads the transaction, so the mapping records the settled status, and a payment is still confirmed when a shopper closes the browser before returning to the storefront.

The notification payload carries no status field of its own, which is why the preprocessing method is required: it replaces the inbound body with P24's own transaction record so `transactionStatus` can be mapped from real content rather than a fixed value.

Because the preprocessing method replaces the inbound body, the notification is authenticated by **IP allowlist** rather than by a signature over the body. The collection ships P24's published server ranges:

```
5.252.202.254, 5.252.202.255, 20.215.81.124,
193.178.213.0/24, 91.220.177.0/24, 20.215.183.48/28, 134.112.88.8/29
```


### Allowlist ###
Add the following domain to the egress allowlist in the OPF workbench, otherwise OPF cannot make the server-to-server calls to P24 (register, verify, transaction lookup). For instructions, see [Adding Tenant-specific Domain to Allowlist](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/3580ff1b17144b8780c055bbb7c2bed3/a6836485b4494cfaad4033b4ee7a9c64.html).

``sandbox.przelewy24.pl`` for the sandbox, ``secure.przelewy24.pl`` for production.

> Note: the redirect to P24's payment page happens in the shopper's browser, not from OPF, so it does **not** need to be allowlisted — only the API host does.


### Import order ###

The collection folders are ordered so they can be run top to bottom:

1. ``Variable`` — P24 configuration values
2. ``AccountGroup`` / ``Account`` — authorization timeout and capture settings
3. ``Authentications`` — outbound Basic Auth, the two SHA-384 signatures, and the inbound IP allowlist
4. ``Preprocessing_methods`` — the notification verify-and-read method
5. ``Authorization``
6. ``Notification``


### Summary

The environment file is now ready for importing into Postman together with the Mapping Configuration Collection file. Ensure you select the correct environment before running the collection.

In summary, you should have edited the following variables:

#### Common
- ``token``
- ``rootUrl``
- ``accountGroupId``
- ``accountId``

#### Przelewy24 Specific
- ``merchantId``
- ``posId``
- ``crcKey``
- ``authentication_outbound_basic_auth_username_export_9001``
- ``authentication_outbound_basic_auth_password_export_9001``
- ``p24SellerCategory``
