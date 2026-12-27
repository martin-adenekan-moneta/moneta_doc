# Send Email

This endpoint allows you to send email notifications to your users with customizable HTML content. Email notifications are ideal for detailed information, receipts, and content that requires rich formatting.

#### Implementation Best Practices

1\. **HTML Email Design**

Create responsive HTML templates that display properly across various email clients and screen sizes.

2\. **Body of email**

Provide HTML content when using raw as the value for the template or pure text when using email.

3\. **Subject Line Optimization**

Keep subject lines under 50 characters and avoid using spam trigger words to improve deliverability.

4\. **Email Validation**

Validate email addresses before sending to prevent bounces and maintain a good sender reputation.

5\. **Handling Attachments**

Keep attachments small (under 10MB total) and use widely supported file formats to ensure delivery.



<mark style="color:green;">`POST`</mark>  `{{`[`baseUrl`](./#base-url-for-push-notifications)`}}/notification`

#### Request Headers

| Name            | Value                                                            |
| --------------- | ---------------------------------------------------------------- |
| Content-Type    | `application/json`                                               |
| X-Service-Token |  `<`[`service_token`](../../payments/#payment-initialization)`>` |

#### Request Parameters for Email

| Parameter           | Type        | Required                                     | Description                                                                          |
| ------------------- | ----------- | -------------------------------------------- | ------------------------------------------------------------------------------------ |
| title               | string      | Required                                     | Subject line of the email                                                            |
| body.content        | string      | Required except you are using 'raw' template | Plain text content                                                                   |
| body.html\_content  | string      | required if body.content is not provided     | HTML content of the email body when your template = raw                              |
| body.otp            | string      | Optional                                     | OTP code when using the 'otp' template                                               |
| notification\_type  | string      | Required                                     | Must be set to 'email'                                                               |
| template            | string      | Required                                     | Template type to use (messaging, otp)                                                |
| notification\_event | string      | Required                                     | Event category for analytics and tracking purposes                                   |
| user\_details       | array       | Required                                     | Array of recipient email addresses                                                   |
| attachments         | array\|null | Optional                                     | Array of attachment objects (optional)                                               |
| sensitive           | boolean     | Optional                                     | Flag to indicate whether the content contains sensitive information (default: false) |

#### Request Example

bash

```bash
curl --location '{{baseUrl}}/notification' \
        --header 'Accept: application/json' \
        --header 'X-Service-Token: {{service_token}}' \
        --data-raw '{
            "title": "Welcome to Our Platform",
            "body": {
                "content": "Welcome to our platform! Thank you for signing up.",
                "html_content": "<h1>Welcome</h1><p>Thank you for joining our platform! We are excited to have you on board.</p>"
            },
            "notification_type": "email",
            "template": "messaging",
            "notification_event": "user_onboarding",
            "user_details": [
                "user@example.com"
            ],
            "attachments": null,
            "sensitive": false
        }'
```

#### OTP Email Example

bash

```bash
curl --location '{{baseUrl}}/notification' \
        --header 'Accept: application/json' \
        --header 'X-Service-Token: {{service_token}}' \
        --data-raw '{
            "title": "Verify Your Account",
            "body": {
                "content": "Your verification code is 123456",
                "html_content": "<h2>Account Verification</h2><p>Use the following code to verify your account:</p><h1 style=\"color: #007bff; font-size: 32px; letter-spacing: 5px;\">123456</h1>",
                "otp": "123456"
            },
            "notification_type": "email",
            "template": "otp",
            "notification_event": "account_verification",
            "user_details": [
                "user@example.com"
            ],
            "attachments": null,
            "sensitive": true
        }'
```

#### Response Format

Success Response

```json
{
  "message": "Successfully queued 1 notifications",
  "data": {
    "cost": 5,
    "reference": "NOTIF-67e2a93e9ab38-561181"
  }
}
```

**Error Response**

```json
{
  "status": "error",
  "message": "Failed to queue email notification",
  "error": {
    "code": "INVALID_EMAIL",
    "description": "One or more email addresses in user_details are invalid"
  },
  "meta": {
    "request_id": "req_20250425175412_t8u9v0"
  }
}
```

####
