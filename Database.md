### Tables
#### Products
Partition Key: `PLU`
```text
{
	"PLU": string,
	"description": string,
	"image_url": string,
	"name": string,
	"price": number
}
```
#### Orders
Partition Key: `OrderId`
Sort Key: `user_id`
```text
{
	"OrderId": string,
	"user_id": string,
	"billingAddress": {
		"city": string,
		"firstName": string,
		"lastName": string,
		"mailingAddress1": string,
		"mailingAddress2": string,
		"middleName": string,
		"state": string,
		"urbanization": string,
		"zip": string
	},
	"items": [
		{
			"PLU": string,
			"price": number
		}
	],
	"paymentInfo": {
		"cardNumber": string
	},
	"shippingAddress": {
		"city": string,
		"firstName": string,
		"lastName": string,
		"mailingAddress1": string,
		"mailingAddress2": string,
		"middleName": string,
		"state": string,
		"urbanization": string,
		"zip": string
	},
	"timestamp": number
}
```
## Permissions
Access to the tables are denied by default. Only admin users and AWS resources given explicit permission can access the data in the tables. Permissions are given through Identity and Access Management (IAM) roles attached to the service. 
## Encryption
Data stored in DynamoDB is encrypted using keys stored in AWS Key Management Service (KMS). By encrypting the data and storing the key in a different service, if an attacker were to gain access to the DynamoDB tables, they will only see encrypted data and the they will not have access to the key to decrypt it. KMS also guarantees that the key will be stored on a special type of hardware called a hardware security module (HSM) providing additional security for the database. The keys are also automatically rotated once a year.