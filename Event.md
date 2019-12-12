## 1. Get list of public events

**Endpoint:** `GET /events`

**Parameter:**
  - `p=<Number>` (pagination)

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|

**Response Data:**

|Code|Description|
|-|-|
|200|Return list of all public events|

*Example response body:*
```
{
    {
    "data": {
        "totalPages": 1,
        "currentPage": 1,
        "itemsPerPage": 20,
        "totalItems": 5,
        "listItems": [
            {
                "category": [
                    {
                        "_id": <category_id>,
                        "value": <category_name>
                    }
                ],
                "_id": <event_id>",
                "name": <event_name>,
                "start_time": <{Timestamp} start_time>,
                "end_time": <{Timestamp} end_time>
            },
            {
                ...
            },
            {
            },
            {
            },
            {
            }
        ]
    }
}

}
```

## 2. Get details of an event

**Endpoint:** `GET /events/{eventId}`

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|

**Response Data:**

|Code|Description|
|-|-|
|200|Return information of event by given Id|

*Example response body:*
```
{
    "data": {
        "contact": {
            "phone_number": "+84123456789",
            "email": "event-admin@gmail.com",
            "facebook": "fb.com/event",
            "website": "easy-event.com"
        },
        "location": {
            "place": "Easy-Event Building",
            "address": "Hanoi",
            "latitude": 21.021916,
            "longitude": 105.7840494
        },
        "category": [
            <categoryId>
        ],
        "_id": <eventId>,
        "name": "Easy Event",
        "description": "Easy Event",
        "start_time": "2020-05-18T16:00:00.000Z",
        "end_time": "2020-05-19T16:00:00.000Z"
    }
}
```

## 3. Get Guests list by EventId

**Endpoint:** `GET 'events/{eventId}/guests`

**Parameter:**
  - `p: Number` (page for pagination)'
**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|
|Authorization|Bearer {token}|

**Response Data:**

|Code|Description|
|-|-|
|200|Return guests list of an event that matches given Id|

*Example response body:*
```
{
    "data": {
        "totalPages": 1,
        "currentPage": 1,
        "itemsPerPage": 10,
        "totalItems": 2,
        "listItems": [
            {
                "info": {
                    "phone_number": "+84123456789,
                    "gender": "male",
                    "major": "IT",
                    "something": "answer"
                },
                "status": {
                    "email_verified": true,
                    "ticket_approved": false
                },
                "ticket": {
                    "code": null,
                    "issue_at": null,
                    "checkin_at": null
                },
                "user": null,
                "_id": <guestId>,
                "event": <eventId>,
                "email": <guestEmail>"
            },
            {
                ...
            }
        ]
    }
}
```

