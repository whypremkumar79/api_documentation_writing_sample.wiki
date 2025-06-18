This is the technical writing portfolio of Prem Kumar.

# Samples Tripe Api Documentation
## Introduction
 -> What is Stripe: What's this API all about; Use this API for ... financial management of online stores...

## How to Connect to the Stripe API
... To connect to the STripe API, you need to use the https://api.stripe.com
You also need to register for an account on stripe.com, to be able to get full access...

## HOw to Authenticate to the STripe API
go there... do that... obtain the API Key.
Stripe API supports the following types of authentiation:
- bearer token ....
give an example how it may look:
"Authorization: Bearer sk_test_

## Requests and REsponses of the Stripe API
What are the requests you can use...
what can you expect as a response...

## Functionality
What you can do using the Stripe API?

As a developer using the Stripe API you can:
- Check the balance on a credit card
- ...

### Balance
You can use the balance request to find out what's the amount available is on a credit card

`GET` operation is possible only for this request!
End-point for this operation:
`{{baseUrl}}/v1/balance `

Responses will return standard codes.

rESPONSE Code `200: OK`
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ]
    }
}
