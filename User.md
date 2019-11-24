## 1. Get user info

**Endpoint:** `GET /users/{userId}`

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|

**Response Data:**

|Code|Description|Example|
|-|-|-|
|200|Return information of <br/>an user except password_hashed|`{`<br/>`"username": "admin",`<br/>`"email": "admin@ee2.namdaoduy.dev",`<br/>`"phone_number": "+84123456789",`<br/>`"full_name": "Adminstrator",`<br/>`"account_type": "admin"`<br/>`}`|

## 2. Get list events by user's id

**Endpoint:** `GET /users/{userId}/events`

**Header:**

|Key|Value|
|-|-|
|Authorization|Bearer {token}|
|Content-type|application/json|

**Response Data:**

|Code|Description|Example|
|-|-|-|
|200|Return list events that associate with <br/>an user||