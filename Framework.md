The following is an overview of the services and technologies used for implementing our project.
### Backend
1. DynamoDB: A NoSQL database used to store data for the application.
2. AWS API Gateway: Powers the API for the application. It handles incoming requests and integrates with AWS Lambda Functions.
3. AWS Lambda Functions: Serverless functions that execute code in response to API requests. They are responsible for handling various tasks, such as retrieving products, and processing orders.
4. AWS Key Management Service (KMS): Responsible for managing keys used to encrypt data stored in DynamoDB.
5. AWS Cognito: Manages user authentication and authorization.
### Frontend
1. AWS Amplify: Hosts the frontend code and manages deployment.
2. HTML/CSS/JavaScript: Used for the static website's code.
### Testing
1. Express: A local server created using Express to emulate API Gateway, Amplify, and DynamoDB for local testing. Provides a mock in-memory database for testing API functions and frontend code without relying on actual AWS infrastructure.
2. Mocha: Used for unit testing the API. Focuses on individual components of the `/orders` API endpoint, ensuring proper behavior, input validation, authorization checks, and error handling.
3. Cypress: Used for end-to-end testing of the frontend application. Simulates user interactions to validate the correct behavior of site features.