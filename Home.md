## Issue Title
Create REST API Endpoint for User Registration

## Description
### Objective
Implement a REST API endpoint that allows users to register for our platform.

### Requirements
- The endpoint should accept user details such as username, email, and password.
- Implement proper validation for input data.
- Store the user information securely in the database.
- Return a response with a success message or appropriate error messages.

### API Specification
**Endpoint:** `POST /api/users/register`

**Request Payload:**

{
  "username": "example_user",
  "email": "user@example.com",
  "password": "secure_password"
}
Response:
{
  "message": "User registered successfully",
  "user_id": "123456",
  "timestamp": "2023-11-09T12:34:56Z"
}

