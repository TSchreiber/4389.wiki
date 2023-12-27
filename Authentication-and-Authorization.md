Our application uses AWS Cognito for user authentication and authorization. When a user registers for an account, they will be required to provide a valid email address. They must verify the email address before they can access any secure resources. The user must provide a password with at least 8 characters. It must contain at least one number, one special character, one uppercase letter, and one lower case letter. The registration and login processes are done entirely on the AWS Cognito platform, so our application does not store user passwords.

Authentication within the application is done using JSON Web Tokens (JWTs) provided by Cognito when the user authenticates. The tokens are asymmetrically signed using the RS256 algorithm. An id for the public key for the signature is provided with the token. To verify the token’s authenticity, the public key used to sign the token can be obtained from Cognito using the public key’s id. The public key can then be used to verify that the token was signed by Cognito and to verify that the token has not been modified.

The client (front-end) retrieves three tokens after the user authenticates:
1. Access Token\
	The access token contains claims about the authenticated user, a list of the user's groups, and a list of scopes. For our project, all authenticated customers have the same access privileges, so we do not use this token for the API.
2. ID Token\
	The ID Token contains identity information about the user. This is the token that the API uses to authenticate a user. The only identity information our application is requesting from the user is their email address, so the only identity information in the token will be the user’s unique Cognito identifier and their email address.
3. Refresh Token\
	The refresh token allows the client to get a new Access and Identity token through the Cognito API without needing to login again. The new tokens are retrieved by providing the refresh token to a Cognito API endpoint.

All three tokens also include the time the user authenticated, the time the token was issued, and the time the token expires. The only one of these our application uses is the expiration time. If the token is expired, it cannot be used so our front-end needs to ensure that it is not attempting to use expired tokens, and the backend needs to ensure that it is not accepting expired tokens.

To provide the user with extra security, requests are not allowed to be made over unsecure HTTP connections. Any such request will attempt to be automatically upgraded to an HTTPS connection. If the user sends an authentication token over an unsecure HTTP connection will result in the token being immediately revoked preventing any snoopers from misusing the token.
#### Token Documentation
[Access Token Documentation](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-access-token.html)\
[ID Token Documentation](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-id-token.html)\
[Refresh Token Documentation](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html)\
[Revoking Tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/token-revocation.html)\
[Verifying Tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html)