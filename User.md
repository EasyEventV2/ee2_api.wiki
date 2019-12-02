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
    "data": [
        {
            "event": {
                "contact": {
                    "phone_number": "+84123123123",
                    "email": "googleio@gmail.com",
                    "facebook": "fb.com/io",
                    "website": "google.com"
                },
                "category": [
                    <categoryIds>
                ],
                "_id": <eventId>,
                "name": "Google I/O",
                "description": "Powered by Google",
                "start_time": "2016-05-18T16:00:00.000Z",
                "end_time": "2016-05-19T16:00:00.000Z"
            }
        }
    ]
}
```