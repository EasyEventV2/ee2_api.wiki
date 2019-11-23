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
|200|Return information of an user except password_hashed|```data: { "username": "admin",
        "email": "admin@easy-event.dev",
        "phone_number": "+84123456789",
        "full_name": "Adminstrator",
        "account_type": "admin" }```|
