This is the technical writing portfolio for testing the Stripe API.

# Sample Stripe API documentation 
## Introduction
-> What is stripe; what's this API all about; use this API for ... financial services of online stores...
## How to connect to the Stripe API
...To connect to the Stripe API you need to connect to the Stripe URL - https://api.stripe.com
You also need to register for an account on Stripe.com to get full access...

## How to authenticate to the Stripe API
go there... do that... obtain the API key
Stripe API supports the following types go authentication
- bearer token
Give an example how it looks

If you need to authenticate with bearer auth, for example, for a cross-origin request, use -H "Authorization: Bearer sk_test_51NrO8CI4a8Dy2D3j6EYGpOX7P1wsdgJrIwj9SgNVAhN4HICX2iXjjyqvOMqlMPzrfh40vHnpzO1pfIbhCHXQ2tJA008X06Scb3" instead of -u sk_test_51NrO8CI4a8Dy2D3j6EYGpOX7P1wsdgJrIwj9SgNVAhN4HICX2iXjjyqvOMqlMPzrfh40vHnpzO1pfIbhCHXQ2tJA008X06Scb3.
## Requests and responses of the stripe API
what are the requests you can us; what can you expect as the response...

## Functionality
What can you do using the Stripe API

As a developer using the Stripe API you can:

- Check balance
- Create charges
- Deal with disputes
- Create files

You can use the balance GET command to find the amount of balance on a credit card:
Only a **GET** command is possible for this function

The endpoint is

**{{baseUrl}}/v1/balance**

Responses:
Responses will return standard codes.

Status code `200: OK` looks like:

{ "object": "balance", "available": [ { "amount": 0, "currency": "gbp", "source_types": { "card": 0 } } ], "livemode": false, "pending": [ { "amount": 0, "currency": "gbp", "source_types": { "card": 0 } } ] }

### Parameters:

`parameter1` - this is when you should use it; optional/mandatory; do we have prefixed values; do we have an example...

Status code `400 Bad Request`

{ "error": { "code": "parameter_unknown", "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown", "message": "Received unknown parameter: parameter1", "param": "parameter1", "request_log_url": "https://dashboard.stripe.com/test/logs/req_g8sA5sOGsDJIBa?t=1694974192", "type": "invalid_request_error" } }





