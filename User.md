## 1. Get user info

**Endpoint:** `GET /users/{userId}`

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|

**Response Data:**

|Code|Description|
|-|-|
|200|Return information of <br/>an user except password_hashed|

  Example:

## 2. Get list events by user's id

**Endpoint:** `GET /users/{userId}/events`

**Header:**

|Key|Value|
|-|-|
|Authorization|Bearer {token}|
|Content-type|application/json|

**Response Data:**

|Code|Description|
|-|-|
|200|Return list events that associate with <br/>an user|

  Example: