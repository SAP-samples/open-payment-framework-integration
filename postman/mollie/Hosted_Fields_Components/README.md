## Introduction

This sample Postman collection integrates [Mollie Custom Checkout with Components](https://docs.mollie.com/docs/custom-checkout-components) with SAP Open Payment Framework (OPF).

Mollie Components v2 embeds payment UI in your storefront and uses the [Checkout Sessions API](https://docs.mollie.com/reference/sessions-api) to create and process payments. OPF uses the **Hosted Fields** integration pattern with **Auto Capture**.

The sample covers:

- Checkout Session creation and rendering with the Mollie Methods Component.
- Payment notifications with HMAC-SHA256 signature verification.
- Refund requests to the original Mollie payment.
- `paybybank` through an OPF Alternative Payment Method (APM).


### In summary

To import the [Postman Collection](mapping_configuration.json), follow these steps:

a) Create your Mollie test account.

b) Create a Mollie payment integration in OPF.

c) Obtain your Mollie credentials and configure webhooks.

d) Create and assign the paybybank Alternative Payment Method (APM).

e) Prepare the [Postman Environment](environment_configuration.json) and run the collection.

### Creating a Mollie account

Sign up for a [Mollie account](https://www.mollie.com/dashboard/signup), obtain a test API key, and enable the payment methods you want to test. Use test credentials while validating the integration.

### Creating a Mollie Payment Integration

Create a payment integration and configuration in OPF Workbench. Select **Hosted Fields** and **Auto Capture**. See [Creating Payment Integration](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/3580ff1b17144b8780c055bbb7c2bed3/20a64f954df1425391757759011e7e6b.html).

### Get the credentials for your Mollie integration

Open **Developers → API keys** in the [Mollie Dashboard](https://my.mollie.com/dashboard/developers/api-keys) to obtain your test API key, which starts with `test_`.

### Preparing the Postman environment_configuration file

Import both files into Postman:

- [Mapping Configuration Collection](mapping_configuration.json)
- [Environment Configuration](environment_configuration.json)

Select the imported environment before running any requests.

**1. OPF connection settings**

| Variable | Value |
|---|---|
| `token` | Your OPF access credentials, configured in the Postman environment. |
| `rootUrl` | Your OPF tenant base URL, without `/opf-workbench` or a trailing slash. |
| `service` | `opf`, unless your tenant uses a different service path. |
| `accountGroupId` | The **Integration ID** from OPF Workbench. |
| `accountId` | The **Configuration ID** from OPF Workbench. |

Obtain an OPF access token by [creating an external app](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/8ccca5bb539a49258e924b467ee4e1c2/d927d21974fe4b368e063f72733bf0fe.html) and [making authorized API calls](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/8ccca5bb539a49258e924b467ee4e1c2/40c792e66e2942209dc853a43533d78d.html).

Configure OPF authentication in the Postman environment according to the linked API documentation. OPF access credentials are separate from the Mollie API key.

**2. Mollie settings**

| Variable | Value |
|---|---|
| `apiKey` | Your raw Mollie test API key. This creates the sensitive OPF account variable. |
| `authentication_outbound_api_key_value_export_1452` | The Mollie API authentication header value, configured in the Postman environment. |
| `host` | `api.mollie.com`. |
| `apiVersion` | `v2`. |
| `locale` | `en-US` by default; use a locale supported by Mollie Components. |
| `webhookSecret` | The original signing secret for your Mollie webhook subscription. See the next section. |

The authentication configuration can reference the `apiKey` OPF account variable, which OPF resolves when calling Mollie.

The environment also provides these account settings:

| Variable | Sample value |
|---|---|
| `capturePattern` | `AUTO_CAPTURE` |
| `enableOverCapture` | `false` |
| `enableCaptureReAuth` | `false` |
| `authorizationTimeoutDays` | `7` |


### Adding a Mollie webhook

In the [Mollie Dashboard](https://my.mollie.com/dashboard/), open **Developers → Webhooks** and create a next-generation webhook subscription.

1. Enter your OPF notification URL, replacing the placeholders with your actual tenant and Integration ID:

   ```text
   {{rootUrl}}/{{service}}/gateway/notifications/{{accountGroupId}}
   ```

2. Select **Snapshot** as the payload style. The Authorization notification mapping reads fields from `_embedded.entity`.
3. Select the payment events handled by the sample: `payment.authorized`, `payment.paid`, `payment.failed`, and `payment.expired`.
4. Create the webhook and copy its signing secret into the Postman `webhookSecret` variable. 

![Create a Mollie webhook with a Snapshot payload](images/webhook_key1.png)

![Copy the webhook signing secret](images/webhook_key2.png)


### Creating the paybybank APM

The sample maps Mollie's `paybybank` method to an OPF APM with the same code. Create and assign this APM **before importing the Notification mapping**. For a card-only integration, remove the `paybybank` entry from the notification payment-method map instead.

1. Open **Alternative Payment Methods** and click **Create**.

   ![Create an Alternative Payment Method](images/create_apm_1.png)

2. Create the `paybybank` APM. See [Creating an Alternative Payment Method](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/8ccca5bb539a49258e924b467ee4e1c2/45767bd743cc45d79f2840a549bd490c.html).

   ![Configure the paybybank APM](images/create_apm_2.png)

3. Open your payment configuration and edit **Alternative Payment Method** under **General Information** to assign the APM to the integration.

   ![Assign the APM to the payment integration](images/create_apm_3.png)

4. Confirm that `paybybank` appears in the Notification **Payment Method** smart field. Reload the page if it still shows only built-in methods.

   ![Confirm paybybank in the Payment Method mapping](images/create_apm_4.png)

### Allowlist

Add `api.mollie.com` to the OPF egress allowlist for both test and live API calls. See [Adding Tenant-specific Domain to Allowlist](https://help.sap.com/docs/OPEN_PAYMENT_FRAMEWORK/3580ff1b17144b8780c055bbb7c2bed3/a6836485b4494cfaad4033b4ee7a9c64.html).

Your storefront must also support OPF Hosted Fields and allow the Mollie JavaScript SDK and frames through its Content Security Policy.


### Summary

The environment is ready to import with the Mapping Configuration Collection. Select the correct environment before running the collection.

The main values to configure are:

- **Common:** `token`, `rootUrl`, `accountGroupId`, `accountId`.
- **Mollie:** `apiKey`, `authentication_outbound_api_key_value_export_1452`, `webhookSecret`.
