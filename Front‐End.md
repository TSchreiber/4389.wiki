### Product Catalog and Cart
<img src="images/product-card.png" alt="Example product card" align="right" height="200"/>

The product catalog is accessible on the home page. When the user visits the home page, the client makes a request to the `/products` endpoint of the API. The API responds with a list of products that the client then adds to the product grid. Each product card has an image of the product, the product’s name, description, and price, and a button to add the product to the user’s cart.

The products that are shown on the page are simply whatever products the API decides to send. At the moment the API is sending every product in the database, but if the API were to change (for example, adding personalized recommendations or sponsored products) the front-end would not need to be changed at all.

<img src="images/cart.png" alt="Example cart" align="right" height="150"/>

When the user presses the “Add to cart” button, they will see the item added at the to right of the screen. The cart list shows the number of items in the cart, and the current subtotal which is simply the sum of the listed price of each item in the cart. They will also have the option to remove any one of the items in the cart and the option to proceed to checkout.

### Authentication Flow
The website uses tokens for authentication, see the Authentication and Authorization section for more information on how authentication works with Cognito. The absence of a refresh token or the presence of an expired refresh token signifies that the user is not authenticated. If an unauthenticated user attempts to access a page that requires authentication or if they click the "Login/Register" button, they will begin the authentication process. Note: the "Login/Register" button is not shown to users when they are already authenticated.

The authentication process is as follows,
1. The client optionally stores a redirect URL in session storage which they can use later to return to the resource they are attempting to access.
2. The user is redirected to the application's dedicated AWS Cognito authentication page.
3. The Cognito page redirects them to the applications `/auth` page with an authorization code included as a URL query string parameter.
	1. If the user did not authenticate then the authorization code will not be provided
	2. The page will skip to the final redirection step.
4. The client makes a POST request to Cognito's `/oauth2/token` endpoint with the authorization code included in the body of the request. 
5. Cognito will respond with the refresh, access, and identity tokens.
6. The access and identity tokens are stored in session storage.
7. The refresh token is stored in local storage.
8. If the client stored a redirect URL, then the user is redirected to their destination. Otherwise, they will be redirected to the home page.

When the client needs to make a request to an authenticated endpoint of the application's API, they will need to include a valid identity token. Identity tokens are short lived, so even though the user should be authenticated at this point, their identity token may be expired. The client should ensure that the token is not expired before making the request. If the token is expired and the user is authenticated, the client will need to use their refresh token to get a new identity token.

The re-authentication process using the refresh token is as follows,
1. The client makes a POST request to Cognito's `/oauth2/token` endpoint with the refresh token included in the body of the request.  
2. Cognito will respond with new access, and identity tokens.
	Note: The old access and identity tokens will be invalid now even if they are not expired.
3. The access and identity tokens are stored in session storage.

Once the client has determined that the user has a valid identity token, it will then make the request with the identity token. The request will include the "Authorization" header with the identity token as its value.

### Forms and Input Validation
The checkout page has three forms,
1. Shipping address
2. Payment information
3. Billing address

The address forms are based on the U.S. Web Design System ([USWDS](https://designsystem.digital.gov/templates/form-templates/)) standards for address and personal information. They do not have a template for card information, but we simply followed the pattern and added fields for payment information with the same classes. The templates did not have any input validation rules except for a pattern on the zip code field, so we added “required” attributes to all the required fields and we added custom validation functions to the card number and card expiration date fields. The card number validator ensures that the card number has a valid number of digits and that it passes the [Luhn check](https://en.wikipedia.org/wiki/Luhn_algorithm). The card expiration validator ensures that the expiration is provided in either `MM/YY` or `MM/YYYY` format and that the card is not expired.

![Showcase of the custom validation rules](images/form-error-messages.png)

The card number input also has a custom formatter to add spaces between chunks of numbers according to the spacing on the card. The formatter automatically detects the card type based on the Issuer Identification Number (IIN) range and sets the spacing pattern accordingly.

Visa, Mastercard, and most other credit cards use the 4-4-4-4 pattern.\
![Showcase of 4-4-4-4 chunking pattern](images/visa-chunking.png)\
American Express, which starts with “34” or “37”, uses the 4-6-5 pattern.\
![Showcase of 4-6-5 chunking pattern](images/amex-chunking.png)

See also: [Credit card spacing patterns](https://baymard.com/checkout-usability/credit-card-patterns)

The form also has a checkbox for selecting whether to use the shipping address as the billing address.

When the box is selected, the rest of the form is not visible,\
![Billing address section with no input boxes](images/use-shipping-address.png)\
When the box is not selected, the rest of the form is visible,\
![Billing address section with input boxes](images/dont-use-shipping-address.png)\
If the box is selected and the user submits the form, then the function that sends the request to the server will first copy the information from the shipping address to the billing address before sending the request.
### Order Summary
After the user has successfully submitted an order, the API will respond with an order id. The client will redirect the user to the summary page for the order which is `/order/{order id}`, where `{order id}` is the order id returned from the API. When the user loads the order page, the client will extract the order id from the URL and fetch the order information from the `/orders/{OrderId+}` endpoint of the API. The client will then show the order summary and the items included in it. The order summary will show all the information about the order, including shipping address, payment method, billing address (if it is different than the shipping address), and the order’s total price. Below the summary box is a list of all the items that were purchased.

![Showcase of order summary page](images/order-summary.png)