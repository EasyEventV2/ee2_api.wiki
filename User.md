## 1. Get user info

**Endpoint:** `GET /users/{userId}`

**Header:**

|Key|Value|
|-|-|
|Authorization|Bearer {token}|
|Content-type|application/json|

**Response Data:**

  1.1. Success


|Code|Description|Example|
|-|-|-|
|200|Return information of <br/>an user except password_hashed|`"data":{`<br/>`"username": "admin",`<br/>`"email": "admin@ee2.namdaoduy.dev",`<br/>`"phone_number": "+84123456789",`<br/>`"full_name": "Adminstrator",`<br/>`"account_type": "admin"`<br/>`}`|
