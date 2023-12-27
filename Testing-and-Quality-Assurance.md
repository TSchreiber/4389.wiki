The Testing and Quality Assurance process is integral to ensuring the reliability and functionality of our application. Through a combination of unit tests, end-to-end tests, and continuous deployment practices, we can ensure that the code we deploy to the production site is robust and reliable. Regular testing iterations contribute to identifying and resolving potential issues throughout the development lifecycle.
### Mock Server
We created a server using express to emulate API Gateway, Amplify, and DynamoDB for local testing. It uses local copies of the Lambda Functions and front-end code and, using dependency injection, it gives the API functions a mock in-memory database. This mock infrastructure allows us to test the API functions and the front-end code without relying on the actual AWS infrastructure, saving time and potentially money
### API Unit Testing
We use Mocha to conduct unit testing for the API. The tests focus on individual components of the `/orders` API endpoint, ensuring that it behaves as expected. These unit tests cover scenarios such as:
- Input Validation: Ensuring that the API properly validates inputs, adhering to the defined rules and constraints, as outlined in the API Integration section.
- Authorization Checks: Verifying that the API correctly enforces authorization rules, preventing unauthorized access to protected endpoints.
- Error Handling: Ensuring that the API returns the correct error code when given an invalid or unauthorized request.
### Cypress for Front-End Testing
We used Cypress for end-to-end testing of the front-end application. The tests simulate user interactions and validate the correct behavior of the site's features, including:
- Authentication Flow: Verifying that the login and registration processes work seamlessly, with proper token issuance and storage.
- Product Catalog Interaction: Ensuring that the product catalog is correctly displayed, and users can add items to their cart.
- Forms and Input Validation: Validating that the forms on the checkout page adhere to the defined standards, including proper input validation and formatting.
- Order Submission: Testing the end-to-end order submission process, from completing forms to receiving and displaying the order summary.

Cypress is configured to run tests across multiple browsers, ensuring a consistent user experience for customers using different browsers.
### Staging
As we found out on multiple occasions, the code can pass all of the testing in a local development environment but fail in the production cloud-based environment. To prevent breaking the production site, each part of the application uses testing stages to ensure the site still works properly in the cloud environment before we deploy the code to production. Lambda Functions have a versioning system, and each version can be given an alias that acts like a tag. The API Gateway can then use the alias to point to a testing version if it is running in the testing stage or the production version if it is in the production stage. DynamoDB simply uses different tables for each stage. Amplify is configured to use the "main" branch of the GitHub repository for the production front-end code and to use the "local-testing" branch of the repository for the testing code. Each stage of the site is hosted at a different URL.