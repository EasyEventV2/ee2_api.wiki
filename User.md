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
|200|Return information of <br/>an user except password_hashed|`"data":{`<br/>`&nbsp;&nbsp;"username": "nam001",`<br/>`"email": "nam+001@namdaoduy.dev",`<br/>`"phone_number": "+8412312312312",`<br/>`"full_name": "",`<br/>`"account_type": "normal"}`|
