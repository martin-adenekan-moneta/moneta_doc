# Send Money

This endpoint allows you to initiate a debit using the generated code and reference to send money from your user wallet, mandate account or virtual account. You have the flexibility to pass just the name\_enquiry\_id if you don't want to specify the beneficiary\_account\_number and destination\_bank\_code, or vice versa. For Disbursement/Payout, the **beneficiary\_account\_number** and **destination\_bank\_code** are required.

## Pay from your wallet

<mark style="color:green;">`POST`</mark> `/v2/debit-instruction/debit`



**Headers**

| Name            | Value                                                            |
| --------------- | ---------------------------------------------------------------- |
| Content-Type    | `application/json`                                               |
| X-Service-Token |  `<`[`service_token`](../../payments/#payment-initialization)`>` |

**Description**

<table><thead><tr><th width="159">Name</th><th width="97">Type</th><th>Description</th></tr></thead><tbody><tr><td><code>mandate_ref</code></td><td>string</td><td><code>The reference ID of the mandate.</code> This is Required together with the mandate_code field. It is not required when Disbursement is set to 'true'. Example: <code>MT-JJF4342JF</code></td></tr><tr><td><code>mandate_code</code>  </td><td>number</td><td><code>The code of the mandate.</code> This is Required for scenarios like collections or money transfer from an account. This is not required when Disbursement is set to 'true'. Example: <code>RC/1234/567890</code></td></tr><tr><td><code>amount</code></td><td>string</td><td>The amount to be debited in Naira not kobo. Example: <code>1000</code></td></tr><tr><td><code>beneficiary_account_number</code>   </td><td></td><td><code>optional string</code> The account number of the beneficiary. Example: <code>0000000000</code></td></tr><tr><td><code>destination_bank_code</code>   </td><td></td><td>optional The bank code of the beneficiary bank. Example: <code>000000</code></td></tr><tr><td><code>name_enquiry_id</code>   </td><td></td><td><code>optional</code> The ID of the name enquiry associated with the mandate. Example: <code>1</code></td></tr><tr><td><code>disbursement</code>   </td><td></td><td><code>optional</code> A boolean indicating whether the mandate is for disbursement or not. This is required for scenerios like salary payment of Transfers from a Particular Pool Account to any desired Destination Account Example: <code>true</code></td></tr></tbody></table>

**Body**

{% tabs %}
{% tab title="Curl" %}
```bash
curl --request POST \
    "https://api.moneta.ng/api/v2/debit-instruction/debit" \
    --header "X-Service-Token: ................." \
    --data "{
    \"mandate_ref\": \"MT-JJF4342JF\",
    \"mandate_code\": \"RC\\/1234\\/567890\",
    \"amount\": \"1000\",
    \"beneficiary_account_number\": \"0000000000\",
    \"destination_bank_code\": \"000000\",
    \"name_enquiry_id\": 1,
    \"disbursement\": true
}"
```
{% endtab %}

{% tab title="Javascript" %}
```javascript
const url = new URL(
    "https://api.moneta.ng/api/v2/debit-instruction/debit"
);

const headers = {
    "X-Service-Token": "...................."
};

let body = {
    "mandate_ref": "MT-JJF4342JF",
    "mandate_code": "RC\/1234\/567890",
    "amount": "1000",
    "beneficiary_account_number": "0000000000",
    "destination_bank_code": "000000",
    "name_enquiry_id": 1,
    "disbursement": true
};

fetch(url, {
    method: "POST",
    headers,
    body: JSON.stringify(body),
}).then(response => response.json());
```
{% endtab %}

{% tab title="PHP" %}
```php
$client = new \GuzzleHttp\Client();
$url = 'https://api.moneta.ng/api/v2/debit-instruction/debit';
$response = $client->post(
    $url,
    [
        'headers' => [
            'X-Service-Token' => '...........................'
        ],
        'json' => [
            'mandate_ref' => 'MT-JJF4342JF',
            'mandate_code' => 'RC/1234/567890',
            'amount' => '1000',
            'beneficiary_account_number' => '0000000000',
            'destination_bank_code' => '000000',
            'name_enquiry_id' => 1,
            'disbursement' => true,
        ],
    ]
);
$body = $response->getBody();
print_r(json_decode((string) $body));
```
{% endtab %}

{% tab title="Python" %}
```python
import requests
import json

url = 'https://api.moneta.ng/api/v2/debit-instruction/debit'
payload = {
    "mandate_ref": "MT-JJF4342JF",
    "mandate_code": "RC\/1234\/567890",
    "amount": "1000",
    "beneficiary_account_number": "0000000000",
    "destination_bank_code": "000000",
    "name_enquiry_id": 1,
    "disbursement": true
}
headers = {
  'X-Service-Token': '......................................'
}

response = requests.request('POST', url, headers=headers, json=payload)
response.json()
```
{% endtab %}
{% endtabs %}

**Response**

{% tabs %}
{% tab title="200" %}
```json
{
 status: true,
 message: "string",
 data: {
 "session_id": "string",
 "transaction_status": "string",
 "moneta_reference": "string",
 "mandate_ref": "string"
  }
 statusCode: 200
}
```
{% endtab %}

{% tab title="400" %}
```json
{
 "status": false,
"data": {
 "session_id": "string|null",
 "transaction_status": "string|null",
 "moneta_reference": "string |null",
 "mandate_ref": "string|null",
     },
  "message": "string"
 "statusCode": 400,
}
```
{% endtab %}

{% tab title="500" %}
```json
{
 "status": false,
"data": {
 "session_id": "string|null",
 "transaction_status": "string|null",
 "moneta_reference": "string |null",
 "mandate_ref": "string|null",
     },
  "message": "string"
 "statusCode": 500,
}
```
{% endtab %}
{% endtabs %}
