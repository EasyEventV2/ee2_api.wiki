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
|200|Return list events that associate with <br/>an user|```[
        {
            "event": {
                "contact": {
                    "phone_number": "+84123123123",
                    "email": "googleio@gmail.com",
                    "facebook": "fb.com/io",
                    "website": "google.com"
                },
                "category": [
                    "5daef1080e604dd62340ef97"
                ],
                "_id": "5daeec120e604dd62340ef8a",
                "name": "Google I/O Extends Hanoi 2020",
                "description": "Su kien chan vl",
                "start_time": "2016-05-18T16:00:00.000Z",
                "end_time": "2016-05-19T16:00:00.000Z"
            }
        }```|