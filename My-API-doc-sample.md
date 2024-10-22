Welcome to the api_doc_writing_course wiki!
My API doc sample for the API doc course on Udemy.

# Sample Stripe API doc
## Introduction
### What is Stripe API? What is it about? 
It is an API for financial services.

## How to connect to the Stripe API
To connect to the Stripe API, use the Stripe API base URL: https://api.stripe.com.
You also need to register an account on Stripe to be able to get access.

## How to authenticate the API key?
* Go to stripe.com
* Search for API keys
* Copy the secret key by clicking on it. 
* Secure the API key.
Next, in Postman:
* Search for Stripe Developer
* Fork the API collection by clicking on Fork.
* Go to Environment.
* Add a new variable "secret_key".
* In the value, add the copied secret key.
* Go to Authorization tab.
* In the Auth Type, Bearer Token is already selected.
* In Token, add the variable name as "{{secret_key}}.

other supported authentication options include: OAuth 1.0, OAth 2.0, Digest Auth.

## Functionality: 
You can use the APIs to check financial balance.

### Balance:
Using the Balance endpoint, you can check the balance on your credit card.

`{{baseUrl}}/v1/balance`

## Response
the response will return standard code: 200

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "aed",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "aed",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

## Parameters:
detail about the parameter.
