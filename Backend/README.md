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

The captain routes are mounted at `/captains`. Only captain registration is currently enabled.

## `POST /captains/register`

Creates a captain account and returns an authentication token with the created captain.

### Request

Send a JSON body with the following fields:

| Field | Required | Rules |
| --- | --- | --- |
| `fullname.firstname` | Yes | Must be at least 3 characters long. |
| `fullname.lastname` | No | If provided, must be at least 3 characters long. |
| `email` | Yes | Must be a valid email address. |
| `password` | Yes | Must be at least 6 characters long. |
| `vehicle.color` | Yes | Must be at least 3 characters long. |
| `vehicle.plate` | Yes | Must be at least 3 characters long. |
| `vehicle.capacity` | Yes | Must be an integer of at least 1. |
| `vehicle.vehicleType` | Yes | Must be `car`, `motorcycle`, or `auto`. |

Example:

```json
{
  "fullname": {
    "firstname": "Sam",
    "lastname": "Rider"
  },
  "email": "sam@example.com",
  "password": "secure123",
  "vehicle": {
    "color": "Black",
    "plate": "MH12AB1234",
    "capacity": 4,
    "vehicleType": "car"
  }
}
```

Set the request `Content-Type` to `application/json`.

### Responses

#### `201 Created`

Registration succeeded. The response contains a 24-hour JWT and the created captain:

```json
{
  "token": "<generated-jwt-token>",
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

The password field is excluded from query results by the model's `select: false` setting.

#### `400 Bad Request`

Returned when one or more request fields fail validation:

```json
{
  "errors": [
    {
      "msg": "Invalid Email"
    }
  ]
}
```

Returned when a captain with the provided email already exists:

```json
{
  "message": "Captain already exist"
}
```

### Currently unavailable routes

The captain login, profile, and logout route implementations are present as commented code and are not currently registered by the router. The following endpoints are therefore not available until they are enabled:

- `POST /captains/login`
- `GET /captains/profile`
- `GET /captains/logout`
