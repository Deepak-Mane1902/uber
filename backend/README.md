# User Registration API Documentation

## Endpoint: POST /register

### Description
This endpoint allows users to register a new account. It validates the input data, hashes the password, creates a new user in the database, and returns an authentication token along with the user details.

### Request
- **Method**: POST
- **URL**: `/register`
- **Content-Type**: `application/json`

#### Request Body
The request body must be a JSON object with the following required fields:

- `fullname` (object): An object containing the user's full name.
  - `firstname` (string): The user's first name. Must be at least 3 characters long.
  - `lastname` (string, optional): The user's last name. Must be at least 3 characters long if provided.
- `email` (string): The user's email address. Must be a valid email format and unique in the system.
- `password` (string): The user's password. Must be at least 5 characters long.

Example request body:
```json
{
  "fullname": {
    "firstname": "John",
    "lastname": "Doe"
  },
  "email": "john.doe@example.com",
  "password": "securepassword"
}
```

### Response

#### Success Response (201 Created)
- **Status Code**: 201
- **Content-Type**: `application/json`
- **Body**:
  ```json
  {
    "token": "jwt_authentication_token_here",
    "user": {
      "id": "user_id",
      "fullname": {
        "firstname": "John",
        "lastname": "Doe"
      },
      "email": "john.doe@example.com"
    }
  }
  ```

#### Error Responses

- **400 Bad Request** (Validation Errors)
  - **Status Code**: 400
  - **Content-Type**: `application/json`
  - **Body**:
    ```json
    {
      "errors": [
        {
          "msg": "Invalid Email",
          "param": "email",
          "location": "body"
        }
      ]
    }
    ```
  - Occurs when validation fails (e.g., invalid email, short first name, short password).

### Notes
- The password is hashed before storing in the database for security.
- A JWT token is generated and returned for authentication in subsequent requests.
- The `lastname` field is optional but must meet the minimum length if provided.

## Endpoint: POST /login

### Description
This endpoint allows existing users to log in to their account. It validates the email and password, and if correct, returns an authentication token along with the user details.

### Request
- **Method**: POST
- **URL**: `/login`
- **Content-Type**: `application/json`

#### Request Body
The request body must be a JSON object with the following required fields:

- `email` (string): The user's email address. Must be a valid email format.
- `password` (string): The user's password. Must be at least 5 characters long.

Example request body:
```json
{
  "email": "john.doe@example.com",
  "password": "securepassword"
}
```

### Response

#### Success Response (200 OK)
- **Status Code**: 200
- **Content-Type**: `application/json`
- **Body**:
  ```json
  {
    "token": "jwt_authentication_token_here",
    "user": {
      "id": "user_id",
      "fullname": {
        "firstname": "John",
        "lastname": "Doe"
      },
      "email": "john.doe@example.com"
    }
  }
  ```

#### Error Responses

- **400 Bad Request** (Validation Errors)
  - **Status Code**: 400
  - **Content-Type**: `application/json`
  - **Body**:
    ```json
    {
      "errors": [
        {
          "msg": "Invalid Email",
          "param": "email",
          "location": "body"
        }
      ]
    }
    ```
  - Occurs when validation fails (e.g., invalid email, short password).

- **401 Unauthorized** (Invalid Credentials)
  - **Status Code**: 401
  - **Content-Type**: `application/json`
  - **Body**:
    ```json
    {
      "message": "Invalid email or password"
    }
    ```
  - Occurs when the email does not exist or the password does not match.

### Notes
- The password is compared against the hashed version stored in the database.
- A JWT token is generated and returned for authentication in subsequent requests.

## Endpoint: GET /profile

### Description
This endpoint allows authenticated users to retrieve their profile information. It requires a valid JWT token in the Authorization header or cookie.

### Request
- **Method**: GET
- **URL**: `/profile`
- **Headers**:
  - `Authorization`: `Bearer <jwt_token>` (optional if token is in cookie)
- **Cookies**:
  - `token`: `<jwt_token>` (optional if token is in header)

#### Request Body
No request body required.

### Response

#### Success Response (200 OK)
- **Status Code**: 200
- **Content-Type**: `application/json`
- **Body**:
  ```json
  {
    "id": "user_id",
    "fullname": {
      "firstname": "John",
      "lastname": "Doe"
    },
    "email": "john.doe@example.com"
  }
  ```

#### Error Responses

- **401 Unauthorized** (Invalid or Missing Token)
  - **Status Code**: 401
  - **Content-Type**: `application/json`
  - **Body**:
    ```json
    {
      "message": "Unauthorized"
    }
    ```
  - Occurs when the JWT token is missing, invalid, or expired.

### Notes
- Authentication is required for this endpoint.
- The response contains the user's profile information excluding sensitive data like passwords.

## Endpoint: GET /logout

### Description
This endpoint allows authenticated users to log out by invalidating their JWT token. The token is added to a blacklist and will expire after 24 hours.

### Request
- **Method**: GET
- **URL**: `/logout`
- **Headers**:
  - `Authorization`: `Bearer <jwt_token>` (optional if token is in cookie)
- **Cookies**:
  - `token`: `<jwt_token>` (optional if token is in header)

#### Request Body
No request body required.

### Response

#### Success Response (200 OK)
- **Status Code**: 200
- **Content-Type**: `application/json`
- **Body**:
  ```json
  {
    "message": "Logged out"
  }
  ```

#### Error Responses

- **401 Unauthorized** (Invalid or Missing Token)
  - **Status Code**: 401
  - **Content-Type**: `application/json`
  - **Body**:
    ```json
    {
      "message": "Unauthorized"
    }
    ```
  - Occurs when the JWT token is missing, invalid, or expired.

### Notes
- Authentication is required for this endpoint.
- The JWT token is added to a blacklist to prevent further use.
- Blacklisted tokens automatically expire after 24 hours.
- The token cookie is cleared on the client side.