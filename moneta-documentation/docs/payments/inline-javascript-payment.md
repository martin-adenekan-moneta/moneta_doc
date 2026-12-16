---
description: >-
  Accept card, bank transfer and USSD payments in a secure pop-up on your own
  website.
---

# Inline JavaScript Payment

MonetaPop adds a secure payment window to your website. Your customer pays by card, bank transfer or USSD without leaving your page, and your page is told the result in JavaScript.

You need two keys from **Dashboard → Settings → API**:

* **Public key** (visit your [settings page](https://merchant.moneta.ng/account/profile-settings/api-keys)). It identifies your business to MonetaPop and is safe to put in web pages and apps.
* **Backend Credentials** (your Client ID and Client Secret from the same settings page above). Use it only on your backend server, to confirm payments. Never put it in a web page, a mobile app or a public code repository.

Use your test client id and client secret generated on your test environment for testing purposes.

### Quick start

#### 1. Add the script to your page

```html
<script src="https://inline.moneta.ng/v1/moneta-inline.js"></script>
```

#### 2. Connect your pay button

```html
<button id="payBtn">Pay ₦2,500</button>

<script>
  MonetaPop.setup({
    button: "payBtn",            // the id of your button (or the element itself)
    key: "YOUR_PUBLIC_KEY",
    email: "customer@example.com",
    amount: 250000,              // in kobo: ₦2,500
    reference: "order_1042",     // optional: your own unique reference
    testMode: true,

    onSuccess: function (result) {
      // result.status is "success", "pending" or "unknown": confirm it on your server
      fetch("/payments/confirm", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ reference: result.reference })
      });
    },
    onClose: function (result) {},
    onError: function (error) { alert(error.message); }
  });
</script>
```

When the customer clicks, the button shows "Please wait…" while the payment is created, then the payment window opens over your page.

#### Start a payment from your own code

If you'd rather start the payment yourself (for example after validating a form), call `open` from a click handler:

```js
MonetaPop.open({
  key: "YOUR_PUBLIC_KEY",
  email: form.email.value,
  amount: cartTotalInKobo,
  onSuccess: confirmOnServer,
  onError: showError
});
```

#### Using npm (React, Next.js, Vue)

```bash
npm install @monetang/moneta-pay
```

```js
import { MonetaPop } from "@monetang/moneta-pay";

function PayButton() {
  return (
    <button onClick={() => MonetaPop.open({ key: "YOUR_PUBLIC_KEY", email, amount: 250000, onSuccess: confirmOnServer })}>
      Pay ₦2,500
    </button>
  );
}
```

The package is safe to import in server-rendered apps; payments only start in the browser. It includes TypeScript types.

### Options

| **Option**                       | **Required** | **What it does**                                                                                                          |
| -------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `key`                            | Yes          | Your Public Key                                                                                                           |
| `email`                          | Yes          | The customer's email address                                                                                              |
| `amount`                         | Yes          | Amount in kobo, from 100 (₦1) to 100,000,000 (₦1,000,000)                                                                 |
| `reference`                      | No           | Your unique reference for this payment: 4–64 letters, numbers, `.`, `_` or `-`. Moneta creates one if you leave it out    |
| `firstName`, `lastName`, `phone` | No           | The customer's details                                                                                                    |
| `metadata`                       | No           | Up to 4 KB of your own data (JSON), stored with the payment                                                               |
| `feeBearer`                      | No           | Who pays the transaction fee: `"merchant"` or `"customer"`. Default: your dashboard setting                               |
| `channels`                       | No           | Payment methods to offer: any of `"card"`, `"transfer"` (or `"bank-transfer"`), `"ussd"`. Default: all                    |
| `channel`                        | No           | The method to open on (see [Opening on a payment method below](inline-javascript-payment.md#opening-on-a-payment-method)) |
| `bankCode`                       | No           | For USSD: the customer's bank, by USSD code (`"737"`) or bank code (`"058"`)                                              |
| `testMode`                       | No           | `true` for test payments. Default: live                                                                                   |
| `button`                         | For `setup`  | Your button: its id or the element                                                                                        |
| `text`, `loadingText`            | No           | The button label, and the label while the payment starts (default "Please wait…")                                         |
| `className`, `style`             | No           | Extra CSS classes for the button, and styles as an object or a CSS string                                                 |
| `beforeOpen`                     | No           | A function run on each click. Return values from your form (for example `{ amount, email }`), or `false` to cancel        |

Invalid options make `setup` and `open` throw an error with `code: "invalid_options"` and a message saying what to fix.

### Callbacks

#### onSuccess: the payment status

`onSuccess(result)` is called **once per payment** whenever the payment is, or may be, paid:

```js
{ reference: "order_1042", status: "success", verify: true, method: "card" }
```

| `status`  | Meaning                                                                                  | What to do                                                                |
| --------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `success` | The customer paid. Reported as soon as it happens                                        | Confirm on your server, then deliver                                      |
| `pending` | A bank transfer or USSD payment was started but not yet confirmed when the window closed | Check from your server until it's paid (transfers can take a few minutes) |
| `unknown` | A timeout or network problem hid the outcome. The payment may have gone through          | Check from your server before telling the customer anything               |

`verify` is always `true`: a browser callback alone is never proof of payment. Send the `reference` to your server and confirm the payment (see the next section).

Payments that fail or are cancelled don't call `onSuccess`; `onClose` and `onError` tell you about those.

#### Other callbacks

* `onLoad({ reference, mode })`: the payment window is showing the payment. `mode` is `"test"` or `"live"`.
* `onPending({ reference, status: "pending", method })`: the customer has been shown transfer or USSD instructions.
* `onClose({ reference, status })`: the window closed. `status` is `success`, `pending`, `failed`, `cancelled` or `unknown`.
* `onError({ reference, code, message })`: something went wrong. `message` is safe to show to the customer.

#### Error codes

| Code                                      | Meaning                                                      |
| ----------------------------------------- | ------------------------------------------------------------ |
| `invalid_key`                             | The public key is wrong, or not enabled for this mode        |
| `domain_not_allowed`                      | This website isn't on your allowed domains (live mode)       |
| `duplicate_reference`                     | This reference was already used                              |
| `invalid_options`                         | An option is missing or invalid; the message says which      |
| `rate_limited`                            | Too many attempts; wait a minute and try again               |
| `network_error`                           | The customer's connection failed                             |
| `initialize_failed`, `inline_unavailable` | The payment couldn't be started right now; try again shortly |
| `transaction_failed`                      | This payment can no longer be completed                      |
| `session_expired`                         | The payment window was open too long; start again            |
| `load_timeout`                            | The payment window took too long to load                     |

### Confirm every payment on your server

Anyone can call your JavaScript callbacks or change the amount on your page, so always confirm a payment from your server before you deliver anything.



{% hint style="info" %}
In your backend, use BASE\_URL = https://api.moneta.ng to communicate with moneta gateway api
{% endhint %}

```http
GET {BASE_URL}/api/v2/transaction/{reference}
X-SERVICE-TOKEN: YOUR_GENERATED_SERVICE_TOKEN
Accept: application/json
```

Use your live secret key for live payments and your test secret key for test payments. Check that:

1. `data.status` is `"success"`;
2. `data.amount` matches the order total (in naira, for example `"2500.00"`);
3. `data.reference` is the order's reference, and you haven't already delivered it.

**Node.js**

```js
const res = await fetch(`${BASE_URL}/api/v2/transaction/${encodeURIComponent(reference)}`, {
  headers: { X-SERVICE-TOKEN: `Bearer ${process.env.YOUR_GENERATED_SERVICE_TOKEN}`, Accept: "application/json" }
});
const body = await res.json();
const paid = res.ok && body.data?.status === "success" && Number(body.data.amount) === order.totalNaira;
```

**PHP**

```php
$ch = curl_init(BASE_URL. '/api/v2/transaction/' . rawurlencode($reference));
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT => 20,
    CURLOPT_HTTPHEADER => ['X-SERVICE-TOKEN: ' . getenv('YOUR_GENERATED_SERVICE_TOKEN'), 'Accept: application/json'],
]);
$body = json_decode(curl_exec($ch), true);
$paid = ($body['data']['status'] ?? '') === 'success' && (float) $body['data']['amount'] === (float) $order->total;
```

#### Timeouts and network problems

* If `onSuccess` reports `pending` or `unknown`, or the customer's browser closed or lost its connection, **don't mark the order as failed**. Check the status from your server instead.
* Bank transfers can arrive a few minutes after the customer sends them. Check again periodically (for example every minute for 30 minutes) while the status is `pending`.
* If you've set a webhook URL in **Dashboard → Settings → API**, Moneta also notifies your server when a payment completes, so you don't depend on the customer's browser at all.
* Make delivery idempotent: confirming the same reference twice should never deliver twice.

### Opening on a payment method

By default the customer picks how to pay. You can skip that step:

```js
// Straight to a bank account to transfer to (the account is generated immediately)
MonetaPop.open({ ..., channels: ["bank-transfer"] });
MonetaPop.open({ ..., channel: "transfer" });   // same, but other methods stay available

// Straight to the USSD code for the customer's bank
MonetaPop.open({ ..., channel: "ussd", bankCode: "737" });  // or the bank code "058"
```

* With `channel: "ussd"` and no `bankCode`, the window opens on USSD and the customer picks their bank.
* An unknown `bankCode`, or a `channel` that isn't in your `channels`, is an `invalid_options` error.
* If generating the account or code fails, the customer sees the usual screen with the error and can try again.

Supported USSD banks: Access, Ecobank, Fidelity, First Bank, FCMB, GTBank, Heritage, Jaiz, Keystone, Polaris, Stanbic IBTC, Sterling, UBA, Union, Unity, Wema and Zenith.

### Going live

1. **Remove `testMode: true`** (or set it to `false`). Your account must be enabled for live payments.
2. **Add your websites** in **Dashboard → Settings → API → Allowed Domains & IP Addresses**, for example `shop.example.com`, or `*.example.com` for all its subdomains. Once you add a domain, live payments only start from the websites on the list. If the list has no domains, any website can use your public key.
3. **Serve your pages over HTTPS.**
4. **If your site sets a Content-Security-Policy**, allow `{`BASE\_URL`}` in `script-src`, `frame-src` and `connect-src`.
5. **Confirm every payment on your server** with your live secret key, and keep that key off your web pages.
6. **Use a new reference for each order.** A reference can only be paid once.

### Testing and troubleshooting

#### Test details

With `testMode: true`, use:

* **Card:** `5300 0000 0000 0001`, any future expiry date (for example `01/99`), CVV `111`, PIN `1111`, OTP `123456`.
* **Bank transfer:** the test account confirms the payment automatically.

#### Common problems

| W**hat you see**                            | **What to check**                                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| The window doesn't open and `onError` fires | Read `error.code` in the error codes table                                                       |
| `domain_not_allowed`                        | Add this website under Allowed Domains & IP Addresses, or test with `testMode: true`             |
| `invalid_key`                               | You're using the secret key, or the wrong mode's key. Use the public key from your settings page |
| `duplicate_reference`                       | Create a new reference for each payment attempt                                                  |
| The button stays on "Please wait…"          | The customer's connection; MonetaPop reports `network_error` if it can't connect                 |
| `onSuccess` says `unknown`                  | The connection dropped mid-payment. Check the reference from your server                         |
| Nothing happens on click with `setup`       | Make sure the script loaded before `setup` runs, and the button id is right                      |

####

####

#### Need help?

Contact Moneta support with the payment `reference` and the `error.code` you saw. Never send your secret key.







