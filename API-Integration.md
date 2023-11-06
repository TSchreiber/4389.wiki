## API Integration
---
The API is powered by AWS API Gateway and AWS Lambda Functions. It has a dedicated domain: [https://jdq3pe0p88.execute-api.us-east-2.amazonaws.com](https://jdq3pe0p88.execute-api.us-east-2.amazonaws.com/). It features two stages: `Prod` for production and `Testing` for testing. API requests are throttled at 10,000 requests per second, with a burst rate of 5,000 requests.
### Resource Types
#### Products

The following JSON structure shows the format of a `Product` resource:
```text
{
	"PLU": string \d{12},
	"name": string,
	"description": string,
	"price": integer,
	"image_url": string
}
```

`PLU` stands for product look-up code. It is the primary identifier for the product resource.
`Price` is listed in cents.

#### Address
The following JSON structure shows the format of an `Address` resource:
```text
{
	"firstName": string,
	"middleName": string,
	"lastName": string,
	"mailingAddress1": string,
	"mailingAddress2": string,
	"city": string,
	"state": string [A-Z]{2},
	"zip": string \d{5}(-\d{4})?,
	"urbanization": string
}
```

#### Payment Method
The following JSON structure shows the format of a `PaymentMethod` resource:
```text
{
	"nameOnCard": string,
	"cardNumber": string \d{8,19},
	"securityCode": string \d+,
	"expiration": string \d{2}/(\d{2}|\d{4})
}
```

#### Order Request
The following JSON structure shows the format of an `OrderRequest` resource:
```text
{
	"items": [string],
	"shippingAddress": Address,
	"billingAddress": Address,
	"paymentInfo": PaymentMethod
}
```
`Items` is a list of product PLUs

#### Order
The following JSON structure shows the format of an `OrderRequest` resource:
```text
{
	"OrderId": string,
	"user_id": string,
	"items": {
		"PLU": string \d{12},
		"unitPrice": integer,
		"quantity": integer
	},
	"shippingAddress": Address,
	"billingAddress": Address,
	"paymentInfo": {
		"cardNumber": string \d{4}
	}
}
```
`user_id` is the Cognito id of the user that placed the order.
`cardNumber` only contains the last four digits of the card number.
### Endpoints
`GET /products`
Retrieves a list of all products in the product catalog.
Authentication is not required to access this endpoint.

`GET /products/{PLU+}`
Retrieves a the product with the provided PLU.
Authentication is not required to access this endpoint.

`GET /orders`
Retrieves all of the authenticated user's orders.
To access this endpoint the `Authorization` header must be provided with a valid Cognito Identity token.

`POST /orders`
Creates an order and returns the generated `OrderId`.
To access this endpoint the `Authorization` header must be provided with a valid Cognito Identity token.
Error codes:
Returns `400 - Bad Request` if any input validation fails. See the input validation section for more information on input validation for order requests.
Returns `403 - Forbidden` if the user has not verified their email address.

`GET /orders/{OrderId+}`
Retrieves the order with the provided order id if it was created by the requester.
To access this endpoint the `Authorization` header must be provided with a valid Cognito Identity token.
### Authentication
Users must provide an Identity Token to access the /orders endpoint. The Identity Token is validated with a Authorizer function provided by Cognito. It is a Lambda Function that takes the token and checks it against Cognito's public to ensure it is valid. The authorizer function is called before each request is sent to the API's handlers. If the token is not provided, the user will receive a `401 - Unauthorized` status code. If the token is not valid, the user will receive a `403 - Forbidden` status code.
### Authorization
The API has two authorization rules:
1. Users must have verified their email to access the /orders endpoint.
2. No user can access an order created by another user.
If the user is not authorized to access the resource, they will receive a  `403 - Forbidden` status code.
### Input Validation
To validate an order request the validator must perform the following actions. The validation steps performed by external services should be done last to prevent unnecessary requests.

2. Check that the user's email has been verified
	- Use the `email_verified` field of the ID token

3. Check that the `name`, `mailingAddress1`, `city`, and `zip` attributes are non-empty strings for both the `order.billingAddress` and `order.shippingAddress` objects. 
	- As per the USPS regulations, these are the minimum required attributes to have a potentially valid United States address.

4. Check that `order.items` is not `null` or `undefined` and that it is not empty

5. Check that the `order.paymentInformation` follows the following rules:
	- `cardNumber`, `CVC`, `nameOnCard`, and `cardExpiration` are a non-empty string
	- `cardNumber` is 8-19 digits
	- `cardNumber` passes the Luhn Algorithm check
	- `cardExpiration` is in the `MM/YY` or `MM/YYYY` format
	- `cardExpiration` is not in the past

6. Check that all items in `order.items` are in the product catalog
	- Even though it isn't an external service, this should be done after simpler checks because it fetches data from the database.

7. Uses the USPS Address API to validate both addresses

8. Use the Stripe API to validate the card information
	- As long as this is the last check made, it can be done by attempting to process the payment.