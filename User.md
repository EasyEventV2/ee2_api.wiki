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

  *Example response body:*
```
{
    "data": {
        "username": "admin",
        "email": "admin@easy-event.net",
        "phone_number": "+84123456789",
        "full_name": "Admin Z",
        "account_type": "admin"
    }
}
```

## 2. Get list events by user's id

**Endpoint:** `GET /users/{userId}/events`

**Parameters:**
  - `p: Number` (page for pagination)

**Header:**

|Key|Value|
|-|-|
|Authorization|Bearer {token}|
|Content-type|application/json|

**Response Data:**

|Code|Description|
|-|-|
|200|Return list events that associate with <br/>an user|

  *Example response body:*
```
{
    "data": {
        "totalPages": 1,
        "currentPage": 1,
        "itemsPerPage": 10,
        "totalItems": 3,
        "itemsList": [
            {
                "event": {
                    "_id": <event1Id>,
                    "name": "EE1 Event",
                    "start_time": "2020-05-18T16:00:00.000Z",
                    "end_time": "2020-05-19T16:00:00.000Z"
                },
                "users": [
                    <userId>
                ],
                "name": "admin",
                "role": <roleId>
            },
            {
                ...
            },
            {
                ...
            }
        ]
    }
}
```

## 3. Sign up

**End point:** `POST /users`

**Header:** 

|Key|Value|
|-|-|
|Content-type|application/json|

**Body:**
```
{
	"userInfo": {
		"username":<username>,
		"email": <email>,
		"password": <password>,
		"fullName": <full_name>,
		"phoneNumber": <phone_number>
	}
}
```

**Response Data:**

|Code|Description|
|-|-|
|200|Return new user that has been created <br/> with default account type is normal|

  *Example response body*
```
{
    "data": {
        "savedUser": {
            "_id": <uid>,
            "username": <username>,
            "password_hashed": <passwordHashed>,
            "email": <email>,
            "email_verified": false, (default)
            "phone_number": <phoneNumber>,
            "full_name": <fullName>,
            "account_type": "normal" (default)
        }
    }
}
```