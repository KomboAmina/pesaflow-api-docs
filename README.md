# PesaFlow API

PesaFlow is a conceptual REST API for initiating mobile money STK push payments and receiving real-time webhook notifications.

Live Redoc portal: https://komboamina.github.io/pesaflow-api-docs/

```mermaid
sequenceDiagram
participant MS as Merchant Server
participant PF as PesaFlow API
participant CH as Customer Handset

MS ->> PF : POST /payments/stk-push request
PF -->> MS : 202 accepted (current_status = pending)
PF ->> CH : Display STK Push PIN prompt
CH ->> PF : Confirm PIN entry
PF -->> MS : Deliver paymentStatusUpdated webhook (current_status = succeeded)
MS ->> PF : 200 OK
PF -) CH : Here is your receipt
```

## Authentication

Every API request requires a JWT token passed in the HTTP header
`Authorization: Bearer <YOUR_TOKEN>`

### Sandbox URL

Send test requests to https://pesaflow.example

## Quickstart

To send your first STK Push

1. Send a sample STK push with customer's phone number, amount, reference and callback URL

   Send cURL or JSON payload to
   `POST /payments/stk-push`

   Note: Your callback URL is your merchant URL eg https://www.merchant.example

   JSON payload:

   ```json
   {
     "phone_number": "254712345678",
     "amount": 1500,
     "reference": "INV-2026-001",
     "callback_url": "https://www.merchant.example"
   }
   ```

2. Inspect the response
   If the payment prompt is accepted and dispatched, API will return `202` and this JSON payload:

   ```json
   {
     "transaction_id": "adfpoit870382740740",
     "phone_number": "254712345678",
     "create_date": "2026-12-21T23:21:46Z",
     "current_status": "pending"
   }
   ```

3. Confirm payment
   Once the customer enters their PIN, PesaFlow sends a POST request to `callback_url` with `current_status: "succeeded"`. Your server must reply with status `200 (OK)`.

## Checking Transaction Status Manually

If a webhook notification is delayed or missed, your server can manually call `GET /payments/{transaction_id}` passing the transaction_id received in Quickstart Step 2 to check whether the payment is `pending`, `succeeded` or `failed`.

## Error Handling

| HTTP Status | Error Code               | Resolution                                         |
| ----------- | ------------------------ | -------------------------------------------------- |
| 400         | INVALID_PHONE            | Ensure the phone number is in 2547XXXXXXXX format. |
| 404         | INVALID_TRANSACTION_CODE | Confirm transaction_id exists.                     |
