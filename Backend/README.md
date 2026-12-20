# User API

## `POST /users/register`

Creates a user account and returns an authentication token with the created user.

### Request

Send a JSON body with the following fields:

| Field | Required | Rules |
| --- | --- | --- |
| `email` | Yes | Must be a valid email address. |
| `fullname.firstname` | Yes | Must be at least 3 characters long. |
| `fullname.lastname` | No | Optional; if provided, must be at least 3 characters long. |
| `password` | Yes | Must be at least 6 characters long. |

Example:

```json
{
  "fullname": {
    "firstname": "Alex",
    "lastname": "Rider"
  },
  "email": "alex@example.com",
  "password": "secure123"
}
```

Set the request `Content-Type` to `application/json`.

### Responses

#### `201 Created`

Registration succeeded. For example, the response has this shape (the token, ID, and hash below are illustrative):

```json
{
  "token": "<generated-jwt-token>",
  "user": {
    "_id": "674a1f2c9b8e3d0012345678",
    "fullname": {
      "firstname": "Alex",
      "lastname": "Rider"
    },
    "email": "alex@example.com",
    "password": "$2b$10$<bcrypt-hash>"
  }
}
```

The controller currently returns the created user document, which may include the hashed password.

#### `400 Bad Request`

One or more request fields failed validation. The response contains the validation errors:

```json
{
  "errors": [
    {
      "msg": "Invalid Email"
    }
  ]
}
```

## `POST /users/login`

Authenticates an existing user with an email address and password, then returns an authentication token and the user.

### Request

Send a JSON body with these fields:

| Field | Required | Rules |
| --- | --- | --- |
| `email` | Yes | Must be a valid email address. |
| `password` | Yes | Must be at least 6 characters long. |

Example:

```json
{
  "email": "alex@example.com",
  "password": "secure123"
}
```

Set the request `Content-Type` to `application/json`.

### Responses

#### `200 OK`

Login succeeded. The response contains an authentication token and the user:

```json
{
  "token": "<generated-jwt-token>",
  "user": {
    "_id": "674a1f2c9b8e3d0012345678",
    "fullname": {
      "firstname": "Alex",
      "lastname": "Rider"
    },
    "email": "alex@example.com",
    "password": "$2b$10$<bcrypt-hash>"
  }
}
```

The current controller includes the stored password hash in the returned user document.

#### `400 Bad Request`

The email or password failed validation. The response contains the validation errors:

```json
{
  "errors": [
    {
      "msg": "Invalid Email"
    }
  ]
}
```

#### `401 Unauthorized`

The email address was not found or the password did not match:

```json
{
  "message": "Invalid email or password"
}
```

## `GET /users/profile`

Returns the profile of the authenticated user.

### Authentication

Send the JWT in the `Authorization` header using the Bearer scheme, or as a `token` cookie:

```http
Authorization: Bearer <generated-jwt-token>
```

### Responses

#### `200 OK`

Returns the authenticated user's profile:

```json
{
  "_id": "674a1f2c9b8e3d0012345678",
  "fullname": {
    "firstname": "Alex",
    "lastname": "Rider"
  },
  "email": "alex@example.com"
}
```

#### `401 Unauthorized`

The token is missing, invalid, expired, or blacklisted:

```json
{
  "message": "Unauthorized"
}
```

## `GET /users/logout`

Logs out the authenticated user by clearing the `token` cookie and blacklisting the current token. The blacklist entry expires after 24 hours.

### Authentication

Authenticate using the same `Authorization: Bearer <token>` header or `token` cookie shown for `/users/profile`.

### Responses

#### `200 OK`

```json
{
  "message": "Logged out"
}
```

#### `401 Unauthorized`

The token is missing, invalid, expired, or blacklisted:

```json
{
  "message": "Unauthorized"
}
```
