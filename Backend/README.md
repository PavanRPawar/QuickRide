# User Registration API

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
