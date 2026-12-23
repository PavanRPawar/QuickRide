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

# Captain API

The captain routes are mounted at `/captains`.

## `POST /captains/register`

Creates a captain account and returns an authentication token with the created captain.

### Request body

Set `Content-Type: application/json`.

```jsonc
{
  "fullname": {
    "firstname": "Sam", // Required: string with at least 3 characters.
    "lastname": "Rider" // Optional: if provided, at least 3 characters.
  },
  "email": "sam@example.com", // Required: must be a valid email address.
  "password": "secure123", // Required: at least 6 characters.
  "vehicle": {
    "color": "Black", // Required: at least 3 characters.
    "plate": "MH12AB1234", // Required: at least 3 characters.
    "capacity": 4, // Required: integer of at least 1.
    "vehicleType": "car" // Required: "car", "motorcycle", or "auto".
  }
}
```

### Responses

#### `201 Created`

```jsonc
{
  "token": "<generated-jwt-token>", // JWT expires after 24 hours.
  "captain": {
    "_id": "674a1f2c9b8e3d0012345678",
    "fullname": {
      "firstname": "Sam",
      "lastname": "Rider"
    },
    "email": "sam@example.com",
    "status": "inactive", // Default status; allowed values are "active" or "inactive".
    "vehicle": {
      "color": "Black",
      "plate": "MH12AB1234",
      "capacity": 4,
      "vehicleType": "car"
    }
  }
}
```

The hashed password is not included in this response shape because it is excluded by the model's `select: false` setting.

#### `400 Bad Request`

When one or more request fields fail validation:

```jsonc
{
  "errors": [
    {
      "msg": "Invalid Email" // Example; the message depends on the failed field.
    }
  ]
}
```

When a captain with the provided email already exists:

```jsonc
{
  "message": "Captain already exist"
}
```

## `POST /captains/login`

Authenticates a captain with an email address and password.

### Request body

Set `Content-Type: application/json`.

```jsonc
{
  "email": "sam@example.com", // Required: must be a valid email address.
  "password": "secure123" // Required: at least 6 characters.
}
```

### Responses

#### `200 OK`

```jsonc
{
  "token": "<generated-jwt-token>", // JWT expires after 24 hours.
  "captain": {
    "_id": "674a1f2c9b8e3d0012345678",
    "fullname": {
      "firstname": "Sam",
      "lastname": "Rider"
    },
    "email": "sam@example.com",
    "password": "$2b$10$<bcrypt-hash>", // The login query explicitly selects the password field.
    "status": "inactive",
    "vehicle": {
      "color": "Black",
      "plate": "MH12AB1234",
      "capacity": 4,
      "vehicleType": "car"
    }
  }
}
```

The controller also sets a `token` cookie on successful login.

#### `400 Bad Request`

```jsonc
{
  "errors": [
    {
      "msg": "Invalid Email" // Example; the message depends on the failed field.
    }
  ]
}
```

#### `401 Unauthorized`

```jsonc
{
  "message": "Invalid email or password"
}
```

## `GET /captains/profile`

Returns the authenticated captain's profile.

### Authentication

Send the JWT in the `Authorization` header using the Bearer scheme, or as a `token` cookie:

```http
Authorization: Bearer <generated-jwt-token>
```

### Request body

No request body is required.

### Responses

#### `200 OK`

```jsonc
{
  "captain": {
    "_id": "674a1f2c9b8e3d0012345678",
    "fullname": {
      "firstname": "Sam",
      "lastname": "Rider"
    },
    "email": "sam@example.com",
    "status": "inactive",
    "vehicle": {
      "color": "Black",
      "plate": "MH12AB1234",
      "capacity": 4,
      "vehicleType": "car"
    }
  }
}
```

#### `401 Unauthorized`

```jsonc
{
  "message": "Unauthorized" // Returned for a missing, invalid, expired, or blacklisted token.
}
```

## `GET /captains/logout`

Blacklists the authenticated captain's current token and clears the `token` cookie.

### Authentication

Send the JWT in the same `Authorization: Bearer <token>` header or `token` cookie used for `/captains/profile`.

### Request body

No request body is required.

### Responses

#### `200 OK`

```jsonc
{
  "message": "Logout successfully"
}
```

The blacklist entry expires after 24 hours.

#### `401 Unauthorized`

```jsonc
{
  "message": "Unauthorized" // Returned for a missing, invalid, expired, or blacklisted token.
}
```
