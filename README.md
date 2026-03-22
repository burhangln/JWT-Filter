Implement a JWT filter. First, create a login endpoint. When a user successfully logs in, return a JWT token.

Next, implement the JWT filter so that every incoming request is validated using the JWT.

If the token is valid, allow the request to proceed.

If the token is missing, invalid, or expired, return an appropriate response with the correct HTTP status code.

Your JWT implementation should follow the RFC specification and follow the structure demonstrated in class.
